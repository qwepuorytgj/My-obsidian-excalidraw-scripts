---
NoteID: ID-20260716-155008-261
zhihu-title: obsidian excalidraw 脚本 Normalize Selected Arrows 代码
zhihu-topics:
  - excalidraw脚本
  - obsidian
zhihu-link: https://zhuanlan.zhihu.com/p/2061117754141324233
zhihu-created-at: 2026-07-16 16:00
share_link: https://share.note.sx/gpnfbd5o
share_updated: 2026-07-16T17:16:03+08:00
created: 20260716-155007
modified: 20260716-171532
mindmap-plugin:
↑:
  - "[[✅工具与技巧]]"
aliases:
↓:
  - "[[与元素中心对齐]]"
  - "[[与边的中点对齐]]"
tags:
zhihu-updated-at: 2026-07-16 17:16
---
# 官方市场下载的 Normalize Selected Arrows 失效了，运行起来完全没有反应，借助AI写了个新的

- 复制以下所有，再删除脚本文档中的所有，然后粘贴为纯文本

## 与元素中心对齐

- 示例图
	- ![excalidraw脚本NormalizeSelectedArrows代码-2026-0716-17:10:06-2*367](https://mouspock-1314119869.cos.ap-beijing.myqcloud.com/COSplugin/excalidraw脚本NormalizeSelectedArrows代码-2026-0716-17:10:06-2.png) 
- svg样式
	- ![excalidraw脚本NormalizeSelectedArrows代码-2026-0716-22:51:53-3](https://mouspock-1314119869.cos.ap-beijing.myqcloud.com/COSplugin/excalidraw脚本NormalizeSelectedArrows代码-2026-0716-22:51:53-3.png)

```
/*
原Normalize Selected Arrows脚本：与元素中心对齐
*/

if(!ea.verifyMinimumPluginVersion || !ea.verifyMinimumPluginVersion("1.5.21")) {
    new Notice("This script requires a newer version of Excalidraw. Please install the latest version.");
    return;
}

const activeLeaf = app.workspace.getLeavesOfType('excalidraw')
    .find(function(leaf) { return leaf.view === app.workspace.activeLeaf.view; }) 
    || app.workspace.getLeavesOfType('excalidraw')[0];

if(activeLeaf && activeLeaf.view) {
    ea.setView(activeLeaf.view);
}

let settings = ea.getScriptSettings();
if(!settings["Gap"]) {
    settings = {
        "Gap" : {
            value: 8,
            description: "The value of the gap between the connection line and the element, which must be greater than 0. If you want the connector to be next to the element, set it to 1."
        }
    };
    ea.setScriptSettings(settings);
}

let gapValue = settings["Gap"].value;

const selectedIndividualArrows = ea.getMaximumGroups(ea.getViewSelectedElements())
    .reduce(function(result, g) { return result.concat(g.filter(function(el) { return el.type === 'arrow'; })); }, []);

if(selectedIndividualArrows.length === 0) {
    new Notice("No arrows selected");
    return;
}

const allElements = ea.getViewElements();
const excalidrawAPI = activeLeaf.view.excalidrawAPI;
let modifiedCount = 0;

// 辅助函数：计算边界上的点（从中心到交点的射线与边界的交点）
function getBoundaryPoint(el, intersectX, intersectY) {
    const cx = el.x + el.width / 2;
    const cy = el.y + el.height / 2;
    const dx = intersectX - cx;
    const dy = intersectY - cy;
    
    if (dx === 0 && dy === 0) {
        return [cx + el.width / 2, cy]; // 默认右边缘中点
    }
    
    const absDx = Math.abs(dx);
    const absDy = Math.abs(dy);
    const scaleX = (el.width / 2) / absDx;
    const scaleY = (el.height / 2) / absDy;
    const scale = Math.min(scaleX, scaleY);
    
    return [cx + dx * scale, cy + dy * scale];
}

// 辅助函数：计算 fixedPoint
function getFixedPoint(el, boundaryX, boundaryY) {
    return [
        (boundaryX - el.x) / el.width,
        (boundaryY - el.y) / el.height
    ];
}

// 辅助函数：计算 focus（旧版格式）
function getFocus(el, boundaryX, boundaryY) {
    const cx = el.x + el.width / 2;
    const cy = el.y + el.height / 2;
    const dx = boundaryX - cx;
    const dy = boundaryY - cy;
    
    if (Math.abs(dx) / (el.width / 2) > Math.abs(dy) / (el.height / 2)) {
        // 垂直边缘（左或右）
        return dy / (el.height / 2);
    } else {
        // 水平边缘（上或下）
        return dx / (el.width / 2);
    }
}

for(let i = 0; i < selectedIndividualArrows.length; i++) {
    const arrow = selectedIndividualArrows[i];
    const startBindingEl = allElements.find(function(el) { return el.id === ((arrow.startBinding || {}).elementId); });
    const endBindingEl = allElements.find(function(el) { return el.id === ((arrow.endBinding || {}).elementId); });
    
    let modified = false;
    
    // ===== 处理起点 =====
    if(startBindingEl) {
        const aX = startBindingEl.x + startBindingEl.width / 2;
        const bX = (arrow.points.length <= 2 && endBindingEl) 
            ? endBindingEl.x + endBindingEl.width / 2 
            : arrow.x + arrow.points[1][0];
        const aY = startBindingEl.y + startBindingEl.height / 2;
        const bY = (arrow.points.length <= 2 && endBindingEl) 
            ? endBindingEl.y + endBindingEl.height / 2 
            : arrow.y + arrow.points[1][1];

        const intersectA = ea.intersectElementWithLine(
            startBindingEl,
            [bX, bY],
            [aX, aY],
            gapValue
        );

        if(intersectA.length > 0) {
            // 更新绘制路径
            arrow.points[0] = [0, 0];
            for(let j = 1; j < arrow.points.length; j++) {
                arrow.points[j][0] -= intersectA[0][0] - arrow.x;
                arrow.points[j][1] -= intersectA[0][1] - arrow.y;
            }
            arrow.x = intersectA[0][0];
            arrow.y = intersectA[0][1];
            
            // 计算边界上的点
            const boundaryPoint = getBoundaryPoint(startBindingEl, intersectA[0][0], intersectA[0][1]);
            const fixedPoint = getFixedPoint(startBindingEl, boundaryPoint[0], boundaryPoint[1]);
            const focus = getFocus(startBindingEl, boundaryPoint[0], boundaryPoint[1]);
            
            // 更新绑定数据（同时支持新版 fixedPoint 和旧版 focus）
            arrow.startBinding = {
                elementId: startBindingEl.id,
                fixedPoint: fixedPoint,
                mode: "orbit",
                focus: focus,
                gap: gapValue
            };
            
            arrow.version = (arrow.version || 0) + 1;
            arrow.versionNonce = Date.now();
            modified = true;
        }
    }
    
    // ===== 处理终点 =====
    if(endBindingEl) {
        const aX = endBindingEl.x + endBindingEl.width / 2;
        const bX = (arrow.points.length <= 2 && startBindingEl) 
            ? startBindingEl.x + startBindingEl.width / 2 
            : arrow.x + arrow.points[arrow.points.length - 2][0];
        const aY = endBindingEl.y + endBindingEl.height / 2;
        const bY = (arrow.points.length <= 2 && startBindingEl) 
            ? startBindingEl.y + startBindingEl.height / 2 
            : arrow.y + arrow.points[arrow.points.length - 2][1];

        const intersectA = ea.intersectElementWithLine(
            endBindingEl,
            [bX, bY],
            [aX, aY],
            gapValue
        );

        if(intersectA.length > 0) {
            // 更新绘制路径
            arrow.points[arrow.points.length - 1] = [
                intersectA[0][0] - arrow.x, 
                intersectA[0][1] - arrow.y
            ];
            
            // 计算边界上的点
            const boundaryPoint = getBoundaryPoint(endBindingEl, intersectA[0][0], intersectA[0][1]);
            const fixedPoint = getFixedPoint(endBindingEl, boundaryPoint[0], boundaryPoint[1]);
            const focus = getFocus(endBindingEl, boundaryPoint[0], boundaryPoint[1]);
            
            // 更新绑定数据（同时支持新版 fixedPoint 和旧版 focus）
            arrow.endBinding = {
                elementId: endBindingEl.id,
                fixedPoint: fixedPoint,
                mode: "orbit",
                focus: focus,
                gap: gapValue
            };
            
            arrow.version = (arrow.version || 0) + 1;
            arrow.versionNonce = Date.now();
            modified = true;
        }
    }
    
    if(modified) modifiedCount++;
}

if(modifiedCount > 0 && excalidrawAPI) {
    const sceneElements = excalidrawAPI.getSceneElements();
    const updatedElements = sceneElements.map(function(el) {
        const updated = selectedIndividualArrows.find(function(a) { return a.id === el.id; });
        return updated ? Object.assign({}, updated) : el;
    });
    
    excalidrawAPI.updateScene({ elements: updatedElements });
    new Notice("Normalized " + modifiedCount + " arrows (with binding updated)");
} else {
    new Notice("No arrows were modified");
}
```

## 与边的中点对齐

- AB元素之间的连接，有4中情况：B在A的左边，右边，上边，下边
- 而元素A在上下左右都会有一个“中心”点：相当于一个矩形4条边每个边的中心点
- 这个脚本实现的是：让B在A4个方向任意的一个方向上时，绑定到最近的边的中心点上
	- 比如将A的周围以`X`的方式分割成4个区域，`X`的中心即A元素的中心，然后B落在上方即与A的上边的中心点连接，落在左边即与A的左边的中心点连接，以此类推
	- 那对应的，B也以`X`的方式被分割成4个区域，再看A落在B的哪个区域，即与B的最近边的中心连接
	- 注：A不一定是矩形，也可能是圆、文本框或是一段文本本身
- 示例图：
	- ![excalidraw脚本NormalizeSelectedArrows代码-2026-0716-17:15:10-3*383](https://mouspock-1314119869.cos.ap-beijing.myqcloud.com/COSplugin/excalidraw脚本NormalizeSelectedArrows代码-2026-0716-17:15:10-3.png)
- svg样式：
	- ![excalidraw脚本NormalizeSelectedArrows代码-2026-0716-22:49:35-1](https://mouspock-1314119869.cos.ap-beijing.myqcloud.com/COSplugin/excalidraw脚本NormalizeSelectedArrows代码-2026-0716-22:49:35-1.png) 

```
/*
原Normalize Selected Arrows脚本：与边的中点对齐
*/

if(!ea.verifyMinimumPluginVersion || !ea.verifyMinimumPluginVersion("1.5.21")) {
    new Notice("This script requires a newer version of Excalidraw. Please install the latest version.");
    return;
}

const activeLeaf = app.workspace.getLeavesOfType('excalidraw')
    .find(function(leaf) { return leaf.view === app.workspace.activeLeaf.view; })
    || app.workspace.getLeavesOfType('excalidraw')[0];

if(activeLeaf && activeLeaf.view) {
    ea.setView(activeLeaf.view);
}

let settings = ea.getScriptSettings();
if(!settings["Gap"]) {
    settings = {
        "Gap" : {
            value: 0, 
        }
    };
    ea.setScriptSettings(settings);
}

let gapValue = settings["Gap"].value;

const selectedIndividualArrows = ea.getMaximumGroups(ea.getViewSelectedElements())
    .reduce(function(result, g) { return result.concat(g.filter(function(el) { return el.type === 'arrow'; })); }, []);

if(selectedIndividualArrows.length === 0) {
    new Notice("No arrows selected");
    return;
}

const allElements = ea.getViewElements();
const excalidrawAPI = activeLeaf.view.excalidrawAPI;
let modifiedCount = 0;

// 判断方向（X型分区）
function getDirection(fromEl, toX, toY) {
    const cx = fromEl.x + fromEl.width / 2;
    const cy = fromEl.y + fromEl.height / 2;
    const dx = toX - cx;
    const dy = toY - cy;
    if (Math.abs(dx) >= Math.abs(dy)) {
        return dx >= 0 ? 0 : 2; // 右:0, 左:2
    } else {
        return dy >= 0 ? 1 : 3; // 下:1, 上:3
    }
}

// 获取边中点的 fixedPoint
function getFixedPointForDirection(el, direction) {
    switch(direction) {
        case 0: return [1, 0.5];   // 右
        case 1: return [0.5, 1];   // 下
        case 2: return [0, 0.5];   // 左
        case 3: return [0.5, 0];   // 上
    }
    return [0.5, 0.5];
}

// 获取边中点的实际坐标（不带 gap）
function getEdgeCenter(el, direction) {
    const cx = el.x + el.width / 2;
    const cy = el.y + el.height / 2;
    switch(direction) {
        case 0: return [el.x + el.width, cy];
        case 1: return [cx, el.y + el.height];
        case 2: return [el.x, cy];
        case 3: return [cx, el.y];
    }
    return [cx, cy];
}

let updatedElementIds = [];

for(let i = 0; i < selectedIndividualArrows.length; i++) {
    const arrow = selectedIndividualArrows[i];
    const startBindingEl = allElements.find(function(el) { return el.id === ((arrow.startBinding || {}).elementId); });
    const endBindingEl = allElements.find(function(el) { return el.id === ((arrow.endBinding || {}).elementId); });
    
    let modified = false;
    
    // 处理起点
    if(startBindingEl) {
        let refX, refY;
        if (endBindingEl) {
            refX = endBindingEl.x + endBindingEl.width / 2;
            refY = endBindingEl.y + endBindingEl.height / 2;
        } else {
            refX = arrow.x + arrow.points[1][0];
            refY = arrow.y + arrow.points[1][1];
        }
        
        const dir = getDirection(startBindingEl, refX, refY);
        const fixedPoint = getFixedPointForDirection(startBindingEl, dir);
        const edgeCenter = getEdgeCenter(startBindingEl, dir);
        
        // 手动设置箭头起点到边中点（不带 gap）
        arrow.points[0] = [0, 0];
        for(let j = 1; j < arrow.points.length; j++) {
            arrow.points[j][0] -= edgeCenter[0] - arrow.x;
            arrow.points[j][1] -= edgeCenter[1] - arrow.y;
        }
        arrow.x = edgeCenter[0];
        arrow.y = edgeCenter[1];
        
        // 绑定数据：orbit 模式，focus=0，gap=gapValue
        arrow.startBinding = {
            elementId: startBindingEl.id,
            fixedPoint: fixedPoint,
            mode: "orbit",
            focus: 0,
            gap: gapValue
        };
        
        arrow.version = (arrow.version || 0) + 1;
        arrow.versionNonce = Date.now();
        modified = true;
        if (updatedElementIds.indexOf(startBindingEl.id) < 0) updatedElementIds.push(startBindingEl.id);
    }
    
    // 处理终点
    if(endBindingEl) {
        let refX, refY;
        if (startBindingEl) {
            refX = startBindingEl.x + startBindingEl.width / 2;
            refY = startBindingEl.y + startBindingEl.height / 2;
        } else {
            refX = arrow.x + arrow.points[arrow.points.length - 2][0];
            refY = arrow.y + arrow.points[arrow.points.length - 2][1];
        }
        
        const dir = getDirection(endBindingEl, refX, refY);
        const fixedPoint = getFixedPointForDirection(endBindingEl, dir);
        const edgeCenter = getEdgeCenter(endBindingEl, dir);
        
        // 手动设置箭头终点到边中点（不带 gap）
        arrow.points[arrow.points.length - 1] = [
            edgeCenter[0] - arrow.x,
            edgeCenter[1] - arrow.y
        ];
        
        arrow.endBinding = {
            elementId: endBindingEl.id,
            fixedPoint: fixedPoint,
            mode: "orbit",
            focus: 0,
            gap: gapValue
        };
        
        arrow.version = (arrow.version || 0) + 1;
        arrow.versionNonce = Date.now();
        modified = true;
        if (updatedElementIds.indexOf(endBindingEl.id) < 0) updatedElementIds.push(endBindingEl.id);
    }
    
    if(modified) {
        modifiedCount++;
        if (updatedElementIds.indexOf(arrow.id) < 0) updatedElementIds.push(arrow.id);
    }
}

if(modifiedCount > 0 && excalidrawAPI) {
    const sceneElements = excalidrawAPI.getSceneElements();
    const updatedElements = sceneElements.map(function(el) {
        if (updatedElementIds.indexOf(el.id) >= 0) {
            const updatedArrow = selectedIndividualArrows.find(function(a) { return a.id === el.id; });
            if (updatedArrow) {
                return Object.assign({}, updatedArrow);
            }
            const refreshed = Object.assign({}, el);
            refreshed.version = (refreshed.version || 0) + 1;
            refreshed.versionNonce = Date.now();
            return refreshed;
        }
        return el;
    });
    excalidrawAPI.updateScene({ elements: updatedElements });
}
```

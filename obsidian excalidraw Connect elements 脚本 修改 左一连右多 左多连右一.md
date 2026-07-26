---
NoteID: ID-20260716-224433-585
zhihu-title: obsidian excalidraw Connect elements脚本 修改 左一连右多 左多连右一
zhihu-topics:
  - excalidraw脚本
  - obsidian
zhihu-link: https://zhuanlan.zhihu.com/p/2061223696333902879
share_link: https://share.note.sx/iwa5ft55
share_updated: 2026-07-16T23:00:20+08:00
created: 20260716-224433
modified: 20260716-230045
mindmap-plugin:
↑:
  - "[[✅工具与技巧]]"
aliases:
↓:
  - "[[左1→右多]]"
  - "[[左多→右1]]"
tags:
zhihu-created-at: 2026-07-16 23:01
---
# obsidian excalidraw Connect elements脚本 修改 左一连右多 左多连右一

## 左1→右多

- 将最左边的元素与右边的所有元素建立箭头连接
- svg样式
	- ![obsidianexcalidrawConnectelements脚本修改左一连右多左多连右一-2026-0716-22:59:23-2](https://mouspock-1314119869.cos.ap-beijing.myqcloud.com/COSplugin/obsidianexcalidrawConnectelements脚本修改左一连右多左多连右一-2026-0716-22:59:23-2.png) 

```
/*
原Connect elements脚本：左1→右多
*/

if(!ea.verifyMinimumPluginVersion || !ea.verifyMinimumPluginVersion("1.5.21")) {
  new Notice("This script requires a newer version of Excalidraw. Please install the latest version.");
  return;
}

settings = ea.getScriptSettings();
if(!settings["Starting arrowhead"]) {
	settings = {
	  "Starting arrowhead" : {
			value: "none",
      valueset: ["none","arrow","triangle","bar","dot"]
		},
		"Ending arrowhead" : {
			value: "triangle",
      valueset: ["none","arrow","triangle","bar","dot"]
		}
	};
	ea.setScriptSettings(settings);
}

const arrowStart = settings["Starting arrowhead"].value === "none" ? null : settings["Starting arrowhead"].value;
const arrowEnd = settings["Ending arrowhead"].value === "none" ? null : settings["Ending arrowhead"].value;

const elements = ea.getViewSelectedElements();
ea.copyViewElementsToEAforEditing(elements);

// Get all scene elements to check existing arrows
const sceneElements = ea.getExcalidrawAPI().getSceneElements();

// Get groups and filter duplicates
let groups = ea.getMaximumGroups(elements);
if(groups.length < 2) {
  new Notice("Please select at least 2 groups/elements.");
  return;
}

let cleanGroups=[];
let idList = [];
for (let group of groups) {
  let keep = true;
  for(let item of group) if(idList.includes(item.id)) keep = false;
  if(keep) {
    cleanGroups.push(group);
    idList = idList.concat(group.map(el=>el.id));
  }
}
if(cleanGroups.length < 2) {
  new Notice("Please select at least 2 groups/elements.");
  return;
}
groups = cleanGroups;

// Get largest element from each group
const groupReps = groups.map(g => ea.getLargestElement(g));

// Find leftmost group as source
let leftIndex = 0;
for (let i = 1; i < groupReps.length; i++) {
  if (groupReps[i].x < groupReps[leftIndex].x) {
    leftIndex = i;
  }
}

const leftEl = groupReps[leftIndex];
const rightEls = [];
for (let i = 0; i < groupReps.length; i++) {
  if (i !== leftIndex) rightEls.push(groupReps[i]);
}

if (rightEls.length === 0) {
  new Notice("Please select at least one element on the right side.");
  return;
}

rightEls.sort((a, b) => a.y - b.y);

// Check if arrow already exists from leftEl to rightEl
const arrowExists = (fromId, toId) => {
  return sceneElements.some(el => 
    el.type === "arrow" &&
    el.startBinding && el.startBinding.elementId === fromId &&
    el.endBinding && el.endBinding.elementId === toId
  );
};

let skipped = 0;
for (const rightEl of rightEls) {
  if (arrowExists(leftEl.id, rightEl.id)) {
    skipped++;
    continue;
  }

  ea.style.strokeColor = leftEl.strokeColor;
  ea.style.strokeWidth = leftEl.strokeWidth;
  ea.style.strokeStyle = leftEl.strokeStyle;
  ea.style.strokeSharpness = "sharp";
  ea.style.roughness = 0;

  ea.connectObjects(
    leftEl.id,
    null,
    rightEl.id,
    null, 
    {
    	endArrowHead: arrowEnd,
    	startArrowHead: arrowStart, 
    	numberOfPoints: 0
    }
  );
}

if (skipped > 0) {
  new Notice(skipped + " connection(s) already exist, skipped.");
}

ea.addElementsToView(false,false,true);
```

## 左多→右1

- 将左边的所有元素与右边1个元素建立箭头连接
- svg样式
	- ![obsidianexcalidrawConnectelements脚本修改左一连右多左多连右一-2026-0716-22:58:20-1](https://mouspock-1314119869.cos.ap-beijing.myqcloud.com/COSplugin/obsidianexcalidrawConnectelements脚本修改左一连右多左多连右一-2026-0716-22:58:20-1.png) 

```
/*
原Connect elements脚本：左多→右1
*/

if(!ea.verifyMinimumPluginVersion || !ea.verifyMinimumPluginVersion("1.5.21")) {
  new Notice("This script requires a newer version of Excalidraw. Please install the latest version.");
  return;
}

settings = ea.getScriptSettings();
if(!settings["Starting arrowhead"]) {
	settings = {
	  "Starting arrowhead" : {
			value: "none",
      valueset: ["none","arrow","triangle","bar","dot"]
		},
		"Ending arrowhead" : {
			value: "triangle",
      valueset: ["none","arrow","triangle","bar","dot"]
		}
	};
	ea.setScriptSettings(settings);
}

const arrowStart = settings["Starting arrowhead"].value === "none" ? null : settings["Starting arrowhead"].value;
const arrowEnd = settings["Ending arrowhead"].value === "none" ? null : settings["Ending arrowhead"].value;

const elements = ea.getViewSelectedElements();
ea.copyViewElementsToEAforEditing(elements);

// Get all scene elements to check existing arrows
const sceneElements = ea.getExcalidrawAPI().getSceneElements();

// Get groups and filter duplicates
let groups = ea.getMaximumGroups(elements);
if(groups.length < 2) {
  new Notice("Please select at least 2 groups/elements.");
  return;
}

let cleanGroups=[];
let idList = [];
for (let group of groups) {
  let keep = true;
  for(let item of group) if(idList.includes(item.id)) keep = false;
  if(keep) {
    cleanGroups.push(group);
    idList = idList.concat(group.map(el=>el.id));
  }
}
if(cleanGroups.length < 2) {
  new Notice("Please select at least 2 groups/elements.");
  return;
}
groups = cleanGroups;

// Get largest element from each group
const groupReps = groups.map(g => ea.getLargestElement(g));

// Find rightmost group as target
let rightIndex = 0;
for (let i = 1; i < groupReps.length; i++) {
  if (groupReps[i].x > groupReps[rightIndex].x) {
    rightIndex = i;
  }
}

const rightEl = groupReps[rightIndex];
const leftEls = [];
for (let i = 0; i < groupReps.length; i++) {
  if (i !== rightIndex) leftEls.push(groupReps[i]);
}

if (leftEls.length === 0) {
  new Notice("Please select at least one element on the left side.");
  return;
}

leftEls.sort((a, b) => a.y - b.y);

// Check if arrow already exists from leftEl to rightEl
const arrowExists = (fromId, toId) => {
  return sceneElements.some(el => 
    el.type === "arrow" &&
    el.startBinding && el.startBinding.elementId === fromId &&
    el.endBinding && el.endBinding.elementId === toId
  );
};

let skipped = 0;
for (const leftEl of leftEls) {
  if (arrowExists(leftEl.id, rightEl.id)) {
    skipped++;
    continue;
  }

  ea.style.strokeColor = leftEl.strokeColor;
  ea.style.strokeWidth = leftEl.strokeWidth;
  ea.style.strokeStyle = leftEl.strokeStyle;
  ea.style.strokeSharpness = "sharp";
  ea.style.roughness = 0;

  ea.connectObjects(
    leftEl.id,
    null,
    rightEl.id,
    null, 
    {
    	endArrowHead: arrowEnd,
    	startArrowHead: arrowStart, 
    	numberOfPoints: 0
    }
  );
}

if (skipped > 0) {
  new Notice(skipped + " connection(s) already exist, skipped.");
}

ea.addElementsToView(false,false,true);
```

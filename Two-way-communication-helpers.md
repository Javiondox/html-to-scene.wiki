# What it does?

Makes syncing an external HTML file and FoundryVTT somewhat easier.

This essentially uses two global unused objects: **FoundryVTTAccess** and **HTMLAccess** that you can access at any time from the browser's console, macros and the iframe code.

* **HTMLAccess is intended for use within FoundryVTT**, enabling direct modification of the iFrame (using <iframe>.contentWindow.document) as if you were writing on it. (Ex: `HTMLAccess.style.backgroundColor = 'red'` in a macro)

* Similarly, **FoundryVTTAccess** (called as "FoundryVTT" on the iframe) **is intended to be used in an HTML file**, enabling you to use mostly the full Foundry API, the 'game' variable and some helpers from the HTML file. (It gives a custom interface to the Foundry API without actually changing it.) (Ex: `FoundryVTT.CONFIG.debug.hooks = true;` in the iframe)

**Note:** FoundryVTTAccess doesn't interface with everything, and neither tries to. It only interfaces things that aren't canvas related (because that will be replaced).

## Why?

The main idea behind this is to lower the barrier to entry to do this type of thing, as you could theoretically do it from the get go, using vanilla JavaScript. 

Mostly because writing (or copying and pasting) `let iframe = getElementById('html-to-scene').contentWindow.document` per macro can get stale pretty fast. Meanwhile, on the HTML, you would write `FoundryVTT` instead of `window.parent`. 

As a consequence, it has a little more of setup than normal, but you will have (what is essentially) a hook that you can use to make stuff, so it is more error-prone.

## Any examples?

[See the example](https://github.com/Javiondox/html-to-scene/blob/main/foundryvttaccess.html)

# Technical stuff

## Sections of the API NOT included* in the FoundryVTTAccess object: 
* Fog Exploration
* Scene
* Embedded Document Types
* The Game Canvas
(Mostly things that affect the canvas)

*(If you need any of these, drop an issue with an example of use, and it will be added)

## Other FoundryVTTAccess objects included:
* game (Primary object variable for automation)
* CONFIG

## HTML To Scene helpers:
* updateRate (value in sync with your update selection)
* [1.2.5+] iFrameReady (calls Hook htmlToSceneIFrameReady) in FoundryVTT.
* [1.2.5+] iFrameUpdated (calls Hook htmlToSceneIFrameUpdated) in FoundryVTT.

### Minimal iframe hook (without hooks)

```js
let F;
//This will triggered exactly once, it will wait to trigger main() until it sees the FoundryVTT node.
(async () => {
	console.log("Waiting for FoundryVTT");
	while (!window.hasOwnProperty("FoundryVTT"))
		await new Promise(resolve => setTimeout(resolve, 1000));
	console.log("FoundryVTT is defined");
	F = FoundryVTT; //References "FoundryVTT" object as "F" to just make it shorter.
	main();
	...
})();
function main(){
	update();
	if(F.updateRate >= 0){
		setInterval(() => {update()}, F.updateRate) //Will sync the update rate with FoundryVTT
	}
	...
}
function update(){
	...
}
```
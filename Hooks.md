This page lists current hooks. The hooks in _cursive_ don't appear unless the user implements them in their code.

## Called by the Module
* **htmlToSceneReady**: Triggered just after inserting the iframe (and enabling the two-way communication helpers, if enabled) in the DOM.

## Called from within the iFrame
* _**htmlToSceneIFrameReady**: Triggered just after getting the FoundryVTT object._
* _**htmlToSceneIFrameUpdated**: Triggered just after a FoundryVTT object update._
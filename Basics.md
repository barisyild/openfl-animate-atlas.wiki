## Creating tile from AnimateAtlasSheet

```haxe
var train:AnimateAtlasTileContainer = AnimateAtlasTileContainer.create(animateAtlasSheet);
```
## Frame Script
```haxe
var frameNumber:Int = 30;
train.addFrameScript(frameNumber, function(){
    trace("frame 30");
});
```
## Playback
### play
```haxe
train.play();
```
### gotoAndPlay
```haxe
var frameNumber:Int = 30;
train.gotoAndPlay(frameNumber);
```
### stop
```haxe
train.stop();
```
### gotoAndStop
```haxe
var frameNumber:Int = 30;
train.gotoAndStop(frameNumber);
```
## Child Access
```haxe
var wagon1:AnimateSymbol = train.getSymbolByName("wagon1");
var wagon1Door:AnimateSymbol  = wagon1.getSymbolByName("door");
wagon1Door.gotoAndStop(50); //Close Door instantly without animation
```
## Child Access #2
```haxe
var wagon1:AnimateSymbol = train.getSymbolByName("wagon1");
var wagon1Door:AnimateSymbol  = wagon1.getSymbolByName("door");
wagon1Door.visible = false; //Make the door invisible
```
## Child Access #3
```haxe
var wagon1:AnimateSymbol = train.getSymbolByName("wagon1");
var wagon1Door:AnimateSymbol  = wagon1.getSymbolByName("door");
wagon1Door.addFrameScript(50, function(){
    trace("door closed");
});
```
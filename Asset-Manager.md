# Loading Assets

### Loading Synchronous Asset

```haxe
var animateTileAtlasSheet:AnimateTileAtlasSheet = AnimateAtlasAssetManager.loadAssetSync("assets/ninja-girl", AnimateTileAtlasSheet);
```

### Loading ASynchronous Asset

```haxe
var future:Future<AnimateAtlasSheet> = AnimateAtlasAssetManager.loadAsset("assets/ninja-girl", AnimateTileAtlasSheet);
future.onComplete(function(animateAtlasSheet:AnimateAtlasSheet) {

}).onError(function(msg) {

});
```

### Loading Synchronous Compressed Asset

```haxe
var animateAtlasSheet:AnimateAtlasSheet = AnimateAtlasAssetManager.loadCompressedAssetSync("assets/ninja-girl.zip", AnimateTileAtlasSheet);
```

### Loading ASynchronous Compressed Asset

```haxe
var future:Future<AnimateAtlasSheet> = AnimateAtlasAssetManager.loadCompressedAsset("assets/ninja-girl.zip", AnimateTileAtlasSheet);
future.onComplete(function(animateAtlasSheet:AnimateAtlasSheet) {

}).onError(function(msg) {

});
```

### Loading External ASynchronous Compressed Asset

```haxe
var future:Future<AnimateAtlasSheet> = AnimateAtlasAssetManager.requestCompressedAsset("http://example.com/assets/ninja-girl.zip", AnimateTileAtlasSheet);
future.onComplete(function(animateAtlasSheet:AnimateAtlasSheet) {

}).onError(function(msg) {

});
```

*Warning: Because of the bom encoding in json files, it may give the error "**Unexpected token ﻿in JSON at position 0**", please remove the bom encoding.*
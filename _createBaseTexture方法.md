_createBaseTexture方法属于bitmap类  
  ·定义于rpg_core.js的774行  
  ·代码原文：   

    Bitmap.prototype._createBaseTexture = function(source){
    this.__baseTexture = new PIXI.BaseTexture(source);
    this.__baseTexture.mipmap = false;
    this.__baseTexture.width = source.width;
    this.__baseTexture.height = source.height;

    if (this._smooth) {
        this._baseTexture.scaleMode = PIXI.SCALE_MODES.LINEAR;
    } else {
        this._baseTexture.scaleMode = PIXI.SCALE_MODES.NEAREST;
    }};  

Resource对象： PIXI.Loader 加载资源后返回 Resource 对象，内部包含了图像数据，可作为source输入。
> 这个函数创建了一个新的PIXI.BaseTexture对象，并将传入的source参数作为参数传递给BaseTexture的构造函数。BaseTexture是PIXI库中的一个类，用于表示图像的纹理。这个函数将创建一个新的BaseTexture对象，并将其赋值给this.__baseTexture属性，这里的source是一个图像资源，比如说_createCanvas方法中的this.__canvas = this.__canvas || document.createElement('canvas');随后调用this._createBaseTexture(this._canvas);。
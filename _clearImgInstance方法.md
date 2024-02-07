_createBaseTexture方法属于bitmap类  
  ·定义于rpg_core.js的787行  
  ·代码原文：   

    Bitmap.prototype._clearImgInstance = function(){
    this._image.src = "";
    this._image.onload = null;
    this._image.onerror = null;
    this._errorListener = null;
    this._loadListener = null;

    Bitmap._reuseImages.push(this._image);
    this._image = null;};  

> 这个函数用于清除Bitmap实例中的图像元素和相关的事件监听器，并在最后清除bitmap。
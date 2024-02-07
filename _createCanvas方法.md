_createCanvas方法属于bitmap类  
  ·定义于rpg_core.js的754行  
  ·代码原文：   

    Bitmap.prototype._createCanvas = function(width, height){   
    this.__canvas = this.__canvas || document.createElement('canvas');  
    this.__context = this.__canvas.getContext('2d');  
    this.__canvas.width = Math.max(width || 0, 1);  
    this.__canvas.height = Math.max(height || 0, 1);  
    if(this._image){  
        var w = Math.max(this._image.width || 0, 1);  
        var h = Math.max(this._image.height || 0, 1);  
        this.__canvas.width = w;  
        this.__canvas.height = h;  
        this._createBaseTexture(this._canvas);  
        this.__context.drawImage(this._image, 0, 0);  
    }  
    this._setDirty();};  
   ·接受两个参数width, height

> 代码含义：如果该Bitmap对象已经存在一个canvas元素，则直接使用该元素。如果该Bitmap对象已经存在一个_image属性，则根据_image的宽度和高度设置canvas的宽度和高度，并在canvas上绘制_image的内容。最后，调用_setDirty方法标记该Bitmap对象为脏了，需要重新渲染。
The ImageWidth property is a numeric value of how wide the image is in pixels.<br>

**Image Class**<br>
With the Image class, the [[ImageHeight]] is also used to indicate how tall the image is.  Both ImageWidth and ImageHeight are read only.<br><br>

**Barcode Class**<br>
In the barcode class, only the ImageWidth is available and is read/write, allowing you to indicate how large of an image is to be created when the barcode is rendered.  When a barcode is loaded, the ImageWidth is updated, but changing after a load/decode it will not change the barcode's width.<br>

### See Also
[[Barcode]]<br>
[[Image]]<br>
[[Class Reference]]
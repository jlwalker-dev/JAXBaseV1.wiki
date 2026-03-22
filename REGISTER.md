REGISTER [IMAGE|SOUND|VIDEO] cFileName [AS cMediaName]<br><br>

### Remarks
Registers a media file into the JAXBase media library using the provided name.<br><br>

### Parameters
**IMAGE|SOUND|VIDEO**<br>
Keyword defining the type of media file being registered.  If not provided, the file extension is used to identify the type.<br>

**cFileName**<br>
The path and name of the media file to load.<br>

**AS cMediaName**<br>
The name the media type is registered under.<br><br>

### Example

	SET PATH TO c:\jax\graphics\icons\toolbar\controls
	
	RESISTER IMAGE "CommandButton.png" AS "CBtn"
	oCmd=CREATEOBJECT("commandbutton",[name='cbtn';picture='cbtn'])

<br>

### Notes
If the AS clause is not included or no value is given for cMediaName, the stem of cFileName will be used.<br>

If the cMediaName name resolves to an already loaded media file, the old one is overwritten, no matter the media type.<br>

The following is a table of recognized media types, however your operating system may need to have specific drivers loaded to support them.  If you want to load other media files with different extensions, then you must include the IMAGE, SOUND, or VIDEO keyword.  If the media keyword is not included and the file extension is not recognized, it will attempt to register it as an image.<br>

Media Type | File Extensions
 -- | --
Image | ICO, JPEG, JPG, PNG, GIF, BMP, TIF, TIFF, SVG, HEIC/HEIF
Sound | MP3, AAC, WAV
Video | MP4, MKV, MOV, AVI, WMV

### See Also
[[CommandButton]] class<br>
[[CommandGroup]] class<br>
[[Container]] class<br>
[[Form]] class<br>
[[Image]] class<br>
[[Sound]] class<br>
[[ToolBar]] class<br>
[[ToolButton]] class<br>
[[Video]] class<br>

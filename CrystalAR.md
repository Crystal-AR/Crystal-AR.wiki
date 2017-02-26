Class for carrying out the various tasks that Crystal-AR provides.

## Important
* Do call setLanguage(String language) after initializing Crystal-AR, as it requires a language.
* processImage(Bitmap bitmap) has to be called before any information can be extracted from the image using Crystal-AR.

### Constructors
CrystalAR(Context applicationContext)

CrystalAR(Context context, Bitmap image)  
Disclaimer: This constructor assumes that the language used is English and calls processImage() automatically.

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| createRect() | Rect | Returns a rectangle which covers a list of words. |
| findCorners(Bitmap image) | IntPair[] |  Finds corners in an image. |
| findCorners(Bitmap image, int cx, int cy) | IntPair[] | Finds corners in an image, assuming that the center of the table is at (cx, cy). |
| findCorners(Bitmap image, int cx, int cy, int paint_threshold, int corner_threshold) | IntPair[] | Finds corners in an image, assuming that the center of the table is at (cx, cy) and that both the paint and corner thresholds are met. |
| getEmails() | List\<Word\> | Return a list of Words where each str is an email found in the image. |
| getPhoneNumbers() | List\<Word\> | Return a list of Words where each str is a phone number found in the image. |
| getPrimitiveString() | String | Return string of text found in image. |
| getURLs() | List\<Word\> | Return a list of Words where each str is a URL found in the image. |
| getWords() | Word[] | Return a list of Words found in image. |
| processImage(Bitmap image) | void | Run Tesseract OCR on image. |
| replaceWithImage(Bitmap image, String[] toReplace, Bitmap[] toAddImages) | Bitmap | Replaces the given words in the image with the given images. |
| setLanguage(String language) | void | Set languages for Tesseract to use. _language_ is a string of three character codes for the languages to be supported. Example, English and German: "eng+deu". Supported languages can be found at [tesseract-ocr](https://github.com/tesseract-ocr/tessdata). |
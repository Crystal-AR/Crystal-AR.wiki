Class for carrying out the various features that Crystal-AR provides.

## Important
* Do call setLanguage(String language) after initializing Crystal-AR, as it requires a language.
* processImage(Bitmap bitmap) has to be called before any information can be extracted from the image using Crystal-AR.

### Constructors
CrystalAR(Context applicationContext)

### Methods
| Method Signature | Return type | Description |
| :-------------: |:-------------:| :-------------:|
| getEmails() | ArrayList\<String\> | Return an arraylist of emails found in image. |
| getPhoneNumbers() | ArrayList\<String\> | Return an arraylist of phone numbers found in image. |
| getPrimitiveString() | String | Return string of text found in image. |
| getURLs() | URL[] | Return a list of URLs found in image. |
| getWords() | Word[] | Return a list of Words found in image. |
| processImage(Bitmap image) | void | Run Tesseract OCR on image. |
| setLanguage(String language) | void | Set languages for Tesseract to use. _language_ is a string of three character codes of supported languages. For example, if you wanted to use English and German: "eng+deu". Supported languages can be found at [tesseract-ocr](https://github.com/tesseract-ocr/tessdata). |
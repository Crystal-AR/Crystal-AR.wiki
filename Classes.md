# CrystalAR
xxx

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

***

# Word
xxx

### Constructors
Word(String word, Rect rect)

### Properties
| Property | Type | Description |
| :-------------: |:-------------:| :-------------:|
| height | int | The height of the rectangle surrounding the word. |
| str | String | The word string itself. |
| width | int | The width of the rectangle surrounding the word. |
| x | int | The x-coordinate of the top left corner of the rectangle surrounding the word. |
| y | int | The y-coordinate of the top left corner of the rectangle surrounding the word. |

### Methods
| Method Signature | Return Type | Description |
| :-------------: |:-------------:| :-------------:|
| toString | String | String representation of the Word: <word>(x, y)(width, height). |

***

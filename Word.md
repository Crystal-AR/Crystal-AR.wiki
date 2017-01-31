Class for storing words and their bounds found using Tesseract. 

### Constructors
Word(String word, Rect rect)

### Properties
| Property | Type | Description |
| :-------------: |:-------------:| :-------------:|
| height | int | The height of the rectangle surrounding the word in the image. |
| str | String | The word string itself. |
| width | int | The width of the rectangle surrounding the word in the image. |
| x | int | The x-coordinate of the top left corner of the rectangle surrounding the word in the image. |
| y | int | The y-coordinate of the top left corner of the rectangle surrounding the word in the image. |

### Methods
| Method Signature | Return Type | Description |
| :-------------: |:-------------:| :-------------:|
| toString() | String | String representation of the Word: "\<word\>(x, y)(width, height)". |
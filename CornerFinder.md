Class for finding corners in an image. 

### Constructors
CornerFinder()

### Properties
| Property | Type | Description |
| :-------------: |:-------------:| :-------------:|
| paint_threshold | int | Threshold for how big the difference in rgb for two pixels need to be in order to paint. |
| corner_threshold | int | Threshold for how far apart two corners need to be in order to be distinct. |

### Methods
| Method Signature | Type | Description |
| :-------------: |:-------------:| :-------------:|
| findCorners(Bitmap img) | IntPair[] | Finds corners in an image. |
| findCorners(Bitmap img, int center_x, int center_y) | IntPair[] | Finds corners in an image, assuming that the center of the table is at (center_x, center_y). |
| findCorners(Bitmap img, int center_x, int center_y, int pt, int ct) | IntPair[] | Finds corners in an image, assuming that the center of the table is at (center_x, center_y) and that both the paint and corner thresholds are met. |
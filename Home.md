## About
Crystal-AR was developed at Carleton College, Northfield, Minnesota, in 2016/2017 as a senior thesis project. The project has been open source since the beginning and is under active development.

Crystal-AR aims to tackle two aspects of augmented reality:

1. Displaying virtual models in a live feed.
2. Recognizing and using text found in images/live feed.

## How to get started
### Setup Tesseract
1. In the assets folder of your application, create a new directory called *tessdata*.
2. Place your Tesseract eng.traineddata file in *tessdata*.
3. Add the module to your application's dependencies list:

>compile 'com.rmtheis:tess-two:5.4.1'

Languages supported by Tesseract can be found at [tesseract-ocr](https://github.com/tesseract-ocr/tessdata)

### Setup Crystal-AR
1. File > New > New Module > Import .AAR Package
2. Make sure the module is included in settings.gradle:

>':crystal-ar-release'

3. Add the module to your application's dependencies list:

>compile project(":crystal-ar-release")

4. You are now ready to start using Crystal-AR!

### Running CrystalAR
1. Import the library in your Java file using:

>import com.crystal_ar.crystal_ar.*

2. Initialize CrystalAR(context) and set the language(s) you want to use with setLanguage(String language).
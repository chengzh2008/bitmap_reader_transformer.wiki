# Bitmap Reader and Transformerhttps:

A small bitmap image manipulation tool. It handles bmp format and can invert, grayscale and red|green|blue scale colors. In the case of grayscale and specific color element scale, It can also take a scale factor. If no factor is given. It will use a default factor of 10. 

How to use:
* `git clone https://github.com/chengzh2008/bitmap_reader_transformer.git`
* `npm install`

Use cases:
* Invert a image: 
* * * `./index.js invert test.bmp`   // output file name: test-invert.bmp file
* Grayscale a image with default scale factor:
* * * `./index.js grayscale test.bmp`   // output file name test-grayscale.bmp
* Grayscale a image with a specified scale factor:
* * * `./index.js grayscale:100 test.bmp`    // output file name test-grayscale-100.bmp
* Scale a image with a specified scale factor:
* * * `./index.js blue:scale:200 test.bmp`    // output file name test-blue-scale-200.bmp
* Scale a image with a specified scale factor:
* * * `./index.js green:scale:500 test.bmp`    // output file name test-green-scale-500.bmp
## Project design:
This project has been done through absulutely Test-driven Development (TDD). Tools and framworks used for this project includes NodeJs, npm, chai, mocha, jshint, jscs and javascript modularity.

It basically contains two modules bitmap.js and transformer.js. 

The first module deals with the Bitmap images manipulation. it contains several application public interface (APIs): * metaReader: read meta info from the imgage file 
* pixelReader: get the binary buffer of the pixel data 
* getPaletteArray: get the palette binary buffer invert: invert a 4 byte color encoded by RGBA 
* grayscale: scale a 4 byte color encoded by RGBA (multiple a factor to rgb values) scale: scale a 4 byte color encoded by RGBA (multiple a sigle r|g|b value) 

The second module acts as an interface between user and the first module. It contains several APIs.
* getOutputFilename: generate a output file name based on user input 
* getTransformer: get the correct color transformer based on user input 
* saveBufToFile: save the modified binary buffer to a file 
* modifyPalette: palette modification transform: an integration method which calls other method to complete the task

## Development procedure:
Exactly follow the TDD principle. Write test first and implement the function to pass the test. 
* Step 1: Setup the overall file structure. 
* * a. Run npm init to generate package.json 
* * b. Create several folders: lib (javascript code), test (javascript test code), and pictures (pictures for test)
* * c. Setup the files .gitignore, .jscsrc .jshintrc and Gruntfile.js, which can extremely simplify your development cycle. Run grunt watch before you write code to check your code and run test cases when you modify the code or change the configuration. 

* Step 2: Write test cases for and implement those functionalities to pass those test
* Step 3: Write command line tool index.js 
## Contours and Color Space

This guide assumes you are pretty much familiar with how the structure of these openCV programs are, if you aren't, check out the basics page on the wiki. All the code is in the repo and has a ton of comments explaining stuff. 

This program is the one we took to worlds and it worked every single time

Start with a new pipeline class and in the process frame module. I wrapped the entire thing in a try-catch block because if not a single contour is found, the program will throw an IndexOutOfBounds error and crash the program, in a try-catch, this can happen and the program will still run.

![image](https://user-images.githubusercontent.com/92613406/177059726-51e62a6c-e829-44ac-aed5-5723a15992fb.png)


At the top, the commented-out code contains upper and lower boundaries for the YCrCb color space. I honestly have no clue what it is and how it works but I have the value that would contain green in the range commented out there.

### Color Spaces

To begin with, the frame is in the color space "red, green, blue". Think of it as coordinates to a point on a three-dimensional object, except this coordinate points out which color something is.

![image](https://user-images.githubusercontent.com/92613406/177059622-1b575628-6916-44ff-8023-12a7d6941540.png)

Now if you refer to the code above, we convert the color space to HSV. I chose this because it is a whole lot easier to sort out different colors

![image](https://user-images.githubusercontent.com/92613406/177059697-64368fe9-6cb7-4be0-af38-da0cb3d99efe.png)

I got the upper and lower boundaries by playing around in my eclipse testing space, but there should be a tool on this repo's site that helps with this. You can't just use google's color picker because it is much different than the values OpenCV uses, but if you want to try and translate them you can. I didn't have much luck doing that.

UPDATED: GO TO THE GITHUB PAGE: [page](https://tejusk2.github.io/FTCVSION/) to find ideal hsv range. 

![hsveditor](https://user-images.githubusercontent.com/92613406/177196721-69e2862f-a3fb-4faa-95cb-fb0701e78785.gif)


How it works^^^

Load green range is the rage that worked for my team this year


![image](https://user-images.githubusercontent.com/92613406/177059819-b5bf6409-f11d-4393-8ca9-4d35aff04001.png)

The inRange function is used to exclude all colors not in the range we set. What it does is it makes everything within the range white and everything else black. That is why it is important to choose a slightly specific range, otherwise everything will be white. 

The next lines are morphological image processors that enhance features within an image, these two are opposites of each other, so I would suggest using one or the other. I just have them listed out in the program, they aren't super important but can really help sometimes. Then I apply a blur effect to spread out the pixel values and make it easier for my program to recognize.

![image](https://user-images.githubusercontent.com/92613406/177059943-7f5ee73e-c751-455a-8a51-a684ea40d0c3.png)

We first declare an ArrayList for all the contours to be stored, then call the findContours method. To be honest I do not know much about the last two parameters but I suggest looking at the OpenCV docs. These edges are now stored in the contours ArrayList and the next part is completely up to you for whatever you want to use it for. 

I decided to iterate through the list and find the biggest contour, draw a rectangle around that, find the midpoint and determine which spot it was on.
For the rest of the file, I just finished the error handling and wrote a few methods to return the location.

The webcam initialization is the exact same just use the new methods



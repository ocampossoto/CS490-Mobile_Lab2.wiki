# CS490 Mobile Lab 2
For this lab assignment we had two parts. Part one was to use the example code given in class to get a Set Counter App. The second part was to create an app that recognizes faces and facial features using the Google’s Mobile Vision API’s. 

[Source Code](https://github.com/ocampossoto/CS490-Mobile_Lab2)

## Part 1:
For the first part I went ahead and downloaded the source code and did all the to TODO instructions.  Next, I proceeded to include the text view for the step counter. Here are screenshots of the App: 

This is before the user starts the count. 
 ![](https://github.com/ocampossoto/CS490-Mobile_Lab2/blob/master/images/Setp-null.jpg)

After the user has started the count and has moved around. 
![](https://github.com/ocampossoto/CS490-Mobile_Lab2/blob/master/images/Step_Counting.jpg)
 
## Part 2:
Part 2 was a little more challenging since we had to use the Google Mobile Vision API’s. At first, I tried to put it all into one app with the step counter. But I kept getting import errors, so I ended up using the templets that they provided on their GitHub. I just modified a couple things on them. I included two of them in my GitHub. The first one is the photo-demo project. I edited it to have a button that redirects the user to take a picture. After the user takes a picture they like it will scan the picture for a face and identify 7 features of the face. The app will display the image and draw a green circle around them and what it is identifying. The 7 features are: right and left Eyes, left and right cheeks, and right, left & bottom of the lips. Here are the screen shots for the Photo-demo App:

This is the home page for the app. The app loads the given example image and processes it. 
 ![](https://github.com/ocampossoto/CS490-Mobile_Lab2/blob/master/images/Photo-home.jpg)

When the user clicks on the capture button it they get redirected to take a picture. I decided to take a picture of a celebrity. 
![](https://github.com/ocampossoto/CS490-Mobile_Lab2/blob/master/images/PhotoTaking1.jpg)

Here is the results after the app processes the image. 
![](https://github.com/ocampossoto/CS490-Mobile_Lab2/blob/master/images/Photo-result1.jpg)


The other project I included was the face tracker project which analyzes the video in real time. I edited the code, so the image is full screen. When editing this I ran into some issues because it would draw the effects in the wrong place. I ended up removing the flipping of the dimension for when the app changed orientation. Since the app already included some calculation of the eyes being open and a smile being present I only had to move the location over and make the display of it more nicely. This is the result. 
From the same google search of celebrities:
![](https://github.com/ocampossoto/CS490-Mobile_Lab2/blob/master/images/video2.jpg)

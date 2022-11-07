Welcome to the FTCVSION wiki

## Why Use OpenCV

OpenCV allows for full customization of computer vision, allowing you to process the image however you want or even create ML models. Most of the time it is so much faster and more efficient for what you need than Tensorflow.

# Installing

You DO NOT need to import the library locally

go to the teamcode gradle

![eocvgr](https://user-images.githubusercontent.com/92613406/177047471-9c5e6845-8a6c-4108-b981-046daf4e24d6.png)

Add this dependency at the very bottom

dependencies {
    implementation 'org.openftc:easyopencv:1.5.2'
}

Now go to build.common.gradle

![image](https://user-images.githubusercontent.com/92613406/177047561-02bffb09-943c-40ca-8c44-f970e75e9121.png)

make both the ndk blocks look like this:

ndk {
                abiFilters "armeabi-v7a"
            }

deleting the reference to "arm64-v8a"

Now complete a gradle sync:

![image](https://user-images.githubusercontent.com/92613406/177047632-af0ed957-debb-434e-b04b-fd29e87f13c0.png)

Now that the dev environment is set up, you need to connect your computer via USB to the rev control hub. Go to the files of the control hub and navigate to the FIRST folder. 
[libOpenCvAndroid453.so](https://github.com/OpenFTC/OpenCV-Repackaged/blob/master/doc/native_libs/armeabi-v7a/libOpenCvAndroid453.so) Download this and drop this library into the FIRST folder of the control hub.

That's it, you are now ready to code with openCV

To learn openCV for java I would definitely recommend downloading the openCV library on eclipse because it allows you to experiment and compile code a lot faster. 
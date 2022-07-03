# Learning the basics

The vision challenge for the 2021-2022 game was to indentify which piece of tape a custom object or duck was out of three tape squares. This code will be for that. The full files are in the repo.

Before we start: MAKE SURE YOUR USB WEBCAM IS CONFIGURED AND PLUGGED IN TO THE CONTROL HUB

In OpenCV, you need to make a pipeline java file that will contain code for all IMG processing. 

![image](https://user-images.githubusercontent.com/92613406/177048874-561a27b7-a051-4dbb-a3ed-04a5919d46da.png)

As we use openCV modules, make sure to hover over the error messages and click to import the necessary modules.

This method, which is the easiest, but the slowest involves just getting RGB color values from image, called a matrix or mat.

In the class, add this:

@Override

public Mat processFrame(Mat input){//code goes in here}

This method returns a Mat object and takes in a Mat input, which will be derived from camera stream. All processing code should take place in here.

![leftRight](https://user-images.githubusercontent.com/92613406/177049336-0f8bc531-e8ad-469c-a92b-bf8a3e76a0ef.jpg)

The idea here is that we draw a bounding box around each tape square and iterate through each pixel in each tape square to get the amount of green. Green is the color of our TSE object so we can use that.




        int avg_greenLeft = 0;
        int avg_greenMiddle = 0;
        int avg_greenRight = 0;
 
        for(int x = x1; x<=x2; x++) {
            for(int y = y1; y<=y2; y++) {
                double[] pixel1 = stream.get(y,x);
                double r1 = pixel1[2]/255.0;
                double b1 = pixel1[0]/255.0;
                double g1 = pixel1[1]/255.0;
 
                if(g1>0.3 && b1<0.5) {
                    avg_greenLeft += 1;
                }
            }
        }

imagine x1,x2, and y1,y2 contain correct int values that define bounding boxes around each tape square. This is a double for loop that will go through every pixel and run the code.

stream.get(y,x) is a method that returns an array of doubles in blue, green, red order.

These values are the amount of each color in the pixel and return a double from 0.0 to 255.0. I divided each value by 255.0 to get a percentage to make it a little bit easier. Now in this example, it checks if the green value is more than 0.3 % of 255 and the blue is less than half of 255. This pixel will be categorized as green and added to a counter. 

Two more of these for loops for each tape square and compare each counter to see where the TSE is. This principal should be able to be applied in any game.

However, the whole process is very slow and repetitive and I don't recommend using it.

Now that the pipeline is programmed, we can set up the webcam and run the image processing.

Create a new java class that you will put your autonomous in.


    public class RunCamera extends LinearOpMode {
 
 
    @Override
    public void runOpMode() throws InterruptedException {
 
        OpenCvWebcam webcam;
 
        int cameraMonitorViewId = hardwareMap.appContext.getResources().getIdentifier("cameraMonitorViewId", "id", hardwareMap.appContext.getPackageName());
        webcam = OpenCvCameraFactory.getInstance().createWebcam(hardwareMap.get(WebcamName.class, "NAMEOFWEBCAMHERE"), cameraMonitorViewId);
        //OpenCV Pipeline
 
        ConceptCV myPipeline = new ConceptCV();
        webcam.setPipeline(myPipeline);
 
        OpenCvWebcam finalWebcam = webcam;
        finalWebcam.openCameraDeviceAsync(new OpenCvCamera.AsyncCameraOpenListener() {
            @Override
            public void onOpened() {
                finalWebcam.startStreaming(1920 ,1080, OpenCvCameraRotation.UPRIGHT);
                telemetry.addData("Initialization passed ", 1);
                telemetry.update();
            }
 
            @Override
            public void onError(int errorCode) {
                telemetry.addData("Init Failed ", errorCode);
                telemetry.update();
 
            }
 
 
 
        });

Take a look at both the computer vision files in the basics directory for full source code. This code above will open a camera, but not actually get values from the pipeline. For that, you need to declare methods in your pipeline to return values and call those methods in the other class, take a look at the code if you are confused.

That is pretty much it for basic computer vision

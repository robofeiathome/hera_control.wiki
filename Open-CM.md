### This documentation will guide you through the main configurations of the openCM with its expansion board, for connecting and controlling Dynamixel motors.

<img src="https://user-images.githubusercontent.com/77806100/222138202-9c48e091-95ba-4d98-8d28-4b7a2518a2ea.jpg" width="300">

There are mostly two main software programs to use when working with the Robotis board and motors: the Dynamixel Wizard and R+ Manager. In the following link, you will find both for download, along with the others available.

[ROBOTIS Software](http://en.robotis.com/service/downloadpage.php?ca_id=10)

# Dynamixel Wizard
The [Dynamixel Wizard 2.0](https://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_wizard2/) is the leading software you will need to search for the board and the motors to connect. Once you find them, the motors will have their own ids and the board is set for a default number of id 200.

Besides the id, there are some settings that you need to be aware of, like the frequency of the motors and the board, as well as its model.

## Connecting e setting up the OpenCM board:

Connect the board with a micro-USB cable to the computer and a 12V battery output. Don't connect the motors on the board just yet.
You should authorize the port to which the USB cable is connected to your computer. For example:

    $ sudo chmod -x /dev/ttyACM0

After that, in the Dynamixel Wizard software, go to "Options". You need to select the setting for your search including the port, the baud rate and the protocol, as shown. Then, click on scan.


<img src="https://user-images.githubusercontent.com/77806100/222141121-4e3942bc-b021-486a-ab3e-489a30190ca5.gif" width="700">


Once it finds the board, there is a need to check if the settings are correct: the board can’t be in the same baud rate as the motors, otherwise, it won't find them afterward. Try putting on the first frequency available, you may need to change this later. Be careful not to change the Baud Rate (Bus), this will end up automatically changing your main Baud Rate (UART) after you selected it. The most important setting is the Dynnamixel Channel, which should be **EXP Board(X-Series)**, if you are using the same Dynamixel models as we are (XM-540 and XM-420).

Click on save and follow the software instructions to power off and restart the board.


<img src="https://user-images.githubusercontent.com/77806100/222137979-a41f1b87-2e7a-47f2-a0c3-784af01b1e62.jpg" width="800">

## Connecting e setting up the Dynamixel motors:

With those setting adjusted, you should be able to find the motors. Now, connect the motor cable to the expansion board. Click again on the scan button. You should find a list with the Dynamixel model and the id of each motor.

<img src="https://user-images.githubusercontent.com/77806100/222146195-ce14bdde-b5c3-46e8-bc67-9cff37f8fe77.gif" width="700">


Notice that all Dynamixel motors have the same Baud Rate while differing from the board's rate.
If your motors are in different Baud Rates or have different ids than planned, you can change that on each motors setup page. You can also turn on the Torque and move it from this software, to test its motion.

# ROS Command

Alongside with the tries in Dynamixel Wizard, you may also try finding the board and the motors with a ROS command. You will need to have the [Dynamixel-Workbench-Controllers](https://github.com/ROBOTIS-GIT/dynamixel-workbench) package installed. Then, try running this command, along with the port that the OpenCM is connected and permitted.

    $ rosrun dynamixel_workbench_controllers find_dynamixel /dev/ttyACM0

It will show you the Dynamixels' IDs and Baud Rates, along with their models.

# R+ Manager
### If any of the previous steps fail, try the following ones.

## Recovering the firmware
You may need to recover or update your board's firmware. For that, you should download the [R+ Manager](https://emanual.robotis.com/docs/en/software/rplus2/manager/).
Start by selecting the OpenCM board on your home page.
<img src="https://user-images.githubusercontent.com/77806100/222157153-b07b7aef-d627-4246-aa81-c40e109b1ffd.gif" width="700">

Afterward, click on Recovery Firmware and follow the steps provided on both the computer and the board.
<img src="https://user-images.githubusercontent.com/77806100/222157143-654ac2c2-6ec7-46c7-bfae-56f60f79ea11.gif" width="700">

## Testing the board and its firmware
If there was no need for firmware recovery, or you just need to test if it worked, click on Test and Update. You will be able to see all the settings of your board, including possible errors in the bottom left corner.

<img src="https://user-images.githubusercontent.com/77806100/222157135-91cb961a-da46-4b0c-9059-cd4ddf90e708.gif" width="700">

If everything looks normal, proceed to the Dynamixel Wizard steps, given at the beginning.
The Robotis board may present some instability. If the Dynamixel Wizard did not find your board, but everything looked normal in the R+ Manager test, you may need to keep trying to scan it, powering it on and off between tries. 






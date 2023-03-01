# Open CM
### This documentation will guide you through the main configurations of the openCM with its expansion board
<img src="https://user-images.githubusercontent.com/77806100/222138202-9c48e091-95ba-4d98-8d28-4b7a2518a2ea.jpg" width="300">

## Dynamixel Wizard
The Dynmixel Wizard is the main software you will need to search for the board and the motors to connect. Once you find them, the motors will have their own ids and the board is set for a default number of id 200.

Besides the id, there are some settings that you need to be aware of, like the frequency of the motors and the board, as well as its model.

## Connecting e setting up the board:

Connect the board with a micro-USB cable to the computer and a 12V battery output. Don't connect the motors on the board just yet.
You should authorize the port to which the USB cable is connected to your computer. For example:

`sudo chmod -x /dev/ttyACM0`

After that, in the Dynamixel Wizard software, go to "Options". You need to select the setting for your search including the port, the baud rate and the protocol, as shown. 

<img src="https://user-images.githubusercontent.com/77806100/222136727-32239b7e-ec53-4079-8b8d-48fd2ca6118b.jpg" width="800">


Then, click on scan.


<img src="https://user-images.githubusercontent.com/77806100/222141121-4e3942bc-b021-486a-ab3e-489a30190ca5.gif" width="700">


Once it finds the board, there is a need to check if the settings are correct: the board can’t be in the same baud rate as the motors, otherwise, it won't find them afterward. Try putting on the first frequency available, you may need to change this later. Be careful not to change the Baud Rate (Bus), this will end up automatically changing your main Baud Rate (UART) after you selected it. The most important setting is the Dynnamixel Channel, which should be **EXP Board(X-Series)**, if you are using the same Dynamixel models as we are (XM-540 and XM-420).

Click on save and follow the software instructions to power off and restart the board.


<img src="https://user-images.githubusercontent.com/77806100/222137979-a41f1b87-2e7a-47f2-a0c3-784af01b1e62.jpg" width="800">


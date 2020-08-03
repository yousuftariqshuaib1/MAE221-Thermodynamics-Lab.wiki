# Setting Up MATLAB Compatability
This tutorial will teach you how to set up your Photon so that it is capable of running off of MATLAB.

## Flashing Code

In order for your Photon to execute commands, you need to send it a program. This is known as flashing. You can flash code at build.particle.io. We will not delve into how exactly to program in Particle IDE, however, the Particle company has set up several very helpful tutorials discussing how to use the Photon and code in Particle IDE. The links for these tutorials can be found [here](https://docs.particle.io/tutorials/device-os/device-os/) and [here](https://docs.particle.io/reference/device-os/firmware/photon/). We highly encourage you to look into Particle IDE as it will be extremely helpful for future projects.

For now, we will only be flashing some intro code to make sure that Photon is properly connected. Go to the [Particle Build](https://build.particle.io/build/) website. To the right, you will see a toolbar. The toolbar contains helpful gadgets that will assist you in using your Photon. The top left has, from top to bottom, the 'Flash' icon, the 'Verify' icon (checks your code to make sure it follows correct syntax), and the 'Save' icon (save your code to your computer so you can flash it via CLI. We will not be doing this). The bottom right has, from top to bottom, the 'Code' icon (which you will use to write programs), the 'Libraries' icon (allows you to use special function libraries for various chipsets, we will not be using this), the 'Help' icon, the 'Docs' icon (where several helpful tutorials are located), 'Devices' icon, the 'Console' icon (where you can manipulate your Photon and receive outputs remotely), and 'Settings' icon.

<p align="center">
  <img width="35%" height="35%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/PhotonSetup/Setup.png">
</p>

Click on 'Devices' (the target icon) and ensure that your Photon is there. If not, repeat the steps in the Photon Setup manual. 

Now go to 'Code' (the two angled brackets icon). You will now see a list of sample programs. Connect an LED from D0 to GND (preferably the one that came with the Photon, not the square LED). Under example apps, click 'Blink an LED' and hit the 'Flash' icon in the top left. Verify that the LED connected to D0 and the LED built into the Photon at D7 are blinking. This may take a while. You may also notice that your Photon's status LED starts flashing random colors. This is normal. Most of your Photons have never been used before and need to update. Wait a few minutes and allow the Photon to update. Eventually, the program should initiate the LEDs will start blinking. If not, hit the 'Flash' icon again. If the LEDs are not blinking, verify that you are flashing your code to the correct Photon and that your Photon is connected to the internet (it should be breathing cyan). If you are having trouble figuring out what is wrong, please consult your Lab AI.

## Flashing MATLAB Integration Code

Now that you have verified that your Photon is properly connected to the internet, it's time to flash our MATLAB integration code. To do this, click 'Create New App' in the Code tab. Then go to this [link](https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/wiki/setup_photon.cpp) and copy and paste the program into the Particle IDE. Give the app a title click the Save icon in the top left. After that, click the Flash icon. Your Photon's status LED will begin flashing various colors and eventually begin to breathe cyan again. If this does not happen, please consult your Lab AI.

## Using MATLAB
# A Sensor for the Measurement of Temperature

## Objectives:
* Become familiar with a temperature measurement sensor (Type T Thermocouple)
* Calibrate a Dial Thermometer
* Understand Signal Conditioning (Instrumentation Amplifier)
* Record and compare Thermocouple data vs Dial Thermometer readings using your Photon

## Introduction

One of the main motivations for teaching electronics and data acquisition in this lab is to help you understand the data acquisition and processing that will occur in the thermodynamics labs that will follow. The final link to this is sensors. This lab introduces thermocouples and signal conditioning. This lab will combine what you have learned in Lab 1 Part 1 - using resistors in series and parallel networks to analyze the behavior of mechanical devices. 

## The Thermocouple

A thermocouple is a temperature measurement sensor consisting of two dissimilar metals joined together at one end (a junction) that produces a small thermoelectric voltage. A change in that voltage is interpreted as a change in temperature. The thermocouple is not a linear sensor, rather, it follows a polynomial relationship. It is a direct polynomial when converting from microvolts to degrees Celsius and an inverse polynomial converting degrees Celsius to microvolts.

There are many types of thermocouples such as J, K, T, and E to name a few. They all have different and sometimes overlapping temperature ranges. For the exercise that follows, we will be using a Type T thermocouple consisting of one copper wire and one copper-nickel alloy (constantan) wire.

Since any junction between dissimilar materials will create a voltage, care must be taken in attaching the thermocouple to the voltmeter to measure voltage. When each wire is attached to one of the voltmeter terminals, a new thermoelectric voltage is created. If the two wires attached to the terminals are of different materials, these voltages are different and depend on the temperature at the terminals. Since we now have three competing junctions, each with its own voltage, it is impossible to say what the voltage (and therefore temperature) is of the original thermocouple junction. 

This situation can be remedied in one of two ways. One way is to use an electronic compensator which is designed to output a compensating voltage to cancel out the spurious terminal voltages. These circuits are used in commercial temperature transmitters. A simpler, though less convenient method, however, is to introduce yet another junction at a known temperature as is shown in Figure 1. Both leads to the terminals are now of the same material, so that the thermoelectric voltages created at the voltmeter terminals cancel. The voltmeter now reads the difference between the voltages of the two remaining junctions which we will call the active and reference junctions. If the reference junction is then held at a constant, known temperature, the temperature of the active junction can be determined. The most convenient temperature is 0°C, which is easily achieved using an ice bath. This technique is known as Cold Junction Compensation (CJC).

<p align="center">
   <img width="65%" height="65%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part2/thermoelectric2.PNG">                                   
</p>
<p align="center">
   <b>Figure 1</b>   
</p>

## Instrumentation Amplifier

<p align="center">
   <img width="85%" height="85%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part2/instrument%20amplifier.PNG">                                   
</p>
<p align="center">
   <b>Figure 2</b>   
</p>

## Setting up the Type T Thermocouple Wire
 
You have been given a four-feet long piece of thermocouple wire. Remove about 2 inches of the brown insulation from both ends of the wire. Do this by cutting down the middle of the insulation with a knife or other cutter, peel off the insulation, and cut it off. Be careful to only cut the brown insulation and not to cut the red or blue wire. Inside you will see a red and blue wire. Remove about **<sup>1</sup>&frasl;<sub>2</sub>** inch of insulation from both wires on both ends of the thermocouple wire. Then twist the bare red and blue wires together on both ends of the thermocouple wire. One end of your twisted thermocouple wire end will act as the active junction and the other will act as the CJC junction.
 
Remove about 3 inches of the brown insulation around the center of the wire. Cut the blue wire in half and strip about **<sup>1</sup>&frasl;<sub>4</sub>** inch of insulation from both blue wires. This is the thermoelectric output from the wire. Refer to Figure 1.

Immerse one of the twisted junctions in a cup of ice water. This will be your CJC junction. This junction generates 0V at 0°C. For now, leave your active junction sitting on the table. 

## Building the Thermocouple Circuit

Construct the circuit in Figure 3. Refer to Figure 4 to identify the pins and their function. Use your clip to clip patch cables to connect one blue wire to pin 2 and the other blue wire to pin 3.

<p align="center">
   <img width="85%" height="85%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part2/circuit.PNG">                                   
</p>
<p align="center">
   <b>Figure 3</b>   
</p>

<p align="center">
   <img width="85%" height="85%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part2/pin%20config.png">                                   
</p>
<p align="center">
   <b>Figure 4</b>   
</p>

<p align="center">
  <img width="40%" height="40%" src="
https://render.githubusercontent.com/render/math?math=V_{out} = 1 %2B \frac{100k \Omega}{R_g} \times V_{in} ">
</p>
<p align="center">
  <b>Equation 1</b>
</p>

**NOTE**: On the chip, you will see a dot in one corner. The pin closest to the dot is pin 1.

**NOTE**: Polarity matters so the blue wire coming from the ice bath (CJC) connects to pin 2. The blue wire coming from the active junction connects to pin 3.

## Testing the Thermocouple Circuit

Connect your multimeter red clip lead to pin 6 and black to ground from your power supply using the banana plug to clip wire you were provided. You should read about ~0.13V depending on the temperature of the room. Now immerse the active junction in the ice water along with the CJC. You should read ~0V.

Boil a cup of water either on the stove or in a microwave. Immerse the active junction in the boiling water. You should read ~0.6V. Divide these voltages by the gain (140) and compare your results to the [table for a type T thermocouple](https://www.thermocoupleinfo.com/pdf/type-t-thermocouple-reference-table.pdf).

## Use Your Photon to Make a Thermometer

Remove the multimeter and connect pin 6 from your AD623 amplifier to one of the analog pins on your Photon. Create a program to convert the thermoelectric voltage to temperature by reading the voltage at the input pin and converting it using the [table for a type T thermocouple](https://www.thermocoupleinfo.com/pdf/type-t-thermocouple-reference-table.pdf). Run the program and record various temperatures. You can use ice water, boiling water, room temperature, etc for these temperature points.. Compare your temperature readings to the Dial Thermometer. Which instrument do you think is more accurate? Why? (Will we make a program? Will we make a 50% done program? Maybe we give them a program to convert the voltage to temperature and they do the voltage reading?)

I hope that you realize by now why it’s important to amplify some sensor signals. The voltage generated by a type T thermocouple at room temperature is only .8 millivolts. Does your multimeter have the ability to read such a small signal? How about the Photon?


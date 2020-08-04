Kit 1 Part 2

 A Sensor for the Measurement of Temperature

Objectives:
•	Become familiar with a temperature measurement sensor (Type T Thermocouple)
•	Calibrate a Dial Thermometer
•	Understand Signal Conditioning (Instrumentation Amplifier)
•	Record and compare Thermocouple data vs Dial Thermometer readings using your Photon
3.1 Introduction
One of the main motivations for teaching electronics and data acquisition in this lab is to help you understand the data acquisition and processing that will occur in the thermodynamics labs that will follow. The final link are sensors. This lab introduces thermocouples, and signal conditioning. This lab will combine what you have learned in Kit 1 Part 1 resistors in series parallel networks to analyze the behavior of mechanical devices. 

3.2 Thermocouple
A thermocouple is a temperature measurement sensor consisting of two dissimilar metals joined together at one end (junction) that produces a small thermoelectric voltage. A change in that voltage is interpreted as a change in temperature. The thermocouple is not a linear sensor, but instead a Direct Polynomial is used when converting μV to Deg C and Inverse Polynomial converting Deg C to μV.

There are many types of thermocouples such as J, K, T, and E, to name a few. They all have different and sometimes overlapping temperature ranges. For the exercises that follow, we will be using Type T: copper for one wire, an alloy consisting of copper, and nickel (constantan) for the second wire.

Since any junction between dissimilar materials will create a voltage, care must be taken in attaching the thermocouple to the voltmeter to measure voltage. When each wire is attached to one of the voltmeter terminals, a new thermoelectric voltage is created. If the two wires attached to the terminals are of different materials, these voltages are different and depend on the temperature at the terminals. Since we now have three competing junctions, each with its own voltage, it is impossible to say what the voltage (and therefore temperature) is of the original thermocouple junction. 

This situation can be remedied in one of two ways. An electronic compensator can be purchased which is designed to output a compensating voltage to cancel out the spurious terminal voltages. These circuits are used in commercial temperature transmitters. A simpler, though less convenient method, however, is to introduce yet another junction at a known temperature as is shown in Figure 3.1. Both leads to the terminals are now of the same material, so that the thermoelectric voltages created at the voltmeter terminals cancel. The voltmeter now reads the difference between the voltages of the two remaining junctions which we will call the active and reference junctions. If the reference junction is then held at a constant, known temperature, the temperature of the active junction can be determined. The most convenient temperature is 0°C, which is easily achieved using an ice bath. This technique is known as Cold Junction Compensation (CJC).










3.3 Instrumentation Amplifier





	


























3.3 Setting up the Type T Thermocouple Wire 
You have been given a 4ft length of thermocouple wire. Remove about 2 inches of the brown insulation from both ends of the wire. Inside you will see a red and blue wire. Remove about ½ inch of insulation from each wire on one side and twist the bare wire together as tightly as you can. Do the same to the other side.  The twisted ends will be your active junction and CJC junction. 
Remove about 3 inches of the brown insulation around the center of the wire. Cut the blue wire in half and stripe about ¼ inch of the insulation from both sides. This is the thermoelectric output from the wire. Refer to Figure 3.1.
Immerse one of the twisted junctions in a cup of ice water. This is your CJC. This junction generates 0 volts at 0 Deg C. For now leave your active junction sitting on the table. 















3.4 Testing the Thermocouple Circuit
Construct the circuit in figure 3.3. Refer to Figure 3.4 to identify the pins and their function. Important: On the chip you will see a dot in one corner. The pin closest to the dot is pin 1.  Use your clip to clip patch cables to connect one blue wire to pin 2 and the other blue wire to pin 3. Important: Polarity matters so the blue wire coming from the ice bath (CJC) connects to pin 2. The blue wire coming from the active junction connects to pin 3.
Connect your multimeter red clip lead to pin 6 and black to ground from your power supply.
You should read about .13 volts depending on the temperature of the room.
Now immerse the active junction in the ice water along with the CJC. You should read about zero volts.
Boil a cup of water either on the stove or in the microwave. Immerse the active junction in the boiling water. You should read .6 volts Divide these voltages by the gain (140) and compare your results to the table for a type T thermocouple:
https://www.thermocoupleinfo.com/pdf/type-t-thermocouple-reference-table.pdf
3.4 Use your Photon to make a thermometer.
Remove the multimeter and connect pin 6 from your AD623 amplifier to AI-0. Connect the ground from your circuit to the ground on the Photon. Run the program Convert thermoelectric voltage to Temperature and record some temperatures. Ice water, boiling water, room temperature just as an example. Compare your temperature readings to the Dial Thermometer. Which instrument do you think is more accurate? Why?
I hope that you realize by now why it’s important to amplify some sensor signals. The voltage generated by a type T thermocouple at room temperature is only .8 millivolts. Does your multimeter have the ability to read such a small signal? How about the Photon?


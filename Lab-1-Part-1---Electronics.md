# Objectives: 
* Become familiar with various electronics equipment.
* Understand series and parallel circuits
* Explore the uses of a resistor 
* Understand the equation _V=IR_
* Convert voltage to current using _V=IR_
* Understand current limiting
* Use and understand a voltage divider

# Introduction 

This laboratory begins by quickly exploring the basics of the equipment that you will be using in the electronics lab. Then, basic concepts of series and parallel circuits are reviewed before proceeding to a detailed investigation of voltage dividers and data acquisition with Photons. It is assumed that you have had an introduction to basic circuit analysis (ie. you are familiar with the concepts of current, voltage, resistance, Ohm’s law, and series and parallel circuits). 
Upon completion of this lab, you will be required to write a technical reference sheet. More information on this is given at the end of this chapter. The technical report will be due at the beginning of your next lab period. 

## Laboratory Tools and Instruments

This introduction will give you a basic understanding of some of the devices you have received in Kit 1.

### The Breadboard
The breadboard is a way to build electronic prototype circuits without soldering. Components are connected to the breadboard by pressing in their pins or wires into the board's holes. On the board, each group of 5 holes in a row is electrically connected (i.e. row 1: column a, b, c, d, and e). Rows are electrically isolated from each other (i.e. row 1 and row 2 are isolated) and groups of 5 holes in a row are also isolated (columns a, b, c, d, and e are isolated from columns f, g, h, i, and j). It is best to use your multimeter and pre-cut wires to explore the layout of the board. 

<p align="center">
  <img width="30%" height="30%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Breadboard.jpg" alt="Breadboard">
</p>

### Wires and Wire Strippers
You have been given many 6 inch wires to be used as jumper cables.
These jumper wires can be used for pretty much everything! They work great with breadboards, Arduinos, and really any 0.1" pitch prototyping board. To make use of the wires, you will need to strip about 1cm of rubber coating from each end of the wire. This can be done using the adjustable wire stripper you have been given. Set the length to 1cm by moving the slider with "20-30 AWG" written on it. Then turn to the wire gauge setter at the end of the stripper to 20 AWG. Insert the wire into the hole at the end, clamp the yellow parts and then pull out the wire. This may be slightly difficult in the case that you have gotten 18 AWG wire, but the strippers should still work.

<p align="center">
  <img width="45%" height="45%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Wires.jpg" alt="Wires">
  <img width="45%" height="45%" src="https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/blob/master/Lab1Part1/Wirestripper.jpg?raw=true" alt="Wire Stripper">
</p>

### Banana Plug to Clip Lead and Clip to Clip Leads

In addition to some basic wires, you were also given a positive and negative banana plug to clip leads and clip to clip leads. You can utilize the banana to clip leads by plugging the banana plug into your multimeter (replacing the probes) and clipping the clip ends to parts of a circuit you wish to measure. You can also use the clip to clip leads to connect parts of a circuit together.

<p align="center">
  <img width="45%" height="45%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Banana%20clips.jpg" alt="Wires">
  <img width="29%" height="29%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/clip%20to%20clip.jpg" alt="Wire Stripper">
</p>
   
### Resistor Kit
Resistors are electrical components that add electrical resistance to a circuit. Their concept is fairly simple, a resistive substance with a specific resistance is covered with an insulating material such as ceramic. Varying the resistive substance creates resistors of different resistances. 
The resistor kit that you have received contains all the resistors you will need to complete this lab and future labs. Open your kit and lay the label printed side up on to the lid. The label now coincides with the resistors and their values starting with 10 Ohms in the upper left. The resistors are coded with color bands. You can identify the resistance value using these bands or by using a multimeter. It is always a good idea to verify the resistance value by using your multimeter.

<p align="center">
  <img width="50%" height="50%" src="
https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/resistor_color_codes_chart.png" alt="Resistor">
</p>

### LEDs and Incandescent Lamps
A light-emitting diode (LED) is a semiconductor device that emits light when an electric current is passed through it. Light is produced when the particles that carry the current (known as electrons and holes) combine together within the semiconductor material. An LED is also a type of diode meaning that current can only flow in one direction. This is accomplished by using a combination of "doped" semiconductors to allow current to flow in only one direction. On the LED, the longer wire is the positive terminal and the shorter wire is the negative terminal.

An incandescent lamp is a source of electric light that works by incandescence, which is the emission of light caused by heating the filament. Most incandescent lamps work by filling a glass container with an inert gas such as argon and running a current across a tungsten filament. The tungsten filament then heats up to ~4600°F (2550°C) causing it to emit light. As one can tell, this way of producing light is highly inefficient as much of the energy is converted into heat.

<p align="center">
  <img width="25%" height="25%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/LED.jpg" alt="LED">
  <img width="25%" height="25%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Lamp.jpg" alt="Wire Stripper">
</p>

### Multimeter
A Digital Multimeter is an instrument that can measure voltage, current, and resistance depending on the dial setting and how the leads are configured. Voltage is always measured in parallel and with respect to the potential, we are measuring. Current and resistance are measured in series. We will give more detail regarding this as we go through the experiments. 

<p align="center">
  <img width="30%" height="30%" src="
https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Multimeter.jpg" alt="Resistor">
</p>

### The Particle Photon

The Particle Photon that we have included in your kit is a powerful tool similar to an Arduino that can measure inputs and output signals. This allows the building of complicated circuits that can be used for a wide array of applications such as robotics, control systems, etc. This tool differs from the Arduino by allowing cloud-based functionalities such as remote-controlled variables, inputs, etc. For the purpose of this lab, we will only be reading and writing voltages to measure things such as the current and voltage at specific parts of a circuit. We will also, for the most part, be ignoring several of the cloud-based functionalities for the sake of simplicity, time, and efficiency. We will discuss the Photon more later on, however, we encourage you to explore this powerful device further.

<p align="center">
  <img width="75%" height="75%" src="
https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Photon.jpg" alt="Resistor">
</p>

## Basic Resistor Circuits

We will now review some of the basic electronic circuits that most of you have had in Physics. We'll then use the tools of this chapter to supply voltages and currents to your circuits and measure the outputs. Below shows how multiple resistors in series behave.

<p align="center">
  <img width="75%" height="75%" src="
https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/series%20resistors.PNG" alt = "Resistors in parallel">
</p>

Recall that the resistors in series follow the following equation:

<p align="center">
  <img width="50%" height="50%" src="
https://render.githubusercontent.com/render/math?math=R_{total} = R_1 %2B R_2 %2B R_3 %2B..." alt= "Series resistor equation: Total resistance = R1 + R2 + R3 + ...">
</p>
<p align="center">
  <b>Equation 1.1</b>
</p>
This means that resistances of each resistor add directly. However, this is different for resistors in parallel as shown below.

<p align="center">
  <img width="75%" height="75%" src="
https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/resistors%20parallel.PNG" alt = "resistors in parallel">
</p>

For parallel resistors, the following equation for resistance applies.

<p align="center">
  <img width="50%" height="50%" src="
https://render.githubusercontent.com/render/math?math=\frac{1}{R_{total}} = \frac{1}{R_1} %2B \frac{1}{R_2} %2B \frac{1}{R_3} %2B ..." alt = "Parallel resistor equation: 1/total resistance = 1/R1 + 1/R2 + 1/R3 + ...">
</p>
<p align="center">
  <b>Equation 1.2</b>
</p>

## Assembling a Circuit
Before preceding any further we will require you to watch these two videos ([How to Use a Breadboard](https://youtu.be/6WReFkfrUIk) and [How to Use a Multimeter](https://youtu.be/6WReFkfrUIk)) and take this quiz. This will ensure that you have a proper understanding of circuits and will not destroy any of the electronics you have been given.

The purpose of this exercise is to familiarize you with the handling of electronic components and the construction of circuits on the breadboard. Build the circuit shown below on your breadboard, installing a 1kΩ resistor onto the board. Plug in your Photon and insert it on your board. Connect the VIN port to the positive terminal and GND port to the negative terminal on the board using two wires. Connect one end of the resistor to the positive terminal and the other end to the negative terminal using more wires. Rotate the dial on your multimeter to DC 200mA and measure the current using the banana plug to clip wires. 

<p align="center">
  <img width="25%" height="25%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%201%20setup.jpg">
  <img width="30%" height="30%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%201%20BB.png">
</p>

The sketch on this page shows connections literally, which we hope is helpful in learning to use the equipment. However, this is not an efficient means of communication. Whenever possible, we will instead use schematic diagrams, such as the equivalent shown below.

<p align="center">
   <img width="35%" height="35%" src="https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/blob/master/Lab1Part1/Figure%201%20schem.png?raw=true">                                   
</p>
<p align="center">
   <b>Figure 1</b>   
</p>

**NOTE **on color coding: The laboratory standard when using a unipolar power supply is Red = +, Black = - (Ground or Common). When using a bipolar power supply Red = +, Black = -, Green = Ground. We will be using a unipolar power supply. As your circuits get more complicated, try to be consistent when choosing colors for connecting different inputs and outputs. It will make debugging your circuits much easier.

# Measuring Parameters with a Multimeter

This part of the lab will take you step by step in measuring currents, voltages, and resistances of various circuits with the use of your multimeter and several resistors.

## The Functions of a Resistor
Resistors slow the flow of electrons, and as a result, they have three basic functions: 
1. Connecting a resistor to the positive and negative terminals of a power supply will result in a unique current flowing through the resistor, given by Ohm’s law, so resistors convert voltage into current. 
2. When current flows through a resistor, there is a measurable voltage drop between the positive and negative sides. This voltage drop can be used to determine the current as per the relationship between current and voltage determined by Ohm’s law. As we will see, this is the basis for an essential diagnostic tool in circuit analysis. 
3. Because resistors slow the flow of electrons, in more complicated circuits, resistors limit the current through a circuit. Because of this behavior, resistors are often used to protect other components in a circuit. 

## The Resistor as a Voltage to Current Converter 
If a known voltage is applied across a given resistance, a unique current will be generated. Start by calculating the expected current across the 1kΩ resistor of Figure 1 using Ohm’s law, the following equation.

<p align="center">
  <img width="15%" height="15%" src="
https://render.githubusercontent.com/render/math?math=V = IR">
</p>
<p align="center">
  <b>Equation 2</b>
</p>

Read the current on the multimeter and verify that this is approximately the same as your calculation (within 10%). If there is a large deviation, make sure you resolve this before proceeding. The current should read approximately 5 mA. 

## The Resistor as a Current to Voltage Converter

Replace the 1k resistor of your circuit with two resistors - a 910Ω (900Ω resistors are rare) and a 100Ω, as shown in Figure 2, and then use the multimeter to measure the voltage across each resistor. The current through the entire circuit will remain at 5mA, but there are two distinct voltages across R1 and R2 (~4.5 V and ~0.5 V, respectively a total of ~5 volts), and both of these voltages can be used as signals to other devices. Use the measured voltages and the values of the resistors to calculate (in your notebook) the current flowing through each resistor. This should equal the total current (5mA). Most data acquisition devices (oscilloscope, computer data acquisition cards, Photon/Argon) measure only voltage, not current. When using one of these devices, this is the only way that current can be measured.

<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%202%20schem.png">                                   
</p>
<p align="center">
   <b>Figure 2</b>   
</p>

## The Resistor as a Current Limiter

An important function of resistors is the protection of circuit elements that can be damaged by excess current. This is because resistors limit the current through a circuit for a given voltage, as imposed by Ohm's law. A classic use of this current-limiting effect is protecting an LED (light-emitting diode). Using the LED supplied in your kit, build the circuit in Figure 3.


<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%203%20schem.png">                                   
</p>
<p align="center">
   <b>Figure 3</b>   
</p>

**NOTE**: An LED is a true diode. An aspect of all diodes is they conduct in only one direction. Current flows from long lead to short, but we all inevitably forget this, so if the LED does not work, just turn it around. The Diode will not conduct until the avalanche voltage is reached. For the LED it’s 1.7 volts. After 1.7 volts, the diode has virtually no resistance. It is essentially a wire. Without the series 470Ω resistor, the diode would quickly burn out. A typical LED needs about 20mA.

Measure the current through the circuit. You should see about 7mA. Measure the voltage drop across D1 and R1 the same way you measured the voltage drop across the resistors in the previous exercise. Refer to Figure 2.4. You should measure about 1.7 volts and 3.3 volts respectively, a total of 5 volts. The current through the entire circuit can be calculated by subtracting the D1 voltage drop from the supply voltage (voltage at the 470Ω resistor) and using Ohms law.

# Series and Parallel Circuits.

Series circuits have the same current through each component; parallel circuits have the same voltage drop across each parallel component. We'll motivate the purpose of the parallel circuit by first building another series circuit. 

## Light Bulb Series Circuits
Build the light bulb circuit in figure 4. Note the current and the bulb brightness and then, one at a time, wire in two more bulbs, as shown in figure 5. You should have noticed that as each light bulb was added, the resistance of the circuit increases so the current must decrease, and therefore the bulbs become dimmer with each additional bulb. Also note that if one light bulb were to burn out, the circuit is broken and all of the bulbs will turn off.

<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%204%20schem.png">                               
</p>
<p align="center">
   <b>Figure 4</b> 
</p>
<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%205%20schem.png"> 
</p>
<p align="center">
   <b>Figure 5</b> 
</p>

## Light Bulb Parallel Circuits

Now wire the bulbs in parallel, as shown in Figure 6, again installing each light bulb one at a time. Notice that the addition of each bulb has no effect on the brightness of the other bulbs. Also notice that as you add each bulb, you are effectively decreasing the resistance in the circuit, and therefore increasing the sum of the currents through all of the branches. Historically, the first city electrical systems were simply lights wired in series. Thomas Edison quickly recognized this problem with series circuits and designed the parallel circuit - an ingenious innovation for the time.
 
<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%206%20schem.png"> 
</p>
<p align="center">
   <b>Figure 6</b> 
</p>

Replace the light bulbs with three resistors of your choice (greater than 500Ω), as shown in Figure 7, and then using Equation 1.2, determine the equivalent resistance _R<sub>eq</sub>_, and predict the current measured by the ammeter A in Figure 7. Verify the theory, practice, and record your results in your notebook.

<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%207%20schem.png"> 
</p>
<p align="center">
   <b>Figure 7</b> 
</p>
<p align="center">
   <img width="40%" height="40%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%208%20schem.png"> 
</p>
<p align="center">
   <b>Figure 8</b> 
</p>

## Voltage Division
Figure 9 contains a voltage divider circuit. The transfer function for this circuit is

<p align="center">
  <img width="50%" height="50%" src="
https://render.githubusercontent.com/render/math?math=V_{out} = \frac{R_2}{R_1 %2B R_3} \times V_{in} ">
</p>
<p align="center">
  <b>Equation 3</b>
</p>

An essential assumption in the derivation of this equation (which you can, and should, easily derive) is that the output (V<sub>out</sub>) draws no current. In reality, all loads draw some current. When designing circuits you must be aware of this current loading effect.

A typical voltage divider is shown in Figure 8. Construct this circuit and measure **_<sup>V<sub>out</sub></sup>&frasl;<sub>V<sub>in</sub></sub>_**. This should agree with Equation 3. 

<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%209%20schem.png"> 
</p>
<p align="center">
   <b>Figure 9</b> 
</p>

# Using Your Photon

In this part of the lab, you will be using your Particle Photon to collect data. Please see Particle Photon tutorial for [setting up your Photon](https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/wiki/Setting-Up-Your-Photon), [setting up your Photon to work with MATLAB](https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/wiki/Setting-Up-Your-Photon-to-Work-With-MATLAB), and this [pin diagram](https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/wiki/Photon-Pin-Diagram) of your Photon. We also recommend that you check out how to program in [MATLAB](https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/wiki/MATLAB-Photon-Coding-Tutorial) and [Particle IDE](https://github.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/wiki/Photon-Programming-Tutorial). This is not required for this lab, however, will be great to learn. Additionally, you will be required to program in MATLAB in future labs.

## Measuring an LED Circuit

Construct the circuit shown in Figure 10 only this time you will use your Photon as your multimeter. Connect one of the analog output pins to the long leg of the diode. Connect the Photon ground pin to the end of the resistor. Connect one of the analog input pins to the junction of the diode and resistor. Open the program "LED_Voltage_vs_Current_Curve.m" in MATLAB. On lines 10, 12, 14, 17, and 19, input the necessary information. Then, run the program. The Program steps the voltage output of the output pin 0.2 volts per loop. Analog input pin reads the voltage drop across the resistor and divides that voltage by the resistor's value (in this case 470Ω) to calculate the current in the circuit. In a series circuit, the current is the same throughout regardless of the number of components (conservation of charge). The program will plot the current on the y-axis and voltage on the x-axis. Now in the program on line 21, change the 470 to 1000. Replace the 470Ω with a 1kΩ in your circuit.

<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%2010%20schem.png"> 
</p>
<p align="center">
   <b>Figure 10</b> 
</p>

**NOTE**: Explain why the slope changes with resistor value. Would you say the diode is a linear or non-linear device. Why do we measure current in the circuit by measuring voltage drop in this way?  

## Measuring an Incandescent Lamp Circuit

Construct the incandescent lamp circuit in Figure 11 and run the program “Lamp Voltage vs Current Curve”. This program is identical to the LED program except for the change in the resistor. Compare the voltage vs current curve to the diode curve. Would you say that the lamp is a linear or non-linear device? What characteristic of the lamp is changing with an increase in voltage? 

<p align="center">
   <img width="50%" height="50%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part1/Figure%2011%20schem.png"> 
</p>
<p align="center">
   <b>Figure 11</b> 
</p>

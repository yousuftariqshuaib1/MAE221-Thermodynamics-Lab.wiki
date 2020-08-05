### A Sensor for the Measurement Pressure

## Objectives

* Explore the uses of a pressure sensor
* Calibrate a U Tube Manometer
* Explore the Maximum Inspiratory Pressure (MIP) and Maximum Expiratory Pressure (MEP) you can achieve with you lungs
* Record max MIP and MEP using your Photon

## Introduction

The last sensor we are going to explore is a pressure transducer. The P-V-T diagram of phase change forms the basis for thermodynamics. How materials exist as solids, liquids, and vapors and co-exist are a locus of all equilibrium states of materials. This exercise will familiarize you with pressure measurements. The three parts of this kit will culminate in to a P-V-T diagram of an ideal gas.

## A Vertical U-Tube Manometer

The vertical u-tube manometer is an inexpensive and common differential pressure measurement device. A clear tube is bent into a u-shape and half-filled with a liquid of known density. One end of the tube is connected to an area of unknown pressure and the other end left open to the atmosphere or connected an area where the pressure is known. 


<p align="center">
   <img width="30%" height="30%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part3/manometer.PNG"> 
</p>
<p align="center">
   <b>Figure 1</b> 
</p>

The pressure difference measured can be calculated as using equation 1.

<p align="center">
  <img width="20%" height="20%" src="
https://render.githubusercontent.com/render/math?math=P_{d} = \rho g h">
</p>
<p align="center">
  <b>Equation 1</b>
</p>
<p align="center">
  <i>P<sub>d</sub></i> = pressure difference; <i>ρ</i> = density of the liquid in the u-tube ( <i>ρ</i><sub>water</sub> = 997 <i><b><sup>kg</sup>&frasl;<sub>m<sup>3</sup></sub></b></i>); <br><i>g</i> = gravity (9.81 <i><b><sup>m</sup>&frasl;<sub>s<sup>2</sup></sub></b></i>); <i>h</i> = height difference of liquid (m)
</p>

## Setting up a Pressure Sensor

For the purposes of this lab, we are using a Honeywell SSCDRRN001PDAA5 pressure sensor. The name tells us a lot about the type of pressure sensor we are using. SSC means that the pressure sensor is standard accuracy, compensated/amplified. The D tells us that it is a dual inline pin sensor. The RR tells us it has two radial barbed ports on the same side. The N tells us that it only operates using dry gases (meaning you should probably not get any water into the sensor). The 001PD tells us that the differential pressure range for the sensor is ±1 psi (±6894.76 Pa). The AA tells us that it outputs an analog signal using a specific transfer function. The 5 tells us that it works with 5V. For the purposes of this experiment, it's also good to know that the accuracy of this sensor is ±0.25%.

Insert the pressure sensor into the breadboard. Wire it up according to Figure 2.
Connect the tubing provided to the top port. 

**NOTE**: This is a differential (+/- 5psi) sensor meaning it compares one port to the other. If both ports are at the same pressure the output voltage should be nominally half the supply voltage (in this case 5 volts). + 5psi = 5 volts and – 5psi = 0 volts.

<p align="center">
   <img width="100%" height="100%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part3/pressure%20sensor.PNG"> 
</p>

<p align="center">
   <img width="100%" height="100%" src="https://raw.githubusercontent.com/yousuftariqshuaib1/MAE221-Thermodynamics-Lab/master/Lab1Part3/pin%20table.PNG"> 
</p>
<p align="center">
   <b>Figure 2</b> 
</p>

**NOTE**: The output type is analog.

Exhale into the tube to measure your maximum expiratory pressure (MEP). Inhale to measure your maximum inspiratory pressure (MIP). Record the output voltages using your multimeter. Measure at least 5 intermediate pressures as well. Plot your results. What can you tell us about the relationship between pressure and output voltage?

<p align="center">
  <img width="70%" height="70%" src="
https://render.githubusercontent.com/render/math?math=P_{app} = P_{min} %2B \frac{P_{max} - P_{min}}{0.8} \times (\frac{V_{out}}{V^{%2B}} - 0.1)">
</p>
<p align="center">
  <b>Equation 2</b>
  <br>
  <i>P<sub>max</sub></i> = +6894.76 Pa; <i>P<sub>min</sub></i> = -6894.76 Pa; <i>V<sup>+</sub></i> = 4.8V; <i>V<sub>out</sub></i> = sensor output voltage; <br> <i>P<sub>app</sub></i> = pressure difference detected
</p>

## Use your Photon to Measure Pressure

Since the Photon can only measure a max of 3.3V, you will have to construct a voltage divider to take the 5V output from the pressure sensor down to 3V. Refer to Lab 1 Part 1 manual's section regarding voltage dividers. It’s a good idea not to use resistors smaller than 1kΩ. The output for the pressure sensor connects to R1. The junction of R1 and R2 connects to analog input port of your Photon. Don’t forget to connect the other side of R2 to Ground. Create a program that takes in the voltage and converts it to the correct voltage using the voltage divider equation (I guess maybe write a function for the calibration curve). How does the data you took by hand compare with the Photon data? 

Kit 1 Part 3
A Sensor for the Measurement Pressure
Objectives:
	Explore the uses of a pressure sensor
	Calibrate a U Tube Manometer
	Explore the Maximum Inspiratory Pressure (MIP) and Maximum Expiratory Pressure (MEP) you can achieve with you lungs
	Record max MIP and MEP using your Photon
4.0 Introduction
The last sensor we are going to explore is a pressure transducer. The P, V, T diagram of phase change forms the basis for thermodynamics. How materials exist as solids, liquids, and vapors and co-exist are locus of all equilibrium states of material. This exercise will familiarize you with pressure measurements. The three parts of this kit will culminate to a P,V,T diagram of an ideal gas.
4.1 A Vertical U-Tube Manometer
The Vertical U-Tube Manometer is an inexpensive and common differential pressure measurement device. A clear tube is bent into a U shape and ½ filled with a liquid of known density. One end of the tube is connected to an area of unknown pressure and the other end left open to atmosphere or connected an area where the pressure is known. 












The pressure difference measured can be calculated as:
P_d= ρgh
Where 
Ρd = Pressure (Pa)
ρ = Density of the liquid in the U-Tube (water 997 kg/m3)
g = Acceleration of gravity (9.81 m/s2)
h = Height of the liquid (m)

4.2 Setting up a Pressure Sensor
Insert the pressure sensor into the breadboard. Wire it up according to Figure 2.
Connect the tubing provided to the top port. Important: This is a differential (+/- 5psi) sensor meaning it compares one port to the other. If both ports are at the same pressure the output voltage should be nominally half the supply voltage (in this case 5 volts). + 5psi = 5 volts and – 5psi = 0 volts. Exhale into the tube to measure your Maximum Expiratory Pressure (MEP). Inhale to measure your Maximum Inspiratory Pressure (MIP). Record the output voltages using your multimeter. Measure at least 5 intermediate pressures as well. Plot your results in Excel. What can you tell us about the relationship between pressure and output voltage?

	







4.3 Use your Photon to Measure Pressure
Since the Photon can only measure a max of 3.3 volts, you will have to construct a voltage divider to take the 5 volt output from the pressure sensor down to 3 volts. Refer to Kit 1 Part 1 Section 2.6 Voltage Divider. It’s a good idea not to use resistors smaller then 1k Ω. The output for the pressure sensor connects to R1. The junction of R1 and R2 connects to AI0 of your Photon. Don’t forget to connect the other side of R2 to Ground. Run the program Measure My Lung Pressures and plot the data. How does the data you took by hand compare with the Photon data. 

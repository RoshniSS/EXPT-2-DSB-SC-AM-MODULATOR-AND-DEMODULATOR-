# EXPT-2-DSB-SC-AM-MODULATOR-AND-DEMODULATOR-
Simulation of DSB-SC AM modulator and demodulator using SCILAB. This experiment demonstrates the generation of a Double Sideband Suppressed Carrier signal and recovery of the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
DSB-SC-AM MODULATOR AND DEMODULATOR 
To write a program to perform DSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm: 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: A sinusoidal signal that will be modulated. 
 Carrier Signal: A high-frequency sinusoidal signal used for modulation. 
3. DSBSC Modulation: 
 Modulated Signal: Multiply the message signal by the carrier signal to 
produce the DSBSC signal. 
4. DSBSC Demodulation: 
 Multiplication: Multiply the modulated signal by the carrier signal to get the 
product of the message signal with itself (i.e., the original message signal plus 
high-frequency components). 
 Low-pass Filtering: Apply a Butterworth low-pass filter to remove the high
frequency components and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, DSBSC modulated signal, and the recovered signal 
after demodulation. 
# Procedure 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# Code
<pre>
clc;
clear;
close;

Em = 5;
Fm = 100;
Ec = 10;
Fc = 1000;
Fs = 10000;

t = 0:1/Fs:0.05;

m = Em * sin(2 * %pi * Fm * t);
subplot(3,1,1);
plot(t, m);
title("Message Signal");

c = Ec * sin(2 * %pi * Fc * t);
subplot(3,1,2);
plot(t, c);
title("Carrier Signal");

dsb = m .* c;
subplot(3,1,3);
plot(t, dsb);
title("DSB-SC Wave");
</pre>
# TABULATION
<img width="1513" height="907" alt="image" src="https://github.com/user-attachments/assets/bec2f4b1-7989-48c9-af07-03b7be416e49" />

# CALCULATION
<img width="891" height="1359" alt="image" src="https://github.com/user-attachments/assets/1fe0f783-4f9a-483f-988e-02d370b3a307" />
<img width="809" height="1320" alt="image" src="https://github.com/user-attachments/assets/00bbee42-a3cd-4036-8066-7116818403c2" />

# MODEL GRAPH
<img width="1500" height="883" alt="image" src="https://github.com/user-attachments/assets/a9c6cab7-d67c-4763-bac7-05485af64443" />

# RESULT
<img width="1280" height="721" alt="image" src="https://github.com/user-attachments/assets/97fd087b-b4e8-444e-9602-5dc3db8a7e3f" />

<img width="1600" height="484" alt="image" src="https://github.com/user-attachments/assets/1ac39825-0ede-4248-918d-cdfd38d2d53b" />


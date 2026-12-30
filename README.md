# EXPT-3-SSB-SC-AM-MODULATOR-AND-DEMODULATOR
Simulation of SSB-SC AM modulator and demodulator using SCILAB. Demonstrates the generation of a Single Sideband Suppressed Carrier signal by selecting one sideband and recovering the original message signal using coherent detection. Includes signal generation, modulation, demodulation and waveform analysis.
# AIM: 
SSB-SC-AM MODULATOR AND DEMODULATOR  
To write a program to perform SSBSC modulation and demodulation using 
SCI LAB and study its spectral characteristics 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB  
Note: Keep all the switch faults in off position 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the message signal. 
 Amplitude: Maximum amplitude of the message signal. 
2. Generate Signals: 
 Message Signal: The baseband signal that will be modulated. 
 Carrier Signal: A high-frequency signal used for modulation. 
 Analytic Signal: Constructed using the Hilbert transform to get the in-phase and 
quadrature components. 
3. SSBSC Modulation: 
 Modulated Signal: Create the SSBSC signal using the in-phase and quadrature 
components, modulated by the carrier. 
4. SSBSC Demodulation: 
 Mixing: Multiply the SSBSC signal with the carrier to retrieve the message signal. 
 Low-pass Filtering: Apply a low-pass filter to remove high-frequency components 
and recover the original message signal. 
5. Visualization: 
Plot the message signal, carrier signal, SSBSC modulated signal, and the recovered signal after 
demodulation. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 
 Verify the generated waveform using Tabulation and Model Waveform 
# TABULATION 

<img width="1280" height="468" alt="image" src="https://github.com/user-attachments/assets/e18f53ff-2831-4ac7-afa8-187287ca1a38" />


# CALCULATION 

<img width="712" height="1280" alt="image" src="https://github.com/user-attachments/assets/11582e2a-76b9-4150-a26f-4f127260cc40" />

<img width="751" height="1280" alt="image" src="https://github.com/user-attachments/assets/f436f3b7-443c-418f-9cc8-c653d55ba8c7" />

# MODEL GRAPH 

<img width="1280" height="1205" alt="image" src="https://github.com/user-attachments/assets/5c1a327a-55ed-4a58-ba74-025f584204ac" />


# RESULT

Thus SSB-SC AM Modulator and Demodulator was generated and simulated successfully using scilab.

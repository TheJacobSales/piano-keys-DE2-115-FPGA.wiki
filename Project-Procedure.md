Setting up Audio Cores in Qsys and checking soft-core system
To access Qsys we clicked the Tools tab at the top of the Quartus project that contained the softcore System. We then selected Qsys. We first added Audio and Video Config Core to our softcore system. To do this we searched Audio in the search bar of the IP Catalog and selected Audio and Video Config from the University Program section. When presented with options for the core, we selected On-Board Peripherals, DE2-115, and Auto Initialize Devices. We set the rest of the audio settings as shown in Figure 6.1.1. We chose a bit length of 32 bits since we wanted our software to be able to send integer values into the Audio Core. 48 kHz was chosen to accommodate audio data. We then connected the core according to Figure 6.1.4.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image6.png?raw=true" height="600px">

Figure 6.1.1: Image showing the settings selected for the Audio Video Config.

We then added the Audio Core by searching Audio in the search bar of the IP Catalog and selected Audio from the University Program section. For the settings, we selected the base setting given to us in Figure 6.1.5. Then we added the Audio Clock for DE-series Boards by searching Audio in the search bar of the IP Catalog and selected Audio Clock for DE-series Boards from the University Program section. For the settings, we selected the base setting given to us in Figure 6.1.6. These settings were chosen based on the datasheet for the WM8731 audio codec. We then connected the cores as shown in Figure 6.1.4.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image9.png?raw=true" height="600px">

Figure 6.1.2: Image connections for the soft-core system.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image8.png?raw=true" height="600px">

Figure 6.1.3:  Image connections for the soft-core system.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image11.png?raw=true" height="400px">

Figure 6.1.4:  Image connections for the soft-core system, the Audio Cores, and GPIO.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image10.png?raw=true" height="600px">

Figure 6.1.5: Image showing the settings selected for the Audio Core.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image13.png?raw=true" height="600px">

Figure 6.1.6: Image showing the settings selected for the Audio Clock for DE-series Boards.

After setting up the Audio Cores, we then set up the GPIO PIO. We added a normal PIO from Qsys since the GPIO is treated as a peripheral. We then filled out the settings as seen in Figure 6.1.7. We chose 32 bit width to make sure that the data register was at its maximum capacity. We also made sure to choose Bidirectional so that we can have pins on the GPIO be treated as inputs or outputs. We use the edge capture register to make sure to capture either edge. This was to make sure that the buttons would be checked whenever there was a change in the signal. We also use the GPIO to have the ability to throw interrupts. This helped us in the software implementation of the key presses. Once we completed the setting, we then connected the core based on Figure 6.1.6.We then selected the Generate tab at the top and selected Generate HDL. We saved our program in our project folder and once the generation was finished we continued onto the design instantiation.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image12.png?raw=true" height="600px">

Figure 6.1.7: Image showing the settings selected for the GPIO PIO.


Instantiation, Pin Assignment, and Compilation
When we were finished generating our HDL, we need to create an instantiation of our new module in a .v file. To create a v-file we selected File > New at the top of Quatus. We then selected Verilog HDL File under Design Files. We copied and pasted the code in Appendix A under “Instantiation Code”. We made sure to save the file with the name of the project. To add this file to the project we selected the Project tab at the top of Quartus and selected Add/Remove Files in Project. Then we searched for the saved file in our directory and added it. We also added our .qip file which was found in  *name of system*>synthesis. We selected, applied and then went back to the Quartus project. Here we started our initial compile in Quartus.

After Quartus stopped it’s compilation process  we accessed the pin assignment. To do this we used  a provided .qsf file which already contains all the pin assignments. The contents were given to us by the instructor. The file itself will not be included in this documentation, but a download to the file can be found in the reference section[6]. The file was then opened in Notepad and the entire file was copied and pasted into the .qsf file located in the project root directory.  After copying and pasting, the file was saved. 

Nios II SBT Project Creation and Board Connection
We began our project by first creating our project workspace. When we started the Nios II SBT application we were prompted to choose a directory for our workspace. We chose the directory we wanted and selected OK as shown in Figure 6.3.1. We then selected File on the top left of the new window, hovered over New, and selected Nios II Application and BSP from Template as shown in Figure 6.3.2. In the new window, we selected our .sopcinfo file that was generated by Qsus and made sure that it was the correct CPU name. Then we gave the project name AudioKeyboard and made sure Blank Project was selected as a project template. The full selected settings are shown in figure 6.3.3. We then selected Finish.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image16.png?raw=true" height="200px">

Figure 6.3.1: Figure showing a popup that occurs when opening Nios II SBT.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image14.png?raw=true" height = "200px">

Figure 6.3.2: Figure showing how to create a new application with a template.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image15.png?raw=true" height="500px">

Figure 6.3.3: Window showing the needed settings for Nios II Application and BSP from Template.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image17.png?raw=true" height="400px">

Figure 6.3.4: Hardware Setup menu with correct selected settings.

We then needed to connect our board via the USB blaster. We selected Nios II at the top and selected Quartus Prime Programmer. A new window appeared, and we then selected Add File on the side. We then navigated to where our .sof file was located and added it to the project. Then we needed to add our hardware. We selected Hardware Setup near the top  left of the Quartus Prime Programmer window. Once selected we were greeted with another window. In the Hardware Setup window,  we clicked on the dropdown menu and selected USB-Blaster[USB-0] as shown in Figure 6.3.4. Once this was done we selected close. After this we selected Start to begin loading our program to the board. Once the download was completed it should look like Figure 6.3.5.  After completion, we did not close out of the programmer. We left the programmer open in the background before we went back to Nios II SBT.

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image18.png?raw=true" height="400px">

Figure 6.3.5: Figure showing the result of the completion of the program download.

Software Implementation of Solution
When starting the program implementation of our solution, we needed to make sure we included the needed libraries for our program. These libraries can be found in Appendix A under AudioKeyboard Code. Initially we created our needed globals that are used for testing and implementation. We created 4 global arrays called contextArray, sinArray, notes, and last_on. ContextArray was used to hold any contexts that were needed for interrupts. SinArray was used to keep any data about the generated waveform used by any of the functions. Notes array was used to keep the needed periods for the waveforms. Finally last_on was used to keep tack if the note was turned on or off when the audio interrupt is handled. We also defined our audio struct that is used to define our audio system. This audio struct will be used to fill in Audio FIFOs for reading and writing data. We also define a sampling frequency FS to be 48000.

We then moved onto working on initializing the interrupts needed for this project. We first had to make pointers to the contextArray, sin_array, and last_on arrays. We had originally set up the IRQ mask for the keys to make sure that interrupt functionality was working on the board. We also made sure to clear the edge capture register for the keys. We set this up so we could read from this register to delay the exit of ISRs. We then used the alt_up_audio_open_dev to open our audio device and initialize the struct. These audio functions were created by the Nios II BSP and provided as a driver for the audio core. We also set up some logic that indicated if the device could be opened or not. We then moved onto setting the GPIO by setting the DDR to 0. This means that all the GPIO pins were set to input. We also set the IRQ mask register to 0xFFF by using IOWR. This made sure to set the first 12 pin of the GPIO to be able to set off interrupts based on the edges of the input signal. After setting this up, we made sure to clear the edge capture register of the GPIO. 

For the Audio core, we needed to reset the FIFOs just in case there was any lingering data. To do this we used the alt_up_audio_reset_audio_core function.  We then disabled the audio write and read interrupts to make sure the audio does not throw any interrupts when the initialization is complete. We then had to register audio interrupts with HAL by using alt_irq_register with the arguments of the IRQ number, context pointer for the interrupt, and name of the ISR function. How we registered the interrupts using alt_irq_register  can be found in the Appendix under AudioKeyboard Code in the pio_init function. To delay the exit of the function, we cleared the edge capture of the keys and read the edge capture register. 

We then worked on the ISR for the audio interrupts called handle_audio_interrupts. We first made sure to make a pointer to the sinArray global. We used this array to contain any changes to the wave function. We then initialized a few variables from the array. We created a variable called ‘n’ that would hold the first index of the array. This would hold the discrete step in time that the signal was at. We initialized the next variable called ‘f’ that will hold the second index of the array. This will hold the period that will be used in the equation used to develop a saw function. The next variable defined was signal which would hold the signal data that is inserted into the FIFO for the Audio Core. Then we create a logic block that would check the write FIFO to figure how much space was left to insert any data for the signal. This value was put into a variable called ‘a’.  We then create another array that was used as a container for generated signal data to sit in before being sent to the FIFO. After setting up some initial variables, we started the main portion of the function by polling the switches. When polling the switches data register, we will shift the period ‘f’ to the right depending on the value of the switches.

The creation of the data for the signal was set up into a for loop that created as many data points as needed by the write FIFO. Each loop, we would update ‘n’ and set the signal to the absolute value of the modulus of the period. Then we would take that same signal and multiply it by the value inside test. The value inside the test was determined by the quotient of 16777216 and ‘f’, with 16777216 being the maximum peak to peak amplitude for the saw wave. We then make sure to increase the n value stored in the sinArray to keep track of where we are in the signal. We would then check if we are greater than or equal to the value of the limit, which is set to 10 times their period of the period value ‘f’. If this was true, then we would set the n value store in sinArray to 0. Then we would shift the signal 8 times to the left and store it into the x array. Then we would calle the audio write FIFO function for the left and right channels and point the buffer to the x array that held our singal data.

We then moved on to create our GPIO handle interrupts ISR. Here we would use the last_on array to check if a button was turned on or off depending on the last time the array was checked. We first checked the edge capture array of the GPIO and initialized a variable called check. Then we set up a for loop that will cycle 12 times. On each loop, check will be set to 1 and shifted to the left based on the idex of the loop. We then check if the edgcapture was set to 1 based on the index of the loop. This is essentially checking if the signal has changed based on the key inputs. If the signal did change, then a logic block would determine if the button was turned on or off the last time it was serviced. If it was turned on, then the program will clear the red LEDs, disable the write interrupt for the audio, and reset the ‘n’ value stored in the sinArray. If the key was turned off the last time the key was serviced, then the program will turn on the red LED corespoining with the value of check. It will also turn on the write interrupts and set the period of the signal based on the notes array. Before the function leaves, the program will read the edge capture register to delay the exit.

Inside the main function, the program remains only to initialize the arrays and interrupts. The first thing the program does is clear the red LEDs. Then it creates a pointer to sinArray and sets the first index to 0. After, it will set the next index some period based on the notes array. Finally it will call the pio-init function to initialize the interrupts and move into an infinite while loop. We would normally try to use the program from here, but we first needed to create our user interface using circuit implementation.

User interface circuit implementation
When we created the user interface circuit, we started by creating a single implementation of the circuit described in Figure 4.5.1. However we did not have access to any schmitt triggers, or capacitor resources were limited, and our number of diodes were limited to 8 LEDs. So when we set up the first 8 circuits, we used the same circuit design but omitted the schmitt trigger. Then for the last 4 circuits we omitted the LEDs and schmitt trigger. A picture of our design can be found in Figure 6.5.1. We set up 12 separate circuits with each one corresponding to a separate note. We spaced the keys to represent the notes on a piano and the notes range chromatically from F to E. 

<img src="https://github.com/TheJacobSales/piano-keys-DE2-115-FPGA/blob/main/images/image19.jpg?raw=true" height="600px">

Figure 6.3.5: Image showing the completed circuit for the user interface.

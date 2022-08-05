# Piano Keys Implementation Using DE2-115 FPGA Board
## Objective Statement
The purpose of this project is to create a keyboard synthesizer that is fully functional with the FPGA board. The keyboard here will be defined as an instrument that will generate sound for the purpose of creating music. The keyboard should be able to work at multiple octaves as a normal keyboard should. This means that we should have about 84 playable notes at varying frequencies.  This would not be as playable as a normal keyboard, but it should be functional enough that if keyboard hardware were connected, then the FPGA could act as a synthesizer. 

The project should use Nios II BSP to implement programming logic that is required for the synthesizer. We will be using a soft-core embedded system as our base design for our system. We want to make sure that the implementation of this project is within the scope of knowledge of the experimenters. This solution should also include a hardware interface for keyboard inputs. For example, the interface should allow the user to play 12 different keys. Each key will be based on a different tone or frequency. We would also like to be able to play at least 3 different notes at the same time.

## Hardware Requirements
* Personal Computer than supports Intel FPGA MonitorProgram 16.1 or greater
* DE2-115 FPGA Education Development Board
* Bread board
* Multi Colored Jumper Wires
* 1 kΩ Resistors x 10
* 680 Ω Resistors x 10
* 1.5 kΩ Resistors x 4
* 8 red LEDs
* 12 QTEATAK Tactile Switches, 2 pin, 6 x 6mm, SPST
* 6 x 0.01 uF MYLAR Capacitor, 100V, 10%
* 5 x 0.1 uF MYLAR Capacitor, 100V, 10%
* 2 x 1 uF MYLAR Capacitor, 100V, 10%

## Software Requirements
* Quartus Prime 16.1 or greater
* Nios II 16.1 SBT for Eclipse
* Notepad

## Background
The work covered in the project covers a broad range of knowledge and techniques used to develop the FPGA and associated user interface. We assume that the experimenter has basic knowledge of the C programming language. We also assume that they understand basic circuit design or at least up to the point of RC circuit design. This project is an FPGA design project based in Nios II, and we will assume that the experimenter has basic design knowledge of Nios II and DE2-115 FPGA Education Development Board. 

Before any experimenter begins to analyze or replicate this project, it is essential that they know the following concepts. The first concept that is needed to understand this project is pulse-code modulation. This will be used to create data for a DAC or Audio Codec. The next needed component would be the knowledge of the WM8731 Audio codec integrated in the DE2-115 board. This knowledge will be necessary to make any comprehensive sound on the board. They should also understand the setup and use of PIOs. This understanding will also help with the understanding of the operation of the GPIO/expansion header on the DE2-115 board. Apart from this, they should understand the basic setup and operation of interrupts in Nios II. Finally they should have a basic understanding of debouncing and ways to implement it for button presses.

### Pulse-code Modulation(PCM)
Pulse-code Modulation is the method of converting an analog signal to a digital signal[1]. An analog signal will be defined as a continuous time signal and a digital will be considered as a discrete time signal. Here we use the idea that an analog signal can be represented by a sampled digital version of the signal. How well this signal can be represented is based on the rate at which this signal is sampled. This is known as the sampling rate or sample rate[1]. It is a common term used in audio, such as the sample rate of digital audio being 44,100 Hz or 48 kHz. This is often determined by the Nyquist frequency which is needed to retrieve all Fourier components of a waveform[2]. Since the range of musical frequencies reaches about 20 kHz, 44.1 kHz or 48 kHz are often used as sampling frequencies.

Samples taken of an analog signal at the specific sample rate can be set on a graph based on time and the amplitudes of the sampled signal as seen in Figure 4.1.1. A sample rate based on the Nyquist sample frequency will reveal a very similar signal to the original analog signal. The higher the sample rate goes, the more and more similar the signal becomes. Yet in terms of this project, the sampling rate can be set to one of 2 values; 44.1 kHz or 48 kHz. This is because the audio codec used is based on reading data in PCM or MP3 format. This is important to understand because the project needs to be able to generate a signal that represents a sound wave. To do this, the program must generate PCM data that will be used by the audio code to control voltage going to headphones or speakers.  The only way of doing this is by understanding the rate at which the DAC will convert the digital signal to analogue. This way we can recreate any signal at any given frequency.


Figure 4.1.1: Image showing a sampled signal over the original analog signal[1]

Another important concept is bit depth. Normally bit depth is the number of bits that can be used to represent amplitude in each sample[1]. For an ADC and DAC, this normally means that data is unsigned. This works by defining the lowest amplitude point as 0 and the highest amplitude point as the maximum unsigned binary value for the bit depth.  For this project, bit depth plays a slightly different role since data produced by the audio codec is represented as 2’s complement, signed data. Here the lowest point will be based on the 2’s complement signed data lowest binary value based on the bit depth. The highest will also be represented on the signed data’s highest binary value based on the bit depth. By understanding bit depth and sample rate, we can create PCM data that can be inserted into the audio codec.

### WM8731 Audio Codec
The WM8731 Audio Codec is described as a Portable Internet Audio CODEC with Headphone Driver and Programmable Sample Rates[3]. This audio codec is used to drive the line out for headphones on the DE2-115 board. There is much to be said about the audio codec which can be found in [3], but here we will focus on the sample rates and bit depth of the codec. The audio codec is said to use 24 bit ADCs and DACs. This should mean that the bit depth is also 24 bits. However, audio data length can be configured to be 16 bits, 20 bits, 24 bits, or 32 bits. Data length and bit depth should be distinguished from each other. Data length should be thought of as the format of the data that will be extracted or input into the audio code. The bit depth is the number of bits used by the ADC/DAC to create the amplitudes of the signal. If the ADC is programmed to use 16 or 20 bits, then it will strip the LSBs of the 24 bits of data[3]. Yet, if the ADC is programmed to use 32 bit length, then it will stuff the LSBs with 0s[3]. The exact opposite happens for the DAC. When the DAC is programmed to use 16 or 20 bits, it will stuff zeros in the LSBs. If it is programmed to use 32 bits, then it will strip away the LSBs before using the data.

This is extremely important to understand. Since the program will be generating the PCM data, not only will it have to create logical data based on sample rate and bit depth, but it must also format that data correctly using the proper data length and data format. Data can also be formatted using the Audio codec. For this project, we decided to use the left justified format for our data. This means that since we also chose to use 32 bit data length to represent our data, our MSB of the 24 bit data will be the MSB of the 32 bit data length. The rest of the unused LSBs will be stuffed with zeros.

### PIOs and GPIO/expansion header
I/O devices come as interrupt capable and are Qsys ready. This means that a designer does not have to define them in Qsys beforehand. They have already been defined for them. To use the I/O devices, they each need to have a defined PIO. PIOs have up to 32 I/O lines and contain 4 different registers: Data Register, DDR, Interrupt Mask Register, and Edge-Capture Register. These registers and their positions are defined in Table 4.3.1 The data register will contain the data from the I/O device. The data register can be read or written depending if the peripheral is an input or output device. For example, we could write to the green LED data register to change the display, we would read from the keys to gain the current data of the peripheral. The DDR is the data direction register. This register will configure if certain pins are input or output. This specific register will define if the GPIO pins are either an input or output. An input for the GPIO is defined as a 0 and an output for the GPIO is defined as a 1. The interrupt mask register will determine if the input port can generate an interrupt or not. The edge capture register will define if the interrupt will be captured at the rising or falling edge of the clock.

Table 4.3.1: Organization of PIO registers and their respective addresses.


<html>
<body>
<!--StartFragment--><b style="font-weight:normal;" id="docs-internal-guid-879ea37a-7fff-69fc-e749-fd7e7ffc7c92"><div dir="ltr" style="margin-left:0pt;" align="center">

Register Name | Address
-- | --
Data Register | Base
DDR | Base + 4
Interrupt Mask Register | Base + 8
Edge-Capture Register | Base + C

</div></b><!--EndFragment-->
</body>
</html>

Though some peripherals will not use the data direction register, the GPIO will use all the PIO registers. The data register will behave differently based on the DDR register. For example, if the GPIO pin in the DDR register is set to 1, then it is set to an output. This means that the corresponding pin in the data register will control if the GPIO will output a logic high or low signal at that pin. If the GPIO pin in the DDR register is set to 0, then the pin is set to an input. Then when the data register is read it will show if the pin is receiving a logic high or logic low signal. Simply put, the data direction register will determine if the data from the data register is readable or writable. The IRQ mask register will be used for their interrupts based on inputs to the GPIO pin. Since the GPIO is defined as a PIO in Qsys, it’s option to generate an interrupt based on the falling and rising edge of the signal is the same as other peripherals. Edge Capture also remains the same for the GPIO.

### Interrupts
HAL registers an interrupt by using the alt_interupt_register function. This function will complete the entire process that was described for interrupts in assembly. This function will have three inputs. The first input is the devices’ IRQ number. It needs to know the IRQ number to check control register 3 or the ienable register. This will make sure that the IRQ is activated so the CPU will accept this specific interrupt. Then it will need a context to be passed into the ISR. This content can be thought of as the saved context that was saved when handling interrupts in assembly. This is also data that needs to be used to figure out which line causes an interrupt in a PIO. In the case of a PIO, the context that is passed is the edge capture register. The last input should be the ISR function. This will act as a pointer to that ISR function that will service the interrupt.  The ISR created will only have a pointer as an input that will contain the context passed into the alt_irq_register. After the ISR services the function, it will always clear the edge capture register and read from the edge capture register. It reads from the edge capture register before exit to make sure it doesn't leave too quickly.

### Debouncing Switches
Switch debouncing is important so that switches do not make any residual noise than happens when a switch is pressed. The reason why bouncing needs to be eliminated is because it could cause a system to register a single press as multiple presses in quick succession. There are 2 methods to debounce a switch: the hardware method and the software method. For this project, we will use and discuss the hardware method. To understand how to stop a circuit from bouncing, we must understand why the switch bounces in the first place. The switch bounce is a cause of the contacts of a switch repeatedly rebounding when force is applied. No matter how much force is applied or how small the switch is, an equal and opposite force will be applied when the contacts connect. This means that when the contacts connect, they will rebound again and again until the connection between the contacts remains stable.

The goal of a hardware debouncer is to filter any changes in the switch signal[5]. An RC circuit diagram of a hardware debouncer can be found in Figure 4.5.1. This uses a capacitor to stop any major changes in the switch signal. When the is not close, it acts as an open circuit. This means that current will flow through the diode since it has nearly no resistance. In this state. The capacitor will gain charge until the voltage level ideally reaches Vcc. At that point the capacitor will act as an open circuit and Vb will remain at a constant voltage. When the switch closes it will act as a short circuit. Without the capacitor, this switch will bounce and cause a change. But with the capacitor, the switch will bounce and the capacitor will take time to charge. This will make sure that changes from the bouncing will not be quick and can be smoothed out because the capacitor takes time to charge. In the project implementation, a Schmitt trigger will not be used due to constraints in resources. In Figure 4.5.1, the schmitt trigger makes sure that the transition between logic high and low is more smooth. For the purpose of this project, the omission of the schmitt trigger will not affect the results significantly.

Figure 4.5.1: Circuit diagram of a switch debouncing circuit[5].

## PROJECT OVERVIEW
1. This project starts in Qsys for a soft-core embedded system. Here we set up the Audio and Video Config Core, the Audio Core, Audio Clock for DE-series Boards, and GPIO expansion. We also made sure that all of our connections for our soft-core system were correct.
2. After generation of Verilog HDL the assignment will move into Quartus where pin assignments will be implemented and the module will be instantiated. Once this is done, the assignment will be compiled.
3. After this we needed to create a new Nios II SBT project and connect the to the DE2-115 board.
4. We then began to work on the full software implementation of our synthesizer. We wrote code based on aspects mentioned in various manuals for the audio core. We also developed our own equation to create a saw wave that will be discussed in Section 8: Analysis of Results. 
5. We then developed our external circuit to connect to the GPIO/extension header for the DE2-115. These were arranged to mimic keys on a  synth keyboard.



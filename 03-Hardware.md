This section covers the Hardware description of the device. It includes the *Bill of Materials* (BOM), an explanation of certain elements and a complete assembly guide.

## 3.1. Bill of Materials (BOM)
The *MiDispositivoMIDI V3* (MDM V3) is built up by several elements both mechanic and electronic. The following BOM shows all the elements, their quantity (Q.), their identifier (ID), their description (DESCRIPTION) and the Part Number (PN).

* 01 Silicone Pad 4x4 10x10cm
* 01 Wood CNC Laser Cut MiDispositivoMIDI V3 Cover
* 01 PCB MDM_V3_ControlBoard
* 01 PCB MDM_V3_LedPad
* 01 Arduino Leonardo Micro Pro
* 16 WS2812B RGB Addressable LED
* 18 Ceramic Capacitor SMD 1206 10uF
* 19 Resistor SMD 1206 10kOhm
* 01 Resistor SMD 1206 47Ohm
* 02 Angled Tactile Switch
* 01 Tactile Switch
* 01 IC 74HC4067 16to1 Multiplexer
* 01 DIP Switch 1x4 SMD
* 01 Male 2x4 Pin Row
* 01 Male 1x3 Pin Row
* 01 Female 2x4 Pin Row
* 01 Female 1x3 Pin Row
* 04 M2x20 Screw
* 04 M2 Black Plastic Screw Separator
* 04 M2 Washer
* 04 M2 Nut

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_Components.jpg]]

The element identifiers (ID) is to be used through the whole document and it is coherent with the IDs present in the *Schematics* (check *GitHub* repository files or the *Annex* of the *Wiki*).

## 3.2. PCBs Description
*MiDispositivoMIDI V3* (MDM V3) makes use of 2 different PCBs connected through two pin row connectors - without wires - conforming a very rigid structure.

### 3.2.1. MDM_ControlBoard
*Control Board (MDM_V3_ControlBoard)* allocates the main processing unit of the device though an *Arduino Leonardo Pro Micro*. Apart from that, it has two control switches (*Switch 0* and *Switch 1*) and a *Reset Switch* (*Reset Switch*).
It also contains a *Bluetooth Module* socket that has not yet been implemented. We encourage users to experiment with a wireless bluetooth *MDM V3*.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_ControlBoard_Layer.jpg]]

### 3.2.2. MDM_LEDPad
The *LED Pad 4x4 (MDM_V3_LEDPad)* is, in combination with the *Silicone Pad*, the main and most attractive feature of the *MDM V3*. It consist in a 4x4 Pad with *16 WS2812B RGB LED*. 
It also contains the *Switch* circuits and a *16to1 74HC4067 Multiplexer* that allows the reading of all the *Pad Switches* through 5 pins (4 *MUX SELECT* and 1 *MUX OUTPUT*).
An interesting feature of the *MDM V3* is the possibility to interconnect up to 4 *MDM_V3_LEDPad* and control them only through one *MDM_V3_ControlBoard*. Through these interconnections (Which are described further in this *Wiki*), a 16x4 *MDM V3* or a 8x8 *MDM V3* can be built. 

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_LEDPAD_Layer.PNG]]

## 3.3. Element Description
This section covers the description of several elements of interest present in the MDM V3.

### 3.3.1. RGB LED WS2812B
The *WS2812B LED* made popular thanks to *Sparkfun* is a technological marvel that greatly simplifies the use of RGB LEDs. Its main feature is the control of full, long RGB stripes though an only pin. Additionally, these LEDs are cheap, small and surprisingly bright.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_WS2812B.jpg]]

Its performance is based in the integration in an only *Integrated Circuit (IC)* of 3 LEDs (RGB), a power regulation circuit and a series register. As a result, through a standard 5V power signal, a whole stripe can be supplied and any color combination (3x8bit code) can be indexed to an specific LED of the stripe, allowing as much as 16 millions different colors.
To control it though *Arduino*, the *Adafruit_Neopixel* library is used, simplifying greatly the control of these LED stripes.

### 3.3.2. Multiplexer 74HC4067
A *Multiplexer* is an *Integrated Circuit (IC)* that has 2^X *Input Ports*, 1 *Output Port* and X *Selection Ports*. The *Output Port* bypasses an specific *Input Port* depending in the code present in the *Selection Ports*. This logic table represent an example of a 4to1 Multiplexer.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_MuxLogicTable.jpg]]

The *74HC4067 IC* is a *16to1 Multiplexer* that allow the processor to sequentially read up to 16 signals through 5 pins (4 *Selection Ports*, 1 *Output Port*). In the *MDM V3*, the 16 *Pads* are read sequentially so fast that for the user it seems as if all the Pads were read at the same time.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_MuxSymbol.jpg]]

In *Arduino Code*, this sequential read would be done as following:

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_MuxCode.jpg]]

In the code, the binary values of the decimal IDs of each *Input Pin* (0 to 15) is set in the *Selection Ports (muxPin[3:0])*. After each value is set, the processor reads the value in the *Output Port* of the Multiplexer and stores it in a matrix (although that is only important in this particular function).

### 3.3.3. Arduino Leonardo Micro Pro
The *Arduino Leonardo Micro Pro* is a version of *Arduino* that makes use of the *ATMEGA3204* processor. Although it is not very powerful in processing terms, it has some particular characteristics that make it very useful for the *MDM V3*.

1. MicroUSB Connector
2. *HID (Human Interface Device)* capability without the need to change the firmware. The PC detects it as a MIDI controllers without further configuration.
3. Reduced size

There are other *Arduino* versions like the *Arduino UNO* or the *Arduino MEGA2504*. Each *Arduino* model has different characteristics (size, processing power, *Bluetooth*) so when facing a new project, it is important to make a research to decide which *Arduino* better fits the needs of the device.

One of the most important features of each *Arduino* model is its *Pinout*. The *Pintout* is the pin definition of the *Arduino Board*. It settles the capabilities of the *Arduino* to communicate, read or manage devices (every external element such as motors, SD cards, LEDs, etc).

*Arduino* has a number of different pin categories depending on their functionality. The main functionalities are:

1. 5V Pin: 5V Power Pin. It is used to supply with power pheriperic elements. It is the output of the 5V internal *Voltage Regulator* of the *Arduino*. It has a *Maximum Output Current of XXXXXX*. 
2. 3.3V Pin: 3.3V Power Pin. It is used to supply with power pheriperic elements. It is the output of the 3.3V internal *Voltage Regulator* of the *Arduino*. It has a *Maximum Output Current of XXXXXX*. 
3. VIN/RAW Pin: Board Power Supply Pin. It connect with the Power Input signal to the Arduino (5V when connected to the Arduino or the battery voltage.
4. GND Pin: Board GND Pin. It connects with the board GND reference signal. Arduino Boards uasully contain several GND pins.
5. Reset Pin: Processor Reset Pin (Active Low). When this pin is connected to a GND signal, the processor reset rebooting the program.
6. Digital (DX) Pin: Pin for the reading and generation of Digital signals. These pins may have additional capabilites such as 12C, SPI or generation of PWM signals.
7. Analógic (AX) Pin: Pin for the reading (Not generation) of analogic signals from 0V to 5V with a 10bit scale (a 5V signal would be read as a 1023 value while a 0 value would correspond to a 0V signal). Additionally these pins can work as Digital Pins.

When designing a system, these are the main thing to take into account:
Never connecting the GND, VIN, 5V, 3V3 signals as this would trigger the reset and the degradation of the Arduino Board.
Use the 5V Power Signal to supply low consuming elements (LEDs, potentiometers or sensors). Use external power supplies to supply high consuming elements (motors, servomotors).
Leave the Reset Signal disconnected or connected to 5V through a Pull-Up Resistor.
These diagram shows the pinout detaills of the Arduino Leonardo Pro Micro used in the MiDispositivoMIDI V3.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_ArduinoPinOut.jpg]]

As shown in the diagram, the board has a total of 11 Analogic Pins [A0:A10] and 3 GND Pins (All connected to the same GND signal). It has dedicated SPI (SCLK, MISO, MOSI) and I2C (SDA, SCL) Pins.
In the MDM V3 pins are used as Digital Pins (to control LED, Multiplexer or the Switches), a Analogic Pins (To read the Multiplexer Output) or for Communication (Pins D0 and D1 are UART RX,TX for the USB Communication.

## 3.4. Assembly Guide
This section covers the complete assembly process of the MiDispositivoMIDI V3 (MDM V3). It is step-organized. Once a step has been completed, the next one can be started.

The assembly process is divided in three sections:
1. Soldering and assembly of the MDM_V3_ControlBoard
2. Soldering and assembly of the  MDM_V3_LedPad
3. Mechanical Assembly of the MiDispositivoMidi V3.

This guide makes mixed use of photograps of an MDM V3 as well as renders from a 3D Model generated through Sketchup (That can be found in Github among the other files).

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_Render.jpg]]

### 3.4.1. Soldering and assembly of MDM_V3_ControlBoard
This section covers the soldering and assembly of the PCB MDM_V3_ControlBoard.
#### 3.4.1.1. Step 1: Arduino Leonardo Pro Micro Soldering
The first step consist in the soldering of the Arduino Leonardo Pro Micro (ALPM). Prior to soldering make sure the ALPM has its Pin Rows soldered (a lot of providers send them without them soldered).

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_Arduino.jpg]]

Once all the pins are soldered, the ALPM is soldered in the MDM_V3_ControlBoard introducing it from the TOP layer and soldering it in the BOT layer. Make sure the USB Connector is oriented to the exterior of the PCB (As the USB Wire wiill be connected there). Once soldered, cut the remaining pins in the BOT layer as close to the PCB as possible.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_ArduinoSoldered.jpg]]

Once the Arduino Leonardo Pro Micro has been soldered, proceed to the next step.

#### 3.4.1.2. Step 2: Switch Circuit Soldering
The second step consist in the soldering of the Switch Circuit, composed by 2 Angled Tactile Switchs (SW_0, SW_1) and 2 10kOhm SMD Switch Resistors (R_SW_0, R_SW_1).
To start with, the Switch Resistors are soldered. The manual soldering of SMD components requires good dexterity. If necessary, tweezers can be used to make the process easier and avoid burns. To manually solder SMD components, the following step have to be followed:

1. Some tin or solder paste is placed in one of the Pads.
2. With the help of fingers or tweezers, the component is properly set in the Pads and one of its Pads soldered. This way the component stays fixed in the correct position.
3. The other Pads are soldered.

If this simple procedure is not strictly followed, the soldering of SMD components (resistors, capacitors, ICs, etc) can be really tedious, being difficult to solve mistakes.
Following the procedure above, R_SW_0 and R_SW_1 are soldered over their Pads.Once the Switch Resistor have been soldered, SW_0 and SW_1 are introduced from the TOP layer oriented to the exterior of the PCB as shown in the photographs. Once soldered the remaining parts of the components are cut in the BOT layer.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_SWCircuit.jpg]]

Once SW_0, SW_1, R_SW_0, R_SW_1 have been soldered, proceed with the next step.

#### 3.4.1.3. Step 3: Reset Switch Circuit Soldering
The third step consists in the soldering of the Reset Switch Circuit, composed by a tactile switch (SW_RST) and a 10kOhm SMD Resistor (R_SW_RST). This circuit allows the user to reset the MDM V3 without disconnecting it from the power supply. Its access is not easy so that no accidental resets occur.
First, the R_SW_RST is soldered following the SMD Soldering Procedure. Then, the SW_RST is introduced from the TOP layer and soldered in the BOT Layer as shown in the image. Once soldered the remaining parts of the components are cut in the BOT layer.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_ResetSwitch.JPG]]

Once SW_RST and R_ SW_RST have been soldered, proceed with the next step.

#### 3.4.1.4. Step 4: PCB Connectors Soldering
The fourth step consists in the soldering of the PCB Connectors (Here Reference). These PCB Connector are the electric interface between the MDM_V3_ControlBoard and the MDM_V3_LEDPad. Additionally it also has a 10uF Decoupling Capacitor (REF) for the LED Stripe and a 47Ohm SMD Resistor (REF) to protect the Data Signal.
First, the (REF LED DATA RESISTOR) and the (REF LED CAPACITOR) are soldered following the SMD Soldering Procedure of the guide. Once soldered, the (REF CONNECTOR) are soldered as shown in the image. Once soldered the remaining parts of the components are cut in the BOT layer.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_ControlBoard_PCBCon.JPG]]

Once (REF TOTAL) are soldered, the assembly of the MDM_V3_ControlBoard is completed and the next section of the Assembly Guide can be started.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_ControlBoardSoldered.jpg]]

### 3.4.2. Soldering and assembly of MDM_V3_LedPad
This section covers the soldering and assembly of the PCB MDM_V3_LedPad.

#### 3.4.2.1. Step 1: LED Stripe Soldering
The first step consist in the soldering of the 16 RGB LED WS2812V (LED[00:15]). This is a crucial step and by far the one that generates more problems. Due to it SMD enclosure, the soldering of the WS2812B represents a challenge even for experienced solderers.
On the first place, all of the LEDs have to be place in the TOP layer with the marked corner oriented to the upper-left side of the PCB as shown in the image.

[HERE AN IMAGE OF THE LED ORIENTATION].

Once the orientation of the LEDs is clear, these are soldered following the SMD Soldering Procedure of the guide. It is recommended to solder first one Pad of each LED (16 total) y afterwards all the other Pads of each LED.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_LEDPad_LEDSoldered.JPG]]

Once all the LED[00:15] have been soldered, proceed to the next step.

#### 3.4.2.2. Step 2: Switch Circuit Soldering
The second step consist in the soldering of 16 Pull-Down SDM Resistors (R_SW[0:15]) and 16 Decoupling SMD Capacitors (C_SW[00:15])
Solder all the components in the BOT layer following the SMD Soldering Procedure of the guide as shown in the image.

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_LEDPad_SW.JPG]]

Once the R_SW[0:15], C_SW[00:15] have been soldered, proceed to the next step.

#### 3.4.2.3. Step 3: Channel Switch Soldering
The third step consist in the soldering of the Channel Switch (SW_CH) which control the Pad Channel (if extra modules are used).
The SW_CH has to be soldered following the SMD Soldering Procedure of the guide. Once soldered, switch it position 1 (Pad Channel 0).

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_LEDPad_DIPSW.JPG]]

Once the SW_CH has been soldered and its channel set, proceed with the next step.

#### 3.4.2.4. Step 4: 16to1 Multiplexer Soldering
The fourth step consist in the soldering of the 16to1 Multiplexer (IC1) and its decoupling SMD Capacitor (CMUL). The 16to1 Multiplexer allows the reading of all the Pad Switches within 5 signals.
The IC1 has to be soldered in the BOT layer using the SMD Soldering Procedure of the guide. Then the CMUL has to be soldered. 

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_LEDPad_MUX.JPG]]

Once IC1, CMUl has been soldered, proceed with the next step.

#### 3.4.2.5. Step 5: PCB Connectors Soldering

The fifth consists in the soldering of the PCB Connectors (Here Reference). These PCB Connector are the electric interface between the MDM_V3_LEDPad and the MDM_V3_ControlBoard. 

[[https://github.com/Bananut-Electronics/MiDispositivoMIDI_VA3C/blob/master/images/MDM_V3_HW_LEDPad_Connector.JPG]]

Once (HERE REF) have been correctly soldered, the soldering of the MDM_V3_LEDPad is finished and you can proceed with the Mechanical Assembly.

### 3.4.3. Mechanical Assembly
This section consist in the Mechanical Assembly of the MDM V3. This guide covers the assembly of the basic enclosure (Other enclosures can be found in the Github Files).
Insert the M3 Screws, M3 Washers and M3 Nuts as shown in the image:

[HERE AN IMAGE DRIAGRAM OF THE MDM V3 ASSEMBLY]
	


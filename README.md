# ⚡ Footstep Power Generation Using Piezoelectric Sensors

An Arduino Nano-based energy harvesting system that converts mechanical energy from human footsteps into electrical energy using piezoelectric discs. The system stores the harvested energy, powers a small LED strip, and monitors the number of footsteps and peak generated voltage through an LCD display.

---

## 📌 Project Overview

A considerable amount of mechanical energy is wasted whenever people walk on floors and pathways. This project explores how a small portion of that energy can be converted into usable electrical energy through the **piezoelectric effect**.

The prototype consists of eight piezoelectric discs mounted beneath a cushioned platform. When a person steps on the platform, the discs bend slightly and generate electrical voltage pulses. These pulses are rectified and stored using a diode and capacitor, with the harvested energy stored in rechargeable 18650 lithium-ion cells.

An Arduino Nano monitors the generated signal, detects and counts individual footsteps, and measures the peak voltage. The readings are displayed on a 16×2 I2C LCD and transmitted to the Arduino Serial Monitor.

The system demonstrates the practical integration of renewable energy harvesting, embedded systems, analog signal measurement, and microcontroller-based monitoring.

## 🎯 Objectives

- Design and develop a low-cost footstep power generation platform using eight piezoelectric discs.
- Convert mechanical pressure from footsteps into electrical energy.
- Rectify and condition the generated voltage pulses.
- Store the harvested energy for powering a low-power LED strip.
- Interface the piezoelectric output with an Arduino Nano for voltage measurement.
- Implement threshold-based footstep detection and debounce logic.
- Display the step count and peak voltage using a 16×2 I2C LCD.
- Demonstrate the potential of human-motion energy harvesting for low-power applications.

## ⚙️ Working Principle

The project works based on the **piezoelectric effect**.

The piezoelectric effect is the ability of certain materials to generate an electrical charge when mechanical stress or pressure is applied to them.

When a person steps on the platform, the applied pressure causes the piezoelectric discs to bend. This mechanical deformation produces an electrical charge, resulting in a voltage pulse.

### System Workflow

```text
        Human Footstep
              |
              v
      Acrylic Sheet
              |
              v
         Foam Layer
              |
              v
   8 Piezoelectric Discs
              |
              v
    Electrical Voltage Pulse
              |
              v
       1N4007 Diode
        (Rectification)
              |
              v
       10 µF Capacitor
       (Charge Storage)
              |
              v
      Energy Storage
      (18650 Batteries)
              |
              v
       BC547 Transistor
              |
              v
          LED Strip
```

**Monitoring path:**

```text
  Piezoelectric Signal
          |
          v
    Arduino Nano
       (A0)
          |
          v
  ADC Conversion
          |
          v
  Step Detection
          |
          v
  Peak Voltage Measurement
          |
          v
     16×2 LCD
          |
          v
    Serial Monitor
```

### Step-by-Step Operation

1. **Footstep Application:** A person steps on the acrylic platform. The applied force is transferred through the foam layer to the piezoelectric discs.

2. **Voltage Generation:** The eight piezoelectric discs bend under pressure and generate electrical pulses. The discs are connected in parallel to combine their output.

3. **Rectification:** The generated output is alternating and pulsed. A 1N4007 diode allows current to flow in one direction and blocks reverse current.

4. **Energy Storage:** A 10 µF capacitor collects and smooths the rectified pulses. The harvested energy is stored in two 3.7 V 18650 lithium-ion cells.

5. **LED Activation:** A BC547 NPN transistor, along with resistors, is used for switching the 4 V LED strip using the stored energy.

6. **Footstep Detection:** The piezoelectric signal is connected to analog pin A0 of the Arduino Nano. The microcontroller reads the signal and identifies a footstep when the reading crosses the configured threshold.

7. **Voltage Measurement:** The Arduino converts the analog signal into a digital value and calculates the corresponding voltage in millivolts. It also tracks the peak voltage.

8. **Output Display:** The step count and peak voltage are displayed on the 16×2 I2C LCD and transmitted to the Serial Monitor.

## 🔬 Hardware Components

| Component | Quantity | Purpose |
|---|---:|---|
| Arduino Nano V3.0 | 1 | Microcontroller and signal monitoring |
| Piezoelectric discs | 8 | Convert mechanical pressure into electrical energy |
| 16×2 LCD with I2C module | 1 | Display step count and peak voltage |
| 4 V LED strip | 1 | Demonstrate the use of harvested energy |
| BC547 NPN transistor | 1 | Electronic switching |
| 1N4007 diode | 1 | Rectification and reverse-current blocking |
| 10 µF capacitor | 1 | Charge collection and voltage smoothing |
| 3.7 V 18650 Li-ion cells | 2 | Energy storage |
| 2-cell battery holder | 1 | Holds the rechargeable cells |
| 1 kΩ resistor | 1 | Circuit signal and transistor configuration |
| 10 kΩ resistor | 1 | Signal conditioning |
| 100 kΩ resistor | 1 | Signal conditioning |
| Acrylic sheet | 1 | Distributes the applied pressure |
| Foam sheet | 1 | Cushions the platform and allows disc deflection |
| MDF base | 1 | Mechanical support |
| Mini breadboard and jumper wires | As required | Circuit connections |

## 💻 Software Requirements

| Software / Tool | Purpose |
|---|---|
| Arduino IDE 1.8.x or 2.x | Writing and uploading the program |
| Embedded C/C++ | Microcontroller programming |
| Wire.h | I2C communication |
| LiquidCrystal_I2C.h | LCD interfacing |
| Serial Monitor | Monitoring voltage and step readings |
| USB-to-Mini-USB cable | Programming and serial communication |

## 🔌 Circuit Connections

### Arduino Nano Pin Configuration

| Arduino Nano Pin | Connected Component | Function |
|---|---|---|
| A0 | Conditioned piezoelectric signal | Analog voltage measurement |
| A4 (SDA) | LCD SDA | I2C data communication |
| A5 (SCL) | LCD SCL | I2C clock communication |
| 5V | LCD VCC | Power supply |
| GND | Common ground | Circuit reference |
| VIN / USB | Power input | Board power and programming |
| TX / RX | USB serial connection | Serial communication |

**LCD Configuration:**
- Display: 16×2 LCD
- Communication: I2C
- I2C address: `0x27`
- Operating voltage: 5 V

## 🧠 Arduino Programming and Logic

The Arduino Nano acts as the main controller of the system. Its 10-bit Analog-to-Digital Converter (ADC) reads the piezoelectric signal through analog pin A0.

The firmware performs the following operations:

- Reads the analog voltage generated by the piezoelectric discs.
- Converts the ADC reading into millivolts.
- Detects footsteps using threshold-based logic.
- Uses a release threshold to prevent repeated counting from the same impact.
- Applies debounce timing to avoid false step detection.
- Tracks the maximum voltage recorded.
- Updates the LCD display every 200 milliseconds.
- Sends readings to the Serial Monitor at 9600 baud.

### Step Detection Logic

The project uses two threshold levels:

| Parameter | ADC Value | Approximate Voltage |
|---|---:|---:|
| Step threshold | 20 counts | 97.7 mV |
| Release threshold | 10 counts | 48.9 mV |
| Debounce time | 300 ms | 0.3 seconds |

A step is registered when the analog reading exceeds the step threshold. The system becomes ready to detect another step only after the signal falls below the release threshold.

This hysteresis-based approach helps prevent multiple counts caused by signal oscillations after a single footstep.

### Voltage Calculation

The Arduino Nano uses a 10-bit ADC with 1024 possible digital levels (0–1023).

**ADC Resolution:**

```text
Resolution = Reference Voltage / 1023

            = 5000 mV / 1023

            = 4.887 mV per count
```

**Voltage Conversion:**

```text
Voltage (mV) = ADC Value × 5.0 × 1000 / 1023
```

**Threshold Voltage:**

```text
Step Threshold = 20 × 4.887
               = 97.7 mV

Release Threshold = 10 × 4.887
                  = 48.9 mV
```

## 📊 Results and Observations

The developed prototype successfully demonstrates the conversion of mechanical energy from footsteps into electrical energy.

The following observations were made during testing:

- The eight piezoelectric discs generated measurable voltage pulses when pressure was applied.
- The peak voltage increased with the force and speed of the footstep.
- The Arduino Nano successfully detected and counted footsteps.
- The two-threshold and debounce logic helped prevent duplicate counts caused by signal oscillations.
- The 16×2 LCD displayed the step count and peak voltage.
- The Serial Monitor provided live readings at 9600 baud.
- The 4 V LED strip illuminated in response to the harvested energy and stored charge.

### Measurement and Accuracy

The ADC resolution was approximately 4.887 mV per count. The step detection threshold was approximately 97.7 mV.

The accuracy of the measured peak voltage depends on the stability of the 5 V reference, resistor tolerances, and the sampling interval. Since piezoelectric pulses are short, a peak may occur between two samples, meaning the actual peak voltage could be slightly higher than the recorded value.

### Testing Observations

The mechanical construction also influenced the output:

- A thick or stiff foam layer reduced the deflection of the piezoelectric discs.
- Very soft foam did not return the platform quickly enough.
- The acrylic sheet helped distribute pressure more evenly across the discs.
- Consistent pressure distribution produced more repeatable readings.

## ✨ Key Features

- **Energy Harvesting:** Converts human footstep pressure into electrical energy.
- **Eight Piezoelectric Sensors:** Uses multiple discs to collect mechanical energy.
- **Energy Storage:** Uses a capacitor and rechargeable battery cells to store harvested energy.
- **Real-Time Step Counting:** Detects and counts footsteps using Arduino Nano.
- **Peak Voltage Monitoring:** Measures the maximum generated voltage.
- **LCD Display:** Shows step count and voltage readings.
- **Serial Monitoring:** Provides live output through the Arduino Serial Monitor.
- **Low-Cost Prototype:** Uses commonly available electronic and mechanical components.
- **Modular Design:** Can be extended by adding more piezoelectric discs or multiple tiles.

## 🌍 Applications

The proposed system can be explored for applications such as:

- Railway stations, metro stations, and bus terminals.
- Airports and other high-footfall public spaces.
- Shopping malls, stadiums, and auditoriums.
- Pathway lighting and low-power LED indicators.
- Footfall counting and crowd-monitoring systems.
- Low-power wireless sensor nodes.
- Smart floors in educational institutions.
- Interactive floors in exhibitions, dance floors, and gymnasiums.

## ⚠️ Advantages and Limitations

### Advantages

- Uses human footsteps as a freely available energy source.
- Produces no operational emissions or noise.
- Has a simple and low-cost construction.
- Requires minimal mechanical maintenance.
- Combines energy harvesting and footfall monitoring.
- Can be expanded by adding more discs or tiles.
- Provides practical experience in embedded systems and electronic circuit design.

### Limitations

- The electrical energy generated by a small number of piezoelectric discs is limited.
- Output varies according to the person's weight, stepping speed, and foot position.
- Piezoelectric ceramic materials can be damaged by excessive mechanical stress.
- The generated output is a high-impedance pulse.
- The prototype is suitable for low-power applications rather than high-power electrical loads.
- The system's performance depends on the mechanical construction and efficiency of the energy-storage circuit.

## 🚀 Future Enhancements

The project can be improved through the following developments:

1. **Increase the Number of Piezoelectric Discs:** Add more discs and connect multiple tiles to increase the total harvested energy.

2. **Improve Rectification:** Replace the single-diode arrangement with a full-wave bridge rectifier to capture both halves of the generated AC waveform.

3. **Energy-Harvesting Circuit:** Integrate a dedicated energy-harvesting IC and a suitable boost converter to improve energy conversion efficiency.

4. **Battery Protection and Charging:** Introduce an appropriate lithium-ion charging and protection circuit, such as a suitably designed TP4056-based charging module.

5. **IoT Integration:** Add wireless communication to monitor footstep counts and generated voltage remotely.

6. **Improved Mechanical Design:** Optimize the platform and cushioning material to achieve better pressure distribution and disc deflection.

7. **Multiple-Tile Installation:** Connect multiple footstep tiles in high-footfall areas to increase the total energy collected.

## 🏁 Conclusion

The **Footstep Power Generation Using Piezoelectric Sensors** project successfully demonstrates the conversion of mechanical energy from human footsteps into electrical energy.

By combining eight piezoelectric discs, a rectification and storage circuit, an Arduino Nano, and an LCD display, the prototype performs both energy harvesting and real-time footstep monitoring.

The project demonstrates the practical application of the piezoelectric effect, analog signal processing, embedded C/C++ programming, and microcontroller interfacing. Although the energy generated from an individual footstep is small, the system provides a foundation for exploring low-power energy harvesting and self-powered sensing applications in public spaces.

---

## 🛠️ How to Run the Project

1. Install the **Arduino IDE** on your computer.
2. Connect the Arduino Nano to your computer using a data-capable Mini-USB cable.
3. Install the `LiquidCrystal_I2C` library through the Arduino IDE Library Manager.
4. Open the Arduino source code (`.ino` file) from this repository.
5. Select **Arduino Nano** under Tools → Board.
6. Select the correct COM port under Tools → Port.
7. Verify the LCD I2C address (`0x27`) and the circuit connections.
8. Upload the program to the Arduino Nano.
9. Open the Serial Monitor and set the baud rate to **9600**.
10. Apply pressure to the platform and observe the step count and peak voltage on the LCD.

## ⚠️ Safety Notes

- Piezoelectric discs can generate short voltage spikes. Use appropriate signal conditioning and protection before connecting them to the Arduino.
- Verify the circuit connections and voltage levels before powering the microcontroller.
- Use a suitable lithium-ion charging and protection arrangement for the 18650 cells.
- Never short-circuit, overcharge, or deeply discharge lithium-ion batteries.
- Do not connect an unprotected battery directly to a charging circuit that is not designed for its configuration.

## 📂 Suggested Repository Structure

```text
Footstep-Power-Generation/
│
├── README.md
│
├── Arduino_Code/
│   └── Footstep_Power_Generation.ino
│
├── Circuit_Diagram/
│   └── circuit_diagram.png
│
├── Hardware_Images/
│   ├── prototype_setup.jpg
│   ├── piezoelectric_discs.jpg
│   └── lcd_output.jpg
│
└── Project_Report/
    └── Footstep_Power_Generation_Report.pdf
```

## 🔑 Keywords

`Footstep Power Generation` · `Piezoelectric Effect` · `Energy Harvesting` · `Arduino Nano` · `Embedded C` · `Voltage Measurement` · `Step Counter` · `I2C LCD` · `Renewable Energy` · `IoT Applications`

---

**Project Domain:** Embedded Systems | Renewable Energy | Energy Harvesting

**Core Technologies:** Arduino Nano, Embedded C/C++, Piezoelectric Sensors, ADC, I2C Communication

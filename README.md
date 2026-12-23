# DC Power Supply 15V-Variable
This is a AC to DC power Supply. It outputs a vaiable voltage roughly ranges from 1.25V-15V. In this Repository i have shared all the details important and enough for building a power supply prototype.
# Transformer
### Step-Down Transformer (12V standard)
The step-down transformer is the first stage of the power supply, responsible for stepping down the high-voltage **220V AC** mains input to a safer, lower-voltage **15V AC**. Because the primary winding has significantly more turns of thinner copper wire than the secondary winding, it reduces the voltage proportionally.

And a **12V Transformer** is enough to give the output of approximatey 15V.

**How to Check Primary and Secondary Coils Using a DMM**
- **Set the DMM:** Turn the multimeter dial to the **Resistance ($\Omega$)** 
- **Identify the Primary Coil (220V input Side):** Measure the resistance across the two input leads. Because the primary coil uses many turns of thin wire, it will show a **higher resistance** reading , note it down.
- **Identify the Secondary Coil (15V output Side):** Measure the resistance across the output leads. Because the secondary coil uses fewer turns of thicker wire, it will show a **very low resistance** reading as compare to that of the primary coil resistance value.
# The Impact of Transformer on 220V AC
<img width="672" height="378" alt="graph 1" src="https://github.com/user-attachments/assets/3af853a8-614c-420f-8145-f95d913b9713" />

**The wave 15V as output by Transformer.**<img width="672" height="378" alt="grap 2" src="https://github.com/user-attachments/assets/59e973c2-34e7-4fa5-b83a-486f8a50136c" />

###Full-Wave Bridge Rectifier
- **Diode:** A two-terminal semiconductor component that allows current to flow easily in one direction (forward bias) while blocking it in the opposite direction (reverse bias).
- **Bridge Rectifier (D1–D4):** A specific Diomand shape arrangement of four diodes used to convert the alternating current (AC) from the transformer into pulsating direct current (DC). 
- **Function:** During both the positive and negative half-cycles of the AC input, two diodes conduct at a time to steer current through the load in the exact same direction, ensuring a continuous unidirectional output.
**Impact of Rectifier on AC wave**<img width="672" height="378" alt="pgrph 3" src="https://github.com/user-attachments/assets/5f0f875f-3ab0-4eb2-9518-20c47a47f59d" />
  
### Filter Capacitor (Smoothing Stage)
- **Why in Parallel:** Connecting the capacitor in parallel across the rectifier output allows it to absorb voltage spikes and supply stored energy directly to the load without blocking the main DC current path.
- **Function (Ripple Reduction):** The bridge rectifier outputs pulsating DC that drops to zero volts between peaks. The capacitor charges up to the peak voltage (~15V DC) during the rising wave and slowly discharges when the wave drops, filling in the gaps to produce a smooth, steady DC voltage.
**Positive lead of the capacitor must connect to the positive rectifier rail, and the negative lead (marked with a stripe) must connect to the ground rail.**
<img width="1344" height="756" alt="graph 4" src="https://github.com/user-attachments/assets/16c48ab6-7a5f-46c4-bfd6-448657c4c2fd" />





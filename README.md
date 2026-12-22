# DC Power Supply 15V-Variable
This is a AC to DC power Supply. It outputs a vaiable voltage roughly ranges from 1.25V-15V. In this Repository i have shared all the details important and enough for building a power supply prototype.
# Transformer
### Step-Down Transformer (12V standard)
The step-down transformer is the first stage of the power supply, responsible for stepping down the high-voltage **220V AC** mains input to a safer, lower-voltage **15V AC** output while providing electrical isolation. Because the primary winding has significantly more turns of thinner copper wire than the secondary winding, it reduces the voltage proportionally before passing it to the bridge rectifier stage.

And a **12V Transformer** is enough to give the output of approximatey 15V.

**How to Check Primary and Secondary Coils Using a DMM**
- **Set the DMM:** Turn the multimeter dial to the **Resistance ($\Omega$)** 
- **Identify the Primary Coil (220V input Side):** Measure the resistance across the two input leads. Because the primary coil uses many turns of thin wire, it will show a **higher resistance** reading , note it down.
- **Identify the Secondary Coil (15V output Side):** Measure the resistance across the output leads. Because the secondary coil uses fewer turns of thicker wire, it will show a **very low resistance** reading as compare to that of the primary coil resistance value.
# The Impact of Transformer on 220V AC
<img width="672" height="378" alt="graph 1" src="https://github.com/user-attachments/assets/3af853a8-614c-420f-8145-f95d913b9713" />

**The wave 15V as output by Transformer.**<img width="1344" height="756" alt="grap 2" src="https://github.com/user-attachments/assets/59e973c2-34e7-4fa5-b83a-486f8a50136c" />



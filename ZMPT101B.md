Welcome to the ZMPT101B-module wiki!
# 1. Setup
[Download the library](https://github.com/ROMDHANA/ZMPT101B-module)
# 2. Load the library into an arduino program:
`#include <ZMPT101B.h>`
# 3. Initialisation of the ZMPT101B-module
ZMPT101B voltageSensor(**PIN**, **FREQ**);

Where:
 - **PIN**: Pin of arduino connected to ZMPT101B
 - **FEQ**: Frequency in MHz

Example: `ZMPT101B voltageSensor(A0, 50);`

# 4. Calibration procedure:

Enter the instruction in the Setup function

`voltageSensor.calibrate(220);`

Specify the reference voltage for the adjustment (eg 220 Volt)

# 4. Get the calibration parameters from Serial

First, turn off the source, the module will perform the first reading at 0 Volt. As soon as the reading is done, a message telling you to start the source, so a second reading will be performed corresponding to the reference voltage specified in the Setup (eg 220 Volt)

Example:

_switch off source_

_Measure at 0 V => 0.11_

_switch on source..._

_Measure at 220.00 V => 81.56_

_Calibration is done:_

_a = 2.70, b = -0.30_

# 5. Read AC Voltage

 - Setup ZMPT101B with the calibrated parameters: 
`voltageSensor.set_a_b(2.70, -0.30);`

 - Read: `float v=voltageSensor.get_ac();`


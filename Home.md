Welcome to the ZMPT101B-module wiki!
# 1. Setup
[Download the library](https://github.com/ROMDHANA/ZMPT101B-module)
# 2. Load the library into an arduino program:
#include <ZMPT101B.h>
# 3. Calibrate the ZMPT101B-module
// ZMPT101B sensor connected to A0 pin of arduino
ZMPT101B voltageSensor(PIN,FREQ);
Where:
 - **PIN**: Pin of arduino connected to ZMPT101B


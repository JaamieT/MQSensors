# CLAUDE.md - MQSensors Project Guide

## Project Overview

**MQSensors** is an Arduino library collection for interfacing with MQ series gas sensors. The project provides simple-to-use C++ classes for reading analog sensor values and converting them to PPM (Parts Per Million) measurements.

**Target Platform:** Arduino (AVR-based boards)
**Language:** C++ (Arduino framework)
**Voltage Requirement:** 5V continuous power

---

## Repository Structure

```
MQSensors/
├── README.md           # User-facing documentation
├── CLAUDE.md          # This file - AI assistant guide
├── MQ3/               # Alcohol sensor library
│   ├── MQ3.h         # Header file
│   └── MQ3.cpp       # Implementation
├── MQ4/               # Methane/CNG sensor library
│   ├── MQ4.h
│   └── MQ4.cpp
├── MQ5/               # LPG/Natural gas sensor library
│   ├── MQ5.h
│   └── MQ5.cpp
└── MQ6/               # LPG/Butane sensor library
    ├── MQ6.h
    └── MQ6.cpp
```

Each sensor library is self-contained in its own directory with matching header and implementation files.

---

## Code Architecture

### Common Class Pattern

All MQ sensor classes follow a consistent structure:

**Private Members:**
- `uint8_t analogPin` - Arduino analog pin (A0-A5)
- `uint8_t digitalPin` - Arduino digital pin for threshold detection
- `float currentValue` - Stores the most recent sensor reading
- Calibration coefficients (MQ4/MQ5/MQ6 only):
  - `float mCoef` - Slope coefficient for PPM calculation
  - `float bCoef` - Y-intercept coefficient
  - `float R0` - Sensor resistance in clean air

**Public Methods:**
- `MQx()` - Default constructor
- `MQx(uint8_t analogPin, uint8_t digitalPin)` - Parameterized constructor
- `float/double takeReading()` - Main method to get sensor reading
- `void setAnalogPin(uint8_t)` - Set analog pin
- `void setDigitalPin(uint8_t)` - Set digital pin
- `uint8_t getAnalogPin()` - Get analog pin
- `uint8_t getDigitalPin()` - Get digital pin
- `float getCurrentValue()` - Get last reading

### Two Implementation Approaches

#### Approach 1: Simple Analog Reading (MQ3)
Located in: `MQ3/MQ3.cpp:11-14`

```cpp
float MQ3::takeReading(){
    currentValue = analogRead(analogPin);
    return currentValue;
}
```
- Returns raw analog value (0-1023)
- No averaging or PPM conversion
- Fast but less accurate

#### Approach 2: PPM Conversion (MQ4, MQ5, MQ6)
Located in: `MQ5/MQ5.cpp:14-26`, `MQ4/MQ4.cpp:14-26`, `MQ6/MQ6.cpp:14-26`

```cpp
double MQx::takeReading(){
    // 1. Average 20 samples with 10ms delay
    for (int i = 0; i < 20; i++){
        currentValue += analogRead(analogPin);
        delay(10);
    }
    currentValue /= 20;

    // 2. Convert to voltage (5V reference, 10-bit ADC)
    float sensorVolts = currentValue*(5.0/1023.0);

    // 3. Calculate sensor resistance
    float RSGas = ((50.0)/sensorVolts) - 10.0;

    // 4. Calculate resistance ratio
    float ratio = RSGas / R0;

    // 5. Convert to PPM using logarithmic relationship
    double PPMLog = (log10(ratio) - bCoef) / mCoef;
    double PPM = pow(10, PPMLog);

    return PPM;
}
```

**Algorithm Breakdown:**
1. **Sampling:** Takes 20 readings over 200ms (10ms × 20) to reduce noise
2. **Voltage conversion:** Maps 10-bit ADC (0-1023) to 0-5V
3. **Resistance calculation:** Uses voltage divider formula with 50kΩ load resistor
4. **Ratio calculation:** Compares gas resistance to clean air baseline (R0)
5. **PPM conversion:** Applies sensor-specific logarithmic curve fitting

---

## Sensor-Specific Calibration Constants

Each sensor has unique calibration values determined from manufacturer datasheets:

| Sensor | Target Gas      | mCoef  | bCoef | R0   |
|--------|----------------|--------|-------|------|
| MQ3    | Alcohol        | N/A    | N/A   | N/A  |
| MQ4    | Methane/CNG    | -2.88  | 8.40  | 2.25 |
| MQ5    | LPG/Natural Gas| -2.42  | 7.62  | 1.54 |
| MQ6    | LPG/Butane     | -2.43  | 7.29  | 1.0  |

*Note: MQ3 defines coefficients in the header (coefficiet_A = 19.32, coefficient_B = -0.64) but doesn't use them in the implementation.*

---

## Development Guidelines

### Adding a New MQ Sensor

To add support for a new MQ sensor (e.g., MQ7 for CO detection):

1. **Create directory structure:**
   ```bash
   mkdir MQ7
   ```

2. **Create header file** (`MQ7/MQ7.h`):
   ```cpp
   #ifndef _MQ7_H_
   #define _MQ7_H_
   #endif

   #include "Arduino.h"

   class MQ7 {
   private:
       uint8_t analogPin;
       uint8_t digitalPin;
       float currentValue;
       float mCoef;
       float R0;
       float bCoef;
   public:
       MQ7();
       MQ7(uint8_t, uint8_t);
       double takeReading();
       void setAnalogPin(uint8_t);
       void setDigitalPin(uint8_t);
       uint8_t getAnalogPin(void);
       uint8_t getDigitalPin(void);
       float getCurrentValue(void);
   };
   ```

3. **Create implementation file** (`MQ7/MQ7.cpp`):
   - Copy from `MQ5/MQ5.cpp` as template
   - Update class name to `MQ7`
   - Set sensor-specific coefficients in constructor
   - Reference the sensor datasheet for accurate mCoef, bCoef, and R0 values

4. **Determine calibration constants:**
   - Consult the sensor's datasheet sensitivity curve
   - Extract two points from the log-log plot
   - Calculate slope (mCoef) and intercept (bCoef)
   - Measure R0 by running sensor in clean air

### Code Style Conventions

**Naming:**
- Class names: PascalCase matching sensor model (MQ3, MQ4, etc.)
- Private members: camelCase (analogPin, currentValue)
- Public methods: camelCase (takeReading, setAnalogPin)
- Constants: snake_case for #defines (coefficient_A, coefficient_B)

**Include Guards:**
- Format: `_MQx_H_` where x is the sensor number
- Always close with `#endif`
- Include `Arduino.h` after guard

**File Organization:**
- One class per sensor
- Header declares interface, .cpp implements
- Keep related sensor code isolated in subdirectories

### Known Issues & Inconsistencies

1. **MQ3 incomplete implementation** (`MQ3/MQ3.cpp:11-14`):
   - Only returns raw analog reading
   - Defined coefficients are unused
   - Should either implement PPM conversion or remove unused constants

2. **Typo in MQ3 header** (`MQ3/MQ3.h:7`):
   - `coefficiet_A` should be `coefficient_A`

3. **Digital pin unused**:
   - All classes accept digitalPin in constructor
   - None of the implementations use it
   - MQ sensors have a digital threshold output that could trigger interrupts

4. **No sensor warm-up handling**:
   - MQ sensors require 24-48 hour burn-in and 2-5 minute warm-up
   - Libraries don't validate sensor readiness

5. **Fixed hardware assumptions**:
   - Hardcoded 50kΩ load resistor (`MQx.cpp:21`)
   - Assumes 5V reference voltage
   - 10-bit ADC (1023 max)
   - These should be configurable or documented

### Testing Recommendations

When modifying or adding sensor libraries:

1. **Hardware validation:**
   - Test with actual sensor connected to Arduino
   - Verify readings against known gas concentrations
   - Check warm-up period behavior

2. **Calibration verification:**
   - Measure R0 in clean air (outdoor or filtered)
   - Verify PPM accuracy with reference gas samples
   - Test across expected concentration range

3. **Code validation:**
   - Ensure constructor initializes all member variables
   - Verify no division by zero in voltage/resistance calculations
   - Check logarithm domain (ratio must be positive)

---

## Usage Examples

### Basic Usage Pattern

```cpp
#include "MQ5.h"

MQ5 mq5(A0, 7);  // Analog pin A0, digital pin 7

void setup() {
    Serial.begin(9600);
    // Wait for sensor warm-up (2-5 minutes recommended)
    delay(300000);
}

void loop() {
    double ppm = mq5.takeReading();
    Serial.print("LPG Concentration: ");
    Serial.print(ppm);
    Serial.println(" PPM");
    delay(1000);
}
```

### Multiple Sensors

```cpp
#include "MQ3.h"
#include "MQ4.h"
#include "MQ5.h"

MQ3 mq3(A0, 2);
MQ4 mq4(A1, 3);
MQ5 mq5(A2, 4);

void loop() {
    float alcohol = mq3.takeReading();    // Raw analog
    double methane = mq4.takeReading();   // PPM
    double lpg = mq5.takeReading();       // PPM

    // Process readings...
}
```

---

## Git Workflow

### Branch Naming Convention

- Feature branches: `claude/descriptive-name-sessionid`
- Always develop on feature branches, never on main
- Example: `claude/add-mq7-support-abc123`

### Commit Message Style

Based on repository history:
- Keep messages concise and descriptive
- Use imperative mood: "Add MQ7 library" not "Added MQ7 library"
- Examples from repo:
  - "Added MQ5 library and conversion to PPM"
  - "Update README.md"

### Push Procedure

```bash
# Ensure on correct feature branch
git checkout claude/feature-name-sessionid

# Add changes
git add .

# Commit with descriptive message
git commit -m "Add MQ7 library for CO detection"

# Push to remote (with retry on network failure)
git push -u origin claude/feature-name-sessionid
```

---

## Dependencies

**Required:**
- Arduino.h (Arduino core library)
- Math functions: `log10()`, `pow()` (included in Arduino)

**Hardware:**
- Arduino board with analog input pins
- 5V power supply
- MQ sensor module with load resistor (typically 50kΩ)

**No external Arduino libraries required** - uses only core functionality.

---

## Performance Considerations

### Timing

- **MQ3 takeReading():** ~100μs (single analogRead)
- **MQ4/5/6 takeReading():** ~200ms (20 samples × 10ms delay)
- **Blocking delays:** All PPM sensors use `delay()` which blocks execution

### Memory Footprint

Per sensor instance:
- Private variables: ~12-16 bytes
- Code size: ~200-300 bytes per class

### Optimization Opportunities

1. **Non-blocking sampling:**
   - Replace `delay(10)` with millis()-based timing
   - Allow other code to run during sampling period

2. **Interrupt-based digital pin:**
   - Use digitalPin with interrupts for threshold alerts
   - Reduce polling overhead

3. **Configurable averaging:**
   - Make sample count a parameter
   - Balance speed vs. accuracy based on use case

---

## Mathematical Background

### PPM Calculation Formula

The relationship between sensor resistance ratio and gas concentration follows:

```
log10(Rs/R0) = m * log10(PPM) + b
```

Solving for PPM:
```
log10(PPM) = (log10(Rs/R0) - b) / m
PPM = 10^((log10(Rs/R0) - b) / m)
```

Where:
- Rs = Sensor resistance in gas
- R0 = Sensor resistance in clean air
- m = Slope (mCoef)
- b = Y-intercept (bCoef)

This is derived from the sensor's characteristic curve in the datasheet, typically shown as a log-log plot of Rs/R0 vs. gas concentration.

---

## Common Modifications

### Changing Load Resistor Value

If using a different load resistor (currently 50kΩ):

In `MQx.cpp:21`, update:
```cpp
float RSGas = ((LOAD_RESISTOR_KΩ)/sensorVolts) - 10.0;
```

### Using 3.3V Arduino

For 3.3V boards, update voltage reference in `MQx.cpp:20`:
```cpp
float sensorVolts = currentValue*(3.3/1023.0);
```

### Recalibrating R0

To measure sensor's clean air resistance:
1. Run sensor in fresh outdoor air for 24 hours
2. Record average analogRead value
3. Calculate: `R0 = ((50.0 * 5.0) / (avgValue * 5.0/1023.0)) - 10.0`
4. Update constructor: `R0 = [calculated_value];`

---

## AI Assistant Guidelines

### When Modifying Code

1. **Always read before editing:** Use Read tool to view current implementation
2. **Maintain consistency:** Follow existing patterns unless fixing a bug
3. **Preserve calibration:** Don't modify mCoef, bCoef, R0 without datasheet reference
4. **Test implications:** Consider Arduino hardware constraints (timing, memory)
5. **Document changes:** Update this CLAUDE.md if architecture changes

### When Adding Features

1. **Check all sensors:** If adding a method, add to all MQx classes for consistency
2. **Arduino compatibility:** Verify features work on resource-constrained devices
3. **No breaking changes:** Maintain backward compatibility with existing sketches
4. **Update README.md:** Add user-facing documentation for new features

### When Debugging

1. **Hardware first:** Many issues stem from sensor warm-up, wiring, or power supply
2. **Check math domain:** Ensure no divide-by-zero or log of negative numbers
3. **Verify assumptions:** Confirm voltage reference, ADC resolution, load resistor value
4. **Serial debugging:** Add debug prints to track voltage, resistance, ratio calculations

### Red Flags to Avoid

- Don't change ADC resolution without verifying Arduino board specs
- Don't remove the delay() in sampling loops (sensors need settling time)
- Don't hardcode pin numbers in class implementations
- Don't assume all sensors use the same calibration approach
- Don't modify voltage divider math without understanding circuit topology

---

## Resources

**MQ Sensor Datasheets:**
- Research specific sensor model (MQ3, MQ4, etc.) for accurate specifications
- Key sections: Sensitivity characteristics, load resistance, heater voltage

**Arduino References:**
- analogRead(): 10-bit ADC, returns 0-1023
- delay(): Blocks for specified milliseconds
- Serial: For debugging and data output

**Mathematical Tools:**
- Log-log curve fitting for determining mCoef and bCoef
- Voltage divider calculations for resistance determination

---

*Last Updated: 2025-12-14*
*Repository: JaamieT/MQSensors*
*Current Branch: claude/claude-md-mj60l48wj7vvlhya-gvIwu*

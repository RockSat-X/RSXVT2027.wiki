# 1. Board Dimensions and Shape

- Vehicle PCBs must be **less than 3.5 inches (88.9 mm) in both length and width**.
- All PCBs must have rounded corners.
- Corner radius: TBD.

# 2. Mounting Holes

- Vehicle PCBs must include four **Ø3.2 mm mounting holes for M3 fasteners**.
- Arrange holes in a centered **3 × 3 inch (76.2 × 76.2 mm) square**, measured center to center.
- Leave clearance for screw heads, washers, and standoffs.
- Hole plating / grounding arrangement: TBD.

# 3. Passive Components

- Use **0402 imperial (1005 metric)** as the default passive component size.
- Larger packages may be used when required by electrical, thermal, availability, or assembly constraints.

# 4. Standard Microcontroller

- All PCBs requiring an MCU must use the **STM32H523VCT6**.

# 5. USB-C

- All boards with MCUs must include a **USB-C receptacle** for interfacing and firmware flashing, as applicable.
- Include the circuitry and firmware needed to support these functions.
- Provide access to boot and reset controls where required.
- Document USB power behavior when external board power is connected.
- Receptacle part number: TBD.

# 6. Debug Access

- MCU boards must expose **SWDIO, SWCLK, NRST, GND, and target VDD reference**.
- Use a **2 mm pitch male header** with a consistent layout and pinout across MCU boards.
- Header layout and pinout: TBD.
- Use an external ST-Link for SWD programming and debugging.
- USB flashing and USB-to-UART converters do not replace SWD debugging.

# 7. Indicator LEDs

- Include a **power LED on each main supply rail**.
- Every MCU must have a **dedicated GPIO-controlled heartbeat LED** that blinks during normal firmware operation.
- Include a current-limiting resistor for each LED.
- Optional fault LEDs may indicate power-protection or motor-driver faults.
- Do not connect LEDs directly to communication lines. Use separate GPIOs for activity indicators.

# 8. Power and Ground Test Points

- Include labeled test points on every power rail.
- Include accessible GND test points near power circuits and signal test points.
- Provide test points before and after power protection or switching stages.
- Leave sufficient clearance for probes without shorting adjacent components.

# 9. Signal Test Points

- Include labeled test points on signals needed for testing and debugging.
- Include communication, reset, boot, enable, interrupt, fault, and analog signals as applicable.
- Provide nearby ground test points for oscilloscope and logic-analyzer connections.
- Avoid long test-point branches on high-speed or sensitive signals.

# 10. Test Point Standards

| Parameter | Standard |
| --- | --- |
| Footprint / part number | TBD |
| Pad diameter | TBD |
| Minimum spacing | TBD |
| Probe clearance | TBD |
| Board side / placement | TBD |
| Labeling convention | TBD |
| Ground test-point arrangement | TBD |

# 11. Board Identification and Connector Labeling

- Silkscreen must show the board name and revision.
- Label connectors and mark pin 1.
- Mark power polarity, voltage, and connector signal names.
- Label motor phases consistently.

# 12. Power Budget

- Document each board’s input voltage and typical/maximum current draw.

| Supply Input | Voltage Range | Typical Current | Maximum Current |


# 13. Testability

- Each board must be testable independently before integration.
- Provide access to required power, programming, and signal connections.
- Document the procedure for powering, flashing, and testing the board independently.

# 14. Connector Placement

- Place **all connectors near a board edge**, including power, motor, board-to-board, USB-C, and SWD connectors.
- Connectors must remain accessible when boards are mounted or stacked.
- Leave clearance for mating connectors, cable plugs, locking mechanisms, and cable bends.
- Maintain required PCB edge clearances for connector pads and mounting features.

# 15. Connector Standards

| Function | Standard | Applicable Boards |
| --- | --- | --- |
| BLDC motor phases | AMASS AT30, three-pin; exact variant TBD | Power/motor board only |
| Battery inputs | AMASS XT30, two-pin; exact variant TBD | Power/motor board only |
| USB-C | Receptacle part number TBD | All boards with MCUs |
| SWD debug | 2 mm pitch male header; layout TH | All boards with MCUs |
| Board 2 Board | 2 mm pitch ; layout TH | All boards that transfer data |


- Connector and wire ratings must meet the required voltage and current.
- Document each connector’s pinout, mating part, and cable wiring.

# 16. Interface Documentation

- Document I²C, SPI, UART, and other interfaces used between boards.
- Include signal voltage, connector pins, and signal direction.
- Document I²C addresses and pull-up locations.
- Document SPI controller/peripheral roles and chip-select assignments.
- Define which device UART TX/RX labels refer to.

# 17. Design Files

- Keep schematics, PCB layouts, custom symbol and footprint libraries, BOMs, and fabrication files in Git.
- Identify fabrication releases with the corresponding board revision.
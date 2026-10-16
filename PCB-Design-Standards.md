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
- Boards without an MCU are exempt.

# 5. USB-C

- All boards with MCUs must include a **USB-C receptacle** for interfacing and firmware flashing, as applicable.
- Include the circuitry and firmware needed to support these functions.
- Provide access to boot and reset controls where required.
- Document USB power behavior when external board power is connected.
- Receptacle part number: TBD.

# 6. Debug Access

- MCU boards must expose **SWDIO, SWCLK, NRST, GND, and target VDD reference**.
- Use a **2.54 mm pitch male header** with a consistent layout and pinout across MCU boards.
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
| --- | --- | --- | --- |
| TBD | TBD | TBD | TBD |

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

## 15.1 Connector Selections

| Function | Standard | Applicable Boards |
| --- | --- | --- |
| BLDC motor phases | AMASS MT30, three-pin; exact variant TBD | Power/motor board only |
| Battery inputs | AMASS XT30, two-pin; exact variant TBD | Power/motor board only |
| Board-to-board signals and other power | JST PAD, 10-position or 20-position | As required |
| USB-C | Receptacle part number TBD | All boards with MCUs |
| SWD debug | 2.54 mm pitch male header; layout TBD | MCU boards |

- Motors and batteries connect directly to the power/motor board.
- Other boards receive power through JST PAD connectors.
- Connector and wire ratings must meet the required voltage and current.
- Document each connector’s pinout, mating part, and cable wiring.
- No universal pinout is required for the 10-position or 20-position JST PAD connectors.
- Motor phase order and battery connector polarity must be consistent.

## 15.2 JST PAD Board-to-Board Connectors

- Use **JST PAD, 2.0 mm pitch, dual-row locking connectors**.
- Approved sizes are **10-position (2 × 5)** and **20-position (2 × 10)**.
- Use right-angle PCB headers with matching cable housings.
- Cable housings require separately purchased crimp contacts.
- Crimp-contact part number: TBD.
- Wire gauge: TBD.
- Define pinouts individually for each connection.

| Positions | Right-Angle PCB Header | Mating Cable Housing |
| --- | --- | --- |
| 10 (2 × 5) | [S10B-PADSS-1](https://www.digikey.com/en/products/detail/jst-sales-america-inc/S10B-PADSS-1/1634773) | [PADP-10V-1-S](https://www.digikey.com/en/products/detail/jst-sales-america-inc/PADP-10V-1-S/1300221) |
| 20 (2 × 10) | [S20B-PADSS-1](https://www.digikey.com/en/products/detail/jst-sales-america-inc/S20B-PADSS-1/1634779) | [PADP-20V-1-S](https://www.digikey.com/en/products/detail/jst-sales-america-inc/PADP-20V-1-S/1300225) |

## 15.3 Motor Connectors

- Connector series: AMASS MT30.
- Exact variant / mating part: TBD.
- Phase order / pinout: TBD.
- Required phase-current rating: TBD.

## 15.4 Battery Connectors

- Connector series: AMASS XT30.
- Exact variant / mating part: TBD.
- Polarity: TBD.
- Required voltage and current rating: TBD.

## 15.5 USB-C

- Receptacle part number: TBD.
- Supported USB functions: TBD.
- USB power arrangement: TBD.

## 15.6 SWD Debug Header

- Type: 2.54 mm pitch male header.
- Header layout / part number: TBD.

| Pin | Signal |
| --- | --- |
| TBD | Target VDD reference |
| TBD | SWDIO |
| TBD | GND |
| TBD | SWCLK |
| TBD | NRST |

# 16. Interface Documentation

- Document I²C, SPI, UART, and other interfaces used between boards.
- Include signal voltage, connector pins, and signal direction.
- Document I²C addresses and pull-up locations.
- Document SPI controller/peripheral roles and chip-select assignments.
- Define which device UART TX/RX labels refer to.

# 17. Design Files

- Keep schematics, PCB layouts, custom symbol and footprint libraries, BOMs, and fabrication files in Git.
- Identify fabrication releases with the corresponding board revision.
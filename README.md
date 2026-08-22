# Ruiheng Wu

Computer Engineering student at **Virginia Tech** and Undergraduate Research Assistant at the **BIOSS Laboratory**, focused on embedded firmware, PCB bring-up, hardware validation, and signal analysis.

**Seeking Summer 2027 internships and 2027-2028 co-op opportunities in embedded systems, firmware, hardware validation, and PCB design.**

## Technical Focus

- **Embedded firmware:** C/C++, STM32 HAL, ESP32-S3/C3, ADC/DMA, GPIO, timers, UART, SPI, I2C, and USB CDC
- **Hardware design:** KiCad, Altium Designer, schematic capture, PCB layout, component selection, bring-up, and precision soldering
- **Testing and analysis:** Oscilloscope debugging, ST-Link, OpenOCD, calibration, FFT, THD, and frequency-domain analysis
- **Digital design:** Verilog, simulation, synthesis, and Intel DE10-Lite FPGA development

## Selected Engineering Work

### [STM32 AC/DC Current Acquisition](https://github.com/wichey66/stm32-current-monitor-portfolio)

- Developed STM32F103 firmware for a dual-channel AACS773 measurement system using timer-triggered ADC/DMA sampling at 32 kS/s per channel.
- Implemented automatic zero calibration, DC current, true RMS, peak estimation, frequency detection, saturation monitoring, USB CDC reporting, and raw waveform capture.
- Built a Windows live-monitoring application and Python FFT workflow; characterized a motor waveform near 647 Hz with approximately 2.9% THD.
- Recorded less than 0.6% relative deviation from approximately 31 A to 144 A in the final photographed comparisons with a 300 A/50 mV reference display. These were field comparisons, not a traceable calibration.

### [Wire-Bond Interconnect Validation](https://github.com/wichey66/esp32-wirebond-tester-portfolio)

- Co-developed an ESP32-S3 validation system using a 14-bit AD7940 ADC and 33 ADG1439 multiplexers to scan up to 132 contact pads.
- Implemented the OLED interface and supported firmware integration, SPI debugging, clock verification, and oscilloscope-based PCB testing.

### [Ultra-Compact Omnetics PCB Design](https://github.com/wichey66/omnetics-pcb-design-portfolio)

- Developed a space-constrained connector adapter through footprint verification, placement, dense fan-out routing, and manufacturability review.
- Documented design trade-offs and a fabrication-focused DFM checklist while keeping the original manufacturing package private.

### GNSS IoT Board Field Validation

- Analyzed the power, communication, and GNSS architecture of a custom IoT terminal.
- Conducted multi-location satellite-acquisition tests and wrote a privacy-preserving Python workflow for aggregate GNSS comparison without publishing coordinates or device identifiers.

### FPGA Digital System Design

- Designed, simulated, synthesized, and deployed combinational and sequential Verilog systems on an Intel DE10-Lite FPGA.

## Portfolio Scope

Public repositories contain selected self-authored source, sanitized examples, and non-identifying test artifacts. Complete employer, laboratory, collaborator, manufacturing, and course materials remain private when subject to restrictions.

## Contact

- [LinkedIn](https://www.linkedin.com/in/ruiheng-wu-34209b383)
- [Email](mailto:rickywu06@vt.edu)

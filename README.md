# ElectroCalc

Eight electrical calculators in one offline page. Download index.html and open it in a current browser. No installation, network connection or account is required. All inputs stay on your device.

Choose a calculator, replace the sample values, and read the result and formula. Reset restores the sample. Use Print / Save PDF for a record.

## Worked example

In AC power choose three-phase and enter 400 V line-to-line, 10 A and 0.85 power factor. For a balanced sinusoidal load the result is about 5.889 kW real power and 6.928 kVA apparent power.

## Scope

- AC power, transformer and motor calculations assume sinusoidal supplies and balanced three-phase loads. Motor power is mechanical output.
- Ohm's law solves for voltage, current or resistance with positive DC values.
- Voltage drop uses the small-drop approximation for a lagging load. Enter one-way length and per-conductor resistance and reactance at operating conditions.
- Power factor correction estimates reactive power for steady lagging loads.
- Energy costs assume a constant rate. Conversion keeps real and apparent power separate.

For education and preliminary estimates only. Never rely on these results alone to select wiring, protection or capacitor banks. Check equipment data, local requirements and the actual installation with a qualified professional.

## References

Schneider Electric Electrical Installation Guide on [voltage drop](https://www.electrical-installation.org/enwiki/Calculation_of_voltage_drop_in_steady_load_conditions), [motors](https://www.electrical-installation.org/enwiki/Induction_motors) and [capacitors](https://www.electrical-installation.org/enwiki/Reactive_power_of_capacitors).

## Development

Run `node test.cjs` with Node.js to check the arithmetic. For browser checks, switch between all three Ohm's law modes, clear a required field, reset, toggle dark mode and check print preview. Report issues with inputs, units and expected results. Remove any confidential project data.

MIT licensed. See LICENSE.

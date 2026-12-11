# Amer Karim - DC Circuits Calculator

The Thanawiya DC chapter as a working page: series and parallel resistance, Ohm's law with any two of
V, I and R, power, the voltage and current dividers, a cell with internal resistance, the Wheatstone
bridge and energy in kilowatt hours. Every number on the page comes from `lib.js`, the file the test
suite runs.

Built by **Amer Karim**.

- Live page: https://amerkarim114-hab.github.io/Amer-Karim-DC-Circuits-Calculator/
- Source: https://github.com/amerkarim114-hab/Amer-Karim-DC-Circuits-Calculator

## The formulas

```
series:  R = R1 + R2 + ...            parallel:  1/R = 1/R1 + 1/R2 + ...
Ohm:     V = I R                      power:     P = V I
divider: V1 = Vin R1/(R1+R2)          I1 = I R2/(R1+R2)
cell:    I = emf/(R + r)              terminal = emf − I r
bridge:  balanced when R1/R2 = R3/R4
energy:  kWh = W h / 1000
```

## Worked examples the tests assert

- **Series 2 + 3 + 5 = 10 Ω**; parallel 4 and 4 gives **2 Ω**; 2, 3 and 6 in parallel gives **1 Ω**.
- **12 V and 2 A** give **6 Ω**; 12 V across 6 Ω gives **2 A**; 2 A through 6 Ω gives **12 V**.
- **Power:** 12 V at 2 A is **24 W**.
- **Voltage divider** 12 V across 4 Ω and 8 Ω: **4 V** and **8 V**.
- **Current divider** 3 A through 2 Ω and 4 Ω: **2 A** and **1 A** (the smaller resistor takes more).
- **A cell of 12 V with 1 Ω internal into 5 Ω:** current **2 A**, terminal **10 V**, 4 W lost inside and
  20 W delivered outside.
- **Wheatstone:** 10:20 matches 30:60 and balances; 30:61 does not.
- **Energy:** a 1 kW heater for 2 hours is **2 kWh**; 2 kW for half an hour is **1 kWh**.

## What the tests also check

- 200 seeded random resistor sets where series equals the sum, parallel equals the reciprocal sum, and
  parallel is always smaller than the smallest branch while series is always larger than the largest.
- The dividers agree with Ohm's law: the two parts add to the supply and the same current flows through
  both; the cell's terminal voltage plus its internal drop is the emf, and the power split adds up.
- Refusals: an empty resistor list, a zero or negative resistance, one or three values given to Ohm's
  law, zero current when finding a resistance, a negative internal resistance, a negative time, and a
  zero power in the energy calculation.

This repo needed no bug fix in the library: the suite passed against the shipped code.

## Tests

```bash
npm test          # node --test, 8 groups
```

## Layout

```
index.html   the page: one panel per topic
lib.js       the library (browser global CircCore, or require in Node)
test/        node:test suite against lib.js
```

## Limits

- Ideal wires and meters; no temperature coefficient of resistance.
- One cell at a time; no multi-loop networks (that is what the linear system solver is for).
- The bridge reports balance only, not the current through the galvanometer.

## License

MIT, Copyright (c) 2026 Amer Karim. See [LICENSE](LICENSE).
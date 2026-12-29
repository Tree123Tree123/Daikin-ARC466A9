# Daikin ARC466A9 / FTXS35K3V1B

Flipper Zero infrared remote file for the Daikin ARC466A9 remote control used with the **FTXS35K3V1B** indoor unit.

## Contents

- `Daikin_ARC466A9.ir` — 75 raw entries using the ARC466 280-bit protocol.

## Temperature ranges

- AUTO: 18–30 °C
- COOL: 18–32 °C
- HEAT: 10–30 °C
- DRY and FAN use the protocol's fixed placeholder temperature bytes.

## Source and generated frames

The protocol and timings are based on the ARC466A1 raw captures in
[`gnlcosta/daikin_emura`](https://github.com/gnlcosta/daikin_emura). The frames are generated with power on, except for `Power Off`.

The clock section is inherited from the `daikin_onoff_on` source capture. Adjust it if you use the timers. The file has not been tested with a physical FTXS35K3V1B.

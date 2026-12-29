# Daikin ARC466A9

Flipper Zero infrared remote file for the Daikin ARC466A9 air-conditioner remote control.

## Contents

- `Daikin_ARC466A9.ir` — raw IR captures using the ARC466 280-bit protocol.

## Source

The IR captures originate from the ARC466A1 remote control in the
[`gnlcosta/daikin_emura`](https://github.com/gnlcosta/daikin_emura) project. The ARC466A1 is also listed as a replacement for the ARC466A9.

Each entry in the `.ir` file is a complete captured state frame, including clock and setting data. Entries marked `power off` were captured with the air conditioner switched off.

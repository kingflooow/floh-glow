# Supported TVs

FLOH Glow is tested on **one** TV, a QN90D from 2024. For everything else this page says what can be expected and why.

FLOH Glow reads the picture with the same TV functions as
[TizenAmbilight](https://github.com/RitwickVerma/TizenAmbilight#compatibility), whose users have reported several
models. Where those functions work, FLOH Glow has good chances. It is still a different app, so these are
**not** reports about FLOH Glow.

| Year | Tizen | Package | FLOH Glow | Known from TizenAmbilight |
|---|---|---|---|---|
| 2026 | 10.0 | normal | not tried | S85H: picture works |
| 2025 | 9.0, 10.0 | normal | not tried | S84F: picture and protected streams work. One Q7F needed a Partner certificate |
| **2024** | 8.0, 9.0 | normal | **QN90D (GQ65QN90D, Tizen 9.0): works** with a Public certificate | |
| 2023 | 7.0, 8.0 | normal | not tried | S90C: picture and protected streams work. CU8005: picture works, protected streams stay dark |
| 2022 | 6.5 | normal | not tried | no reports |
| 2021 | 6.0 | 2020-2021 | not tried | Q70A, QN800A, AU7172: picture works, with a Partner certificate. Q70A: protected streams stay dark |
| 2020 | 5.5 | 2020-2021 | not tried | TU7000, Q60T: picture works, TU7000 with a Partner certificate |
| 2019 and older | up to 5.0 | none | does not run | |

TVs from 2023 on get newer Tizen versions by update, so look at *Settings → Support → About This TV* rather than at the
year. An update of the TV may remove installed apps. Then install FLOH Glow again.

## What was checked on the QN90D

| | |
|---|---|
| Live TV | works |
| Video in an app, without copy protection | works, 28 colours a second |
| HDMI, for example a console | should work like live TV, not checked yet |
| Menus and still pictures | works, 25 colours a second |
| App, remote control, modes | works |
| Netflix, Disney+ and other protected streams | should work like the menus, not checked yet |
| HDR | built in, not checked yet |
| Starting and stopping with the TV | built in, not checked yet. Opening the app always starts it |

## Hue

| | |
|---|---|
| Hue Bridge v2 (square, white) | works |
| Hue Bridge Pro | not tried |
| Hue Bridge v1 (round) | does not work, it has no entertainment areas |
| Lamps over Bluetooth, without a bridge | does not work |

## Report your TV

[Use this form](../../../issues/new?template=tv-report.yml). These pages on your TV have the answers, open them in a
browser while a film is running:

- `http://<address of your TV>:8770/log`
- `http://<address of your TV>:8770/test/picture` (good: `codes 0`)
- `http://<address of your TV>:8770/test/meter` (good: a table of colours)
- `http://<address of your TV>:8770/test/signal`

# Characteristic Units
The nanowire network functions by default use the units described in `units.py`. They are also listed here. These units are used to make the calculations more stable. One can change the the base unit values by using:
```py
NWN = create_NWN()
set_characteristic_units(NWN, v0=5)
```
The scale of the nanowire network will be dependent on these values.

## Base Units
Here, the base units are listed.
- `v0` = 1V. Voltage.
- `Ron`= 10. Junction resistance in the ON state.
- `l0` = 7&#956;m. Wire length.
- `D0` = 50
- `D` = 10
- `rho0` = 22.6
- `u0` = 0.01
- `Roff_Ron` = 160

# OrangeFox R12 (fox_12.1) for the Galaxy S9 (G960F / G960N, starlte) - Exynos 9810

OrangeFox recovery with zip64 support (flashes ROM zips larger than 4 GB).

## Kernel

`prebuilt/F` (G960F) and `prebuilt/N` (G960N): DS-ACK V1.15 kernel,
permissive (recovery only; the ROM keeps its own kernel).

## Build

Run the "Build OrangeFox starlte" workflow in GitHub Actions. It syncs OrangeFox 12.1,
builds `recoveryimage`, repacks it into the Samsung 9810 format with
`ofox_repack.py` (DTBH in the dt slot + SEANDROIDENFORCE) and publishes to the
`builds` branch:

- `OrangeFox-starlte.zip` - flash from any TWRP/OrangeFox; picks the F or N image
  from the bootloader name and checks it before and after flashing.
- `OrangeFox-starlte-F.tar` / `OrangeFox-starlte-N.tar` - Odin (AP).

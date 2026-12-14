![photo_2021-09-14_11-54-07](https://user-images.githubusercontent.com/37450282/133236639-b7a9ccb2-f9db-4020-b20b-270eb2cbf64e.jpg)
*Note: this is still an alpha version, a trackpoint will be added in the future and the decals will be replaced with sublimation decals (or maybe just redone with waterslide but using a steadier hand). Also yes, i screwed up the 'S' a bit. One day i'll replace it.*

# Components
- Gateron Red switches 
- Blank SDA Keycaps from AliExpress
- Custom Waterslide decals fixed with varnish.
- Teensy 2.0 Controller
- Through Hole 1N4148 Diodes
- Custom PCB from JLCPCB
- Plexiglass underside screwed in with rubber feet under the screws

# QMK Firmware of the Keebodrd 
This repository holds the custom qmk firmware of my personal keyboard, here are some of its highlights:
- It has all the buttons found in a normal fullsize ANSI/ISO keyboard (SysRq key included), easily accessible in a 72 buttons hybrid layout.
- Mouse buttons to use in conjunction with the trackpoint (to be added)
- It contains the following layers:
  * Base layer
  * Function layer: containing all the F<N> keys, media/brightness/volume controls, control keys etc.
  * Numpad layer: giving you access to a full numpad embedded in the middle of the keyboard (just below the '7'-'8'-'9' keys)
  * Special functions layer: to control the reset of the Keyboard's MCU, PC power and activation/deactivation of the mouse buttons

# Building
This repository only contains the keyboard folder. It builds against QMK **0.13.38** (August 2021); newer QMK versions renamed several keycodes and moved settings to `info.json`, so they will not build it as-is.

```sh
git clone --branch 0.13.38 https://github.com/qmk/qmk_firmware
cd qmk_firmware
git submodule update --init lib/lufa lib/printf
cp -r ../keebodrd-qmk-fw/keyboards/keebodrd keyboards/
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
make keebodrd:default
teensy_loader_cli -mmcu=atmega32u4 -w -v keebodrd_default.hex
```

With recent toolchains, two workarounds are needed:
- GCC 16 fails on an unused variable in `tmk_core/protocol/lufa/lufa.c`; build with `make keebodrd:default EXTRAFLAGS=-Wno-error=unused-but-set-variable`.
- Python 3.14 removed `ast.Num`, used in `lib/python/qmk/math.py`; replace `ast.Num` with `ast.Constant` and `node.n` with `node.value` there.

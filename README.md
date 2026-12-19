# bzzy build kit

Everything you need to build your own [bzzy](https://bzzy.ca) desk busy light: the LED ring board to order, the case and mounts to print, and the firmware to flash. Once it's built, you run it from the free app at [bzzy.ca](https://bzzy.ca), and it updates itself over Wi-Fi.

> **A snapshot, not a project.** This repo holds the DIY files as they were in November 2026. It isn't developed here and may stop being kept up. Built bzzys are sold in small batches at [shop.bzzy.ca](https://shop.bzzy.ca), if you'd rather not build one.

> **Not built yet.** The ring board (rev D) is drawn from a caliper-measured Waveshare board and passes KiCad's design-rule check, but the first boards are still being made. Treat it as unproven until someone builds one.

| Front | Busy | Top |
|---|---|---|
| ![front](images/case-front.png) | ![busy](images/case-busy.png) | ![top](images/case-top.png) |

## What you need

| | |
|---|---|
| Brains and screen | A **Waveshare ESP32-S3-Touch-LCD-1.69** (SKU 27350), the touch version |
| LED ring board | Order it from JLCPCB, assembled, from the files in [`ring-board/`](ring-board/). See [Order the ring board](#order-the-ring-board) |
| Case | Five printed parts in [`case/`](case/), two frosted and three black. See [Print the case](#print-the-case) |
| A mount | One of [`mounts/`](mounts/): a desk stand, a tripod adapter or a magnet plate |
| Screws | 4 × M2 × 12 socket head (DIN 912) or button head (ISO 7380) |
| Threaded inserts | 4 × M2 × 3 mm knurled brass, 3.2 to 3.5 mm OD, glued into the front cap with epoxy |
| Other | Four short wires, a square of 3 mm foam tape, a USB-C data cable |

## Order the ring board

The ring board has 16 RGB LEDs, a level shifter and the top button, all on the front, so JLCPCB assembles it in one go.

1. Upload [`ring-board/gerbers.zip`](ring-board/gerbers.zip) at jlcpcb.com. The defaults are fine: 2 layers, 1.6 mm, HASL lead-free or ENIG, any colour.
2. Turn on **PCB Assembly** (Standard, top side) and upload [`bom-jlcpcb.csv`](ring-board/bom-jlcpcb.csv) and [`cpl-jlcpcb.csv`](ring-board/cpl-jlcpcb.csv).
3. In the parts step, confirm the LCSC part on each line. If one is out of stock, swap in a part with the same package and pins.
4. In the placement preview, **check every LED, U1 and SW1**: the pin 1 dot should match the drawing. U1 matters most. Placed backwards, it gets 5 V on its ground pin.

Rough cost: about US$30 to $50 for 5 assembled boards before shipping and duty. That's an estimate, not a quote.

| Front | Back | Schematic |
|---|---|---|
| ![pcb front](images/pcb-front.svg) | ![pcb back](images/pcb-back.svg) | ![schematic](images/schematic.svg) |

**Wiring:** J1, on the left side, is four plated holes: IO18, 5V, GND and IO17, from top to bottom, labelled on the back. Solder four short wires from them to the matching pads along the bottom edge of the Waveshare board. Those are the only joints you make by hand.

## Print the case

| Part | Print it in | Notes |
|---|---|---|
| `light.stl` | **Frosted white**: translucent resin (SLA), sanded or bead-blasted matte. Natural PETG at a pinch | The front cap, which the LEDs light. It wraps round the edges so you can see your status from behind. Not MJF nylon, which is grey and nearly opaque |
| `button.stl` | **Frosted white**, same as the light | Cap for the top button |
| `frame.stl` | **Black**: PLA, PETG, or MJF nylon dyed black | The body, with the USB-C opening and the wordmark |
| `back.stl` | **Black** | Back plate, with the rail the mounts slide onto |
| `trim.stl` | **Black** | Sleeve round the Waveshare board. Keeps LED light off the screen |

**Updated 2026-12-19, after the first full build.** `light.stl` and `frame.stl` now fit the top switch: the earlier files left too little room over it, so the front cap stood off the body and the button cap missed the switch's plunger. `back.stl` has thicker walls round the screw heads (1.2 mm, for nylon printing). If you printed the earlier files, reprint `light.stl` and `frame.stl`. The other parts still fit.

Each file is already turned the way it prints best. For a print service (JLC3DP, PCBWay, Craftcloud, a local shop), order the two frosted parts in translucent resin with a matte finish, so the LEDs don't show as dots, and the rest in black.

**Mounts** all slide onto the rail on the back plate and click into place:

| `stand.stl` | `tripod.stl` | `magnet.stl` |
|---|---|---|
| ![stand](images/mount-stand.png) | ![tripod](images/mount-tripod.png) | ![magnet](images/mount-magnet.png) |
| Desk stand, tilted back 15° | Takes a 1/4"-20 hex nut pressed in, for a tripod or arm | Four 10 × 3 mm magnets, or stick it to a wall with tape |

## Put it together

![exploded](images/case-exploded.png)

1. Glue the four brass inserts into the front cap's bosses with a little epoxy, flush with the tops, and let it cure. Keep glue out of the threads.
2. Put the front cap face down. Put the button cap into its hole in the cap's top edge, from the inside.
3. Put the trim in from the back, face down, through the cap's middle.
4. Put the ring board, LEDs down, onto the cap's bosses, then the Waveshare board into the trim.
5. Lower the body over everything, front edge down, so its lip drops into the step inside the cap.
6. Put a square of foam tape on the back of the Waveshare board, put the back plate on, and do up the four M2 × 12 screws, snug, not tight.
7. Slide it onto a mount.

## Flash the firmware

You only flash over USB once. After that, the light updates itself over Wi-Fi.

1. Download [`firmware/bzzy-waveshare_s3_touch_lcd169-0.3.10-full.bin`](firmware/bzzy-waveshare_s3_touch_lcd169-0.3.10-full.bin) (SHA-256 `dc9f5fad45801919e166dad80f15373f791c475de0eee919d6fa6347ad540b24`).
2. Install esptool. On a Mac, in Terminal:

   ```sh
   python3 -m pip install --user esptool
   ```

3. Plug the Waveshare board in with a USB-C data cable and flash it (the full image goes at `0x0`):

   ```sh
   python3 -m esptool --chip esp32s3 write_flash 0x0 ~/Downloads/bzzy-waveshare_s3_touch_lcd169-*-full.bin
   ```

   If esptool can't find the board, hold BOOT, press and let go of RST, then let go of BOOT, and try again. If it picks the wrong port, add `--port /dev/cu.usbmodem…` (run `ls /dev/cu.*` to see which one appears when you plug it in).

4. Press RST. The light shows the bzzy logo.

It doesn't matter that this file is older than the newest firmware: once the light is set up, it updates itself to the latest release on its first quiet moment.

## Set it up

The light walks you through setup on its screen:

1. **Join its Wi-Fi.** Scan the QR code with your phone's camera. It joins an open network named after the light, like `bzzy-3F2A`.
2. **Pick your Wi-Fi.** The setup page usually opens by itself; if not, the screen shows a second QR code for it. Choose your network and enter its password. Guest Wi-Fi is fine: the light only makes outgoing connections.
3. **Add it to bzzy.** Once it's online, the light shows a QR code and a short code like `K7Q-F2M`. Scan it, or type the code at [bzzy.ca/pair](https://bzzy.ca/pair), sign in, and name the light.

To change the Wi-Fi later, hold the top button for 3 seconds while plugging it in.

**Controls:** tap the screen or press the top button to step through Free, Busy, Do not disturb and Away. Hold it for a second to go back to automatic (your calendar). Set GIFs, colours, calendars and working hours at [bzzy.ca](https://bzzy.ca).

## Help and security

Questions, and anything you find while building one: use the contact form at [bzzy.ca](https://bzzy.ca/#hello). To report a security problem, see [SECURITY.md](SECURITY.md).

## License

Free to build and use, not to sell. See [LICENSE.md](LICENSE.md).

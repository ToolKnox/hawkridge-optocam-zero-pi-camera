# Optocam Zero Pocket Camera with Raspberry Pi Zero 2 W

![Photo of the finished Optocam Zero camera from the screen side: a translucent yellow PETG body with a square screen in a black frame, a black joystick, four corner screws and the optocam zero logo](images/cover.jpg)

A pocket digital camera you print and build yourself. A Raspberry Pi Zero 2 W, the autofocus Raspberry Pi Camera Module 3, a 1.3 inch screen with a joystick and a rechargeable 14500 Li-ion cell fit in a 51 x 71 x 18 mm PETG body. It boots to the live camera view in about 5 seconds, takes 2592 x 2592 photos, has 8 photo filters and a GIF mode, and turns into a Wi-Fi hotspot so you can copy photos to your phone or computer in a browser.

Remix of [Optocam Zero](https://github.com/dorukkumkumoglu/optocamzero) by Doruk Kumkumoglu, updated/refurbished for modern use. Print files and software unchanged.

## Install and build guide

The camera software is the original designer's ready SD-card image (release v1.2.1, linked in section 1), used unchanged; its source is mirrored in `source/upstream/software/`. The 18 print files (16 STL and the two Bambu Studio 3MF projects) are in `print-files/`. The original repository is mirrored unchanged in `source/upstream/`, including the STEP models in `hardware/cad/` and the designer's illustrated build guide `hardware/optocamzero-build-guide.pdf`.

Optocam Zero is a small digital camera you build from off-the-shelf boards and a printed PETG body. Inside are a
Raspberry Pi Zero 2 W, the autofocus Raspberry Pi Camera Module 3, a Waveshare 1.3 inch LCD HAT (screen, joystick and
one key used as the shutter) and a Waveshare Li-ion Battery HAT that charges and protects a single 14500 cell over
USB-C. The three boards are stacked as close as possible on a hand-cut pin header, which is what makes the body only
51 x 71 x 18 mm.

The camera software is open source by the original designer and is used unchanged: you write his ready SD-card image
and the camera boots to the live camera view in about 5 seconds. Plan an evening or two. The build needs careful soldering
and desoldering; if you have never soldered, practise on scrap boards first, and read the whole guide before you start
because some steps cannot easily be undone.

Keep the original designer's illustrated build guide open next to this one: it has a photo for every step, which you
need for the cable folds and the lead routing. It is `source/upstream/hardware/optocamzero-build-guide.pdf` in this
repository, and in his repository:
https://github.com/dorukkumkumoglu/optocamzero/blob/a60f1f28aff38f8822f80ba8972cd87f1a54014d/hardware/optocamzero-build-guide.pdf

### What you need

- The printed parts (section 2), in PETG. Optional: the TPU sleeve.
- Everything in the Bill of Material: Pi Zero 2 W without header, Camera Module 3 (standard lens; the Arducam IMX708
  75 degree autofocus copy also works), an A2 microSD card,
  the Waveshare Li-ion Battery HAT and 1.3 inch LCD HAT, two 200 mm Pi Zero/Pi 5 camera cables (22-pin to 15-pin; one
  is a spare), a 14500 3.7 V Li-ion cell, a micro JST 1.25 mm 2-pin pigtail pair, a 2 x 20 male pin header, thin
  enamelled wire, four M3 x 16 mm countersunk screws, four M3 heat-set inserts (4 mm long, 4 mm OD), six M3 nuts, eight
  12 x 3 x 1 mm magnets, Kapton tape and flux. The lanyard needs two M3 x 6 mm countersunk screws, 4 mm paracord and
  1 mm cord.
- Tools: soldering iron with an M3 heat-set insert tip, desoldering pump, flush cutters, 2 mm hex driver. A utility
  knife, small pliers, tweezers and fine sandpaper are also used.
- A computer with an SD card reader, and a USB-C cable and charger for charging the camera.

### 1. Write the camera software to the SD card

Do this first, so you can test the boards as soon as they are joined.

1. Download the image `optocam-zero-buildroot-v1.2.1.img` from the original designer's releases page:
   https://github.com/dorukkumkumoglu/optocamzero/releases/tag/v1.2.1 (369 MB). A newer release on the same page
   works the same way.
2. Install Raspberry Pi Imager from https://www.raspberrypi.com/software/ and start it.
3. Device: **Raspberry Pi Zero 2 W**. Operating system: scroll to the bottom, **Use custom**, and pick the `.img` file.
   Storage: your microSD card. Write it. When Imager asks about OS customisation, answer **No**: the camera does not
   need your Wi-Fi details.
4. Keep the card aside until section 12.

The image is a small Buildroot system made for exactly this hardware: it loads the Camera Module 3 (IMX708) driver and
drives the ST7789 screen of the LCD HAT. It sets `camera_auto_detect=0` and `dtoverlay=imx708`, which is also what
Arducam's IMX708 75 degree autofocus copy of the Camera Module 3 needs, so either camera works. The source is in the `software/firmware-buildroot` folder of the original
repository (mirrored here in `source/upstream/`), and `software/python-legacy` holds the older Raspberry Pi OS version, which is slower to start and is no
longer updated.

### 2. Print the parts

Print everything in PETG: PLA can soften from the heat of the boards. Clear PETG gives the see-through look; dry it
well first and print on a smooth plate for the clearest result (a textured plate gives a frosted finish). The front and
back panels print flat, so the plate texture shows on the outside. Bambu Studio users can open the ready projects; the
same 3MF files also open in PrusaSlicer and OrcaSlicer.

| File | Qty | Notes |
|---|---|---|
| enclosure_v1.0.stl or enclosure-opaque_v1.0.stl | 1 | Main body. Use the opaque version for coloured filament. |
| back-panel_v1.0.stl | 1 | Takes the four heat-set inserts. |
| front-panel_v1.0.stl | 1 | Push fit. The logo needs a second colour (optional). |
| front-spacer_v1.0.stl | 1 | Sits on the screen. Print both spacers and use the one that fits flush. |
| front-spacer-thicker-screen_v1.0.stl | 1 | Spacer for screens that sit higher on the HAT. |
| camera-cover_v1.0.stl | 1 | |
| camera-circle_v1.0.stl | 1 | Camera Module 3 screws to it. |
| battery-door_v1.0.stl | 1 | Takes two magnets. |
| battery-level-visor_v1.0.stl | 1 | Over the charge LEDs of the battery HAT. |
| on-off-button_v1.0.stl | 1 | Snaps onto the battery HAT switch. |
| joystick-button_v1.0.stl | 1 | |
| washer 1 mm and washer 4 mm | 4 + 4 | Only in the 3MF projects (optocamzero_v1.1 / optocamzero-transparent_v1.1). |
| lanyard-lock-top_v1.0.stl and lanyard-lock-bottom_v1.0.stl | 1 + 1 | Optional, PETG. |
| case_v1.0.stl or case-b_v1.0.stl | 1 | Optional sleeve, TPU. |

Pick the washers (and any other part) from the 3MF projects if you do not want to print every STL by hand: the
`optocamzero_v1.1_bambustudio.3mf` project is for PETG or PETG-CF, the `optocamzero-transparent_v1.1_bambustudio.3mf`
project for clear PETG.

### 3. Prepare the LCD HAT

1. Desolder the three keys on the right-hand side of the LCD HAT (KEY1 to KEY3) with flux and the desoldering pump.
2. Take one of these keys. Bend its legs inwards and solder two pieces of 0.3 mm enamelled wire, about 4 cm each, to
   one pair of legs that are switched by the key (check with a multimeter or by eye on the old pads). Scrape the enamel
   off the wire ends first, or burn it off with a hot iron and a little solder.
3. Solder the other two wire ends to the pads of the topmost key, KEY1. The camera software reads KEY1 (GPIO21) as the
   shutter. KEY2 and KEY3 stay unused.

### 4. Make the battery lead

Cut the micro JST pigtail pair so that, plugged together, the lead is about 20 cm long; the male half goes to the
battery HAT and the female half to the battery contacts in the body. If you skip the connector, cut two 15 to 20 cm
pieces of thin wire instead (the body is harder to take apart later). Keep red for plus and black for minus.

### 5. Prepare the battery HAT

1. Before you remove anything, note which pads of the battery holder are **+** and **-** (they are printed on the
   board). Mark them with a pen.
2. Desolder the battery holder, the 40-pin header, the USB-A socket and the micro-USB socket. The header comes out more
   easily if you first cut its plastic strip between the pins with flush cutters and pull the pins one by one. Clean
   every header hole completely with the pump.
3. Pull the two metal contacts out of the battery holder and keep them; the plastic holder is not needed.
4. Solder the male half of the battery lead to the former holder pads: red to **+**, black to **-**.

### 6. Insulate the Pi and cut the header pins

1. Cover the underside of the Pi Zero 2 W with Kapton tape, leaving the 40 header holes and the four mounting holes
   open. This keeps the Pi from shorting against the battery HAT right below it.
2. Cut the short ends of the 2 x 20 header pins flush with the plastic, then pull the 40 shortened pins out of the
   plastic one by one with pliers. (If you can find a header with 8 to 9 mm long pins, use it as it is.)

### 7. Join the Pi and the LCD HAT

1. Clamp the LCD HAT to the Pi with four M3 x 16 mm screws, the printed 4 mm washers and four M3 nuts. The Pi's mounting
   holes are a little small for M3: open them with a 3 mm drill bit by hand, or let the screw cut its own thread. Pull
   the screws tight so the boards sit as close as the washers allow.
2. Push the shortened pins through the Pi's header holes one by one, until each pin sits in the LCD HAT's socket.
3. Solder each pin to the Pi with very little solder. The solder must not run up the pin or form blobs, or the battery
   HAT will not fit later.
4. Unscrew the LCD HAT and check every joint: the pins must stand straight and not move. Now is a good moment for a
   first test: put the SD card in, power the Pi from its micro-USB port and check that its green activity LED flashes
   while it starts. Unplug it again before you go on.

### 8. Add the battery HAT

1. Stack the three boards: LCD HAT, Pi, battery HAT. Pushing the pins into the battery HAT's cleaned holes is fiddly;
   take your time.
2. Clamp the stack with the four M3 screws and nuts, a 1 mm and a 4 mm washer on each screw, so the boards are as close
   as the washers allow.
3. Solder at least the 5 V and GND pins to the battery HAT. The camera only needs power through the header.
4. Remove the screws, nuts and washers and take the LCD HAT off again. Keep the washers.

### 9. Prepare and fit the camera cable

1. At the narrow (Pi) end of the 200 mm cable there is a plastic stiffener glued to the ribbon. Slide a sharp blade
   under it in small steps to free the glue, without scratching the ribbon. When half of it is free, cut that half off
   and keep the cut piece.
2. Fold the cable four times as in the photo of step 11 in the original guide: fold each crease once and let go. Never fold back and forth on
   the same spot and never crease it completely flat; leave a slight curve in every fold, or the ribbon breaks. This is
   why a spare cable is on the Bill of Material.
3. Pull the black clip out of the Pi's camera port; it is not used again. Push the folded narrow end into the port and
   wedge it in place with the piece of stiffener you cut off.
4. Plug the LCD HAT back on. Most of the folded cable lies between the Pi and the LCD HAT, and only the camera end
   sticks out. The camera itself is connected later.

### 10. Make the camera module thinner

Unplug the image sensor from the Camera Module 3 board, peel it off the foam pad, and remove all of the foam. A layer of
double-sided tape should stay on the board; if it comes off, add a thin piece of your own. Plug the sensor back in and
press it onto the tape. Handle the sensor by its edges and keep the lens clean.

### 11. Build the back cover

1. Press the four M3 heat-set inserts into the back panel with the iron and the insert tip. Stop when each insert is
   flush with the surface; do not push it deeper.
2. Screw the camera module to the printed camera circle with the two M2 x 6 mm screws that come with the LCD HAT, all
   the way in.
3. Snap the camera circle into the camera cover, then snap that assembly into the back panel.

### 12. Fit the battery contacts, front panel and magnets

1. Sand the ends of the two battery contacts and add flux so the solder takes. Keeping the contacts' pins is better than
   cutting them off: you can fold them over later to lock the contacts.
2. Push the female half of the battery lead through the openings in the enclosure, then solder the leads to the
   contacts in the same polarity as on the old holder: the contact that sat on the **+** pad gets red, the **-** one
   black. Press the contacts into their slots as far as they go and fold their pins in towards the case.
3. Route the lead as in the photo of step 19 in the original guide; the wire from the positive contact runs in the channel moulded into the
   enclosure. Press the front panel in; it is a tight push fit and needs some force to sit flush.
4. Slide three magnets into each side of the enclosure and one into each side of the battery door. Check the polarity
   before you push them home: the door must snap shut, not jump away.

### 13. Close the camera

1. Put the 1 mm and 4 mm washers between the boards again and lay the front spacer on the screen. The spacer must sit
   flush on the LCD HAT: if it rocks or presses on the glass, use the other spacer thickness. A spacer that is too thick
   can crack the screen when you tighten the screws.
2. Lower the stack into the enclosure and push the four M3 x 16 mm screws in from the front. Plug the battery lead
   together and tuck it in; the shutter key on its wires and the camera cable stay outside.
3. Connect the camera cable to the camera module on the back cover (tweezers help with the clip). Put the printed on/off
   button on the battery HAT switch and slide the shutter key into its seat in the back cover.
4. Hold the back cover down firmly and tighten all four screws with the 2 mm hex driver.
5. Check that the shutter and the on/off button click. Insert the SD card and the 14500 cell (its + end, the button,
   against the contact wired to red) and close the battery door.

### 14. First start and controls

Switch the camera on with the side switch. After about 5 seconds the live camera view appears. Charge the cell over the
battery HAT's USB-C port; you can keep using the camera while it charges. Wait until the saving circle at the bottom
of the screen has gone before you switch off.

- **Joystick left/right:** colour temperature (shown top left). **Up/down:** photo filter (top right; 8 filters).
- **Shutter:** take a photo (2592 x 2592 JPEG). **Long press shutter:** switch between photo and GIF mode. In GIF mode
  one press records 10 frames over 5 seconds; press again to cancel.
- **Joystick centre:** open or close the gallery. In the gallery left/right browses, up asks to delete (up again
  confirms, any other button cancels).
- Bottom left shows the ISO, bottom right the shutter speed; focus, shutter and ISO are automatic.

### 15. Copy your photos

1. Long press the joystick centre to start transfer mode. The camera becomes a Wi-Fi hotspot called **Optocam Zero**;
   the password is shown on the screen.
2. Join that network with your phone or computer and open http://192.168.4.1 in a browser. You can download single
   photos or select several, delete photos, and since v1.2.0 change power-on defaults, exposure, GIF settings, screen
   calibration and your own filters in the settings panel.
3. Long press the joystick centre again to leave transfer mode.

Security note: the hotspot password and the camera's SSH login are factory defaults that are the same on every
Optocam Zero. Only turn transfer mode on while you copy photos, and turn it off again, especially in public places.

### 16. Optional lanyard and sleeve

Cut 30 cm of 4 mm paracord and seal both ends with a lighter. Tie 15 cm of 1 mm cord into a loop of about 5 cm, trim
it and seal the knot. Put two M3 nuts in the lanyard lock, lay both cords in it, put the other half on and close it
with two M3 x 6 mm screws, tight. Fix the lanyard to the TPU sleeve, push the camera into the sleeve with the port
openings lined up, and click in the USB-C cover.

### Troubleshooting

- **Black screen:** check the 5 V and GND joints to the battery HAT and that the cell is charged; try USB-C power. Check
  that the SD card holds the Optocam image.
- **Screen works but no camera image:** the camera cable is not fully in the Pi port or the camera board, or a fold has
  broken it. Fit the spare cable. The image only supports IMX708 cameras (Camera Module 3 or the Arducam IMX708 copy).
- **Shutter does nothing:** check the two enamelled wires on the KEY1 pads and that the enamel was removed at the joints.
- **Some joystick directions or the screen fail:** a header pin is not soldered or touches its neighbour; reflow it.
- **Battery door does not close:** a magnet is the wrong way round.
- **Screen cracked or pressed:** the front spacer is too thick for your screen; use the thinner one.

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-optocam-zero-pi-camera/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=optocam-zero-pi-camera)
- [Bill of Material (PDF)](docs/Optocam%20Zero%20Pocket%20Camera%20with%20Raspberry%20Pi%20Zero%202%20W%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Optocam%20Zero%20Pocket%20Camera%20with%20Raspberry%20Pi%20Zero%202%20W%20-%20Build%20Guide.pdf)

## Repository contents

- `print-files/` - the 18 print files, unchanged from the original: 16 STL (clear and opaque enclosure, back and front panels, two front spacers, camera cover and circle, battery door, battery level visor, on/off and joystick buttons, lanyard lock halves and two TPU sleeve variants) and the two Bambu Studio 3MF projects, which also hold the 1 mm and 4 mm washers.
- `source/upstream/` - the original repository at commit `a60f1f28aff38f8822f80ba8972cd87f1a54014d`, unchanged: `hardware/` (STL, 3MF and STEP files, the original parts list and the illustrated build guide PDF), `software/` (the Buildroot image source with the C++ camera app, and the older Python version), `assets/` (photos) and the original `LICENSE`.
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes and the licence record.
- `images/` - cover image.

## Credits and license

Original design, files, photos and software: Doruk Kumkumoglu, Optocam Zero - https://github.com/dorukkumkumoglu/optocamzero (commit `a60f1f28aff38f8822f80ba8972cd87f1a54014d`).

Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) - see `LICENSE.md`. Optocam Zero, with its print files, CAD, build guide, photos and camera software, is published by Doruk Kumkumoglu under CC BY-SA 4.0 (his licence file is kept at `source/upstream/LICENSE`). This remix is shared under the same licence: credit the original author, link the licence and share changes under the same terms. Third-party files inside `source/upstream/software/` keep their own terms (CMU fonts: SIL Open Font License; libcamera imx708 tuning file: BSD-2-Clause).

Changes in this repository: install steps for the current v1.2.1 camera image and today's Raspberry Pi Imager, the 26 original build steps rewritten as 16 sections with the measured insert, magnet and battery sizes, a security note on the shared hotspot and SSH passwords, and a Bill of Material with US-available parts and every screw, insert, nut and magnet on its own row. Print files and software unchanged.

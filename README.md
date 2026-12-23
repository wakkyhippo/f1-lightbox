<p align="center">
  <img src="images/banner.svg" alt="F1 Lightbox: a lamp that follows live Formula 1 flags, all by itself" width="100%">
</p>

<p align="center">
  <a href="https://github.com/wakkyhippo/f1-lightbox/releases/latest/download/f1-lightbox-full.bin"><b>Download the install file</b></a> &nbsp;|&nbsp;
  <a href="#install-it">Install it</a> &nbsp;|&nbsp;
  <a href="#wire-it-up">Wire it up</a> &nbsp;|&nbsp;
  <a href="#use-it">Use it</a> &nbsp;|&nbsp;
  <a href="#if-something-goes-wrong">Fix a problem</a>
</p>

F1 Lightbox is firmware for a small ESP32-C3 board and a strip of LEDs. The lamp connects to F1 live timing over your
Wi-Fi and changes colour with the flags on track. It needs no Home Assistant, no PC and no F1 account.

- **Follows the session live**: green, yellow, double yellow, Safety Car, Virtual Safety Car, red and chequered flags
- **300 light effects**: 30 for each situation, and you choose which one plays
- **Matches your TV**: delays the lights so they change when your screen does
- **Looks good between races**: 18 colour palettes, shuffle, night mode and a countdown to the next session
- **Controlled from any browser**: the lamp has its own page, so there is no app to install

## What the lights mean

These animations are made from the lamp's real effects. You can swap each one for 29 others.

| Light | Meaning | Light | Meaning |
|---|---|---|---|
| <img src="images/green.svg" width="200" alt="Green light"> | **Green flag**<br>The track is clear | <img src="images/yellow.svg" width="200" alt="Yellow light"> | **Yellow flag**<br>Danger, slow down |
| <img src="images/double-yellow.svg" width="200" alt="Fast yellow light"> | **Double yellow**<br>Serious danger ahead | <img src="images/safety-car.svg" width="200" alt="Amber light moving along the lamp"> | **Safety Car**<br>Everyone lines up behind it |
| <img src="images/vsc.svg" width="200" alt="Amber light"> | **Virtual Safety Car**<br>Everyone slows down | <img src="images/vsc-ending.svg" width="200" alt="Yellow fading to green"> | **VSC ending**<br>Racing is about to resume |
| <img src="images/red.svg" width="200" alt="Red light"> | **Red flag**<br>The session is stopped | <img src="images/chequered.svg" width="200" alt="Black and white bands"> | **Chequered flag**<br>The session is over |
| <img src="images/before-start.svg" width="200" alt="Red bands on a dark lamp"> | **Before the start**<br>Also between Q1, Q2 and Q3 | <img src="images/no-race.svg" width="200" alt="Slow red and pink waves"> | **No race**<br>Just a nice lamp |

A race start always shows five red lights, then lights out. A few lights have a fixed meaning:

| Light | What the lamp is doing |
|---|---|
| Purple, breathing | Joining your Wi-Fi |
| Purple, going round | Waiting for you to set up the Wi-Fi |
| Blue bar filling up | Installing an update. Leave it plugged in |
| Dim red with a blue glint | It can't reach F1 |
| Red, filling up one LED at a time | A session starts within 10 minutes |

## What you need

| Part | Notes |
|---|---|
| ESP32-C3 SuperMini | The version with 4 MB of flash. Other ESP32 types, such as the ESP32, S2 or S3, won't work with this file |
| WS2812B LED strip, 5 V | 22 LEDs in three sections (11, 6 and 5) by default. You can change this later, up to 150 LEDs |
| USB plug, 5 V and at least 2 A | Plus a USB-C cable that carries data, not only power |
| 330 ohm resistor | Recommended, in the data wire |
| 1000 uF capacitor, 6.3 V or more | Recommended, across 5V and GND at the strip |

## Wire it up

<p align="center"><img src="images/wiring.svg" alt="Wiring diagram. Board 5V to strip 5V, board GND to strip GND, board GPIO4 through a 330 ohm resistor to strip DIN, and a 1000 microfarad capacitor between 5V and GND at the strip" width="100%"></p>

| Board | LED strip |
|---|---|
| 5V | 5V |
| GND | GND |
| GPIO4 | DIN (the end the arrows point away from) |

> [!WARNING]
> Unplug the board before you touch the wiring. Check that no bare wires can touch, and leave some air around the board.
> The firmware limits the strip to about 800 mA, but it can't protect against a short circuit.

## Install it

You install over USB once, from a browser. After that, everything happens over Wi-Fi.

> [!IMPORTANT]
> This replaces whatever is on the board, including any saved settings and Wi-Fi details.

1. Download **[f1-lightbox-full.bin](https://github.com/wakkyhippo/f1-lightbox/releases/latest/download/f1-lightbox-full.bin)**.
2. Plug the board into your computer with a USB-C data cable.
3. Open **[Espressif's ESP Tool](https://espressif.github.io/esptool-js/)** in Chrome or Edge on a computer. It is the
   official installer from the maker of the chip. Safari doesn't support it.
4. Under **Program**, press **Connect** and choose the board, usually called "USB JTAG/serial debug unit".
5. Change **Flash Address** from `0x1000` to **`0x0`**, and choose the file you downloaded.
6. Press **Program** and wait until it finishes.
7. Unplug the board and plug it in again. The LEDs turn purple.

**Board not in the list?** Hold **BOOT**, press and release **RESET**, then let go of **BOOT** and try again. If that
doesn't help, try another cable, as many carry only power.

<details>
<summary><b>Install from the command line instead</b></summary>

With [Python](https://www.python.org/downloads/) installed, run these in the folder that holds the file:

```sh
python -m pip install esptool
python -m esptool --chip esp32c3 write_flash 0x0 f1-lightbox-full.bin
```

</details>

<details>
<summary><b>Which file is which?</b></summary>

| File | Use it for |
|---|---|
| `f1-lightbox-full.bin` | Installing on a new board over USB, at address `0x0` |
| `firmware.bin` | Updating a lamp that already runs F1 Lightbox. It won't start on an empty board |
| `version.txt` | Tells the lamp which version is the newest |

</details>

## Connect it to your Wi-Fi

1. Wait until the purple light goes round the lamp.
2. On your phone, join the Wi-Fi network **F1-Lightbox-Setup**. It has no password.
3. A setup page opens. Choose your home Wi-Fi and enter its password. It must be a **2.4 GHz** network.
4. Go back to your home Wi-Fi and open **http://f1light.local**.

Setting it up for someone else? Send them this picture. Click it to see it full size.

<p align="center">
  <a href="images/setup-guide.png"><img src="images/setup-guide.png" alt="Picture guide in five steps: plug the lamp in, join the Wi-Fi network F1-Lightbox-Setup, choose your home Wi-Fi and enter its password, wait until the purple light stops, then open http://f1light.local" width="380"></a>
</p>

Then, on the lamp's page, open **Settings** and:

- Set the number of LEDs in each section. If red shows as green, change **Colour order**.
- Set a **PIN** if other people use your Wi-Fi.
- To get new versions automatically, enter `https://github.com/wakkyhippo/f1-lightbox` as the **Update address**.

## Use it

<p align="center">
  <img src="images/page-home.jpg" alt="The lamp's page, previewing the green flag" width="280"> &nbsp;&nbsp;
  <img src="images/page-effects.jpg" alt="Choosing a chequered flag effect" width="280">
</p>

| Feature | What it does |
|---|---|
| **Try it out** | Shows any flag on the lamp, or replays the last session in about a minute |
| **TV delay** | Holds the lights back, because TV and streams run behind. **Match my TV** [measures the delay for you](#match-my-tv) |
| **Effects** | Choose a look for each situation and save up to four sets. **Calm** and **Flashy** are ready made |
| **Shuffle** | Plays a different "No race" look every hour or every day |
| **Night mode** | Dims the lamp or turns it off between two times |
| **Special days** | Throws a light party with your own message, such as on a birthday |
| **Giving it away** | Saves a message and a light show for the first time the lamp joins its new home's Wi-Fi |

### Match my TV

**What it does:** the lamp gets each flag straight from F1, often before your TV or stream shows it. That can spoil
the surprise. **Match my TV** measures how far your TV is behind, then makes the lamp wait that long every time.

**When to press it:** during a live session, while you are watching. You need a flag to measure with, so the start of a
race is a good moment.

1. Open the lamp's page, press **Match my TV** and keep the page open.
2. Watch your TV. When a flag comes out, a button for it appears on the page, usually before your TV shows it.
3. **Don't press it yet.** Wait until you see that same flag on your TV, then press the button straight away.
4. The page says how many seconds the lamp will now wait. That's it, the lamp remembers it.

For example, if your TV shows a yellow flag 30 seconds after the button appears, the lamp waits 30 seconds from then on.

| Question | Answer |
|---|---|
| Can I try it first? | Yes. Press **Match my TV**, then **Practise**. It uses a pretend TV and doesn't change the lamp |
| Why is there no button? | No flag has come out in the last 3 minutes, or there is no live session. Keep the page open and wait |
| There are several buttons | Press only the one for the flag you are seeing right now |
| I pressed at the wrong moment | Do it again with the next flag. The new time replaces the old one |
| When do I do it again? | When you change TV, app or streaming service, or when the lights and the screen drift apart |
| Can I set it by hand? | Yes. Press **+** if the lamp changes too early, or **&minus;** if it changes too late |
| How long can the delay be? | Up to 3 minutes. The lamp can't follow a recording that you watch later |

## Updates

With the update address set, the lamp looks for a new version every hour, but never during a session. If a new version
doesn't start properly or can't get online, the lamp goes back to the old one by itself.

An automatic update runs whatever is published here. To stay on one version, leave the address empty and install
`firmware.bin` yourself under **Settings > Software updates > Install from a file**.

## If something goes wrong

| Problem | Try this |
|---|---|
| The LEDs stay dark | Check that the data wire goes to **DIN**, not DOUT, and to **GPIO4**. Check 5V and GND |
| Red and green are swapped | Change **Colour order** in Settings |
| **f1light.local** doesn't open | Make sure your phone is on the same Wi-Fi. Or find the lamp's IP address in your router and open that |
| It won't join the Wi-Fi | Use a 2.4 GHz network. The setup network reopens by itself after about a minute |
| You forgot the PIN or changed router | Hold **BOOT** for 5 seconds while the lamp is on. This erases the Wi-Fi details and the PIN |
| The page says **Cannot reach F1** | Check your internet connection |
| The page says **Refused by F1** | F1 has closed its public feed, so the firmware needs an update |
| The lights change before your TV does | Use [Match my TV](#match-my-tv) during a live session |

Still stuck? [Open an issue](https://github.com/wakkyhippo/f1-lightbox/issues) and include the version number from Settings.

## Good to know

- **Live sessions:** the flag logic has been tested with recorded F1 data, but not yet during a live session.
- **The F1 feed is unofficial.** It can change or stop without notice.
- **Privacy:** the lamp has no account and no tracking. It connects to F1 live timing, the race calendar and time servers,
  plus GitHub if you set the update address.
- **Flashing lights:** effects are limited to 3 flashes per second in each section. Take care if you are sensitive to them.
- **Source code:** this repository holds the ready-to-install firmware, not the source code.

## Thanks to

- [Nicxe/f1_sensor](https://github.com/Nicxe/f1_sensor), for working out how the F1 feed behaves
- [sportstimes/f1](https://github.com/sportstimes/f1), for the race calendar
- [WLED](https://github.com/wled/WLED), for inspiring many of the "No race" looks
- [FastLED](https://github.com/FastLED/FastLED), [WiFiManager](https://github.com/tzapu/WiFiManager),
  [ArduinoJson](https://github.com/bblanchon/ArduinoJson) and [Arduino for ESP32](https://github.com/espressif/arduino-esp32),
  which the firmware is built with

<sub>This is an unofficial fan project. It is not associated with Formula 1 or its companies. F1, FORMULA 1 and related
marks are trade marks of Formula One Licensing B.V.</sub>

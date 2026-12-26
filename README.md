# Marine Display Catalog

Open screen designs for small homemade boat displays. Each design has pictures, a description of the layout, the boat data
it needs, and a prompt you can paste into Claude, ChatGPT or another assistant to make your own version.

> **A supplement, not a replacement.** These displays are meant to add redundancy, a better view and more fun sailing.
> They are not intended to replace your boat's primary instruments, and should only listen to the boat's data, never
> interfere with it.

**[Open the catalog](https://fairseas.github.io/marine-display-catalog/)**

| Wind | Anchor watch | Engines | Boat attitude |
|---|---|---|---|
| <img src="designs/fairseas-wind/normal.png" width="200" alt="Wind screen"> | <img src="designs/fairseas-anchor/normal.png" width="200" alt="Anchor watch screen"> | <img src="designs/fairseas-engines/normal.png" width="200" alt="Engines screen"> | <img src="designs/fairseas-boat/normal.png" width="200" alt="Boat attitude screen"> |

The catalog starts with twenty-two designs from [FairSeas](https://github.com/FairSeas/FairSeas). More are welcome:
[add your design](CONTRIBUTING.md).

## What you need

For a small ESP32 touch display: the display, a USB data cable, a computer with the free
[Arduino IDE](https://www.arduino.cc/en/software), and an AI assistant that accepts pictures. The
[catalog page](https://fairseas.github.io/marine-display-catalog/) has the full list, and the
[board page](boards/guition-esp32-4848s040.md) has the versions that were tested.

## Tools for testing and control

No boat at hand? The [boat emulator](https://fairseas.github.io/marine-display-catalog/#tool-boat-emulator) makes up wind, depth,
engines and faults. The [screen mirror](https://fairseas.github.io/marine-display-catalog/#tool-screen-mirror) shows a display on your
laptop. The catalog page lists these and more, with commands and a prompt for each.

## What is here

| Folder or file | What it is |
|---|---|
| `designs/` | One folder per design: `card.json` and its pictures |
| `boards/` | Notes on display hardware |
| `tools.json` | Helpers for testing and control: boat emulator, screen mirror, pictures, Wi-Fi update, anchor alarm, health check |
| `projects.json` | Links to similar projects by others |
| `index.html` | The catalog page. No build step |

## Safety

These are hobby designs with no warranty. Use your boat's primary instruments for navigation and engine monitoring. The
prompts ask for displays that only read data and never send anything to the boat's network.

## License

The catalog page and the FairSeas designs are under the [MIT license](LICENSE). Each `card.json` states the license of its
own design.

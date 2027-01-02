# Add your design

A design is one folder with a description and one to three pictures. You don't have to share any code.

## Steps

1. Copy `designs/_template` to `designs/<your-name>-<screen>`, in lower case with dashes, such as `sailor-jane-tanks`.
2. Add your pictures: `normal.png`, and `day.png` and `night.png` if you have them.
3. Fill in `card.json`.
4. Add the folder name to `designs/index.json`.
5. Open a pull request.

Not used to GitHub? Open an issue with your pictures and a short description instead.

## What goes in card.json

| Field | What to write |
|---|---|
| `title`, `summary` | The name, and one sentence about what the screen is good for |
| `category` | `Sailing`, `Navigation`, `Engine`, `Weather` or `System` |
| `author`, `source` | Your name or nickname, and a link starting with `https://` |
| `guide` | Optional link to instructions for this screen |
| `license` | For example `MIT` or `CC BY 4.0` |
| `screen` | Width and height in pixels, shape (`square`, `round`, `wide` or `tall`) and size in inches |
| `board` | An `id` from `boards/boards.json`, or `other` |
| `pictures` | File names. Leave out `day` and `night` if you don't have them |
| `highlights` | Optional: three to five short lines for people. The page then folds `layout`, `behavior` and `data` away; the prompt still has everything |
| `views` | Optional: pictures of other views of the same screen, each with `file` and `title` |
| `simulated` | `true` if the pictures show simulated boat data |
| `pictureNote` | Optional, such as "The picture is a drawing with example names." |
| `data` | Each value with its [Signal K path](https://signalk.org/specification/1.8.2/doc/vesselsBranch.html) and unit. Say which way is positive, such as `rad, + = starboard`. List everything the picture shows |
| `layout`, `behavior` | Short sentences. They go straight into the prompt, so write what another person needs to rebuild the screen. Explain every icon and small text in the picture, and everything you can tap or hold |
| `note` | Optional safety note |

## Rules

- **Only your own work**, or work you have permission to share. For other projects, suggest a link in `projects.json`.
- **Check your pictures for private details:** position, boat name, MMSI, Wi-Fi name and network addresses.
- **Say so when a design can send commands** to an autopilot, engine or switch, and describe the risk in `note`.
- **Show missing data clearly.** An old value must never look current.

## Try it on your computer

The page needs a web server; opening `index.html` directly does not work. With Python installed, run this in the catalog
folder and open <http://localhost:8000>:

```
python -m http.server
```

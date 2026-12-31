# Tusok-Tusok sa Kanto

A 2D pixel-art cooking game about running a Filipino street food cart at *uwian* time. Fry the food, add the sauce, and serve everyone before they walk away.

![Start screen](docs/menu.png)

## Play

Download `index.html` and open it in a browser. There is nothing to install or build.

To run it on localhost instead:

```bash
git clone https://github.com/Stobeeney/TusokGame.git
cd TusokGame
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

### On a phone

- **Android:** press PLAY. The game goes full screen and turns sideways by itself.
- **iPhone:** Safari has no full screen button for games. Tap Share, then **Add to Home Screen**, and open the game from its icon to play without the browser bars.

You can hold the phone sideways or upright. If it is upright, the game is drawn turned so it still fills the screen.

## How to play

1. Tap a raw tray to drop food in the kawali.
2. Tap the food when it turns golden. It goes into the selected cup.
3. Tap a sauce jar to pour it on that cup.
4. Tap the dispenser for sago't gulaman.
5. Tap the customer to serve, or drag the cup or drink to them.

Fast service earns bigger tips, and serving in a row builds a combo. Burnt food, wrong orders and walk-aways end the combo.

![A basketball timeout rush in Endless mode](docs/gameplay.png)

### Keyboard

| Key | Action |
|---|---|
| `1` to `4` | Fry fishball, chicken ball, kikiam, kwek-kwek |
| `Space` | Skewer cooked food, or throw away burnt food |
| `A` `S` `D` | Sweet sauce, spicy sauce, suka |
| `F` | Pour gulaman |
| `Z` `X` `C` `V` | Serve customers 1 to 4 |
| `Left` `Right` | Choose a cup |
| `T` | Empty the selected cup |
| `P` or `Esc` | Pause |
| `M` | Mute |

## Game modes

- **Levels:** 12 levels of 90 seconds each, on Easy, Normal or Hard. New food, sauces and events unlock over the first five. Get one star to open the next level.
- **Endless:** every food, sauce and drink is unlocked, and there is no timer. It starts easy and gets harder every 30 seconds, and ends when five customers walk away.

![Level select](docs/levels.png)

## Features

- Seven places: kanto, labas ng school, loob ng court, plaza, palengke, perya and tabing-dagat. Pick one, or leave it on Auto to move every two levels
- Rush events with a warning on the clock: the school bell (*Uwian na!*) and the basketball timeout
- Payday and rainy day twists in later levels
- Five kinds of customers, each with their own idle animation and moods
- Five upgrades: kawali, burner, cups, gulaman dispenser and bell prep
- Full screen, mouse, touch and keyboard support
- Progress saved in your browser

## How it is made

Everything is in one `index.html`, written in plain HTML, CSS and JavaScript with no libraries. The art is drawn in code on a canvas, and the music and sound effects are generated with the Web Audio API.

Numbers for difficulty, prices and timing are in the `CONFIG` block at the top of the script.

Development followed guides from [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills).

## Para kay Cheemky

The little hamster on the cart is Cheemky. He is there in every level. Sleep well, little one.

# Open It UP: Premiere Brasil Reimplementation

An open-source reimplementation of the **Pump It Up: The Premiere** (R6 v4.01, February 2001) engine, in its **Brazilian** edition, made to play the game on modern platforms without the original arcade hardware. It follows Open It UP: 1st, 2nd, 3rd, 3rd SE, The Collection, Perfect Collection and EXTRA Reimplementation, and is built on Perfect Collection's engine, read again from the Premiere's own binary.

> **In development.** The whole machine runs: attract loop and demo, title, the new mode and song carousels, the game, results, the bonus stage and the service menu. There is very little footage of the original to compare with, so expect small differences.

> This repository contains no game files. You need your own copy to play.

> **Web version:** it only works from a web server. Double-clicking `piu.html` will not load the game. See [Web version](#web-version).

## About

Open It UP replicates the behavior of the original binary: game rules, timing, scoring, the life bar, screens, the service menu and game modes. The goal is to behave like the machine, not to reinterpret it. That is why the game runs at a fixed 60 frames per second, at any resolution you want, and why **the original's bugs are kept on purpose** (see [Original bugs kept on purpose](#original-bugs-kept-on-purpose)): they are part of how the machine played.

- **Open source.** All the code in this repository is under the [MIT](LICENSE) license. Anyone can study it, fix it or port it.
- **BYOG: bring your own game.** The engine includes no images, music, charts or code from the original game. The launcher reads a backup of your own copy and extracts the files once, on your own computer. Nothing is uploaded anywhere.
- **100% AI-assisted.** This project was made entirely with the help of artificial intelligence. We aim to make the game available and preserve it, not to produce handcrafted work. Fixes are welcome.
- **Preservation.** We support the preservation and rescue of abandonware. Arcade games depend on hardware that ages and disappears, and this is an attempt to keep this one playable.

### What the Premiere brings

- **97 songs:** songs of the first four games and of Perfect Collection (Beethoven Virus among them, listed as "Virus"), **six international hits** (Oops! I did it again, Bye Bye Bye, I need to Know, Let's get loud, Mambo No.5 and Take on me) and, on this Brazilian disc, **eight Brazilian songs** (A cerca, De Volta ao Planeta, Pensamento, Popozuda Rock'n roll, Rebola na boa, Sempre assim, Uma bomba and Vaqueiro bom demais).
- **New screens.** The modes are a carousel of four big cards (Easy, Hard, Double, Crazy); the songs are a carousel of jackets, with the level of the song in the middle.
- **No Remix.** The Remix lists are still in `STAGE.CFG`, but empty, and no card leads to them.
- **New codes**, of five panels, and speed codes of three: the speed now goes up and down one step at a time (see [Codes](#codes)).
- **Played songs stay.** A song you have played is still in the list for the next stages.
- **MP3 music** on the disc, encrypted. The extractor decrypts it with the key from your own copy of the game; this program does not include it.

## Download and play

Download your version from the **Releases** section of this repository. None of them include game files.

| Version | File | Status |
|---|---|---|
| Windows | `.exe` | New, in testing |
| macOS (Apple Silicon) | `.zip` with the `.app` | New, in testing |
| Web | `.zip` (needs a web server, see [below](#web-version)) | New, in testing |

You will need these files from your own copy:

| File | Purpose | Required? |
|---|---|---|
| The Premiere Brasil's CHD (any file name) | BGAs, steps, sprites, jackets, title pictures, the music and the key to read it | Yes |
| `piu10.u9` | Extra sound effects (grades, coins, menus and more), the same file the O.B.G. uses | No, but those effects will be missing |

To make the CHD from a BIN/CUE backup, use `chdman` (part of MAME's tools, for example from `brew install rom-tools`):

```
chdman createcd -i game.cue -o game.chd
```

The launcher checks the disc's contents, not the file's name. It needs the Brazilian disc (with `TITLE/T701.PNZ`): the Premiere without the Brazilian songs is not accepted.

**Windows.** Put the `.exe` in its own folder and open it. The program is not signed, so Windows may block it: choose **More info > Run anyway**.

**macOS.** Unzip the file, put the `.app` in its own folder and open it. It is not signed by Apple, so macOS will block it the first time: allow it in **System Settings > Privacy & Security > Open Anyway**.

To modify the game or compile it yourself, see [BUILDING.md](BUILDING.md).

### Web version

The web version **needs a web server**. If you double-click `piu.html`, the browser opens it as a local file and blocks the storage the game needs, so it will not load.

1. Unzip `OpenItUPPremiereBrasil-Web.zip` into its own folder.
2. Open a terminal in that folder and start a local server ([Python](https://www.python.org/downloads/) required; on Windows, use `py` if `python3` is not found):

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

3. Open <http://localhost:8000/piu.html> in a recent browser with WebGL 2 (Chrome, Edge, Firefox or Safari). Keep the terminal open while you play; `Ctrl+C` stops the server.

Any other web server works too. To put it online, upload the contents of the `.zip` to a static host served over **HTTPS**. Never upload the game files: each visitor picks their own copy, and it is extracted in their browser.

### Updating and saved data

Download the new version and replace the program. On Windows and macOS, keep the `Data` folder next to it so you don't have to extract again. On the web, reload the page with `Cmd+Shift+R` or `Ctrl+Shift+R`.

| Version | Extracted files | Settings, controls and the machine's settings |
|---|---|---|
| Web | That site's browsing data | That site's browsing data |
| macOS and Windows | `Data` folder, next to the game | `Data/settings.json` and `Data/eeprom.bin` |

On the web, clearing the site's data means extracting again. If macOS or Windows cannot write next to the program, they use `~/Library/Application Support/Open It UP Premiere Brasil` or `%LOCALAPPDATA%\Open It UP Premiere Brasil`. Other versions of Open It UP keep their files apart, so they can live side by side.

## How to play

1. In the launcher, choose the game's CHD (any file name) and, if you have it, `piu10.u9`. You only do this once.
2. Adjust the settings, such as the aspect ratio and screen filter (turn on [AUTO PLAY](#auto-play) if you play without a dance pad), then press **Launch game**. Launching is like turning the machine on: it starts with no credits.
3. Insert coins. By default, 5 coins are 1 credit, and each player pays one credit.
4. Step on the **center** of your pad on the title screen.
5. On the mode carousel, the lower corners turn it; step on the **center twice** to choose the card in the middle, before the 30-second countdown ends.
6. On the song carousel, the lower corners turn it (hold them to keep turning). Step on the center once to mark the song in the middle (its preview plays half a second later) and again to play it. You have 60 seconds.
7. Step on each arrow as it reaches the fixed arrows at the top.

With SHOW HELP on, a how-to-play screen comes before the mode carousel. While nobody plays, the attract loop shows the logo, the intro, the title and a demo song.

A second player can join on either carousel by stepping on their center panel, if there is a credit (not in Double, nor while the Double card is chosen).

### Controls

These are the default keys.

| Panel | Player 1 | Player 2 |
|---|---|---|
| Up-left ↖ | `Q` | `U` |
| Up-right ↗ | `E` | `O` |
| Center ● | `S` | `K` |
| Down-left ↙ | `Z` | `M` |
| Down-right ↘ | `C` | `.` |

| Action | Key |
|---|---|
| Insert coin | `5` or `6` |
| Service menu: open and move (TEST) | `F2` |
| Service menu: select (SERVICE) | `F3` |
| CLEAR button | `F4` |
| Back to the launcher (turns the machine off) | `Esc` |
| Close the game | `Cmd+Q` on macOS, `Alt+F4` on Windows |

On some Macs the `F` keys need `Fn`. Game keys do not work in the launcher. Outside the service menu, SERVICE also counts as a coin. CLEAR empties the coins, and during a song it leaves the song.

To change them, open **Additional settings > Map controls** in the launcher. Click a panel, coin or service button, press the key you want, and press **Save** when you are done. A key cannot be used for two things. **Reset** restores the defaults, and `Esc` cancels. `Esc` cannot be assigned.

### Audio calibration

If the music feels out of step with the arrows, open **Additional settings > Calibrate audio** in the launcher. Listen to the beat, press any key on each one 20 times, and press **Save**. The arrows then wait for what you actually hear. It does not change the game's rules or timing windows. Calibrate again if you change speakers or headphones. **Set to 0** turns it off.

### Adaptive aspect ratio

**Adaptive (fills the screen)** in **Aspect ratio** stretches the game to the whole window, or the whole screen in fullscreen, whatever its shape: 16:10 like many Macs, 21:9, or a window you resized. **Original (4:3)** keeps the shape of the arcade monitor and **Widescreen (16:9)** stretches it to 16:9. Adaptive is not part of the original game.

### CRT Filter

**Screen filter** lets you play as if on an arcade monitor. **CRT Filter** works with every aspect ratio. **CRT Filter (Bezel)** is only offered with **Widescreen (16:9)**: the game keeps its 4:3 shape inside a 16:9 bezel. Both have soft scanlines on the game's 480 lines, the fine grid of a tube and a little glow around bright things. The game is still drawn at your screen's resolution, so nothing gets blurry. They only change how it looks, not the game, and they are not part of the original game.

The bezel is `Data/crt/bezel.png`, next to the game; it is written there the first time you use **CRT Filter (Bezel)**. To use another one, replace that file with a PNG of any size whose middle is see-through: the game puts the picture in the see-through window, and the frame's shadow falls on its edges. If the file cannot be read, the game goes back to the one it carries. The web version uses `bezel.png` next to `piu.html`.

### AUTO PLAY

To follow the songs without a dance pad, turn on **AUTO PLAY (every arrow PERFECT)** in **Additional settings**. The machine steps every arrow on its exact time and judges it PERFECT; your own steps still light the pads but do not count. It works in every mode, with one or two players.

Songs played with AUTO PLAY count like any other: the score and the grade show them, and they can earn the [bonus stage](#bonus-stage). It is saved with the other settings, so remember to turn it off when you want to play for real. It is not part of the original game and does not change the demo.

### Anti screen burn

The original draws the life bar, its low-life warning and the DEMO sign on every other frame, so they flicker 30 times a second (on a CRT they looked half bright). Shown for a long time, that flicker can leave marks on some modern screens. Turn on **Anti screen burn (no flicker)** in **Additional settings** and they stay on screen without flickering, at the brightness the flicker gives to the eye. It only changes how they look, not the game, and it is not part of the original game.

### Family Festival date

The picture before stage 2 depends on the machine's date (see [Loading pictures and the date](#loading-pictures-and-the-date)). Turn on **Family Festival date (27 Dec 2000)** in **Additional settings** and the machine runs on the day of the Pump It Up Family Festival, so LOAD1 shows before every stage 2 without touching the service menu. Your computer's clock is not changed. It is not part of the original game.

### Life and grades

PERFECT and GREAT raise the life bar and keep the combo; GOOD breaks the combo; BAD and MISS break it and take life, a MISS much more. The life bar beats with the song. STAGE BREAK sets from which stage the life bar can run out mid-song and end the game; with the default setting it cannot happen on stage 1.

Each song ends with a rating from your PERFECT, GREAT, GOOD, BAD and MISS, plus your best combo (how it is counted is [below](#bonus-stage)). **DANCE GRADE** shows your grade over your totals, and the announcer says the better grade of the two players.

| Grade | Rating |
|---|---|
| The best | 1.0 or more, with no MISS |
| Second | 0.9 or more |
| Third | 0.8 or more |
| Fourth | 0.7 or more |
| Fifth | 0.6 or more |
| Failed | below 0.6: the game ends |

## Game modes

| Card | Mode | Players | Stages |
|---|---|---|---|
| 1st | Easy | 1 or 2 | 3, and a bonus stage |
| 2nd | Hard | 1 or 2 | 3, and a bonus stage |
| 3rd | Double (1 player) or Battle (2 players) | 1 / 2 | Double 3 and a bonus stage; Battle 3 |
| 4th | Crazy | 1 or 2 | 3, and a bonus stage |

- **Choosing a mode.** The carousel opens on Easy and turns both ways. Step on the center to mark the card in the middle, and again to choose it. When the 30 seconds run out, the card in the middle is chosen (Easy if nothing was stepped).
- **Choosing a song.** Each mode has its own list (Easy 75 songs, Hard 79, Double 81, Crazy 37); Battle plays Hard's. The carousel goes round both ways. When the 60 seconds run out, the song in the middle is played.
- **Double.** One player uses both pads, with 10 panels. While the Double card is chosen, a second player cannot join.
- **Battle.** Both players dance Hard's songs, three stages. When a combo of 15 or more breaks, the rival gets an effect for a while (speed, VANISH, shuffled arrows or APPEAR). A bar shows who is ahead. Then the results show who won; there, the seven digits under each player are their rating × 100,000, not their score.
- **Crazy.** The hardest steps of 37 songs. With two players both play the Crazy steps.

### Bonus stage

Nothing is kept between games: everything depends on how you play during the same credit. With two players, the better rating counts.

- **Easy, Hard and Crazy.** A rating of 0.9 or more on the three stages.
- **Double.** 1.0 or more on stage 1 (practically perfect), and 0.9 or more on stages 2 and 3.
- **A perfect game.** A game with no GOOD, BAD or MISS skips the GAME OVER screen and goes back to the attract loop (see [Secrets and curiosities](#secrets-and-curiosities)).

The rating is your PERFECT count plus 0.9 of each GREAT, 0.6 of each GOOD, minus 0.5 of each BAD and 1 of each MISS, plus 0.03 of your best combo, all divided by the number of rows. 0.9 and 0.8 are the second and third best grades.

At 150 BPM a PERFECT is about ±47 ms, a GREAT ±80 ms and a GOOD ±120 ms, as in Perfect Collection. Calibrate the audio from the launcher if every step feels early or late.

### Loading pictures and the date

Before stage 2, stage 3 and the bonus stage the game shows a picture while it loads: `LOAD1` before stage 2, `LOAD2` before stage 3 and `LOAD3` before the bonus stage. From the 28th of December 2000 on, the machine shows `LOAD4` before stage 2 instead of `LOAD1`, as The Collection and Perfect Collection did with the Pump It Up Family Festival of 27 December 2000.

The Premiere came out in February 2001, so a machine with its factory date always showed `LOAD4`. `LOAD1` only showed if the operator set a date in the service menu's **DATE** page, which only allows November and December 2000: any date saved there puts the machine back in 2000, and until the 27th of December it shows `LOAD1`.

The machine reads the date from its clock. On a computer of today that is always after the festival. There are two ways to see `LOAD1`:

- Turn on [Family Festival date](#family-festival-date) in the launcher.
- Or open the service menu, choose **DATE**, set a day of November or December 2000 and **SAVE AND EXIT** (the page only allows the year 2000 and those two months, as on the original). The date moves on with the computer's clock and is kept with the other settings. Your computer's clock is not changed; **DEFAULT SETTING** and **SAVE AND EXIT** go back to today.

The original keeps each picture on screen while it reads the next list from the CD, then shows half a second of black before the song carousel. Loading here takes no time, so the port holds these pictures for 4 seconds, an estimate of that loading. Before the first song there is no picture: the last frame of the mode's animation stays about 2 seconds.

### Event mode

Turn it on from the service menu: GAME OPTION, set GAME MODE to EVENT, then SAVE AND EXIT.

- Credits are not needed.
- Each game is **one song**, chosen as usual. With two players the third card is Battle. After the grade, it goes back to the start.
- Nobody fails a song. The score is a grade from 0 to 500, out of every arrow of the song.
- With two players, both get player 1's steps.

### Free play

In COIN OPTION, set COIN SETTING to **FREE**, then SAVE AND EXIT. Nobody needs a credit, and coins are not counted.

## Service menu

Press `F2` at any time to open it. Every page draws and answers as Perfect Collection's (checked against the original program in an emulator).

| Option | Values | Default |
|---|---|---|
| GAME MODE | Normal, Event | Normal |
| LEVEL | 1.Easy, 2.Normal, 3.Hard | 2.Normal |
| STAGE BREAK | Off, 1 to 4 Stage | 2 Stage |
| LANGUAGE | English, Chinese (the original asks for a Chinese carousel that this disc does not have; the port changes nothing) | English |
| DEMO SOUND | Off, On (music in the attract loop) | Off |
| SHOW HELP | Off, On (the how-to-play screen) | Off |
| COIN SETTING (in COIN OPTION) | Free, or 1 to 10 coins per credit | 5 |
| DATE | Year 2000, November or December, the day | The computer's date |

DATE moves the machine's date without touching your computer's clock (see [Loading pictures and the date](#loading-pictures-and-the-date)). The footer shows `PUMP IT UP (R6/v4.01)` and `Feb 22 2001`. The main page shows `Lock OK` and `Err`, the count of its checks of the sound board's lock; the port has no board, so they are always OK.

**DEFAULT SETTING** puts the game options back to their defaults. Use **SAVE AND EXIT** to save. Settings persist after closing the game. Credits are lost when the machine is turned off, as on the original. The service menu also has I/O TEST, EEPROM TEST, SCREEN TEST and SOUND TEST (AUDIO #01 to #48 and every effect; only #01 to #03 exist on this disc, the rest is silence).

The original machine also lights the cabinet lamps; that is not reproduced.

## Codes

Enter them by stepping on the panels on either carousel. The keys shown are the defaults. Each player has their own, and they do not work in Battle. Entering a code again turns it off. The program remembers each player's last five panels and their last three.

The panels also play on those screens: the lower corners turn the carousel and the center marks the card in the middle. Stepping on the center twice in a row without turning the carousel in between chooses it, so if a code ends on the center and the next one does too, turn the carousel between them.

| Code | Sequence | P1 keys | P2 keys | Effect |
|---|---|---|---|---|
| Speed up | ↖ ↖ ↖ | `Q Q Q` | `U U U` | 1 → 2 → 4 → 8 → random speed → 1. |
| Speed down | ↗ ↗ ↗ | `E E E` | `O O O` | 8 → 4 → 2 → 1 → random speed, and from random speed to 4 (see [bugs](#original-bugs-kept-on-purpose)). |
| Vanish | ↖ ↖ ↗ ↗ ● | `Q Q E E S` | `U U O O K` | Arrows disappear before reaching the top. |
| Appear | ↙ ● ↘ ● ↙ | `Z S C S Z` | `M K . K M` | Arrows appear only near the top. |
| Mirror | ↖ ↙ ↗ ↘ ● | `Q Z E C S` | `U M O . K` | Each corner swaps with the opposite one. |
| Random | ↖ ↙ ↘ ↗ ● | `Q Z C E S` | `U M . O K` | Each row's arrows fall on random panels. |
| No arrows | ↖ ↗ ● ↖ ↗ | `Q E S Q E` | `U O K U O` | The arrows are not drawn, but they still count. |
| Copy | ↖ ↗ ↖ ↗ ● | `Q E Q E S` | `U O U O K` | With two players, P2 gets P1's arrows. |
| Reverse copy | ↗ ↖ ↗ ↖ ● | `E Q E Q S` | `O U O U K` | With two players, P2 gets P1's arrows mirrored. |
| Double mirror | ↙ ↖ ↗ ↘ ● | `Z Q E C S` | `M U O . K` | Double only: every arrow also appears on its mirror panel. |
| Clear all | ↙ ↘ ↙ ↘ ↙ | `Z C Z C Z` | `M . M . M` | Removes all of that player's codes. |

- **New codes.** Perfect Collection and the SE used sequences of eight panels and one code per speed; the Premiere uses five panels, and the speed goes up or down one step at a time. The Remix Double and Remix Crazy codes are gone with the Remix lists.
- Every panel stepped on the carousels plays a sound, even on the pad of a player who has not joined; a code that changes something plays another.
- While an upper corner is held, the carousel lights up a mark on its side.
- **The icons.** Each player's active codes show as icons down their side of the screen, at the same places as in Perfect Collection, so on the Premiere's new screens they sit over the left card and the "1P PLAYER" sign. Appear shows the icon drawn "Vanish × Random", as in Perfect Collection; Copy and Reverse copy show SYNC and COUPLE; Double mirror has no icon.

## Secrets and curiosities

All of these come from the original program; the port keeps them as they were.

- **Battle's background has a misnamed frame.** `BB.SPR`, the animated background behind Battle, lists seven frames, but the disc names the last one `BB067.TGA` instead of `BB06.TGA`. The game skips a frame it cannot find, so the background loops through six.
- **A Battle screen nobody sees.** The program has a whole other song screen for Battle: four random jackets, its own loading pictures (`MEZ` to `MCZ`, `C1`…) and an error message, `sel_music_init() - ErrMode`, for any other mode. No screen leads to it.
- **A hidden show.** The program can play `84.DAT` with track 84 for about 30 seconds, or until START, and then go back to the title with everything reset. Nothing starts it, and track 84 is not on the disc.
- **Empty Remix.** `STAGE.CFG` still has the Remix, Remix Double and Remix Crazy lists, empty, and the `MENU` list of Perfect Collection's mode bars, never shown. The program even stops reading `STAGE.CFG`'s sections one early, so `MENU` gets no songs at all. Battle plays Hard's list.
- **Played songs come back.** Perfect Collection took a played song out of the list until the credit ended. The Premiere still clears that mark at the first stage, but never sets it, so every song stays.
- **The speed carries over.** The arrows' speed changes little by little, and it only goes back to normal when the machine is turned on, when the game ends and on the first stage's mode screen. A song played after one with random speed starts at the speed the last one ended with.
- **Old songs, old paths.** The remixes of the 1st and the 2nd are gone, but the program still sends them to `BGA\116.DAT`, which is not on the disc. Its table of jackets still has entries for songs this disc dropped, and `CD10`, `CD17` and `mv_left` are not on the disc.
- **A Chinese screen that isn't there.** With LANGUAGE on CHINESE, the program looks for `=bga\099.DAT`, a Chinese version of the carousels that this disc does not have.
- **Names nobody sees.** `STAGE.CFG` lists "Rebola na boa" as "rbola na boa", and Tashannie's "Don't bother me" (song 312, whose title picture says so) as "Advice". Song titles are never drawn, so nobody saw them.
- **Two players, two dances.** Many two-player charts of songs from the 1st, the 2nd and the 3rd give each player different steps: in some rows only one of them gets the arrow, as a call and answer. Don't bother me on Easy is one, with 28 of its 108 rows split that way. The songs of the SE and later give both players the same steps. The Copy code gives player 2 player 1's steps.
- **A perfect game skips GAME OVER.** If nobody gets a GOOD, BAD or MISS in the whole game, the machine goes straight back to the attract loop. It takes **two players**: the pad of a player who did not join counts every arrow as missed. The demo's songs count too.
- **The music keeps playing.** The song is not stopped when it ends, so the rest of the track plays over DANCE GRADE until the next screen.
- **Leftovers on the disc.** `98.DAT` (The Collection's mode screens) and `091`-`096.DAT` (Perfect Collection's list backgrounds) are still on the disc but never loaded. `99.DAT` is loaded for its five mode cards, but its own animation is never drawn. The SOUND TEST lists 48 tracks of which only the first three exist.
- **A developer command.** The program's command line gained `idle`, which switches the attract loop for an "idle..." text.
- **Version 4.01.** The title screen shows "401", and the program is dated 22 February 2001.

### Original bugs kept on purpose

These look like mistakes of the original program, not choices. Open It UP keeps them, because fixing them would give a different experience from the machine's.

| Bug | What happens | Why |
|---|---|---|
| Speed down from random goes to 4 | ↗ ↗ ↗ with random speed gives 4, not 8. | The program sets speed 8 and then reads it back as the speed before, so it lowers it once more. |
| A stray card | Turning the mode carousel to the right from Easy, the faint left-most card shows a piece of the levels' texture (once a song list has loaded it). | The card's place is wrapped only once and reads the word just before the table of mode cards. |
| A perfect game needs two players | Playing alone, a game with no mistakes still shows GAME OVER. | The game counts the mistakes of both sides of the pad without checking who joined, so the empty side misses all its arrows. |
| The demo spoils a perfect game | After a demo song, the next game cannot skip GAME OVER, however well it is played. | The same count includes the demo's steps, and it only goes back to zero at a GAME OVER. |
| The song plays on | The end of the track plays over DANCE GRADE. | Nothing stops the music when the steps end. |

## Disclaimer

This is a fan project with no affiliation with Andamiro or the Pump It Up rights holders. Trademarks and game content belong to their respective owners. Only use files obtained from a legal backup of your own copy.

## Thanks

The setup screens use the [Inter](https://github.com/rsms/inter) typeface, under the [SIL Open Font License](assets/fonts/OFL-Inter.txt).

To the whole Pump It Up community: to everyone who has kept the machines alive, documented the game and kept dancing for more than 25 years. This is for you. We hope you enjoy it.

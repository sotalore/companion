# SotA Lore companion

A desktop app (Linux, and Windows) that runs beside *Shroud of the Avatar* and connects the game to
[sotalore.com](https://www.sotalore.com). Built with [Tauri](https://tauri.app): a Rust core with a web UI.

Roadmap (tracked in sotalore/hq#3):

1. Upload the `sl-admin` plugin's export files to the site as they appear.
2. Check the plugin's all-skills export against the site and say what changed.
3. Upload screenshots to the gallery of the scene they were taken in.
4. Record and transcribe spoken notes while playing, labelled by scene, for an agent to turn into scene narratives.

How this repo works with the others: https://github.com/sotalore/hq.

## The window

The companion is an ordinary window with a taskbar button (no tray icon): keep it on another monitor, or
minimize it. Closing it quits the app. It reopens where it was, at the same size.

- **The status strip** at the top shows the scene you're in, the connection to the site, and "● Recording" while
  the talk key is held.
- **Tabs:** Screenshots, Notes, Skills, Exports (the files and the upload activity) and Settings (token, folders,
  talk key, Whisper model). Each tab's badge says what waits on you there, and Settings gets a `!` when something
  keeps a feature from working. The tab you used last opens next time.
- **The title**, also on the taskbar button, sums up what waits: "Companion: 2 screenshots, 3 notes, skills".
  Nothing in game ever brings the window forward or flashes the taskbar.

## Phase 1: the export uploader

The app watches the game's `Lua/` folder. When `sl-admin` writes an export, the app reads its `type` and uploads
`recipes`, `items` and `finds` files to the site (`POST /api/v1/recipe_imports`, `/item_catalog_imports`,
`/finds_imports`, per `docs/api.md` in sotalore/sotalore). Other types (`gameSkills`, `skills`) are never sent.
Each upload's result and its review link show in the window's Exports tab.

- **Token:** make an AI account at ADM → AI Access with a token that has the `upload` scope, and paste it in.
  It's kept in the system's keyring (GNOME Keyring on Linux, Credential Manager on Windows) as
  `sotalore-companion`, one per site URL, never in a settings file.
- **What gets sent:** only files written while the app runs (and auto upload is on), and only if those exact
  bytes weren't uploaded before. Files already in the folder are listed with an **Upload** button.
- **Retries:** network errors and 5xx are retried 5 times over about a minute; a 4xx is shown and not retried.
- On Linux, settings live in `~/.config/com.sotalore.companion/settings.json`, and the upload history in
  `~/.local/share/com.sotalore.companion/uploads.json`. On Windows both are in `%APPDATA%\com.sotalore.companion\`.

### Build and run

Needs Rust and Node, and on Linux (Pop!_OS, Ubuntu) these packages: `libwebkit2gtk-4.1-dev`, `libgtk-3-dev`,
`libasound2-dev`, `libdbus-1-dev`, `libssl-dev`, `libclang-dev`, `clang` and `cmake`.

```sh
npm install
npm run dev                     # run it from source (debug build)
npx tauri build --no-bundle     # src-tauri/target/release/sotalore-companion
npx tauri build                 # the same, and a .deb in src-tauri/target/release/bundle/deb/
cd src-tauri && cargo test      # unit tests; one uses the system's real keyring
```

On Windows it needs the MSVC Rust, the Visual Studio C++ build tools and WebView2, and each Cargo command needs
the settings in `.cargo/windows.toml`: `cargo test --config .cargo/windows.toml`, or
`npx tauri build --no-bundle -- --config .cargo/windows.toml`. The Windows build hasn't been tried since the move
to Linux.

### Trying it without the site

`npm run fake-api` starts a stand-in API on `http://localhost:4567` (token `slt_fake`) that answers like the
real one: `201` for a new file, `200` for a repeat, `422` for a wrong type. `FAIL_FIRST=2` makes the first two
uploads fail with `503`, so you can watch the retries, and `SCOPES=read` gives a token without `upload`. In the
app, set the site to `http://localhost:4567` and paste `slt_fake`.

To keep a test run away from your own settings, give it another identifier, which gives it its own folders:
`npm run dev -- --config '{"identifier":"com.sotalore.companion.test"}'`. It starts with the default settings (the
real site and the game's own folders), so write `~/.config/com.sotalore.companion.test/settings.json` first.

## Phase 2: is the site's skill list in step with the game?

When `sl-admin` writes `sotalore-game-skills.json` (`/sladmin gameskills`), the app compares it with the site's
skills (`GET /api/v1/skills`, scope `read`) and shows what differs, matching skills on the game's `id` (a game
`key` can change). It also checks on start, when the token changes, and from the Skills section's Check button.
It reports in the terms of `rails skills:sync`, which is what brings the site in step:

- **New in the game:** sync would add them. **Changed** (name, game key or XP factor): sync would update them.
- **Moved school or category:** sync only reports these, since a skill's site key names its school. The game's
  school names are mapped to the site's first (`game_schools`: Polearms is `polearm`, Moon is `lunar`).
- **Gone from the game:** sync would remove them. **On the site with no game id:** not linked to any game skill.

Nothing is sent: updating the site is an app change. **Copy issue text** gives Markdown for an issue in
sotalore/sotalore. The fake API's `GET /skills` builds the site's list from a game-skills file (`SKILLS_FILE`, by
default the regular client's) and puts six skills out of step on purpose; `SKILLS_DRIFT=0` keeps it in step.

## Phase 3: screenshots to the scene's gallery

The app watches the game's screenshot folder (`Pictures/SotA` for the regular client, `Pictures/SotA/DEV` for the
QA client, which isn't confirmed on Linux; a setting). The game makes the folder with its first screenshot, so the
app waits for a folder that isn't there yet (the `Lua/` folder too). When a new screenshot appears (F11 in game; F10
hides the interface first), the app:

1. waits until the image is completely written;
2. takes its time from the file itself, and finds the scene the player was in then. `sl-admin` 0.16.0 and later
   write `sotalore-current-scene.json` to the `Lua/` folder on every scene change, and the app records each change
   as it happens (sladmin's `EXPORT-FORMAT.md`, "The current scene"). A screenshot taken while loading or logged
   out belongs to no scene;
3. looks that scene up on the site by its game name (`GET /api/v1/scenes?game_name=`);
4. lists the screenshot in the window, with a thumbnail and the scene it would go to. **Nothing is sent until you
   press Send**, because a sent screenshot goes live in the gallery at once. You can choose another scene by name,
   or Skip. Skipping never touches the file.

The window's title (and so its taskbar button) says how many screenshots are waiting; the window never pops up
over the game. Waiting screenshots are kept across restarts (`screenshots.json` in the app's data folder).

- **Token scopes:** `upload` for exports, `read` to find scenes, and `images` to send screenshots. A token can't
  gain a scope, so make a new one with all three and paste it in: it replaces the saved one. The window says which
  scope is missing.
- Match the clients: the Lua folder and the screenshot folder should be the same client's (the window warns
  if they look different).
- The fake API (`npm run fake-api`) has three scenes: Owl's Head (`OwlsHead_01`), Novia (`Novia`), and West
  Ravenswood with no game name. `SCOPES=upload,images` makes a token without `read`.

## Phase 4: spoken notes

Hold the **talk key** (F9 by default; a setting) and say something about the scene you're in. While you hold the
key, the app records from the system's default microphone. It opens the mic only then, and the window's title starts
with "● Recording". When you let go, it saves the note as a WAV file in the app's data folder (`notes/`) and labels it with the
scene you were in when you pressed the key, the same way screenshots are matched. A note recorded while loading
or logged out belongs to no scene, so choose one by name. Taps shorter than half a second are dropped. **The
recordings never leave this PC.**

- The talk key is registered with the system, so it works while the game has focus. On Windows
  (`RegisterHotKey`) it works in any other app too. On merry (Wayland) it works **only** while the game has focus,
  not in other apps or the companion itself: it's registered through X11, which fits the game being an X11
  window. If the game's client ever becomes a native Wayland window, the key could stop working.
- While the companion runs, the game no longer receives that key, so pick one the game doesn't use. Key names:
  `F9`, `Ctrl+F9`, `Numpad0`, `ScrollLock`, and so on.
- Each note can be played back, given another scene, or deleted (which deletes its recording too).
- **Transcribe** runs every untranscribed note through Whisper in one batch, at low priority on half the CPU's
  cores. It runs only when you press the button, never on its own. Read each transcript through and correct it in
  the window.
- **Upload** sends one note's text (never its audio) to its scene's private notes on the site
  (`POST /api/v1/scenes/:id/notes`, scope `notes`), with when it was recorded, its length and the Whisper model.
  Only root sees notes on the site. Nothing is uploaded unless you press the button. Once a note is uploaded, its
  text and scene are locked. Each note has its own `client_id`, made when it's recorded and sent on every try, so
  a retry never adds it twice: the site answers a repeat with the note it has. Network errors and 5xx are retried;
  a `409` (the site has that `client_id` with other text or another scene) is shown and not retried.
- **The token** needs `notes` as well as `upload`, `read` and `images`. The fake API (`npm run fake-api`) takes
  notes too, and prints only their length, never their text.
- Whisper (whisper.cpp, through `whisper-rs`) runs on the CPU. On peregrin, `small.en` takes about 3.5 s a note,
  most of it a fixed cost per note. Whisper is also told the game's name and the note's scene, which helps it
  spell names.
- Building Whisper (the `whisper` feature, on by default) needs libclang and CMake. On Windows those are
  `winget install LLVM.LLVM` and the VS Build Tools' "C++ CMake tools"; `src-tauri/.cargo/windows.toml` says where
  they are on peregrin, and sets whisper.cpp's optimization flags, which that build would otherwise drop (it then
  runs about 4 times slower). Linux needs no flags. If the flags change, run `cargo clean -p whisper-rs-sys` to rebuild it. `--no-default-features` builds without
  Whisper: notes are recorded but can't be transcribed.
- You also need a model file. `ggml-small.en.bin` (466 MB) is from the whisper.cpp models on Hugging Face
  (`huggingface.co/ggerganov/whisper.cpp`). Set its full path under Settings → "Whisper model file".

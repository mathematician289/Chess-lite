# Chess Lite Android project

A light, minimal Android chess app with:
- Local Player vs Player
- Player vs Stockfish 19 (real WASM engine, offline after install)
- 8 approximate strength settings
- Legal chess rules through chess.js: castling, en passant, promotion, check/checkmate, stalemate
- Undo, restart, move list, board flip

## Important: this is a source project, not a compiled APK
This project is configured to build a debug APK in GitHub Actions, so you do not need Android Studio or a PC. You will need access to a GitHub account and a browser to upload this ZIP as a repository and download the generated APK from the Actions run. The workflow is included at `.github/workflows/build-apk.yml`.

## Build the APK using GitHub Actions
1. Extract this ZIP.
2. Create a new empty GitHub repository.
3. Upload the contents of this folder to the repository (not the ZIP file itself).
4. Open the repository's **Actions** tab and enable Actions if prompted.
5. The workflow named **Build Chess Lite APK** starts on push. If it does not, open it and choose **Run workflow**.
6. Wait for the green check mark, open the completed workflow run, and download the `Chess-Lite-debug-apk` artifact.
7. Extract the artifact ZIP. It contains `app-debug.apk`. Install it on your Android phone.

The workflow builds the web UI, copies the real Stockfish.js engine and matching WASM file into Android assets, then builds the APK.

## Engine details
- Stockfish.js 19.0.2, lite single-threaded WebAssembly edition.
- Engine is loaded locally from the app assets. No internet is required for chess play after installation.
- Levels 1-8 map to Stockfish's `Skill Level` option and search depth. They are approximate playing-strength settings, not official Elo ratings.
- The lite engine is about 1.7 MB for its JS + WASM pair. It is much smaller than the full engine.
- Engine starts only when you choose **vs Stockfish**.

## Licensing
Stockfish.js is GPL-3.0. Its license text is included in `licenses/Stockfish-GPL-3.0.txt`. This project includes the corresponding upstream source reference and npm package version in `THIRD_PARTY_NOTICES.md`. If you redistribute the APK, keep the GPL notice and provide the exact corresponding source for the Stockfish build as required by GPLv3.

## Notes
- The Android shell uses AndroidX WebKit's `WebViewAssetLoader` to serve app assets on a local HTTPS-style origin, allowing the local Worker and WASM files to load.
- No permissions or network access are requested by the app.
- For best performance, use the phone's default browser/WebView updates and close other heavy apps while playing.

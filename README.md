# QuizMode Desktop

A Windows desktop app for https://saurishmonga.com/quizmode, with its own loader screen and icon.

## Files to hand out (in `dist/`)

| File | What it does | Admin needed? |
|---|---|---|
| `QuizMode-Setup-1.1.0.exe` | One-click installer. Installs for the signed-in user into `%LOCALAPPDATA%\Programs\quizmode-desktop`, adds Desktop and Start Menu shortcuts, then opens the app. Installing over an older version upgrades it. | No |
| `QuizMode-Portable-1.1.0.exe` | Single exe that runs without installing. Works from a USB stick or a shared network folder. | No |

Both exes request `asInvoker`, so Windows shows no admin (UAC) prompt.

### Lab rollout
- **Each student account:** run `QuizMode-Setup-1.1.0.exe` once. Use the silent switch if you want: `QuizMode-Setup-1.1.0.exe /S`
- **Shared or locked-down PCs:** put `QuizMode-Portable-1.1.0.exe` on a shared drive and let students double-click it. The installed version starts faster.
- The first launch may show SmartScreen's "Windows protected your PC" warning because the exe isn't code-signed. Click **More info → Run anyway**. A code-signing certificate removes this warning.

## The loader
On some PCs, especially ones with heavy antivirus, Electron (the browser engine inside the app) takes 5–10 seconds before it can draw anything. So the loader is a separate tiny native Windows program, `splash/Splash.cs`, that draws itself without Electron:

- The Desktop and Start Menu shortcuts open the loader (`resources\splash\QuizModeSplash.exe`). It appears in under half a second, then starts `QuizMode.exe` in the background.
- When the site has drawn, the app tells the loader over a named pipe. The loader fills its bar and fades out, revealing the site.
- If `QuizMode.exe` is started directly (a taskbar pin, or the portable exe), the app starts the loader itself. That's a bit later, because Windows has to launch Electron first.
- The loader is built with the C# compiler that ships with Windows (.NET Framework 4.8), so it needs nothing extra on lab PCs.
- `src/loader.html` is a fallback that is used only if the native loader can't run.

## In the app
- Students stay signed in for 30 days between launches (`KEEP_SIGNED_IN_DAYS` in `src/main.js`). On a lab PC where everyone uses the same Windows account, students should click **Sign out** when they finish, or the next student opens the app already signed in as them.
- With no internet, the app shows a friendly "Can't reach QuizMode" page and reconnects automatically.
- Links to other websites open in the normal browser.
- Keys: `F5` reload · `F11` fullscreen · `Alt+←/→` back/forward · `Ctrl +/-/0` zoom.
- Only one copy of the app can run at a time.

## Developing
```
npm install
npm start          # run the app
npm run icons      # re-render icons from build/icon.svg
npm run splash     # rebuild the native loader (splash/Splash.cs)
npm run dist       # icons + loader + installer and portable exe into dist/
```
To change the site URL, edit `START_URL` in `src/main.js`. The icon source is `build/icon.svg`.

Don't add the `in-process-gpu` Chromium switch: it turns the windows blank white.

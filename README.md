# S&P 500 Gyvas Terminalas — paruoštas paketas

Viduje jau yra viskas, ko reikia įdiegimui:
- `index.html`, `manifest.json`, `sw.js`, `icons/` — paruošta PWA (programėlė telefone).
- `capacitor-android/capacitor.config.json` — šablonas Android `.apk` surinkimui.

## Greičiausias įdiegimas į telefoną (be kompiuterio)
1. Įkelk šio ZIP turinį į **Netlify Drop** (app.netlify.com/drop) arba **Vercel** / **GitHub Pages**, kad gautum `https://` nuorodą.
2. Atidaryk nuorodą telefone:
   - **Android (Chrome):** meniu `⋮` -> **Add to Home screen** / **Install app**.
   - **iPhone (Safari):** **Share** -> **Add to Home Screen**.

## Jei reikia `.apk` failo (kompiuteryje)
1. Įrašyk `capacitor.config.json` savo `https://` nuorodą.
2. Paleisk `npx cap add android` ir sukompiliuok APK per Android Studio.

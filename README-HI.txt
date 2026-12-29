SENSEX AI TRADER — Android-ready PWA package

इस ZIP में:
- index.html, style.css, app.js: ऐप का मुख्य कोड
- manifest.webmanifest और icon files: Android Home Screen install support
- sw.js: offline cache support

ANDROID में INSTALL:
1. ZIP को extract करें।
2. सभी फाइलों को किसी HTTPS static hosting पर एक ही folder में upload करें
   (उदाहरण: GitHub Pages, Netlify या अपनी hosting)।
3. वेबसाइट का URL Android Chrome में खोलें।
4. Chrome के ⋮ menu में "Install app" या "Add to Home screen" चुनें।
5. ऐप Home Screen पर खुल जाएगा।

ध्यान दें:
- यह installable PWA है, signed APK नहीं।
- Live market data default रूप से connected नहीं है। Authorized broker/data-provider API आवश्यक है।
- AI score वास्तव में transparent rule-based score है, ML prediction नहीं।
- ऐप order place नहीं करता। सभी inputs और risk स्वयं verify करें।
- Data उसी browser/device के local storage में रहता है। समय-समय पर JSON backup export करें।
- API key इस prototype में browser local storage में रखी जा सकती है; production में backend proxy और secure key storage उपयोग करें।

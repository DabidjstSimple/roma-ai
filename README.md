# Roma AI

A mobile-friendly ChatGPT-style chatbot powered by TurboRouter. The browser never receives your API key. A Cloudflare Pages Function proxies requests.

## Deploy
1. Import this repository into Cloudflare Pages.
2. Use the repository root as the project root. No build command is required. Set the build output directory to `/` or leave it empty if supported by the dashboard.
3. In Cloudflare Pages, open Settings, Variables and Secrets. Add encrypted secret `TURBOROUTER_API_KEY` with your newly generated TurboRouter key.
4. Add `TURBOROUTER_BASE_URL` as `https://turborouter.net/v1` only if TurboRouter confirms this is the correct API base URL.
5. Add `TURBOROUTER_MODEL` with a model ID supported by your TurboRouter account. The default in code is `claude-fable-5`.
6. Redeploy.

## Install on Android
Open your deployed site in Chrome, tap the three-dot menu, then Install app or Add to Home screen.

## Security
Never place API keys in `app.js`, HTML, or public repository files. Rotate any key shared in chat or committed to GitHub.

## Notes
This is an installable PWA, not a compiled APK. The app needs an internet connection for AI replies. Confirm TurboRouter's base URL and model ID with its current documentation before deployment.
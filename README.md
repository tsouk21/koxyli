# Κοστολόγιο

Recipe costing and supplier orders. Plain HTML/JS with no build step or dependencies; the whole app is `index.html`.

- **Run locally:** double-click `index.html`, or run `python3 -m http.server` here and open http://localhost:8000
- **Online:** https://tsouk21.github.io/koxyli/ is served from the `gh-pages` branch. Work on `main`, then publish with `git push origin main main:gh-pages`
- **Data** is kept in the browser of each device (localStorage), so the app works offline.
- **Sync** between devices is optional and uses Firebase (Firestore + email login). It is off until `CLOUD` in `index.html` has a project ID and web API key; both only identify the project. Access is controlled by the login and `firestore.rules`, which must be published in the Firebase console.

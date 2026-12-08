# Megállapítások

- Egyetlen commit van a main ágon (`9bd9b73`, „Irányítópult GitHub Pages-re…”), lezárt PR nincs. A teljes alkalmazás egyetlen kb. 2900 soros `index.html`.
- Az app eredetileg claude.ai artifactként futott (`window.claude.use("db" | "user" | "downloads")`). A GitHub-adapter (`index.html:855-980`) ezt az API-t utánozza: Firestore-szerű `collection().doc().set()` és `onSnapshot`, a háttérben egyetlen `data.json` írásával és olvasásával.
- Mentés: 450 ms-os késleltetéssel összevont PUT a teljes `data.json`-ra, `sha` alapú ütközéskezeléssel (409/422 → újratöltés, majd a függő módosítások újrajátszása, legfeljebb 4 próbálkozás). Szinkron 20 mp-es lekérdezéssel (poll) és láthatóságváltáskor.
- A `presence` (ki van online) GitHub módban ki van kapcsolva (`LOCAL_ONLY`, CSS: `.gh-in .presence {display:none}`).
- A `userNS.profiles` üres objektumot ad, így névmegjelenítés a claude.ai-profilból nincs. A „me” beállítás a prefs-ben van.
- 401/403/404 PUT-válasznál az app olvasási módba vált (`GH.blocked`).
- Döntés: a TV-nézetet (1920px, távirányító) a kiadási definícióban nyitott kérdésként jelöltem, mert ez belső adminfelület.

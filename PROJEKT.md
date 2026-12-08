# PROJEKT – Analog Studio Art irányítópult

## Mi ez
Az Analog Studio Art Egyesület belső irányítópultja egyetlen statikus oldalon (`index.html`, GitHub Pages: https://jtdevzero.github.io/analog-studio-art/). Itt kezelik a projekteket, feladatokat, ütemtervet, pályázatokat, workshopokat, kommunikációt, tagokat, eszközöket és pénzügyeket. Az oldal nyilvános, az adatok viszont egy privát adatrepóban (`analog-studio-art-adat`, `data.json`) vannak, és GitHub hozzáférési kulccsal (fine-grained token) érhetők el. Egy alkalmazás van a repóban, nincsenek almappás alprojektek. Az `img/` mappában csak képek vannak.

## Kiadás definíciója (vázlat, JT jóváhagyására vár)
- [ ] A GitHub Pages-oldal betölt, és a böngészőkonzolban nincs hiba, se mobilon (390px), se asztalon (1440px).
- [ ] Belépés működik mindhárom úton: kulcs beírásával, belépési linkkel (`#k=…`), és újranyitáskor a megjegyzett kulccsal. Érvénytelen kulcsnál érthető magyar hibaüzenet jelenik meg.
- [ ] Fő út végigjárható: belépés → új feladat létrehozása → állapot módosítása a táblán → oldal újratöltése után a változás megvan (visszaolvasható a `data.json`-ból).
- [ ] Hálózati hiba vagy ütközés esetén nem vész el szerkesztés szó nélkül: a felhasználó látja, hogy nem mentődött, és újra tudja próbálni.
- [ ] Csak olvasási jogú kulccsal az oldal olvasható módba vált, és ezt jelzi.
- [ ] Mind a 15 nézet/gyűjtemény (projektek, feladatok, ütemterv, pályázatok, költségsorok, workshopok, résztvevők, kommunikáció, feliratkozók, partnerek, dokumentumok, tagok, eszközök, pénzügyek, napló) megnyitható üres és kitöltött adattal is, hiba nélkül.
- [ ] Mobilon nincs vízszintes görgetés, az alsó menü és a „Több” lap minden funkciót elér.
- [ ] Billentyűs vezérlés (súgó szerint: Ctrl+K, /, N, nyilak, Enter, Esc) működik asztalon.
- [ ] Minden külső link (Google Fonts, dokumentum- és felhívás-linkek) működik, a képek (`img/`) betöltenek.
- [ ] Az oldal szövegeiben nem maradt a korábbi claude.ai-os működésre utaló üzenet.
- [ ] ❓ JT döntése: elfogadható-e biztonsági modellként, hogy a belépési link a teljes írási jogú tokent tartalmazza, és a token a böngésző localStorage-ában marad? Vagy kell lejárati idő, külön olvasási kulcs, esetleg más háttér?
- [ ] ❓ JT döntése: kell-e TV-nézet (1920px, nyilas és Enter-navigáció)? Ez belső adminfelület, valószínűleg elég az asztali és a mobil nézet.
- [ ] ❓ JT döntése: kell-e adatvédelmi tájékoztató vagy megőrzési szabály a személyes adatokra (feliratkozók, résztvevők, tagok: név, e-mail, telefon)?

## Hátralévő lépések
1. **Fontos hiba (adatvesztés):** sikertelen mentésnél ne dobja el a helyi módosításokat (`index.html:906-908`). Tartsa meg őket, jelezze, és próbálja újra, amikor visszajön a kapcsolat.
2. **Fontos hiba:** a régi claude.ai-os hibaszövegek cseréje a GitHub-belépésnek megfelelő szövegre (`index.html:2886`, `index.html:2889`).
3. **Fontos hiba:** a `revoked` kódra épülő üzenet (`index.html:2292`) halott ág, mert az adapter ilyen kódot nem küld. Vagy kösd be a 401/403 esetre (lejárt vagy visszavont kulcs), vagy töröld.
4. **Kiadást blokkoló:** független QA (konzol, 390px és asztali nézet, fő út, linkek, localStorage) lefuttatása, és a talált hibák javítása.
5. **Csiszolás:** a fel nem használt `img/hero.jpg` (kb. 310 KB) eltávolítása vagy felhasználása.
6. **Csiszolás:** a README kiegészítése a kulcs létrehozásának lépéseivel (milyen jogosultság kell a fine-grained tokenhez: Contents read/write az adatrepón).

## Ismert hibák
- `index.html:906-908`: a `flush()` hibaágában `GH.pending = GH.pending.slice(n)`, utána pedig a távoli adat betöltése következik. Hálózati hibánál vagy 5xx válasznál így a felhasználó még el nem mentett módosításai elvesznek. Toast ugyan megjelenhet, de a szerkesztést újra kell kezdeni.
- `index.html:2886` és `2889`: a hibaüzenetek claude.ai-bejelentkezést és irányítópultot említenek. Ez a korábbi artifact-alapú működés maradványa, a GitHub-belépésre nem igaz.
- `index.html:2292`: az `err.code === "revoked"` ág soha nem fut le, mert a GitHub-adapter nem hív hibakezelőt.
- `index.html:949`, `862-865`: a belépési link a hozzáférési tokent az URL-ben (`#k=`) viszi, a token pedig localStorage-ban vagy sessionStorage-ban tárolódik. A működés szándékos és a README-ben dokumentált, de biztonsági kockázat: aki a linket vagy az eszközt megkapja, írhat az adatokba. A token értéke nincs a kódban.
- `img/hero.jpg`: sehol sincs hivatkozva.
- Független QA még nem futott.

## Utolsó QA-ítélet
2026-12-08 – **Élesíthető** (a PROJEKT.md-PR, csak dokumentáció). Az app állapota: kritikus nincs; fontos – sikertelen mentésnél elvész a módosítás (index.html:906-908), a bezárt panelben ragad a fókusz, olvasási kulcs csak az első hibás mentés után vált olvasási módba (index.html:927). Részletek: a PR #1 QA-kommentje.

## Mentett adatok formátuma
Ha az alábbiak közül bármelyik változik, a PR nem merge-elhető automatikusan. (Ez a repó egyébként is csak jóváhagyással merge-elhető.)

**localStorage / sessionStorage (böngészőnként):**
| Kulcs | Hol | Tartalom |
|---|---|---|
| `asa.gh.token` | `index.html:860` | GitHub hozzáférési kulcs, nyers szöveg. „Megjegyzés” bepipálva localStorage-ba kerül, különben sessionStorage-ba. |
| `asa.gh.repo` | `index.html:860` | adatrepó neve (`tulajdonos/repo`) |
| `asa.device` | `index.html:920` | véletlen eszközazonosító (`d` + 8 karakter) |
| `asa.prefs` | `index.html:7`, `1140-1142` | JSON objektum: `theme`, `density`, `zoom`, `me`, `mine`, `favs[]`, `recent[]`, `viewMode{}`, `sortBy{}`, `savedFilters[]`, `ovLayout`, `lastSeenAt`, és szűrők: `fProject`, `fPrio`, `fOwner`, `fChannel`, `fPType`, `fTag`, `fLate`, `fWeek`, `fDocProject`, `fAssetCat` |

**JSON-adatfájl:** `jtdevzero/analog-studio-art-adat` → `data.json` (GitHub Contents API, `index.html:858`).
- Szerkezet: `{ "updatedAt": ISO-dátum, "collections": { "<gyűjtemény>": { "<id>": { …mezők } } } }`
- Gyűjtemények (`COLS`, `index.html:981`): `projects`, `tasks`, `milestones`, `grants`, `workshops`, `posts`, `subscribers`, `partners`, `expenses`, `participants`, `documents`, `log`, `members`, `assets`, `finance`. A `presence` csak helyben él, nem mentődik (`index.html:885`).
- Mezőséma: a `SCHEMA` objektum (`index.html:1019-1111`). Személyes adatot tartalmaz (`PRIVATE_COLS`, `index.html:1001`): `subscribers`, `participants`, `members`.

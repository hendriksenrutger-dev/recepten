# Cucina

Eigen receptenapp, zie `README.md` voor wat hij kan. Communiceer in het Nederlands.

## Werkwijze
- Werk op een branch, nooit direct op `main`: wat op `main` staat, is meteen live.
- Maak alleen een pull request als de eigenaar erom vraagt.
- Voeg pas samen als de eigenaar "merge" zegt.
- De eigenaar werkt vooral op een Android-telefoon. Controleer alles wat je bouwt ook op een smal scherm (ongeveer 360 tot 412 px breed).
- Er zijn geen automatische tests. Test in de browser met nagebootste gegevens van Supabase en meld wat niet met de echte database is getest.
- **Deze repo is openbaar.** Geen namen, e-mailadressen, wachtwoorden of geheime sleutels committen. De `sb_publishable_`-sleutel in `index.html` is bedoeld om openbaar te zijn.

## Opbouw
- `index.html`: de hele app in één bestand, gewone JavaScript, geen bouwstap.
- Verhoog `<meta name="version">` bij elke wijziging van `index.html`.
- `sw.js`: app zelf netwerk eerst, met cache als reserve. Ruimt alleen caches op met voorvoegsel `cucina-`. Hoeft niet mee te veranderen bij een nieuwe `index.html`.
- Hosting: GitHub Pages vanaf `main`, adres `/recepten/`.
- SQL staat in `supabase/`. De eigenaar voert die zelf uit in de SQL Editor van Supabase.

## Gedeeld met de andere apps
Cucina, Boodschappen en Calotel delen dezelfde origin (dus ook localStorage), dezelfde login en dezelfde Supabase-database. Een wijziging hier kan een andere app breken.
- **Sessie:** `cucina_session` in localStorage, met `access_token`, `refresh_token` en `expires_at` in milliseconden. Verander die vorm niet: de andere apps lezen en verversen hem ook.
- Gebruik `sbf` of `verseToken` voor aanvragen aan Supabase. `verseToken` leest de sessie steeds opnieuw, omdat een andere app hem net ververst kan hebben.
- **`recipes`** is van Cucina. Calotel leest de tabel ook, dus hernoem of verwijder geen kolommen en houd `ingredients` een lijst met teksten.
- **`boodschappen_items`** is van Boodschappen. Cucina voegt alleen ingrediënten toe.
- **`boodschappen_instellingen`** is van Boodschappen. Cucina leest `kruiden` en beheert alleen `cucina_vandaag` ("Vandaag koken").
- De regels voor kruiden (`kruidPast` en omgeving) zijn gelijk aan die in Boodschappen. Houd ze gelijk.
- Toegang tot de database loopt via RLS met `public.is_toegestaan()`, zie `supabase/beveiliging.sql`.

## AI
- De app roept de Claude API rechtstreeks vanuit de browser aan, met de eigen sleutel van de gebruiker uit localStorage. Nooit een sleutel in de code zetten.
- De modellen staan op één plek: `AI_MODEL` en `AI_MODEL_SNEL`.

## Stijl
- Kleuren via de CSS-variabelen in `:root`: donkerblauw `--bd` als hoofdkleur, oranje `--or` als accent, crème `--cr` als achtergrond.
- Playfair Display voor titels, DM Sans voor tekst, Cormorant Garamond op het openingsscherm.
- De app is maximaal 480 px breed.
- Zet tekst uit recepten, AI of internet altijd door `esc`, `jsArg` of `safeUrl` voordat die in HTML komt.

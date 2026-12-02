# Onze Financiën: stappenplan

Een app voor jullie twee om uitgaven, inkomsten, budgetten en vaste kosten bij te houden. Alle data staat in één bestand (`financien.json`) in jullie gedeelde Google Drive-map. Elke gsm houdt ook een lokale kopie, dus de app werkt ook zonder internet en synchroniseert zodra er weer verbinding is.

Je hoeft maar één keer de volgende 5 stappen te doen.

## Stap 1: de app online zetten (gratis)

Een Android-app heeft een https-adres nodig om te kunnen installeren en om in te loggen bij Google. Het eenvoudigst is GitHub Pages:

1. Maak een gratis account op github.com.
2. Maak een nieuwe repository, bv. `financien` (public).
3. Kies *Add file → Upload files* en upload deze 5 bestanden: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
4. Ga naar *Settings → Pages*. Kies bij *Source* "Deploy from a branch", branch `main`, map `/ (root)`, en bewaar.
5. Na een minuut staat je app op `https://JOUWGEBRUIKERSNAAM.github.io/financien/`. Noteer dit adres.

De code is dan publiek zichtbaar, maar **jullie gegevens niet**: die staan alleen in jullie Drive-map.

Alternatieven zonder account-gedoe: Netlify Drop (app.netlify.com/drop) of Cloudflare Pages werken ook.

## Stap 2: Google Cloud client ID aanmaken

Dit is nodig zodat de app namens jullie in Drive mag lezen en schrijven.

1. Ga naar console.cloud.google.com en log in met je Google-account.
2. Maak een nieuw project, bv. "Financien".
3. Ga naar *APIs & Services → Library*, zoek **Google Drive API** en klik *Enable*.
4. Ga naar *OAuth consent screen* (in de nieuwe console: *Google Auth Platform*). Kies type **External**, vul een app-naam in (bv. "Onze Financiën") en je e-mailadres.
5. Zet de publicatiestatus op **Testing** en voeg bij *Test users* **beide Google-e-mailadressen** toe (jouw adres en dat van je vriendin).
6. Ga naar *Credentials → Create credentials → OAuth client ID*. Kies **Web application**.
7. Vul bij *Authorized JavaScript origins* in: `https://JOUWGEBRUIKERSNAAM.github.io` (zonder `/financien` en zonder slash op het einde).
8. Klik *Create* en kopieer de **Client ID** (eindigt op `.apps.googleusercontent.com`).

Tip: in de modus *Testing* vraagt Google af en toe opnieuw toestemming (ongeveer wekelijks). Wil je dat niet, zet de status dan op *In production*. Voor 2 gebruikers is dat prima; je krijgt wel een waarschuwing "niet geverifieerde app" die je kunt negeren.

## Stap 3: gedeelde Drive-map

1. Maak in Google Drive een map, bv. "Financiën".
2. Deel de map met je vriendin als **Editor**.
3. Open de map en kopieer de link uit de adresbalk, of kies *Delen → Link kopiëren*.

## Stap 4: installeren op jouw gsm

1. Open het adres uit stap 1 in **Chrome** op je Android-gsm.
2. Tik op het menu (⋮) en kies **App installeren** of **Toevoegen aan startscherm**.
3. Open de app. Kies **Nieuw beginnen** en vul jullie twee namen in.
4. Ga naar **Instellingen → Google Drive**. Plak de Client ID en de link van de Drive-map en tik op **Opslaan & synchroniseren**.
5. Log in bij Google. Zie je "Google heeft deze app niet geverifieerd", kies dan *Geavanceerd → Doorgaan* en geef toegang tot Drive.

Bovenaan de app zie je nu een vinkje met het tijdstip van de laatste synchronisatie.

## Stap 5: de gsm van je vriendin

1. Zelfde adres openen in Chrome en installeren zoals hierboven.
2. Kies **Mijn partner heeft al een app, aansluiten** (dus **niet** "Nieuw beginnen").
3. Vul in Instellingen dezelfde Client ID en Drive-map in en log in met **haar** Google-account.
4. Na de eerste synchronisatie vraagt de app "Wie ben jij?". Kies haar naam.

## Hoe het werkt

- **Uitgave of inkomst toevoegen:** tik op de **+** knop. Kies wie betaalde en of de uitgave **gedeeld** (50/50) is of voor één van jullie alleen.
- **Verrekenen:** het tabblad *Verrekenen* toont wie wie nog geld moet. Met één tik registreer je een verrekening, waarna jullie weer quitte staan.
- **Budget:** tik op een categorie om een maandbudget in te stellen. De balk wordt rood bij overschrijding.
- **Vaste kosten:** bv. huur of Netflix. Ze komen automatisch als transactie in de lijst zodra de datum bereikt is (wekelijks, maandelijks of jaarlijks).
- **Synchronisatie:** gebeurt automatisch bij openen en bij elke wijziging. Je kunt ook op het wolkje bovenaan tikken. Wijzigingen van beide gsm's worden samengevoegd; bij dezelfde transactie wint de laatste wijziging.
- **Back-up:** in Instellingen kun je een back-up downloaden of importeren.

## Een update plaatsen

Upload de nieuwe `index.html` naar dezelfde repository. Wil je zeker zijn dat gsm's meteen de nieuwe versie ophalen, verhoog dan `VERSION` bovenaan `sw.js` (bv. `v2`).

## Problemen

- **"Aanmelden" of 🔑 bovenaan:** tik erop om opnieuw in te loggen bij Google.
- **Fout `redirect_uri_mismatch` of `origin_mismatch`:** het adres bij *Authorized JavaScript origins* klopt niet met het adres van de app (stap 2.7).
- **`access_denied`:** het Google-account staat niet bij de *Test users* (stap 2.5).
- **"Map niet gevonden":** de map is niet gedeeld met het account waarmee je ingelogd bent, of de link klopt niet.

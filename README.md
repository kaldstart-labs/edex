[README.md](https://github.com/user-attachments/files/36341878/README.md)
# EDEX

European Defence Exchange. MVP til eksamen i LPI2100 (H-2026). Plattformen der nordiske forsvarskjøpere finner, sammenligner og kjøper fra verifiserte leverandører og ledig produksjonskapasitet, og der tilbakemeldinger fra brukere går tilbake til leverandøren.

Alle selskaper, produkter, personer og tall er syntetiske. Innlogging, verifisering, eksportlisens og fakturering er simulert.

## Lenke for sensor

**https://kaldstart-labs.github.io/edex/**

Logg inn med en av testbrukerne under. Passord for alle: `edex-demo`. Lenken, testbrukerne og passordet står også på siden "Test guide" i appen.

Appen virker også uten internett: åpne fila `docs/index.html`, se under.

## Hvilken fil er appen

Appen er **`docs/index.html`**. Fila inneholder alt: kode, stiler, skrifter og logo.

- Dobbeltklikk på `docs/index.html`, så åpnes appen i nettleseren. Det trengs ikke internett, og ingenting må installeres.
- `index.html` i rotmappa er ikke appen. Den er kildefila for Vite og viser en hvit side hvis den åpnes direkte.
- Appen er testet automatisk i Chromium (Chrome og Edge) og WebKit (Safari).

## Testbrukere

Passord for alle: `edex-demo`. Tabellen over testbrukerne står også på innloggingssiden.

| Brukernavn | Rolle | Person og organisasjon |
|---|---|---|
| `buyer.no` | Kjøper (Norge) | K. Hansen, NO Defence Procurement (synthetic) |
| `buyer.se` | Kjøper (Sverige) | A. Lindqvist, SE Defence Procurement (synthetic) |
| `supplier` | Leverandør (Norge) | Marte Lie, Nordlys Dynamics AS (synthetic) |
| `supplier.fi` | Leverandør (Finland) | J. Virtanen, Kvarken Systems Oy (synthetic) |
| `capacity` | Kapasitetspartner (Norge) | O. Berg, Vestfold Flex Works AS (synthetic) |
| `unit.no` | Brukerenhet (Norge) | Air Defence Battery North (NO) (synthetic) |
| `unit.ua` | Brukerenhet (Ukraina) | Partner unit via Ukrainian partner (UA) (synthetic) |
| `admin` | Administrator | EDEX Platform Operations (synthetic) |
| `pending` | Leverandør som ikke er verifisert | New Supplier AS (synthetic) |

Det er ikke nødvendig å logge inn og ut for hånd. Knappen "Demo account switch" øverst til høyre bytter testbruker uten passord. Byttet finnes bare i demoen og logges i revisjonssporet.

## Testveiledning

Den raskeste veien gjennom appen er guiden:

1. Åpne appen. Innloggingssiden vises.
2. Trykk **Start guided demo** og bekreft. Guiden nullstiller demodataene først, så scenarioet alltid virker.
3. Følg linjen nederst i vinduet. Den sier hvilket steg du er på, hvem du er logget inn som, hva du skal gjøre og hvorfor. Knappen på linjen bytter til riktig testbruker og åpner riktig side, og det du skal trykke på eller fylle ut er markert med blå ramme.
4. Du styrer tempoet. Når steget er gjort, sier linjen hva som skjedde, for eksempel "Step 3 done: offer sent", og du trykker "Continue to step 4" (med nummeret på neste steg) når du er klar. Siden blir stående der den er.
5. "Back", "Skip" og "Exit guide" står på linjen. Går du til en annen side, sier linjen "You are off the guided path" og har en knapp tilbake. Pilen til høyre på linjen minimerer den til én linje, og det huskes når siden lastes på nytt.

Guiden har 11 steg og følger kjerneinteraksjonen fra ende til ende:

| Steg | Hvem | Hva |
|---|---|---|
| 1 | `buyer.no` | Publiserer et kall på 500 avskjæringsdroner, minst L3, makspris NOK 20 000 |
| 2 | `buyer.no` | Leser matchingen: filtrene og poengene per kriterium |
| 3 | `supplier` | Sender tilbud med K-4 og reservert kapasitet hos en kapasitetspartner |
| 4 | `supplier.fi` | Sender tilbud med Falk 2 |
| 5 | `buyer.no` | Tildeler Falk 2, med skriftlig begrunnelse fordi det ikke er nummer 1 |
| 6 | `supplier.fi` | Melder leveransen til Delivered |
| 7 | `unit.no` | Bekrefter mottak. Transaksjonsavgiften regnes ut (simulert) |
| 8 | `unit.no` | Gir tilbakemelding med resultat i bruk |
| 9 | `supplier.fi` | Svarer på tilbakemeldingen |
| 10 | `buyer.no` | Validerer tilbakemeldingen som L4-evidens |
| 11 | `buyer.no` | Ser læringssløyfen: evidensen og plasseringen til Falk 2 før og etter |

Etter steg 11 kan du velge to korte steg til: kapasitetspartneren ser reservasjonen fra steg 3 (steg 12), og administrator ser hele guiden i revisjonssporet (steg 13).

Mer å prøve utenfor guiden står på siden "Test guide" (lenke fra innloggingssiden og nederst på hver side):

- Avrop i kanal B: `buyer.no` fordeler budsjett under "Budget", og `unit.no` bestiller fra godkjent sortiment under "Call-offs".
- Produksjonskapasitet: `capacity` svarer på forespørsler og melder utnyttelse under "Reservations".
- Administrator: `admin` verifiserer deltakere, kontrollerer evidens, godkjenner lisenssjekk og ber om unntakstilgang til innholdet i et tilbud.
- Sikkerhet: `pending` er ikke verifisert og ser bare "Verification pending". Skriv adressen til en side for en annen rolle, for eksempel `#/admin` som `supplier`, så vises "No access", og forsøket logges.

Det er greit å vite:

- Det du gjør, lagres bare i din nettleser. Knappen "Reset demo data" nederst på hver side setter alt tilbake.
- Revisjonssporet ligger i nettleserens localStorage, fordi MVP-en ikke har server. Det kan endres med nettleserens utviklerverktøy. I det fulle designet kan loggen ikke endres.
- Plattformen lagrer bare UNCLASSIFIED. Høyere nivåer vises låst, "NOT IN MVP".
- Betaling mellom partene skjer utenfor EDEX. Avgiftene vises, men faktureres ikke.

## Publisering

Appen ligger på GitHub Pages i et eget offentlig repo, `kaldstart-labs/edex`. Der ligger bare én fil, `index.html` i rota av repoet, som er en kopi av `docs/index.html` herfra. Prosjektet med koden er ikke lagt ut. Slik publiseres en ny versjon:

1. Bygg appen med `npm run build`. Det lager `docs/index.html` på nytt. Kjør `npm test` først, så alle tester er grønne.
2. Åpne repoet `kaldstart-labs/edex` på GitHub, velg **Add file > Upload files**, og last opp `docs/index.html` fra prosjektet. Den legger seg som `index.html` i rota og erstatter den gamle. Velg "Commit changes".
3. Vent et par minutter. Åpne så https://kaldstart-labs.github.io/edex/ og last siden på nytt for å se den nye versjonen.

## For gruppen

- `START-PROMPT.md`: promptene, steg for steg
- `CLAUDE.md`: regler Claude Code følger
- `historier.md`: brukerhistoriene, delt i segmenter
- `design/`: designsystem, logo og skjermskisser
- `dokumenter/`: designdokumentet og leveranse 6
- `logg.md` og `promptlogg/`: råstoff til leveranse 6
- Utvikling: `npm install` én gang, så `npm run dev` for å se appen, `npm test` for å kjøre testene (Vitest og Playwright i Chromium og WebKit) og `npm run build` for å lage `docs/index.html`

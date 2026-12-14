Dokumentasjon av KI-bruk – AI Study Buddy
1. Prosjektinformasjon
- Emne: IBE160 – Programmering med KI
- Prosjekt: AI Study Buddy
- Student: Sara Krogstad Magnussen
- KI-verktøy: ChatGPT og OpenAI Codex
- Prosjektmetodikk: BMAD
- Versjonskontroll: Git og GitHub
- Repository: https://github.com/IBE160-2026/G133-magnussen
2. Formål med KI-bruken
Kunstig intelligens har blitt brukt som støtte i planlegging, prosjektutvikling, teknisk oppsett, feilsøking og læring. ChatGPT har blant annet blitt brukt til å forstå tekniske begreper, få veiledning i bruk av Terminal og GitHub, samt kontrollere at prosjektarbeidet følger kravene i IBE160.
3. Avgrensning av dokumentasjonen
Denne dokumentasjonen er basert på den tilgjengelige samtalehistorikken i ChatGPT. Oversikten er et utvalg av samtaler knyttet til prosjektarbeidet.

De originale promptene er gjengitt uten språklige rettelser. Formål og resultat er oppsummeringer av samtalen.

Enkelte tidligere deler av samtalen er kun tilgjengelige som oppsummeringer. Originale prompts fra disse delene kan derfor ikke gjengis ordrett.

Eksakte datoer er ikke tilgjengelige for alle meldingene. Promptene er presentert i kronologisk rekkefølge.

Korte bekreftelser, skjermbilder og terminalutskrifter er ikke gjengitt som selvstendige prompts.
4. Tidligere KI-bruk – originale prompts ikke tilgjengelige
Følgende aktiviteter er dokumentert gjennom tilgjengelige oppsummeringer, men de originale promptene kan ikke gjengis:
- Valg og avgrensning av AI Study Buddy som prosjekt.
- Utarbeidelse av problemstilling.
- Identifisering av målgruppe og brukerbehov.
- Definering av MVP og prosjektets omfang.
- Planlegging av prosjektets utvikling over tre måneder.
- Installasjon og konfigurering av BMAD.
- Installasjon av nødvendige utviklingsverktøy.
- Oppsett av Claude Code og overgang til OpenAI Codex.
- Kloning av prosjektets GitHub-repository.
- Utarbeidelse av Product Brief etter BMAD-malen.
- Gjennomgang og forbedring av suksesskriterier.
- Vurdering av krav om fullstack, database og Docker.
- Opprettelse av Git-commits.
- Opprydding i lokal Git-historikk og opprettelse av backup-branch.
- Feilsøking av autentisering mellom Git og GitHub.
- Opprettelse av SSH-nøkkel.
Dette er beskrivelser av aktivitetene, ikke rekonstruerte prompts.
5. Originale prompts i kronologisk rekkefølge
Prompt 01 – Problemer med SSH-nøkkel
Original prompt:
jeg fikk ikngen nøkkel

Formål: Få hjelp til å finne den genererte SSH-nøkkelen.

Resultat: ChatGPT forklarte hvordan den offentlige SSH-nøkkelen kunne kopieres fra Terminal og legges inn på GitHub.
Prompt 02 – Feilsøking av SSH-nøkkel
Original prompt:
jeg fikk ikke noe lang nøkkel

Formål: Kontrollere at SSH-nøkkelen faktisk eksisterte.

Resultat: Kommandoen cat ~/.ssh/id_ed25519.pub ble brukt for å kontrollere at den offentlige nøkkelen eksisterte.
Prompt 03 – Kopiering av SSH-nøkkel
Original prompt:
fikk bare litt av kommandoen

Formål: Få hjelp til å kopiere hele SSH-nøkkelen.

Resultat: Kommandoen pbcopy < ~/.ssh/id_ed25519.pub ble brukt for å kopiere nøkkelen til utklippstavlen. Nøkkelen ble deretter limt inn på GitHub.
Prompt 04 – Lagring av SSH-nøkkel
Original prompt:
men må jeg ikke lagre i github?

Formål: Kontrollere hvordan SSH-nøkkelen skulle registreres på GitHub.

Resultat: Den offentlige SSH-nøkkelen ble lagt til på GitHub. SSH-autentiseringen ble deretter testet med ssh -T git@github.com og fungerte.
Prompt 05 – Kontroll av filer før push
Original prompt:
så ikke 200 filer men bare den?

Formål: Forsikre meg om at bare Product Briefen ble sendt til GitHub.

Resultat: Git-historikken og filendringene ble kontrollert. Kun product-brief.md ble lagt til GitHub i denne omgangen. De øvrige prosjektfilene var bevart i en lokal backup-branch.
Prompt 06 – Kontroll av GitHub
Original prompt:
hvordan sjekke dette i github?

Formål: Lære hvordan jeg kunne kontrollere at Product Briefen var tilgjengelig på GitHub.

Resultat: Jeg fikk veiledning i å kontrollere fillisten og commit-historikken på GitHub. Et skjermbilde bekreftet at Product Briefen var tilgjengelig.
Prompt 07 – Kontroll av oppgavekrav
Original prompt:
da har jeg svart på opgacven?

Formål: Kontrollere om arbeidet med Product Brief oppfylte oppgavekravene.

Resultat: ChatGPT vurderte at selve Product Brief-oppgaven var gjennomført, men påpekte at eventuelle ytterligere innleveringskrav måtte kontrolleres.
Prompt 08 – Navigering til prosjektmappe
Dato: 23. september 2026.

Original prompt:
må førdt komme i rikitg mappe

Formål: Få hjelp til å navigere til riktig prosjektmappe før videre arbeid med Git.

Resultat: Følgende kommandoer ble brukt:
cd ~/G133-magnussen
pwd
Det ble bekreftet at jeg befant meg i riktig prosjektmappe.
Prompt 09 – Vurdering av antall prosjektfiler
Dato: 23. september 2026.

Original prompt:
men skal jeg pushe alle 263 filene?

Formål: Kontrollere om alle BMAD-relaterte prosjektfiler skulle legges på GitHub.

Resultat: ChatGPT forklarte forskjellen mellom delte prosjektfiler og lokale konfigurasjonsfiler. Backup-branchen og .gitignore ble undersøkt før filene ble gjenopprettet.
Prompt 10 – Navigering i Terminal
Dato: 23. september 2026.

Original prompt:
kommer ikkt tilbake

Formål: Få hjelp til å avslutte en lengre visning av Git-resultater i Terminal.

Resultat: Jeg fikk beskjed om å trykke q for å avslutte visningen og komme tilbake til kommandolinjen.
Prompt 11 – Forståelse av prosjektstruktur
Dato: 23. september 2026.

Original prompt:
men er dte vanlig å ha så mange filer på en product brief?

Formål: Forstå hvorfor prosjektet inneholdt 263 nye filer når oppgaven handlet om én Product Brief.

Resultat: ChatGPT forklarte at Product Briefen fortsatt var ett dokument, mens de øvrige filene tilhørte BMAD-rammeverket, Claude-integrasjonen og prosjektdokumentasjonen.
Prompt 12 – Kontroll før publisering
Dato: 23. september 2026.

Original prompt:
ok så da blir dette rikitg?

Formål: Få en siste bekreftelse på at prosjektfilene skulle pushes til GitHub.

Resultat: De 263 prosjektfilene ble lagt til i en egen commit og pushet til GitHub. Et skjermbilde av GitHub bekreftet at prosjektmappene var tilgjengelige.
Prompt 13 – Forståelse av Python
Original prompt:
hva betyr python

Formål: Lære hva programmeringsspråket Python er og hvordan det kan brukes.

Resultat: ChatGPT forklarte Python som programmeringsspråk og ga et enkelt kodeeksempel. Det ble også forklart hvordan Python potensielt kunne brukes til PDF-behandling, KI-integrasjon og databasekommunikasjon i AI Study Buddy.

Det ble ikke tatt en endelig beslutning om programmeringsspråk i denne delen av samtalen.
Prompt 14 – Dokumentasjon av KI-bruk
Dato: 13. desember 2026.

Original prompt:
Jeg skal levere prosjektet AI Study Buddy i IBE160 og trenger å dokumentere KI-bruken min.

Kan du hente ut alle relevante originale prompts jeg har skrevet i denne samtalen, i kronologisk rekkefølge? Inkluder gjerne dato dersom den er tilgjengelig, hva prompten skulle oppnå, og hva resultatet ble.

Behold mine originale formuleringer. Ikke konstruer eller omskriv prompts. Oppgi dersom deler av samtalen ikke er tilgjengelige.

Presenter det i Markdown, slik at jeg kan legge det inn på GitHub.

Formål: Dokumentere KI-bruken på en transparent og etterprøvbar måte.

Resultat: Denne dokumentasjonen ble utarbeidet med originale prompts fra den tilgjengelige samtalehistorikken, samt beskrivelser av formål, resultater og begrensninger.
6. Dokumenterte tekniske resultater
GitHub og autentisering
SSH-autentisering mellom den lokale Mac-en og GitHub ble konfigurert og testet.

Prosjektets GitHub-tilkobling ble endret fra HTTPS til SSH.
Product Brief
Product Briefen ble utarbeidet etter BMAD-malen og lagt i prosjektets rotmappe som:
product-brief.md
Gjenoppretting av prosjektfiler
Deretter ble BMAD-, Claude- og dokumentasjonsfilene gjenopprettet fra en lokal backup-branch.

Følgende kommandoer ble brukt med veiledning fra ChatGPT:
git restore --source=backup-before-product-brief-cleanup -- .claude .docs _bmad
git add .claude .docs _bmad
git commit -m "Add BMAD project files"
git push origin main
Lokale brukerinnstillinger ble holdt utenfor ved hjelp av .gitignore.

Filnavn og Git-status ble kontrollert før publisering. Det ble ikke gjennomført en fullstendig sikkerhetsgjennomgang av innholdet i alle prosjektfilene.
Git-historikk
Følgende commits dokumenterer arbeidet med Product Brief og prosjektoppsettet:
Commit	Beskrivelse
4a15c11	Add AI Study Buddy product brief
bf26cec	Refine AI Study Buddy success criteria
8d35ab4	Add BMAD project files


Prosjektstruktur etter publisering
G133-magnussen/
├── .claude/
├── .docs/
├── _bmad/
├── .gitignore
├── README.md
└── product-brief.md
7. Oppsummering av KI-bruken
Den dokumenterte KI-bruken omfatter:
- Idéutvikling og prosjektplanlegging.
- Utarbeidelse og forbedring av Product Brief.
- Veiledning i BMAD-metodikken.
- Installasjon og konfigurering av utviklingsverktøy.
- Teknisk feilsøking.
- Veiledning i Git, GitHub og SSH.
- Kontroll av prosjektstruktur og versjonskontroll.
- Forklaring av programmeringsbegreper.
- Dokumentasjon av egen KI-bruk.
ChatGPT ga forslag, forklaringer og kommandoer, mens jeg utførte kommandoene i Terminal, og kontrollerte resultatene.
8. Begrensninger og åpenhet
Denne dokumentasjonen er ikke en fullstendig eksport av all KI-bruk gjennom prosjektperioden.

Tidligere originale prompts fra deler av ChatGPT-samtalen er ikke tilgjengelige. Separate samtaler og prompts fra OpenAI Codex er heller ikke inkludert som ordrette logger.

Det er derfor viktig å skille mellom:
- Originale prompts som er gjengitt ordrett.
- Oppsummeringer av tidligere KI-bruk.
- Dokumenterte tekniske resultater.
- KI-genererte beskrivelser av formål og resultater.
Ingen manglende originale prompts er konstruert eller rekonstruert.

Dokumentasjonen bør suppleres med eventuelle tilgjengelige samtaler og logger fra Codex og andre KI-verktøy som har blitt brukt i prosjektet.

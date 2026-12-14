# KI-bruk i prosjektet AI Study Buddy

## Oversikt

Jeg brukte KI til å oversette og forbedre PRD-en for AI Study Buddy, forklare krav og foreslå justeringer. Jeg ba også om gjennomgang av dokumentet og om å pushe den oppdaterte PRD-en til GitHub.

Originalformuleringene nedenfor er beholdt slik de ble skrevet, inkludert skrivefeil. Datoer for enkeltmeldingene er ikke tilgjengelige.

## Prompts i kronologisk rekkefølge

### Oversettelse og forståelse av PRD-en

1. **Original prompt:** «kan du oversette dette?»
   - **Mål:** Oversette deler av PRD-en fra engelsk til norsk.
   - **Resultat:** PRD-innholdet ble oversatt til norsk.

2. **Original prompt:** «Hva vuil disse punkteen si?»
   - **Mål:** Få forklart de testbare konsekvensene under FR-2.
   - **Resultat:** Punktene ble forklart med enklere norsk.

3. **Original prompt:** «hva vil funksjonelle krav si?»
   - **Mål:** Forstå uttrykket «funksjonelle krav».
   - **Resultat:** Begrepet ble forklart.

4. **Original prompt:** «men for at appen skal kunne lage quiz, flashcards, nløkkelpunkter eller sammendrag må de laste opp en pdf fil. Hvis ikke fungerer det ikke»
   - **Mål:** Tydeliggjøre at PDF-opplasting må være nødvendig før appen kan lage studieressurser.
   - **Resultat:** Kravet om PDF som forutsetning ble lagt inn i FR-1.

5. **Original prompt:** «ja så er det mulig på endre dette i prd fila?»
   - **Mål:** Få endringen inn i PRD-filen.
   - **Resultat:** FR-1 ble oppdatert med kravet om at PDF-en må lastes opp og behandles før generering.

6. **Original prompt:** «kan du åpne den her på siden?»
   - **Mål:** Åpne PRD-filen i brukergrensesnittet.
   - **Resultat:** Arbeidet fortsatte med den aktuelle PRD-filen.

7. **Original prompt:** «oversett»
   - **Mål:** Oversette den markerte FR-1-teksten til norsk.
   - **Resultat:** Teksten om å laste opp én PDF per studieøkt ble oversatt.

8. **Original prompt:** «men hva er da forskjellen på fr1 OG FR2?»
   - **Mål:** Forstå skillet mellom opplasting som forutsetning (FR-1) og bruk av PDF-teksten til generering (FR-2).
   - **Resultat:** Forskjellen ble forklart, og formuleringene ble justert i flere omganger.

9. **Original prompt:** «KAN DU ENDRE formuleringen?»
   - **Mål:** Forbedre formuleringen av FR-2.
   - **Resultat:** FR-2 ble formulert enklere.

10. **Original prompt:** «oversett»
    - **Mål:** Oversette den oppdaterte FR-1- og FR-2-teksten.
    - **Resultat:** Kravene og de testbare konsekvensene ble oversatt til norsk.

11. **Original prompt:** «hva vil disse di?»
    - **Mål:** Få forklart konsekvensene under FR-2.
    - **Resultat:** Punktene ble forklart på enklere norsk.

12. **Original prompt:** «ja kan du endre til denne forklsringen»
    - **Mål:** Bruke den enklere forklaringen i PRD-en.
    - **Resultat:** FR-2-konsekvensene ble oppdatert.

13. **Original prompt:** «kan du formulere denne bedre?»
    - **Mål:** Forbedre formuleringen av FR-2-punktet om delvis tekstuthenting.
    - **Resultat:** Punktet ble formulert tydeligere.

14. **Original prompt:** «men er ikke dette envnt i fr2?»
    - **Mål:** Avklare om FR-3 om feil ved tekstuthenting allerede var dekket av FR-2.
    - **Resultat:** Overlappet ble forklart, og kravene ble gjennomgått for å skille mellom delvis og mislykket tekstuthenting.

15. **Original prompt:** «oversett»
    - **Mål:** Oversette FR-4 om valg av studieressurs.
    - **Resultat:** FR-4 og beskrivelsen av funksjonen ble oversatt.

16. **Original prompt:** «oversett»
    - **Mål:** Oversette FR-5 om sammendrag og FR-6 om nøkkelbegreper.
    - **Resultat:** Kravene ble oversatt, og formuleringen ble senere justert etter tilbakemelding.

17. **Original prompt:** «dette var litt rart! Nøkkelbegreper viser sidetall og lite sammendrag fra hvor infoen er funnet i dokumentet til studentenh. Sammebdrag viser bare sidetall til der infoen er hentet»
    - **Mål:** Skille tydelig mellom kildeinformasjonen for sammendrag og nøkkelbegreper.
    - **Resultat:** Sammendrag ble beskrevet med sidetall, mens nøkkelbegreper fikk sidetall og et kort kildeutdrag.

18. **Original prompt:** «men kan vi egt lage et punkt for nøkkelbegreper og et for sammendrag»
    - **Mål:** Dele kravene for sammendrag og nøkkelbegreper i hvert sitt funksjonelle krav.
    - **Resultat:** FR-5 og FR-6 ble skilt fra hverandre.

19. **Original prompt:** «oversett»
    - **Mål:** Oversette FR-4 til FR-8.
    - **Resultat:** Kravene for ressursvalg, sammendrag, nøkkelbegreper, flashkort og quiz ble oversatt.

20. **Original prompt:** «det viser vell bare sidetaller der infoen er hentet. vViktig at dette står gjennom hele fila»
    - **Mål:** Presisere at sidetallet viser hvor informasjonen ble hentet fra.
    - **Resultat:** Formuleringen om sidereferanser ble rettet flere steder i PRD-en.

21. **Original prompt:** «men dette har vi nevnt hundre ganger»
    - **Mål:** Redusere gjentakelser om kildereferanser.
    - **Resultat:** Kravene ble samlet og gjentatte formuleringer ble senere kortet ned.

22. **Original prompt:** «ja kan du formulere det bedre i prd fila?»
    - **Mål:** Forbedre formuleringen av avsnittet om kildekontroll i PRD-en.
    - **Resultat:** Avsnittet ble formulert enklere.

23. **Original prompt:** «oversett»
    - **Mål:** Oversette «Non-Goals» til norsk.
    - **Resultat:** Punktene utenfor MVP-ens omfang ble oversatt.

24. **Original prompt:** «oversett»
    - **Mål:** Oversette «In Scope» for MVP-en.
    - **Resultat:** Punktene som inngår i MVP-en, ble oversatt.

25. **Original prompt:** «oversett»
    - **Mål:** Oversette «Out of Scope for MVP».
    - **Resultat:** Punktene som ikke inngår i MVP-en, ble oversatt.

### Målinger og testkrav

26. **Original prompt:** «hva vil dette si?»
    - **Mål:** Få forklart et punkt under suksessmålingene.
    - **Resultat:** Testpunktet ble forklart som en del av prosjektets evaluering, ikke som noe studenten må gjøre hver gang.

27. **Original prompt:** «men er dette i test fasen eller må brukerne gjøre dette hver gang»
    - **Mål:** Avklare hvem som utfører testene og når de utføres.
    - **Resultat:** Det ble presisert at dette er en prosjektevaluering.

28. **Original prompt:** «ja kan du endre teksten i prd fila der du forklarer dette bedre»
    - **Mål:** Gjøre det tydelig i PRD-en at testen gjøres av prosjektgruppen.
    - **Resultat:** SM-1 ble omformulert.

29. **Original prompt:** «kan du skrive testen sjekker om appen oppfyller f på alle der det står»
    - **Mål:** Gjøre det tydelig at hver test kontrollerer om appen oppfyller de tilhørende funksjonelle kravene.
    - **Resultat:** Testpunktene fikk formuleringer som sier hvilke FR-krav de kontrollerer.

30. **Original prompt:** «fra der infoen i pdf fila er hentet»
    - **Mål:** Presisere at sidetallene i SM-2 viser hvor informasjonen ble funnet i PDF-en.
    - **Resultat:** SM-2 ble formulert med denne presiseringen.

31. **Original prompt:** «dette var litt rart formulert¨»
    - **Mål:** Forbedre formuleringen av motmålet.
    - **Resultat:** Motmålet ble skrevet om.

32. **Original prompt:** «hva mener du for hele kurset?»
    - **Mål:** Forstå hva formuleringen om dekning av hele kurset betydde.
    - **Resultat:** Det ble forklart at manuell kildekontroll ikke viser om ressursene dekker alt studenten forventes å kunne.

33. **Original prompt:** «kan du formulere det bedre?»
    - **Mål:** Forbedre formuleringen om hva manuell kontroll av kilder kan og ikke kan vise.
    - **Resultat:** Setningen ble gjort tydeligere.

### Struktur og gjennomgang av PRD-en

34. **Original prompt:** «kan du endre strukturen i hele prd fila slik at den er lik»
    - **Mål:** Gjøre strukturen i PRD-en mer konsekvent.
    - **Resultat:** Avsnitt og punkter ble gjennomgått og strukturert mer enhetlig.

35. **Original prompt:** «nei jeg mener at du endrer hvordan innedelingen av avsnitt og punkter er gjort»
    - **Mål:** Presisere at ønsket gjaldt inndelingen av avsnitt og punktlister.
    - **Resultat:** Inndelingen ble justert uten at selve kravinnholdet skulle endres.

36. **Original prompt:** «nå er sleve innholdet det samme?»
    - **Mål:** Kontrollere om strukturendringen hadde endret innholdet.
    - **Resultat:** Det ble bekreftet at endringen gjaldt strukturen.

37. **Original prompt:** «kan du gå gjennom hele? og gi tilbakemelding»
    - **Mål:** Få en gjennomgang av hele PRD-en og tilbakemelding på innholdet.
    - **Resultat:** Mulige uklarheter og forbedringspunkter ble identifisert.

38. **Original prompt:** «ja enig vil ha overskrifter som gir mening og er lett å forstå»
    - **Mål:** Bruke mer forståelige overskrifter.
    - **Resultat:** Flere overskrifter ble gjort tydeligere.

39. **Original prompt:** «lirr mindre»
    - **Mål:** Gjøre en overskrift kortere.
    - **Resultat:** Overskriften ble forkortet.

40. **Original prompt:** «kan du gå gjennom hele på nytt?»
    - **Mål:** Få en ny helhetlig gjennomgang av PRD-en.
    - **Resultat:** Dokumentet ble gjennomgått på nytt, og inkonsekvent språk for quizresultater ble funnet.

41. **Original prompt:** «jeg støtter anbefalingen og ønsker at du endrer prd fila»
    - **Mål:** Endre quiz- og knappetekster slik at de er på norsk.
    - **Resultat:** PRD-en ble oppdatert med «Avslutt studieøkt», «Riktig» og «Feil».

42. **Original prompt:** «kan du også oppdatere dato for oppdatering»
    - **Mål:** Oppdatere metadatafeltet for sist oppdatert.
    - **Resultat:** Datoen ble endret til 2026-11-05.

43. **Original prompt:** «var det flere punkter?»
    - **Mål:** Få vite om gjennomgangen hadde avdekket flere endringer.
    - **Resultat:** Flere mulige presiseringer ble gjennomgått.

44. **Original prompt:** «Kan du nå gå gjennom fila å se om det er noe mer?»
    - **Mål:** Få en ny gjennomgang for å finne flere problemer.
    - **Resultat:** PRD-en ble gjennomgått på nytt.

45. **Original prompt:** «kan du gå over oppdtaert versjon?»
    - **Mål:** Kontrollere den oppdaterte versjonen.
    - **Resultat:** Det ble funnet en mulig uklarhet om hvilke sider i PDF-en som skulle testes for tekstuthenting.

46. **Original prompt:** «kan du gå over på nyy i den oppdatterte versjonen?»
    - **Mål:** Få enda en gjennomgang av den nyeste versjonen.
    - **Resultat:** Det ble funnet at quizens nye rekkefølge burde beskrives som en garanti.

47. **Original prompt:** «kan du gå over nå?»
    - **Mål:** Kontrollere en nyere versjon av PRD-en.
    - **Resultat:** En ekstra presisering ble foreslått for test-PDF-er med latinske anatomiske begreper.

48. **Original prompt:** «kan du nå se gjennom. Jeg vil ikke gjøre dette for komplisert»
    - **Mål:** Gjennomgå PRD-en med særlig vekt på å holde omfanget enkelt.
    - **Resultat:** Gjentakelser og en inkonsekvent engelsk merking ble pekt ut.

49. **Original prompt:** «ja enige i begge disse»
    - **Mål:** Godkjenne de foreslåtte forenklingene.
    - **Resultat:** Gjentatte krav ble kortet ned, og den synlige merkingen ble endret til «Ubekreftet».

50. **Original prompt:** «kan du nå se over»
    - **Mål:** Kontrollere at forenklingene var gjennomført uten å miste krav.
    - **Resultat:** Den oppdaterte PRD-en ble gjennomgått.

### Oversettelse, GitHub og dokumentasjon av KI-bruk

51. **Original prompt:** «kan du nå oversette hele den oppdaterte versjonen til norsk slik at jeg kan lese gjennom hele+»
    - **Mål:** Få en full norsk oversettelse av den oppdaterte PRD-en.
    - **Resultat:** Hele PRD-en ble oversatt i samtalen.

52. **Original prompt:** «AI Study Buddy hjelper en student med å gjøre én tekstbasert PDF fra et kurs om til studiemateriell i løpet av én studieøkt. kan vi forenkle språket her?»
    - **Mål:** Forenkle formuleringen av visjonen på norsk.
    - **Resultat:** En enklere formulering ble foreslått: «AI Study Buddy hjelper studenten med å lage studieressurser fra én tekstbasert PDF i løpet av én studieøkt.»

53. **Original prompt:** «ja kan du endre det i prd fila?»
    - **Mål:** Forenkle tilsvarende setning i den engelske PRD-filen.
    - **Resultat:** Visjonssetningen ble endret i PRD-en.

54. **Original prompt:** «kan du nå oversette hele den oppdaterte versjonen til norsk»
    - **Mål:** Få en ny fullstendig norsk oversettelse etter oppdateringen av visjonen.
    - **Resultat:** En oppdatert norsk versjon ble gitt i samtalen.

55. **Original prompt:** «Ligger den oppdtaerte versjonen i vs code?»
    - **Mål:** Finne ut om den oppdaterte PRD-en lå i prosjektet som kunne åpnes i VS Code.
    - **Resultat:** Filplasseringen ble oppgitt.

56. **Original prompt:** «kan vi pushe denne til repoet mitt i github?»
    - **Mål:** Publisere PRD-endringene i GitHub-repoet.
    - **Resultat:** Endringene ble committet og pushet til `main` i `IBE160-2026/G133-magnussen`, commit `29df845`.

57. **Original prompt:** «så denne prd fila er nå grei og kan brukes videre?»
    - **Mål:** Avklare om PRD-en var klar til å brukes som grunnlag for neste fase.
    - **Resultat:** Den ble vurdert som et godt grunnlag for arkitektur og implementering, med leverandørstøtte og datahåndtering igjen til arkitekturfasen.

58. **Original prompt:** «hva heter mappa i terminal?»
    - **Mål:** Finne prosjektnavnet/mappenavnet i terminalen.
    - **Resultat:** Mappenavnet `G133-magnussen` ble oppgitt.

59. **Original prompt:** «hva med github repoet mitt?»
    - **Mål:** Finne navnet og adressen til GitHub-repoet.
    - **Resultat:** Repoet ble oppgitt som `IBE160-2026/G133-magnussen`.

60. **Original prompt:** «Jeg skal levere prosjektet AI Study Buddy i IBE160 og trenger å dokumentere KI-bruken min.

Kan du hente ut alle relevante originale prompts jeg har skrevet i denne samtalen, i kronologisk rekkefølge? Inkluder gjerne dato dersom den er tilgjengelig, hva prompten skulle oppnå, og hva resultatet ble.

Behold mine originale formuleringer. Ikke konstruer eller omskriv prompts. Oppgi dersom deler av samtalen ikke er tilgjengelige.

Presenter det i Markdown, slik at jeg kan legge det inn på GitHub.»
    - **Mål:** Lage en kronologisk oversikt over KI-bruken i prosjektet.
    - **Resultat:** Denne oversikten ble laget. Datoer per melding var ikke tilgjengelige.

## Begrensninger i oversikten

- Datoer for enkeltmeldingene var ikke tilgjengelige i samtalehistorikken.
- Lange PRD-avsnitt som ble limt inn for oversettelse, er ikke gjengitt i sin helhet. De ble behandlet som kildetekst, ikke som instruksjoner.
- Korte bekreftelser og navigeringsmeldinger som «ja», «neste» og «ok» er utelatt når de ikke inneholdt en egen konkret oppgave.
- Resultatene er oppsummert; promptene i anførselstegn er beholdt i sin opprinnelige form.

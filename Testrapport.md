# Testrapport GeoProfs

**Projectnaam: GeoProfs**

**Gemaakt door:** Angelo Mansabdar, Manuel Raaijmakers, Stijn Janssen, Alec Peters  
**Docent:** Erik Seldenthuis

---

## Inleiding
In dit document staan testscenario’s voor de GeoProfs applicatie. 
Dit is een Vue.js/Laravel applicatie die ervoor zorgt dat ze verlof aanvragen en saldo’s hiervan allemaal via een applicatie kunnen regelen in plaats van de excel sheets die ze nu handmatig moeten bij houden.
De gebruiker kan een verzoek invullen voor verlof, hierin komt de duur (datum van---tot datum). Dan kan een manager het verzoek inzien en goedkeuren of afkeuren. Ook kunen managers zien wie wanneer verlof heeft in een overzichtje.

Met deze testscenario’s kan je controleren of alles goed werkt.
Denk aan dingen zoals: laad de juiste informatie? Werken de api calls correct? Loopt alles aan beide de front-end en backend goed?
Je test de belangrijkste functies, zodat je zeker weet dat de app duidelijk, snel en betrouwbaar is voordat het live mag .

Voor het testen werk je in de volgende omgeving:
Het is een vue/laravel project in dit geval gebruiken we de jetbrains intellj en phpstorm code editor voor gemakkelijk testen.
De betrokkenen in dit geval is alleen ons groepje als tester en de tech stack waarmee je werkt is het volgende, Vue.js, Laravel, Tailwind.

 **Doelstellingen en acceptatiecriteria**
- De testen uit dit document zijn voor 80% geslaagd
- De post content wordt zonder fouten weergegeven
- De UI/UX voelt vanzelfsprekend en je hoeft niet te veel rond te zoeken
- De database calls worden correct gemaakt

De applicatie mag dus gemergd worden wanneer:  
80% van de tests uit dit document is geslaagd,  
De doelstellingen ALLEMAAL zijn behaald,  
Er geen ernstige errors zijn,  


## Test scenario 1 — Inloggen als medewerker

| **Test case ID: 1** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bevindt je op de homepagina | **Test uitgevoerd door:** Angelo Mansabdar |
| **Test case title:** Inloggen als medewerker | **Test uitgevoerd op:** - |
| **Test case description:** Je gaat inloggen als medewerker en ziet je persoonlijke dashboard | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
|---|---|---|---|---|---|---|
| 1 | Gebruiker klikt op de knop in de header "Login" | Gebruiker wordt verwezen naar de loginpagina | - | Volgens verwachting | Passed | De login button verwijst naar de loginpagina |
| 2 | Gebruiker voert gebruikersnaam in bij het label "username" | Gebruiker kan zonder problemen de username intypen | Testuser | Volgens verwachting | Passed | Het username veld is invulbaar |
| 3 | Gebruiker voert wachtwoord in bij het label "password" | Gebruiker kan zonder problemen het password intypen | Testpass | Volgens verwachting | Passed | Het passwordveld is invulbaar |
| 4 | Gebruiker klikt op de knop "Login" | Gebruiker komt met correcte gegevens op het dashboard | - | Volgens verwachting | Passed | Login geeft data goed door en werkt |

---

## Test scenario 2 — Inloggen met fout wachtwoord

| **Test case ID: 2** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bevindt je op de inlogpagina | **Test uitgevoerd door:** Angelo Mansabdar |
| **Test case title:** Inloggen met fout wachtwoord | **Test uitgevoerd op:** - |
| **Test case description:** Gebruiker geeft een fout wachtwoord op en hoort een foutmelding te zien | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
|---|---|---|---|---|---|---|
| 1 | Gebruiker vult gebruikersnaam in | Veld wordt zonder problemen ingevuld | TestUser | Volgens verwachting | Passed | Veld werkt correct |
| 2 | Gebruiker vult wachtwoord in met typefout | Veld wordt zonder problemen ingevuld | TestPass | Volgens verwachting | Passed | Veld werkt correct |
| 3 | Gebruiker klikt op de login knop | Login geeft error dat het wachtwoord niet klopt | - | Volgens verwachting | Passed | Error wordt weergegeven en login wordt niet uitgevoerd |

---

## Test scenario 3 — Verlof verzoek aanvragen

| **Test case ID: 3** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bevindt je ingelogd op het dashboard | **Test uitgevoerd door:** Alec Peters |
| **Test case title:** Verlof aanvragen | **Test uitgevoerd op:** |
| **Test case description:** Je gaat een simpel verzoek voor verlof aanvragen | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
|---|---|---|---|---|---|---|
| 1 | Gebruiker klikt op "verlof" | Verlof pop-up venster verschijnt | - | Volgens verwachting | Passed | Veld werkt correct |
| 2 | Gebruiker vult de van - tot datum in | Datum is correct geselecteerd | 10–15 oktober | Volgens verwachting | Passed | Veld werkt correct met selectie |
| 3 | Gebruiker vult de reden voor verlof in | Reden veld wordt correct ingevuld | "Test aanvraag" | Volgens verwachting | Passed | Veld werkt correct |
| 4 | Gebruiker klikt op indienen | Verlof verzoek wordt correct opgestuurd | - | Volgens verwachting | Passed | Verzoek wordt zonder error verstuurd |
| 5 | Gebruiker ziet nu in grijs het verzoek op de aangegeven datum (in afwachting) | Je ziet correct de in-afwachting status van de verlofdatum | - | Volgens verwachting | Passed | Grijze weergave van correcte datum wordt goed weergegeven |

---

## Test scenario 4 — Verlof verzoek fout invoeren

| **Test case ID: 4** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bevindt je ingelogd op het dashboard | **Test uitgevoerd door:** |
| **Test case title:** Verlof aanvragen met foutieve invoer | **Test uitgevoerd op:** |
| **Test case description:** Je gaat een verlofverzoek fout invoeren | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Gebruiker klikt op "verlof" | Verlof pop-up venster verschijnt | - | Volgens verwachting | Passed | Veld werkt correct |
| 2 | Gebruiker vult van-tot datum in | Datum is in het verleden ingevoerd | 1–6 oktober | Volgens verwachting | Passed | Datumselectie werkt correct |
| 3 | Gebruiker vult reden in | Reden veld wordt correct ingevuld | "Test aanvraag" | Volgens verwachting | Passed | Veld werkt correct |
| 4 | Gebruiker klikt op indienen | Verzoek wordt niet verzonden door ongeldige invoer | - | Volgens verwachting | Passed | Verzoek wordt niet doorgestuurd |
| 5 | Gebruiker ziet foutmelding over datum | Foutmelding: datum in verleden is ongeldig | - | Volgens verwachting | Passed | Correcte foutmelding wordt getoond |

---

## Test scenario 5 — Manager permissies

| **Test case ID: 5** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bent ingelogd als manager | **Test uitgevoerd door:**<br>**Test geschreven door:** Manuel Raaijmakers |
| **Test case title:** Manager permissies | **Test uitgevoerd op:** . |
| **Test case description:** Controleren of een manager toegang heeft tot goed/afkeuren van verlof | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Manager klikt op verlofverzoek | Dashboard toont opties voor goed/afkeuren | Seeded verlof lijst | Volgens verwachting | Passed | Dashboard toont volledige manager functionaliteiten |
| 2 | Manager klikt op "goedkeuren" | Status verandert naar goedgekeurd | Eerste aanvraag | Volgens verwachting | Passed | Status wordt aangepast |
| 3 | Manager vult reden in | Veld wordt correct ingevuld | "Test aanvraag" | Volgens verwachting | Passed | Veld werkt correct |

---

## Test scenario 6 — Werknemer permissies

| **Test case ID: 6** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bent ingelogd als werknemer | **Test uitgevoerd door:**<br>**Test geschreven door:** Manuel Raaijmakers |
| **Test case title:** Werknemer permissies | **Test uitgevoerd op:** . |
| **Test case description:** Controleren dat werknemer geen manager acties kan doen | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Gebruiker bekijkt eigen verlofaanvragen | Gebruiker ziet alleen eigen aanvragen, zonder manager-opties | Test verlofaanvraag | Volgens verwachting | Passed | Werknemer ziet geen manager-functionaliteiten |

---

## Test scenario 7 — Ophalen van een weekrooster

| **Test case ID: 7** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bent ingelogd als werknemer | **Test uitgevoerd door:**<br>**Test geschreven door:** Alec Peters |
| **Test case title:** Weekrooster Ophalen | **Test uitgevoerd op:** . |
| **Test case description:** Het rooster wordt opgehaald en toont het totale aantal werknemers, aantal op kantoor en aantal op verlof | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Werknemer gaat naar de homepagina | Pagina toont agenda met aan- en afwezigheid | - | Volgens verwachting | Passed | Pagina toont agenda met alle belangrijke informatie (werknemers, aanwezig, afwezig) |
| 2 | Werknemer klikt op > naast het weeknummer | Weeknummer wordt met 1 verhoogd en de agenda veranderd naar de volgende week | - | Volgens verwachting | Passed | Weeknummer + 1 en gaat naar volgende week |
| 3 | Werknemer klikt op < naast het weeknummer | Weeknummer wordt met 1 verminderd en de agenda veranderd naar de vorige week | - | Volgens verwachting | Passend | Weeknummer - 1 en gaat naar vorige week |
| 4 | Werknemer gaat naar week 1 en klikt op < naast het weeknummer | DE knop is grijs en werkt niet | - | Volgens verwachting | Passed | Je kan niet naar een week lager dan week 1 gaan |

---

## Test scenario 8 — Notificatie bij verlofaanvraag

| **Test case ID: 8** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bent ingelogd op een manager/admin account | **Test uitgevoerd door:** Stijn Janssen |
| **Test case title:** Notificatie verlofaanvraag | **Test uitgevoerd op:** . |
| **Test case description:** Een notificatie ontvangen dat er een verlofaanvraag aangevraagd is. | **Test status:** Geslaagd |

| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Systeem initialiseert testomgeving en "faked" de notificatie-server | Systeem is klaar om notificaties af te vangen zonder ze echt te versturen | Notification::fake() | Volgens verwachting | Passed | Notificaties worden niet echt verzonden naar externe diensten (zoals mail) |
| 2 | Er wordt een beheerder (Admin) en een medewerker (User) aangemaakt | Beiden zijn aanwezig in de database met de correcte rollen en saldo's | Admin (saldo 20), Gebruiker (saldo 5) | Volgens verwachting | Passed | Rollen zijn correct toegewezen |
| 3 | De medewerker dient een verlofaanvraag in voor een specifieke periode | De aanvraag wordt opgeslagen met de status 'aangevraagd' | 04-12-2025 t/m 05-12-2025, reden: ziekte | Volgens verwachting | Passed | Aanvraag is succesvol aangemaakt in de database |
| 4 | Het systeem verstuurt de notificatie naar de beheerder | De admin ontvangt een notificatie gekoppeld aan de zojuist gemaakte aanvraag | VerlofAangevraagdNotification | Volgens verwachting | Passed | De notificatie moet exact naar de juiste Admin-gebruiker gaan |
| 5 | Controleer of de notificatie de juiste data bevat | De notificatie bevat het ID van de specifieke verlofaanvraag van stap 3 | VerlofAanvraag ID match | Volgens verwachting | Passed | De data in de notificatie komt 100% overeen met de aanvraag |

---

## Conclusie
De testen zijn met 100% geslaagd, wat betekent dat alle branches gemerged mogen worden. De voorafgestelde eis van 80% geslaagd is hiermee behaald.

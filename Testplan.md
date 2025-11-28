# Testplan GeoProfs

**Datum: 15 - 29 sept**

**Projectnaam: GeoProfs**

**Versienummer: 0.0.5**

**Gemaakt door:** Angelo Mansabdar, Manuel Raaijmakers, Stijn Janssen, Alec Peters  
**Docent:** Erik Seldenthuis

---

# Test scenario 1 — Inloggen als medewerker

## Meta-info
| **Test case ID: 1** | **Prioriteit:** |
| --- | --- |
| **Pre-condition:** Je bevindt je op de homepagina | **Test uitgevoerd door:** Angelo |
| **Test case title:** Inloggen als medewerker | **Test uitgevoerd op:** - |
| **Test case description:** Je gaat inloggen als medewerker en ziet je persoonlijke dashboard | **Test status:** Geslaagd |

## Teststappen
| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
|---|---|---|---|---|---|---|
| 1 | Gebruiker klikt op de knop in de header "Login" | Gebruiker wordt verwezen naar de loginpagina | - | Volgens verwachting | Passed | De login button verwijst naar de loginpagina |
| 2 | Gebruiker voert gebruikersnaam in bij het label "username" | Gebruiker kan zonder problemen de username intypen | Testuser | Volgens verwachting | Passed | Het username veld is invulbaar |
| 3 | Gebruiker voert wachtwoord in bij het label "password" | Gebruiker kan zonder problemen het password intypen | Testpass | Volgens verwachting | Passed | Het passwordveld is invulbaar |
| 4 | Gebruiker klikt op de knop "Login" | Gebruiker komt met correcte gegevens op het dashboard | - | Volgens verwachting | Passed | Login geeft data goed door en werkt |

---

# Test scenario 2 — Inloggen met fout wachtwoord

## Meta-info
| **Test case ID: 2** | **Prioriteit:** |
| --- | --- |
| **Pre-condition:** Je bevindt je op de inlogpagina | **Test uitgevoerd door:** Angelo |
| **Test case title:** Inloggen met fout wachtwoord | **Test uitgevoerd op:** - |
| **Test case description:** Gebruiker geeft een fout wachtwoord op en hoort een foutmelding te zien | **Test status:** Geslaagd |

## Teststappen
| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
|---|---|---|---|---|---|---|
| 1 | Gebruiker vult gebruikersnaam in | Veld wordt zonder problemen ingevuld | TestUser | Volgens verwachting | Passed | Veld werkt correct |
| 2 | Gebruiker vult wachtwoord in met typefout | Veld wordt zonder problemen ingevuld | TestPassM | Volgens verwachting | Passed | Veld werkt correct |
| 3 | Gebruiker klikt op de login knop | Login geeft error dat het wachtwoord niet klopt | - | Volgens verwachting | Passed | Error wordt weergegeven en login wordt niet uitgevoerd |

---

# Test scenario 3 — Verlof verzoek aanvragen

## Meta-info
| **Test case ID: 3** | **Prioriteit:** |
| --- | --- |
| **Pre-condition:** Je bevindt je ingelogd op het dashboard | **Test uitgevoerd door:** |
| **Test case title:** Verlof aanvragen | **Test uitgevoerd op:** |
| **Test case description:** Je gaat een simpel verzoek voor verlof aanvragen | **Test status:** |

## Teststappen
| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
|---|---|---|---|---|---|---|
| 1 | Gebruiker klikt op "verlof" | Verlof pop-up venster verschijnt | - | Passed | Veld werkt correct |
| 2 | Gebruiker vult de van - tot datum in | Datum is correct geselecteerd | 10–15 oktober | Passed | Veld werkt correct met selectie |
| 3 | Gebruiker vult de reden voor verlof in | Reden veld wordt correct ingevuld | "Test aanvraag" | Passed | Veld werkt correct |
| 4 | Gebruiker klikt op indienen | Verlof verzoek wordt correct opgestuurd | - | Passed | Verzoek wordt zonder error verstuurd |
| 5 | Gebruiker ziet nu in grijs het verzoek op de aangegeven datum (in afwachting) | Je ziet correct de in-afwachting status van de verlofdatum | - | Passed | Grijze weergave van correcte datum wordt goed weergegeven |

---

# Test scenario 4 — Verlof verzoek fout invoeren

## Meta-info
| **Test case ID: 4** | **Prioriteit:** |
| --- | --- |
| **Pre-condition:** Je bevindt je ingelogd op het dashboard | **Test uitgevoerd door:** |
| **Test case title:** Verlof aanvragen met foutieve invoer | **Test uitgevoerd op:** |
| **Test case description:** Je gaat een verlofverzoek fout invoeren | **Test status:** |

## Teststappen
| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Gebruiker klikt op "verlof" | Verlof pop-up venster verschijnt | - | - | Passed | Veld werkt correct |
| 2 | Gebruiker vult van-tot datum in | Datum is in het verleden ingevoerd | 1–6 oktober | - | Passed | Datumselectie werkt correct |
| 3 | Gebruiker vult reden in | Reden veld wordt correct ingevuld | "Test aanvraag" | - | Passed | Veld werkt correct |
| 4 | Gebruiker klikt op indienen | Verzoek wordt niet verzonden door ongeldige invoer | - | - | Passed | Verzoek wordt niet doorgestuurd |
| 5 | Gebruiker ziet foutmelding over datum | Foutmelding: datum in verleden is ongeldig | - | - | Passed | Correcte foutmelding wordt getoond |

---

# Test scenario 5 — Manager permissies

## Meta-info
| **Test case ID: 5** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bent ingelogd als manager | **Test uitgevoerd door:**<br>**Test geschreven door:** Manuel Raaijmakers |
| **Test case title:** Manager permissies | **Test uitgevoerd op:** . |
| **Test case description:** Controleren of een manager toegang heeft tot goed/afkeuren van verlof | **Test status:** Niet uitgevoerd |

## Teststappen
| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Manager klikt op verlofverzoek | Dashboard toont opties voor goed/afkeuren | Seeded verlof lijst | - | Passed | Dashboard toont volledige manager functionaliteiten |
| 2 | Manager klikt op "goedkeuren" | Status verandert naar goedgekeurd | Eerste aanvraag | - | Passed | Status wordt aangepast |
| 3 | Manager vult reden in | Veld wordt correct ingevuld | "Test aanvraag" | - | Passed | Veld werkt correct |

---

# Test scenario 6 — Werknemer permissies

## Meta-info
| **Test case ID: 6** | **Prioriteit:** 1 |
| --- | --- |
| **Pre-condition:** Je bent ingelogd als werknemer | **Test uitgevoerd door:**<br>**Test geschreven door:** Manuel Raaijmakers |
| **Test case title:** Werknemer permissies | **Test uitgevoerd op:** . |
| **Test case description:** Controleren dat werknemer geen manager acties kan doen | **Test status:** Niet uitgevoerd |

## Teststappen
| **Stap #** | **Test stap** | **Verwacht resultaat** | **Test Data** | **Werkelijk resultaat** | **Status** | **Acceptatiecriteria** |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Gebruiker bekijkt eigen verlofaanvragen | Gebruiker ziet alleen eigen aanvragen, zonder manager-opties | Test verlofaanvraag | - | Passed | Werknemer ziet geen manager-functionaliteiten |


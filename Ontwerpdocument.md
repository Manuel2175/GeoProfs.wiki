# Project Opzet

## Inhoudsopgave
- [Groepssamenstelling](#Groepssamenstelling)
- [Tech Stack](#Tech-Stack)
- [Pilaren Criteria](#pilaren-criteria)
- [Eisen GeoProfs BV](#Eisen-Geoprofs-Bv)
- [Vragen voor productowner GeoProfs BV](#Vragen-voor-productowner-GeoProfs-BV)
- [Abuse cases](#Abuse-case)
- [Dataflowdiagramen](#Dataflowdiagramen)
- [Toelichtingkeuzes](#Toelichtingkeuzes )

## Groepssamenstelling
**Stijn Janssen:**
1. MVC Framework (dubbele punten)
2. API design
3. API testing
4. Secure coding
5. Normaliseren van data

**Alec Peters:**
1. Accessibility (a11y)
2. End-to-end testen
3. Responsive applicatie
4. Web framework *
5. CSS Framework

**Manuel Raaijmakers:**
1. MVC Framework (dubbele punten)
2. OOP gestructureerde code
3. Api design
4. Api testen
5. Secure coding

**Angelo Mansabdar:**
1. Accessibility a11y
2. Responsive applicatie
3. Web framework
4. End to end testen
5. CSS Framework


## Pilaren Criteria

| Pilaar  | Criteria           | Manier van uitvoeren |
|---------|------------------|--------------------|
| Web     | Accessibility     | Tijdens het bouwen van de applicatie rekening houden wanneer je welke h tags gebruikt en het testen met een screenreader. |
| Web     | End-To-End Testen | Eerst een testplan met testscenario’s op zetten en daarmee de echte end-to-end testen controleren. En aan het einde een test rapport maken met verbeter voorstellen. |
| Web     | Responsive App    | Als eerst het op mobiel werkend maken en daarna op desktop. Hiervoor kunnen we de MobileView extensie gebruiken in vscode, dan zien we in de workspace onze mobile view van de appplicatie. |
| Web     | Web Framewrok     | Vue.js omgeving klaarzetten en installeren, daarna basis integratie met de backend erin zetten voor we aan het werk gaan. Denk ook aan front-end validatie van bijvoorbeeld invoeren. |
| Web     | CSS Framework     | Tailwind gebruiken om components te stylen in Vue js. Soms nog steeds vanilla css op veel gebruikte tags die geen components zijn. |
| Backend | MVC Framework (dubbele punten) | Het gebruiken van laravel als mvc frameworks daarmee gebruiken we het api template zodat we gelijk kunnen starten. |
| Backend | API-Design        | We ontwerpen en bedenken de endpoints en daarin de acties die moeten gebeuren we halen uit resources welke endpoints er moeten komen. |
| Backend | API-Testing       | Api testing gebruiken we swagger reflect waarmee we endpoints gaan testen of die werken daarmee testen we al end-to-end. |
| Backend | Secure Coding     | Voor de app gaan we secure coding principes toepassen dit gaan we doen door goede authentication principes toe te passen in csrf en ook xss. |
| Backend | Normaliseren van data | Het maken van een database diagram en het goed beveiligen van data door alleen data te delen die een bepaalde gebruiker mag zien. |
| Software | OOP gestructureerde code | Door het mvc model maken we onze code oop gestructureerd we maken gebruik van classes als principe van models de models krijgen een identiteit en ook acties die kunnen worden uitgevoerd en ook bij controllers gebruiken we oop principes. |


## Abuse cases

### Sprint 1
**Inlog abuse case:**
<img width="939" height="730" alt="image" src="https://github.com/user-attachments/assets/3f9642d7-aecf-402b-bb7c-834aa77e5b55" />
Het abuse-case-diagram voor het inlogsysteem toont verschillende potentiële dreigingen, zoals brute-force-aanvallen, bots en SQL-injecties. Voor deze kwetsbaarheden zijn passende mitigerende maatregelen opgenomen:

Na vijf mislukte inlogpogingen wordt het account tijdelijk geblokkeerd. Dit beperkt de kans op succesvolle brute-force-aanvallen.

Alle gebruikersinput wordt strikt gevalideerd en geparametriseerd verwerkt, waardoor SQL-injecties worden voorkomen.

Door deze maatregelen is het systeem beter beschermd tegen geautomatiseerde bots en manipulatie van invoer.
### Sprint 2
**Abuse case verlof aanvragen:**
<img width="939" height="702" alt="image" src="https://github.com/user-attachments/assets/7a84bfc3-cdcb-4c66-a202-1adb31adf91f" />
Het abuse-case-diagram voor het verlofaanvraagsysteem identificeert meerdere kwetsbaarheden en misbruikscenario’s:

Meer verlof aanvragen dan het beschikbare saldo.
Dit kan leiden tot ongeautoriseerde afwezigheden of fouten in de planning.

Verlof aanvragen voor data in het verleden.
Dit kan worden misbruikt om registraties te manipuleren of verantwoording te ontwijken.

Onvoldoende toegangsrechten (permissies).

Een medewerker mag uitsluitend zijn eigen aanvragen en saldo inzien.

Een manager moet een volledig overzicht kunnen zien van alle medewerkers binnen zijn eigen afdeling, maar niet daarbuiten.

Deze kwetsbaarheden worden gemitigeerd door regels voor datavalidatie (zoals datumcontrole en saldochecks) en een strikt autorisatiemodel dat op rol- en afdelingsniveau bepaalt welke informatie zichtbaar en wijzigbaar is.
### Sprint 3
**Abuse case rollen:**
<img width="1420" height="820" alt="Abuse Case Rollen" src="https://github.com/user-attachments/assets/9b51d104-0394-4b43-89c5-13a46b5c61de" />
De abuse-case voor rollen en autorisatie toont hoe misbruik kan ontstaan wanneer gebruikers meer gegevens kunnen bekijken dan waarvoor zij geautoriseerd zijn. Om dit te voorkomen wordt in het systeem een middleware-laag toegepast die bij iedere aanvraag controleert welke rol de gebruiker heeft. Deze rol bepaalt strikt welke gegevens zichtbaar zijn:

Werknemer: kan uitsluitend eigen verlofaanvragen en saldo bekijken.

Manager: kan verlofaanvragen zien van alle medewerkers binnen de eigen afdeling, naast de eigen gegevens.

HR: heeft toegang tot alle verlofaanvragen binnen de organisatie.

Door deze centrale rolcontrole in de middleware wordt voorkomen dat gebruikers gevoelige gegevens van anderen kunnen inzien of manipuleren.
### Sprint 4
**Abuse case afdeling overzien:**
<img width="1447" height="693" alt="AngeloAbuseCase" src="https://github.com/user-attachments/assets/1cef90f0-e6b7-4444-8370-665bcdf65bf0" />
De abuse-case voor afdeling overzien toont hoe misbruik kan ontstaan wanneer gebruikers meer gegevens kunnen bekijken dan waarvoor zij geautoriseerd zijn. Om dit te voorkomen wordt in het systeem een check gedaan die bij iedere aanvraag controleert welke rol de gebruiker heeft. Deze rol bepaalt strikt welke gegevens zichtbaar zijn:

Werknemer: kan uitsluitend eigen rooster zien en bezetting van eigen afdeling saldo bekijken.

Manager: kan alles zien van iedereen binnen zijn/haar afdeling en enkel de roosters van externe afdelingen, naast de eigen gegevens.

HR: heeft toegang tot alles binnen de organisatie.

Door deze check uit te voerek voorkom je dat gebruikers gevoelige gegevens van anderen kunnen inzien of manipuleren.

## Dataflowdiagrammen

**dataflow verlofaanvragen:**
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/4209c9f5-b8ca-4ff8-8cba-4deb89e09017" />

**Dataflow Diagram verlof goedkeuren/afkeuren als manager:**
<img width="1491" height="756" alt="Goedkeuren_Afkeuren Manager" src="https://github.com/user-attachments/assets/abcf7da0-1c19-4c10-98e6-3b9b90d3644b" />
Het verlof goedkeuren/afkeuren kan alleen gedaan worden door een manager, waarbij de pagina als eerste de aangevraagde verloven ophaalt uit de verlofs_aanvraags tabel in de database samen met de users om persoonsgegevens te laten zien. Nadat dat opgehaald wordt dan wordt het teruggegeven aan de manager, waar de manager verder een specifieke aanvraag kan selecteren en de keuze heeft om hem goed of af te keuren. Bij het afkeuren heb je een optionele optie om een reden mee te geven, maar beide worden uiteindelijk naar de verlofs_aanvraags tabel gestuurd met een aangepaste status. Als laatste wordt de veranderde status teruggegeven bij het ophalen van de data, zodat de pagina update en je alleen de verloven kan zien met aangevraagd als status.  

**dataflow inloggen:**
<img width="1347" height="670" alt="AngeloDFD()goed" src="https://github.com/user-attachments/assets/486d116c-9432-427c-a1a0-02c6d05aab6e" />
De dataflow diagram voor inloggen gaat door alle stappen heen. hier zie je dat een verzoek altijd voor authorisatie langs de database afkomt.
En dan pas de volgende stappen mag zetten en verder gaat controleren op de user en eventuele rollen / permissies.
Is je inlog foutief? Dan ga je ook niet verder de stappen of site in en keer je gelijk terug naar de start van de login cyclus.
  
**Als werknemer wil ik een reden voor mijn verlof kunnen opgeven, zodat mijn manager weet waarom ik afwezig ben.**

<img width="1480" height="541" alt="dfd" src="https://github.com/user-attachments/assets/b366a414-5c03-462b-9ffb-de360ab71b2c" />
Deze dataflowdiagram wordt gebruikt voor de user story om de reden aan te geven aan de manager. Als eerste wordt het verlof aangevraagd door de medewerker daarna kan de manager dit bekijken bij een overzicht daarbij ziet hij de reden. Door de desbetreffende reden kan de manager bepalen of het een geldige reden is. Dan keurt hij het goed en veranderd de status naar goedgekeurd. Of de manager vindt de reden niet goed en keurt hem af.

## Wireframes

**Link naar wireframe:**
https://www.figma.com/design/ZTiTiymkFRkqdj0wFXQSwc/GeoProfs-Wireframes?node-id=0-1&t=QSnAMpRpEIOP6xv7-1

## Tech Stack

**Trello – Planning**
We hebben gekozen om een trello bord te maken in Github met de scrum methode, om zo duidelijk te hebben wat de specifieke eisen zijn, waar we mee bezig zijn, wat we gedaan hebben en wat nog gedaan moet worden.

We hebben voor de kollommen: User Stories, Backlog, Doing, Testing en Done gekozen. We hebben voor deze gekozen, omdat we dan duidelijk de algemene eisen hebben in user stories, daarna naar concrete taken vertaald in de backlog en tot slot bij te houden hoever we met wat zijn.

We gaan de taken verdelen op basis van het gekozen criterium vanuit de pilaren. Zo doen Stijn en Manuel vooral de backend, waarbij Manuel ook nog software doet en Angelo en Alec werken vooral aan het web.

**XYX – Framework/component/onderdeel/tool/taal/IDE/library/plugin/…**  
Frameworks:
- Laravel
- Vue.js
- Tailwind css

Test frameworks:
- Cypress end-to-end (Testen front-end)
- Pest unit testing (testen backend)
- Zed attack proxy (Security testing)

Plugins:
- Laravel permission plugin
- Laravel excel plugin

Versie beheer:
- Git

Planning:
- Github

Ontwerp:
- Swagger api hub design (Api design)
- Drawio (Database design)

Als techstack hebben we gekozen om een full stack webapplicatie te maken voor het geoprofs verlofregistratie systeem als backend hebben we gekozen om een laravel api te bouwen die we kunnen gebruiken in onze Vue.js front-end. We hebben Vue.js gekozen, omdat het te integreren is met Laravel. Als test stack gebruiken we cypress voor front-end, pest voor backend en swagger voor de api. Als plugin hebben we al besloten om laravel permission plugin te gebruiken voor role based management daarmee kan je rollen toewijzen aan gebruikers wat makkelijk werkt. Voor versiebeheer gebruiken we git dat werkt voor ons het beste en hebben we de meeste ervaring mee. Voor de planning hebben we gekozen voor github dit is nieuw en werkt goed en ook makkelijker dan trello volgens ons.

**GIT – Versie Beheer + Werkplanning**
Manuel Raaijmakers, Alec Peters, Stijn Janssen, Angelo Mansabdar en Eric Seldenthuis  
Public met invites en MIT license  
We gebruiken de standaard laravel .gitignore en Vue js .gitignore  
Standaard OOP-principes  
Feature based branches die afsplitsen van een frontend en backend branch.  
Elke functie commit en eind van dag commit  
Nooit gelijk mergen op GitHub, eerst een pull request maken die de ander bekijkt en vervolgens goed of afkeurt met comments erop.  
Acceptatiecriteria staan binnen userstories als subissues je kan ze ook vinden binnen de no status tab maar daar staan ze chaotisch en ik kan die tab niet weghalen

**DoD (Definition of Done):**  
Elke feature moet af zijn en getest zijn voordat je een pull request mag maken, de code moet de Vue js en Laravel conventies volgen.

**Fron-end sprint planning werkafspraken:**  
- Maken van wireframe in figma
- Cypress integratie testen uitwerken volgens het testplan
- Cypress end-to-end testen uitwerken volgens het testplan

**Backend sprint planning werkafspraken:**  
- Maken database diagram
- Endpoints bedenken/ontwerpen api
- Coderen controllers, models en migrations op basis van ontwerp
- Integratie testen pest op basis van testscenario’s
- ZED attack proxy test maken (Alleen als authenticatie en veiligheidsrisico’s aanwezig zijn)
- Swagger goed documenteren en uitproberen endpoints


## Vragen voor productowner GeoProfs BV

- Welke tool kan je het beste gebruiken voor api design?  
- Is er een design dat je moet volgen of moeten we die zelf maken?  
- Op welke manier moeten we laten zien dat we aan de criteria gewerkt hebben?  
- Tot hoeveel diepgang moeten de taken op trello?  
- Wat zijn handige conventies om aan te houden?  
- Aangeven dat Angelo vaak afwezig is


## Eisen GeoProfs BV

**Werknemer:**  
- Als werknemer wil ik de verlofplanning van mijn eigen afdeling kunnen bekijken, zodat ik rekening kan houden met de planning van mijn collega’s.  
- Als werknemer wil ik online verlof kunnen aanvragen via mijn computer of smartphone, zodat ik mijn verlof gemakkelijk digitaal kan regelen.  
- Als werknemer wil ik een reden voor mijn verlof kunnen opgeven, zodat mijn manager weet waarom ik afwezig ben.  
- Als werknemer wil ik mijn resterende verlofsaldo kunnen inzien, zodat ik weet hoeveel verlofdagen ik nog over heb.  

**Werknemer/ Werkgever:**  
- Als gebruiker wil ik veilig kunnen inloggen, zodat mijn persoonlijke gegevens beschermd zijn.  
- Als gebruiker wil ik mijn profiel kunnen beheren, zodat mijn gegevens up-to-date blijven.  

**Werkgever:**  
- Als gebruiker wil ik een specifieke rol toegewezen krijgen, zodat ik alleen zie en kan wat voor mij van toepassing is.  
- Als administrator wil ik een audit trail kunnen inzien, zodat ik kan controleren wie welke acties heeft uitgevoerd in het systeem.  
- Als medewerker wil ik automatisch op de hoogte worden gebracht van de status van mijn verlofaanvraag, zodat ik direct weet waar ik aan toe ben.  

## Toelichting keuzes 

 

**Inloggen :**

Bij het inloggen maak je meerdere controles voordat je uberhaupt een gebruiker doorlaat.  
 De flow ziet er ongeveer zo uit: 

1. Controleren of de gebruiker al is ingelogd 
 Dit voorkomt dubbele handelingen. Als er bijvoorbeeld al een geldige sessie of token bestaat, hoeft de gebruiker niet opnieuw zijn gegevens in te voeren.   
 Dit verbetert zowel de gebruikservaring als de performance. 

2. Gegevens valideren via de API 
 Zodra iemand inlogt, stuurt de front end de ingevulde gegevens door naar de server.  
 De front end vertrouwt niet op eigen logica om rechten te bepalen  dat is bewust.  
 De server bepaalt of de gegevens kloppen, en welke rol daarbij hoort.  

3. Gebruikers met verschillende rollen naar de juiste omgeving sturen
 Denk aan medewerker vs admin.  
 Een medewerker mag nooit zomaar in een admin dashboard komen, zelfs niet per ongeluk.  
 Daarom laat je zowel aan de front-end kant als aan de back end kant controles uitvoeren:  
    a. De front end om gebruikerservaring te sturen (bijv de juiste pagina tonen)  
    b. De back end als harde beveiligings laag die ongewenste toegang onmogelijk maakt. 


**Verlof aanvragen :**

Dit kan Alec evt nog aanvullen mischien  
 maar ik kan alvast aangeven. 

- Je valideert in de front end al basisdingen zoals verplichte velden. 

- Vervolgens stuur je de aanvraag naar de API omdat alleen de server kan bepalen: 

  - Of de gebruiker verlof mag aanvragen. 

  - Of de data klopt met bestaande afspraken (bijv saldo, data, overlapping). 



**Afdeling inzien als manager :**

De reden dat je eerst controleert op rol + loginstatus is om de gebruiker direct te sturen naar waar hij of zij hoort  dus de flow is:
1.	Is deze gebruiker ingelogd?
 Zo niet  terug naar de loginpagina.  
 Dit voorkomt dat iemand rechtstreeks een URL probeert te openen.

2.	Is deze gebruiker een manager?
 Zo niet  naar het medewerkersdashboard.  
 Je voorkomt hiermee dat medewerkers schermen zien die niet voor hen bedoeld zijn.

3.	De API opnieuw aanroepen voor correcte gegevens per afdeling  
 Dit doe je bewust, omdat:  
    a.	Afdelingsinformatie dynamisch is (kan veranderen medewerkers verplaatst, etc).   
    b.	Je nooit vertrouwt op lokaal opgeslagen of “oude” data.  
    c.	De beveiliging van deze data belangrijk is (alleen een manager mag het zien).  

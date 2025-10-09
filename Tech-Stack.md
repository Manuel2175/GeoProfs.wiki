# Tech Stack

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

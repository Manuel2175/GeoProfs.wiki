# Project Opzet

## Inhoudsopgave
- [Groepssamenstelling](./Groepssamenstelling)
- [Tech Stack](./Tech-Stack)
- [Pilaren Criteria](./Pilaren-Criteria)
- [Eisen GeoProfs BV](./Eisen-GeoProfs-BV)
- [Vragen voor productowner GeoProfs BV](./Vragen-voor-productowner-GeoProfs-BV)
- [Abuse cases](./Abuse-cases)
- [Dataflowdiagramen](./Dataflowdiagramen)
# Groepssamenstelling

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


# Pilaren Criteria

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


# Abuse cases

**Inlog abuse case**
<img width="939" height="730" alt="image" src="https://github.com/user-attachments/assets/3f9642d7-aecf-402b-bb7c-834aa77e5b55" />

**Abuse case verlof aanvragen:**
<img width="939" height="702" alt="image" src="https://github.com/user-attachments/assets/7a84bfc3-cdcb-4c66-a202-1adb31adf91f" />

Dataflowdiagrammen:
dataflow verlofaanvragen:
<img width="1000" height="550" alt="image" src="https://github.com/user-attachments/assets/4209c9f5-b8ca-4ff8-8cba-4deb89e09017" />


# API Ontwerpdocument

## Inhoud
- [Endpoints](#endpoints)
  - [Sprint 1 – Basis Login](#sprint-1--basis-login)
  - [Sprint 2 – Verlofaanvragen en Reden Aanvraag Verlof](#sprint-2--verlofaanvragen-en-reden-aanvraag-verlof)
  - [User Stories](#user-stories)
  - [Sprint 3](#sprint-3)
- [Data Modeling](#data-modeling)
- [Middleware’s](#middlewares)
  - [Eigen Middleware’s](#eigen-middlewares)
  - [Gebruikte Middleware’s](#gebruikte-middlewares)

---

## Endpoints
De endpoints zijn cruciaal voor de API.  
Bij iedere sprint hebben we endpoints bedacht; deze hebben een beschrijving en een HTTP-method.

---

### Sprint 1 – Basis Login
Deze endpoints zijn gemaakt om een veilig en goed inlogproces te creëren doormiddel van sanctum tokens is de inlog gemaakt om te werken met sessies waardoor het veilig is. De 3 routes die gemaakt zijn het aanmaken van de sessie , verwijderen en verkijgen van auth user
| Method | Route | Beschrijving |
|:--------|:------|:--------------|
| **POST** | `/auth/request` | Authenticate user |
| **DELETE** | `/auth/request` | Destroy authenticated session |
| **GET** | `/auth/request` | Verkrijgen authenticated user |

---

### Sprint 2 – Verlofaanvragen en Reden Aanvraag Verlof
Deze endpoints leggen een basis voor verlofaanvragen met het aanmaken van een aanvraag en het verkrijgen van alle verlofaanvragen die behoren bij een specifieke gebruiker. Daarnaast kan je nu ook een specifieke verlofaanvraag ophalen doormiddel van de id mee te geven in de endpoint.
| Method | Route | Beschrijving |
|:--------|:------|:--------------|
| **POST** | `/user/{user}/verlofaanvraag` | Aanvragen verlof |
| **GET** | `/user/{user}/verlofaanvraag` | Verkrijgen aanvragen, goedkeuringen en afwijzingen van een user |
| **GET** | `/user/{user}/verlofaanvraag/{verlofaanvraag}` | Verkrijgen specifieke verlofaanvraag van gebruiker, inclusief status |

---

## User Stories

### User Story 1
****Als gebruiker wil ik een specifieke rol toegewezen krijgen, zodat ik alleen zie en kan wat voor mij van toepassing is.****
<br>
Met deze specifieke endpoint worden alle gebruikers opgehaald met daarbij alle informatie van de gebruiker inclusief rol
| Method | Route | Beschrijving |
|:--------|:------|:--------------|
| **GET** | `/user` | Verkrijgen gebruikers met desbetreffende informatie |

---

### User Story 2
****Als manager wil ik verlofaanvragen van mijn teamleden kunnen inzien en beoordelen, zodat ik deze kan goedkeuren of afwijzen.****
<br>
Met deze userstory staan 3 endpoints centraal de eerste wordt gebruikt om een gebruiker op te halen door in de frontend een gebruiker id mee te geven in de endpoint. De andere 2 endpoints focussen op het goedkeuren en afkeuren van de verlofaanvraag dit wordt gedaan door een update request. De status wordt veranderd naar goedgekeurd of afgekeurd.
| Method | Route | Beschrijving |
|:--------|:------|:--------------|
| **GET** | `/user/{user}` | Verkrijgen personeelsgegevens van specifieke gebruiker |
| **PUT** | `/user/{user}/verlofaanvraag/{verlofaanvraag}/reject` | Afkeuren verlofaanvraag en veranderen status naar afgekeurd |
| **PUT** | `/user/{user}/verlofaanvraag/{verlofaanvraag}/approve` | Goedkeuren verlofaanvraag en veranderen status naar goedgekeurd |

---

## Data Modeling (ERD)
De erd is gemaakt om een overzicht te krijgen hoe de data is opgeslagen de erd bevat relationships waardoor het een relational database is. De erd bestaat uit 2 tabellen namelijk verlofaanvraag en user. De verlofaanvraag tabel bestaat uit onder andere de status en ook de relatie tot een gebruiker. De user tabel bevat alle basis velden die al gemaakt worden door laravel alleen het verlofsaldo wordt toegevoegd. Het rooster_user tabel is een koppeltabel om ervoor te zorgen dat een weekrooster gekoppeld wordt aan een gebruiker door deze koppeling ligt er een belongstomany relatie tussen deze 2 tabellen. Het rooster_week tabel bevat het weeknummer en een has_many relatie tussen rooster_dag tabel waardoor alle dagen in de week zitten. Door de koppeltabel is de gebruiker al automatisch gekoppeld aan het rooster wat handig en efficiënt werkt. De rooster dag tabel bevat een belongs_to relatie die ervoor zorgt dat de tabel behoort tot een week. De tabel bevat ochtend en middag dit wordt aanwezig of afwezig (true/false) op basis van goedgekeurd verlof. Ook heeft het een kolom waarin staat welke dag het is.
<img width="1454" height="540" alt="image" src="https://github.com/user-attachments/assets/4b66b77c-0dc4-4893-bcbc-268d1a514f03" />
De volgende diagram toont de datamodellen en hun relatie:

**Relatie:**  
Een *Verlofaanvraag* **behoort toe aan** één *User* (BelongsTo-relatie).

---

### **Tabel: User**

| Kolom | Type | Omschrijving |
|:--------|:------|:--------------|
| **id** | pk | Primaire sleutel |
| **voornaam** | String | Voornaam van de gebruiker |
| **achternaam** | String | Achternaam van de gebruiker |
| **verlofSaldo** | int | Aantal verlofdagen beschikbaar |
| **wachtwoord** | String | Wachtwoord van de gebruiker |
| **rol** | String | Rol van de gebruiker (bijv. admin, HR, manager, medewerker) |

---

### **Tabel: Verlofaanvraag**

| Kolom | Type | Omschrijving |
|:--------|:------|:--------------|
| **id** | pk | Primaire sleutel |
| **userId** | fk | Verwijst naar `User.id` |
| **reden** | varchar(255) | Reden van de verlofaanvraag |
| **startdatum** | date | Startdatum van het verlof |
| **einddatum** | date | Einddatum van het verlof |
| **status** | enum | Status van de aanvraag (bijv. aangevraagd, goedgekeurd, afgekeurd) |
| **afkeuringsreden** | varchar(255) | Optionele reden bij afkeuring |

---

## Middleware’s

### Eigen Middleware’s

<html>
<body>
<!--StartFragment--><html><head></head><body>
Naam | Beschrijving | Error(s) | Condities | Acties
-- | -- | -- | -- | --
checkRole | Controleert of de gebruiker de juiste rol heeft (admin, HR of manager) | Restricted access error (403) | 1. Gebruiker moet authenticated zijn.2. Gebruiker moet minimaal één geldige rol hebben (admin, HR of manager). | Indien één of meerdere condities niet kloppen, krijgt de gebruiker geen toegang tot de betreffende route.
checkManagement | Controleert of de gebruiker bevoegd is om managementfunctionaliteiten te gebruiken | Restricted access error (403) | 1. Gebruiker moet authenticated zijn.2. Gebruiker moet manager of HR zijn. | Indien de gebruiker niet voldoet aan de condities, wordt toegang tot managementroutes geweigerd.

</body></html><!--EndFragment-->
</body>
</html>

---

### Gebruikte Middleware’s
- **auth:sanctum** → Voor beveiligde, geauthenticeerde pagina’s.

---

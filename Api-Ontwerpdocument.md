# API Ontwerpdocument

## Inhoud
1. Endpoints  
2. Sprint 1 – Basis Login  
3. Sprint 2 – Verlofaanvragen  
4. Data Modeling  

---

## 1. Endpoints

De endpoints zijn cruciaal voor de API.  
Voor elke sprint zijn specifieke endpoints ontworpen met een beschrijving en HTTP-methode.

---

### Sprint 1 – Basis Login

| Methode | Route | Beschrijving |
|----------|--------|--------------|
| **POST** | `/auth/request` | Authenticeer gebruiker |
| **DELETE** | `/auth/request` | Verwijder geauthenticeerde sessie |
| **GET** | `/auth/request` | Verkrijg informatie van geauthenticeerde gebruiker |

---

### Sprint 2 – Verlofaanvragen

*(Nog in te vullen – beschrijf endpoints voor het aanvragen, bekijken en goedkeuren van verlofaanvragen)*

| Methode | Route | Beschrijving |
|----------|--------|--------------|
| **POST** | `/leave/request` | Maak een nieuwe verlofaanvraag aan |
| **GET** | `/leave/requests` | Haal alle verlofaanvragen van een gebruiker op |
| **GET** | `/leave/request/{id}` | Bekijk details van één specifieke verlofaanvraag |
| **PUT** | `/leave/request/{id}` | Werk een bestaande verlofaanvraag bij |
| **DELETE** | `/leave/request/{id}` | Verwijder een verlofaanvraag |

---

## 2. Data Modeling

Hieronder wordt het datamodel weergegeven dat gebruikt wordt voor de API.

### Entiteiten

#### **User**
| Veld | Type | Beschrijving |
|------|------|---------------|
| `id` | Integer | Unieke identificatie van de gebruiker |
| `name` | String | Naam van de gebruiker |
| `email` | String | E-mailadres van de gebruiker |
| `password` | String | Versleuteld wachtwoord |
| `role` | String | Rol van de gebruiker (bijv. admin, medewerker) |

#### **LeaveRequest**
| Veld | Type | Beschrijving |
|------|------|---------------|
| `id` | Integer | Unieke ID van de aanvraag |
| `user_id` | Integer | Verwijzing naar de gebruiker |
| `reason` | String | Reden van de verlofaanvraag |
| `start_date` | Date | Startdatum van het verlof |
| `end_date` | Date | Einddatum van het verlof |
| `status` | String | Status van de aanvraag (pending, approved, rejected) |
| `created_at` | Timestamp | Datum waarop de aanvraag is gemaakt |
| `updated_at` | Timestamp | Laatste wijziging van de aanvraag |

---

### Relaties
- **Een gebruiker** kan meerdere **verlofaanvragen** hebben.  
  → *User (1) hasMany Verlofaanvragen*
  → *Verlofaanvraag (1) belongsTo User*

---

## 3. Opmerkingen
- API-authenticatie verloopt via sessie of token (afhankelijk van implementatie).  
- Verdere endpoints (zoals adminbeheer of rapportages) kunnen in latere sprints toegevoegd worden.

---
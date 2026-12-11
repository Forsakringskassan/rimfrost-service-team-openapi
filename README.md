# rimfrost-service-team-openapi

OpenAPI-specifikation för Team API.

API:et tillhandahåller metoder för att:
- Hämta de team som en individ tillhör (`POST /individ/team`). Individen skickas som `Idtyp { typId, varde }` i request-bodyn, så att identiteten (t.ex. ett personnummer) inte syns i URL:er och åtkomstloggar
- Hämta alla individer som är medlemmar i ett givet team

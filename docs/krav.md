# Krav — rimfrost-service-team-openapi

## FKPOC-1610 — Path-parametrar `{typId}/{varde}` (0.2.0)

### Bakgrund

Identitet (typ + värde) beskrivs med komponenten `Idtyp { typId, varde }` i Rimfrosts kontrakt. `GET /individ/{idTyp}/{idVarde}/team` är det enda kontraktet med identitet i path, och parametrarna hade andra namn än fälten i `Idtyp`. Normen och övriga avvikare beskrivs i berättelsen FKPOC-1596.

### Krav

- **IDN-FR-07.1** Path-parametrar som bär en identitet ska heta `typId` och `varde`, så att `GET /individ/{idTyp}/{idVarde}/team` blir `GET /individ/{typId}/{varde}/team`.
- **IDN-FR-07.2** Parameterbeskrivningar, 400-beskrivningen och övriga texter i team-openapi ska använda `typId`/`varde`.
- **IDN-FR-07.3** Kontraktet ska släppas i en ny version (0.2.0) med en CHANGELOG-post. Posten ska säga att URL:en och wire-formatet är oförändrade och att bara parameternamnen ändras.

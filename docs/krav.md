# Krav — rimfrost-service-team-openapi

## FKPOC-1610 — Path-parametrar `{typId}/{varde}` (0.2.0) — ersatt av FKPOC-1627

### Bakgrund

Identitet (typ + värde) beskrivs med komponenten `Idtyp { typId, varde }` i Rimfrosts kontrakt. `GET /individ/{idTyp}/{idVarde}/team` är det enda kontraktet med identitet i path, och parametrarna hade andra namn än fälten i `Idtyp`. Normen och övriga avvikare beskrivs i berättelsen FKPOC-1596.

### Krav

- **IDN-FR-07.1** Path-parametrar som bär en identitet ska heta `typId` och `varde`, så att `GET /individ/{idTyp}/{idVarde}/team` blir `GET /individ/{typId}/{varde}/team`.
- **IDN-FR-07.2** Parameterbeskrivningar, 400-beskrivningen och övriga texter i team-openapi ska använda `typId`/`varde`.
- **IDN-FR-07.3** Kontraktet ska släppas i en ny version (0.2.0) med en CHANGELOG-post. Posten ska säga att URL:en och wire-formatet är oförändrade och att bara parameternamnen ändras.

## FKPOC-1627 — `POST /individ/team` med `Idtyp` i bodyn (0.3.0)

### Bakgrund

0.2.0 bytte bara namn på path-parametrarna, men identiteten (t.ex. ett personnummer) låg fortfarande i URL:en och hamnade därmed i URL:er och åtkomstloggar. Enligt beslut 2026-12-10 ersätts GET av en POST med identiteten i bodyn, enligt samma mönster som OUL:s `POST /uppgifter/individ/unassignable`. IDN-FR-07.1–07.3 nedan ersätter kraven för 0.2.0 ovan.

### Krav

- **IDN-FR-07.1** `GET /individ/{typId}/{varde}/team` ska ersättas av `POST /individ/team` (operationId `postIndividTeam`) med request-bodyn `PostIndividTeamRequest { individ: Idtyp }`, där `individ` är obligatoriskt. Ingen identitet får ligga i path eller query.
- **IDN-FR-07.2** GET-endpointen tas bort i samma version, utan övergångsperiod. Svaret `PostIndividTeamResponse { team: Team[] }` och statuskoderna 400/404/500 är oförändrade i innehåll. 400 beskrivs som saknad eller ogiltig individ. `GET /team/{teamId}/individer` är oförändrad.
- **IDN-FR-07.3** Kontraktet ska släppas som en ny brytande version (0.3.0) med en CHANGELOG-post som säger att GET ersätts av POST så att personuppgifter inte syns i URL:er.

## 0.3.0 (2026-12-14)

### Features

-  replace GET /individ/{typId}/{varde}/team with POST /individ/team taking Idtyp in the body, so personal data no longer appears in URLs and access logs (breaking, FKPOC-1627) ([48ac6](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/48ac65a7bf8c8c7) LisaWedin_Ductus)  

### Bug Fixes

-  åtgärda review-kommentarer (FKPOC-1627) ([7507e](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/7507ec18d69e9a3) LisaWedin_Ductus)  

### Other changes


## 0.2.0 (2026-12-10)

### Features

-  rename team path params to {typId}/{varde}, URL and wire format unchanged, only parameter names change (FKPOC-1610) ([dc4d0](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/dc4d0c01159a2e8) LisaWedin_Ductus)  

### Bug Fixes

-  åtgärda review-kommentarer (FKPOC-1610) ([04759](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/04759592e1dbb36) LisaWedin_Ductus)  
-  **deps**  update jackson monorepo ([acbbc](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/acbbc7acfca3152) renovate[bot])  

### Dependency updates

- update forsakringskassan/.github digest to 1c8b290 ([5fe3e](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/5fe3efdc407b4d5) renovate[bot])  
### Other changes


## 0.1.3 (2026-10-27)

### Bug Fixes

-  Replace github workflows ([5c9df](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/5c9df2e1eac913d) Lars Persson)  

## 0.1.2 (2026-09-30)

### Bug Fixes

-  remove hasSidPermission endpoint from Team API ([13964](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/1396452ccf5805b) Ulf Slunga)  

## 0.1.2 (2026-09-30)

### Bug Fixes

-  remove hasSidPermission endpoint from Team API ([13964](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/1396452ccf5805b) Ulf Slunga)  

## 0.1.1 (2026-08-31)

### Bug Fixes

-  rename to hasSidPermission ([2beb1](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/2beb1e7006df1d7) Nils Elveros)  
-  replace getBehorigheter with hasSidPermission ([eda6d](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/eda6d96e3517d1e) Nils Elveros)  

## 0.1.0 (2026-08-25)

### Features

-  add GET /individ/{idTyp}/{idVarde}/behorigheter endpoint ([e4731](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/e4731a23982aac2) LisaWedin_Ductus)  

## 0.0.2 (2026-08-19)

### Bug Fixes

-  correct group to se.fk.rimfrost.team and bump version to 0.0.2 ([706e2](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/706e2b217c5c09b) Ulf Slunga)  

# rimfrost-service-team-openapi changelog

Changelog of rimfrost-service-team-openapi.

## 0.0.1 (2026-08-12)

### Bug Fixes

-  add initial Team API OpenAPI spec ([a263d](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/a263d858f7a5cf0) Ulf Slunga)  

### Other changes

**Create gradle-release.yaml**


[15cf7](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/15cf71f7f785d41) Ulf Slunga *2026-08-10 08:21:31*

**Create gradle-ci.yaml**


[a6f09](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/a6f095d7d66fc4f) Ulf Slunga *2026-08-10 08:20:53*

**Create CODEOWNERS**


[e00b9](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/e00b91b3a5db8d8) Ulf Slunga *2026-08-10 08:20:04*

**Initial commit**


[d1e2c](https://github.com/Forsakringskassan/rimfrost-service-team-openapi/commit/d1e2ce24518b11e) Ulf Slunga *2026-08-10 08:16:07*



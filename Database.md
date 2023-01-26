## 5. Database Schema

PIPS is powered by the PostgreSQL server with PostgreSQL database.

```shell
[pips-user@localhost ~]$ psql --version
psql (PostgreSQL) 9.2.24
```

The entity relationship diagram is shown below.

![ERD](pips_db.png)

### All Tables

| Name                          |  Rows |  Auto_increment | Comment                                                                            |
|-------------------------------|------:|----------------:|------------------------------------------------------------------------------------|
| activity_log                  |     0 |               1 | Table to store activity logs of users                                              |
| agencies                      |    18 |              20 | Table for agencies: OSEC, Attached Agencies and Attached Corporations              |
| agendas                       |     8 |               9 | Reference table for socioeconomic agenda                                           |
| announcements                 |     0 |               1 | Table to store site-wide announcements                                             |
| approval_levels               |     6 |             100 | Reference table for level of approval in NEDA                                      |
| bases                         |     7 |               8 | Reference table for basis for implementation                                       |
| categories                    |     4 |             100 | Reference table for categories based on 2TBA of DBM                                |
| checklists                    |     0 |               1 | Table for storing validation results                                               |
| cip_types                     |     9 |             100 | Reference table for typology of CIP                                                |
| colors                        |   373 |             374 | Table for colors in hex code                                                       |
| comments                      |     0 |               1 | Table for storing comments                                                         |
| commodities                   |    43 |              44 | Reference table for commodities                                                    |
| failed_jobs                   |     0 |               1 | Table for failed jobs                                                              |
| financial_accomplishments     |     0 |               1 | Table for financial accomplishments of PAPs: NEP, GAA, Disbursement                |
| fs_infrastructures            |     0 |               1 | Table for infrastructure cost per funding source                                   |
| fs_investments                |     0 |               1 | Table for investment cost breakdown per funding source                             |
| fs_statuses                   |     4 |             100 | Reference table for status of feasibility study                                    |
| funding_institutions          |    51 |              52 | Reference table for funding institutions                                           |
| funding_sources               |     7 |               8 | Reference table for funding sources                                                |
| gads                          |     5 |             100 | Reference table for level of gender and development responsiveness                 |
| implementation_modes          |     6 |             100 | Reference table for modes of implementation                                        |
| infrastructure_indicators     |    57 |              58 | Reference table for infrastructure indicators                                      |
| infrastructure_sectors        |    26 |              27 | Reference table for infrastructure sectors/subsectors                              |
| jobs                          |     0 |               1 | Table for queued jobs                                                              |
| locations                     |    99 |             100 | Reference table for regions and provinces                                          |
| migrations                    |     0 |                 |                                                                                    |
| model_has_permissions         |     0 |                 |                                                                                    |
| model_has_roles               |   232 |                 |                                                                                    |
| nafmip_outputs                |     7 |             100 | Reference table for NAFMIP outputs                                                 |
| notifications                 |     0 |                 | Table for notifications                                                            |
| oauth_access_tokens           |     0 |                 |                                                                                    |
| oauth_auth_codes              |     0 |                 |                                                                                    |
| oauth_clients                 |     0 |               1 |                                                                                    |
| oauth_personal_access_clients |     0 |                 |                                                                                    |
| oauth_refresh_tokens          |     0 |                 |                                                                                    |
| office_reviewer               |   115 |                 | Table for reviewers (IPD staff) assigned per office                                |
| offices                       |    59 |              60 | Table for storing offices (lower level OUs that submit PAPs to PIPS)               |
| operating_units               |    41 |              42 | Table for operating units based on PREXC structure                                 |
| password_resets               |     0 |                 | Table for password reset token                                                     |
| pdp_chapters                  |    25 |              26 | Reference table for chapters of the Philippine Development Plan                    |
| pdp_strategies                |    39 |             100 | Reference table for PDP strategies provided by PPD                                 |
| permissions                   |     0 |               1 |                                                                                    |
| personal_access_tokens        |     0 |               1 | Table for storing personal access tokens for Laravel Passport                      |
| pipol_statuses                |     6 |               7 | Reference table for status in the PIPOL System                                     |
| pips_statuses                 |     4 |               5 | Reference table for status of submission of PAP in PIPS                            |
| preparation_documents         |     6 |             100 | Reference table for project preparation documents                                  |
| prerequisites                 |    10 |              11 | Table for status of implementation readiness (under TRIP)                          |
| prexcs                        |   564 |             565 | Reference table for PREXC programs/subprograms/activities                          |
| programs                      |    15 |             100 | Table for banner programs under OSEC                                               |
| project_agenda                |     0 |                 | Table to store relationship between PAP and socioeconomic agenda                   |
| project_basis                 |     0 |                 | Table to store relationship between PAP and basis for implementation               |
| project_commodity             |     0 |                 | Table for storing relationship between PAP and commodity                           |
| project_funding_institution   |     0 |                 | Table to store relationship between PAP and funding institutions                   |
| project_funding_source        |     0 |                 | Table to store relationship between project and funding source                     |
| project_infra_indicator       |     0 |                 | Table to store relationship between PAP and infrastructure sector                  |
| project_infrastructure_sector |     0 |                 | Table for storing relationship between project and infrastructure sector/subsector |
| project_issues                |     0 |               1 | Table for automatically generated issues                                           |
| project_location              |     0 |                 | Table for storing relationship between project and location                        |
| project_nafmip_output         |     0 |                 | Table for storing relationship between PAP and NAFMIP outputs                      |
| project_operating_unit        |     0 |                 | Table for storing implementing units of PAPs                                       |
| project_pdp_chapter           |     0 |                 | Table for storing relationship between PAP and other PDP chapters                  |
| project_pdp_strategy          |     0 |                 | Table for storing relationship between PAP and PDP strategy                        |
| project_prerequisite          |     0 |                 | Table to store relationship between PAP and funding institutions                   |
| project_prexc                 |     0 |                 | Table for storing relationship between PAP and PREXC                               |
| project_sdg                   |     0 |                 | Table to store relationship between PAP and sustainable development goals          |
| project_statuses              |     3 |               4 | Reference table for status of PAP                                                  |
| project_vc_segment            |     0 |                 | Table to store relationship between PAP and value chain segment                    |
| projects                      |     0 |               1 | Table for programs and projects                                                    |
| readiness_levels              |     4 |               6 | Reference table for levels of implementation readiness                             |
| regional_investments          |     0 |               1 | Table for storing investment cost per region                                       |
| regions                       |     0 |               1 | Reference table for Philippine regions                                             |
| role_has_permissions          |     0 |                 |                                                                                    |
| roles                         |     5 |               6 |                                                                                    |
| sdgs                          |    17 |              18 | Reference table for sustainable development goals                                  |
| spatial_coverages             |     4 |               5 | Reference table for spatial coverage                                               |
| types                         |     2 |               3 | Reference table for PAP types                                                      |
| typologies                    |     5 |             100 | Reference table for typology of PIP                                                |
| users                         |   232 |             233 | Table for users                                                                    |
| vc_segments                   |     9 |              10 | Reference table for value chain segments                                           |
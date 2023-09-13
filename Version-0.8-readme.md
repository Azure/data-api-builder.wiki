### Data API builder version 0.8

|Version |Release Data
|- |-
|0.8.49 | 8/30/2023
|0.8.50 | 9/7/2023

 * Link to branch: https://github.com/Azure/data-api-builder/tree/release/0.8
 * Link to release: https://github.com/Azure/data-api-builder/releases/tag/v0.8.50
 * Link to container: https://mcr.microsoft.com/en-us/product/azure-databases/data-api-builder/

### Container image
`docker pull mcr.microsoft.com/azure-databases/data-api-builder:0.8.50`

### New Features
1. Application insights/telemetry
1. Hot reload

### Bug Fixes
1. Add support for providing environment var/values in a .env file read by dotenv.net #1374
1. That changed

### Breaking Changes
1. `GraphQL` returns values without `READ` permission
1. `REST` returns `Id` (or key field(s)) when not specified in `$select`

### Notes
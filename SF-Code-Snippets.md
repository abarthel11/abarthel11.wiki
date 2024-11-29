# Below are some useful snippets I've found for developing for Salesforce.
## Salesforce CLI commands
`bash sf project deploy start `
```bash
sf project generate
sf org create scratch --definition-file config/project-scratch-def.json --duration-days 7
sf source push --target-org my-scratch-org
sf project deploy start --source-dir force-app
sf org open --target-org my-scratch-org
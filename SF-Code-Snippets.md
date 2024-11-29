# Below are some useful snippets I've found for developing for Salesforce.
***

## Salesforce CLI commands
- [Generate Scratch Org](#generate-scratch-org)
- [Query Scratch Orgs](#query-scratch-orgs)
***

### **Generate Scratch Org**
**Example**
```bash
sf org create scratch \
  --definition-file __PATH_TO_SCRATCH_DEF__ \
  --duration-days __DAYS_TIL_EXPIRATION__ \
  --alias __ALIAS_OF_SCRATCH_ORG__ \
  --target-dev-hub __DEV_HUB_ALIAS__
```

**MacOS**
```bash
sf org create scratch \
  --definition-file config/project-scratch-def.json \
  --duration-days 30 \
  --alias my-scratch-org \
  --target-dev-hub "Dev Org"
```

**Windows Powershell**
```bash
sf org create scratch `
  --definition-file config/project-scratch-def.json `
  --duration-days 30 `
  --alias my-scratch-org `
  --target-dev-hub "Dev Org"
```

**Windows Powershell**
```bash
sf org create scratch ^
  --definition-file config/project-scratch-def.json ^
  --duration-days 30 ^
  --alias my-scratch-org ^
  --target-dev-hub "Dev Org"
```
***

### **Query Scratch Orgs**
**Example**
```bash
sf 
```

**MacOS**
```bash
sf 
```


**Windows Powershell**
```bash
sf 
```


**Windows Powershell**
```bash
sf 
```

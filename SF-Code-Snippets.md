# Below are some useful snippets I've found for developing for Salesforce.
## Salesforce CLI commands
- [Generate Scratch Org](#generate-scratch-org)
-adsfjkas
-adsfjkas
-adsfjkas
### **Generate Scratch Org**
**MacOS**
```bash
sf org create scratch \
  --definition-file config/project-scratch-def.json \
  --duration-days 30 \
  --alias my-scratch-org \
  --target-dev-hub "Dev Org"

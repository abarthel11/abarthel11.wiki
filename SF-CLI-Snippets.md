# Below are some useful snippets I've found for developing with Salesforce.

**Note:** Commands are made for macOS and on seperate lines for readability. If the commands are going to be used on Windows the new line separator will need to be changed to either

## Salesforce CLI commands

-   [Generate Scratch Org](#generate-scratch-org)
-   [Query Scratch Orgs](#query-scratch-orgs)
-   [Validate Project Against Org](#validate-project-against-org)
-   [Create Unlocked Package](#create-unlocked-package)

---

### **[Generate Scratch Org](https://shorturl.at/cIZhC)**

**MacOS Example:**

```bash
sf org create scratch \
	--name ScratchOrg1 \
	--alias ScratchOrg1 \
	--duration-days 30 \
	--wait 10 \
	--edition developer \
	--json --no-namespace --set-default \
  	--definition-file config/project-scratch-def.json \
 	--target-dev-hub "Dev Org"
```

---

### **[Generate Manifest](https://shorturl.at/67Ad5)**

**MacOS Example:**

```bash
sf project generate manifest \
	--name package \
	--source-dir force-app \
	--output-dir ./manifest \
	--loglevel info
```

---

### **[Validate Project Against Org](https://shorturl.at/djGll)**

**MacOS Example:**

```bash
sf project deploy validate \
	--manifest ./manifest/package.xml \
	--target-org "Dev Org" \
	--test-level RunSpecifiedTests \
	--tests Test1 Test2
```

---

### **[Create Unlocked Package](https://shorturl.at/9UXlh)**

**MacOS Example:**

```bash
sf package create \
	--name "MyPackage" \
	--type Unlocked \
	--description "A demo package"
	--path force-app
```

---

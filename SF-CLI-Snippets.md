# 🚀 **Salesforce CLI Snippets**

Below are some useful snippets for Salesforce development. These commands are tailored for macOS, formatted for readability, and include examples. If you're on Windows, adjust the new line separator (`\`) accordingly.

---

## 📋 **Index of Commands**

-   [Generate Scratch Org](#generate-scratch-org)
-   [Generate Manifest](#generate-manifest)
-   [Validate Project Against Org](#validate-project-against-org)
-   [Create Unlocked Package](#create-unlocked-package)

---

## 🔨 **[Generate Scratch Org](https://shorturl.at/cIZhC)**

Easily create a new Scratch Org with the desired configuration.

### **MacOS Example:**

```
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

## 🗂️ **[Generate Manifest](https://shorturl.at/67Ad5)**

Generate a `package.xml` manifest file from the source directory.

### **MacOS Example:**

```
sf project generate manifest \
 --name package \
 --source-dir force-app \
 --output-dir ./manifest \
 --loglevel info
```

---

## ✅ **[Validate Project Against Org](https://shorturl.at/djGll)**

Validate your Salesforce project metadata against a specific org.

### **MacOS Example:**

```
sf project deploy validate \
 --manifest ./manifest/package.xml \
 --target-org "Dev Org" \
 --test-level RunSpecifiedTests \
 --tests Test1 Test2
```

---

## 📦 **[Create Unlocked Package](https://shorturl.at/9UXlh)**

Create an unlocked package to distribute and manage Salesforce metadata.

### **MacOS Example:**

```
sf package create \
 --name "MyPackage" \
 --type Unlocked \
 --description "A demo package" \
 --path force-app
```

---

### 💡 **Notes:**

-   Each example assumes the required metadata and configuration files are set up (e.g., `project-scratch-def.json` and `package.xml`).
-   Adjust the paths, names, and parameters to suit your specific project needs.
-   Visit the links for detailed documentation and further customization options.

---

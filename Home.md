# APIM Structure Validation (Pre‑Publish Check)

This page documents our **APIM structure validation** that runs locally and in **GitHub Actions**. It verifies that the repository layout and key artifacts are present and minimally valid before any publish/deploy happens.

## Goals

- Catch **missing folders/files** in `external/` and `internal/` trees **per environment**.
- Validate essential **JSON/YAML/XML** content early (fast feedback).
- Provide **clear pass/fail icons** in logs and a **non‑zero exit code** to fail CI on errors.
- (Optional) Write a **job summary** in GitHub Actions without modifying the script.

## Repository Layout Expected

Per environment (e.g., `base`, `dev`, `test`, `pre`) under both `external` and `internal`:

```
<root>/
  external|internal/
    base|dev|test|pre/
      apis/
        apiInformation.json
        Specification.yaml
        Policy.xml
      products/
        productInformation.json
        productApiInformation.json
      version sets/
        versionSetInformation.json
      named values/
        namedValueInformation.json
```

---

## What the Script Validates

**Presence:**
- `external/<env>/apis`, `products`, `version sets`, `named values`
- Required files under each of the folders above

**Content checks (fast heuristics):**
- `apiInformation.json`  
  `properties.path`, `properties.apiVersion`, `properties.apiVersionSetId`, `properties.isCurrent`, `properties.displayName`, `properties.protocols`, `properties.serviceUrl`, `properties.subscriptionRequired`
- `productInformation.json`  
  `properties.displayName`, `properties.description`, `properties.state`, `properties.subscriptionRequired`
- `namedValueInformation.json`  
  `properties.displayName`, `properties.secret`, `properties.tags`, `properties.value`
- `versionSetInformation.json`  
  `properties.displayName`, `properties.versioningScheme`
- `Specification.yaml`  
  Must contain `openapi`/`swagger`, `info:`, and `paths:`
- `Policy.xml`  
  Must contain `<policies>`, `<inbound>`, and markers for `<validate-jwt>` + `<openid-config>` + `<audience>` + `<issuer>`, and `<rate-limit>` with `calls` + `renewal-period`

> These are **repo‑sanity checks**. Full policy evaluation still occurs in APIM at publish time.

## Script Parameters

> The script has no mandatory named switches other than `-RootPath`; the others default sensibly.

```powershell
-RootPath         Path to the repository root to validate
-Journey          Array of roots to validate: external, internal, both (default: @("both"))
-Environments     Array of environments to check: base, dev, pre, tst, all   (default: @("all"))
```

**Exit codes:**
- `0` → All checks passed
- `1` → One or more errors found


## Local Usage

From the repository root:

```powershell
# Validate only the external journey in base:
pwsh -File .\scripts\Validate-APIMStructure.ps1 -Journey external -Environment base -FailOnError

# Validate both journeys across all four envs:
pwsh -File .\scripts\Validate-APIMStructure.ps1 -Journey both -Environment all -FailOnError

# If you ever rename the resource folders, override:
pwsh -File .\scripts\Validate-APIMStructure.ps1 `
  -Journey internal -Environment pre `
  -ApiName 'address-lookup-v10' `
  -ProductName 'addresslookup-product' `
  -VersionSetName 'addressLookupVersionset' `
  -NamedValueName 'addresslookupv10-backend-scopeid' -FailOnError

```

**Tip (emoji in console):**
```powershell
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
```


## Icons in Console

The script writes with icons for readability:

- **Pass** → `✔️`
- **Fail** → `❌`

Sample final output:

```text
✔️ Folder exists: D:\...\external\base\apis
✔️ File exists:   D:\...\external\base\apis\Specification.yaml
❌ Missing file:  D:\...\external\base\products\productInformation.json

❌ Validation FAILED. 2 issue(s) found:
❌ Missing file: D:\...\external\base\products\productInformation.json
❌ Missing folder: D:\...\internal\base\products

(exit code = 1)
```
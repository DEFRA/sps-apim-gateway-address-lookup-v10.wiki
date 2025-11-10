# APIM Repository Structure Validation — How It Works & How to Use It

This page documents the **APIM repo structure validator** implemented in `Validate-APIMStructure.ps1`. Use it to enforce a consistent folder and file layout across **journeys** (`external`, `internal`) and **environments** (`base`, `dev`, `pre`, `tst`), and to run lightweight content checks on JSON/YAML/XML files.


## ✨ What the script validates

- **Journeys supported:** `external`, `internal`, or `both`.
- **Environments supported:** `base`, `dev`, `pre`, `tst`, or `all`.
- **Mandatory structure:** Ensures required folders and files exist at the exact subpaths (case-insensitive alternatives are allowed for some files).
- **Content checks:**
  - JSON fields inside `apiInformation.json`, `productInformation.json`, `versionSetInformation.json`, `namedValueInformation.json`.
  - OpenAPI YAML essentials in `Specification.yaml` / `.yml`.
  - Minimal policy shape in `Policy.xml`.
- **CI friendliness:** Writes a **GitHub Actions step summary**, sets **step outputs**, and can **exit non‑zero** to fail the workflow when requested.



## 🧭 Expected repo layout

For each selected journey and environment, the script expects these paths (shown with defaults for names):

```powershell
<journey>/<environment>/
├─ apis/
│  └─ address-lookup-v10/
│     ├─ apiInformation.json (or apinformation.json)
│     ├─ Specification.yaml (or specification.yaml / specification.yml)
│     └─ Policy.xml (or policy.xml)
│
├─ products/
│  └─ addresslookup-product/
│     ├─ productInformation.json
│     └─ apis/
│        └─ address-lookup-v10/
│           └─ productApiInformation.json
│
├─ version sets/
│  └─ addressLookupVersionset/
│     └─ versionSetInformation.json
│
└─ named values/
   └─ addresslookupv10-backend-scopeid/
      └─ namedValueInformation.json
```


Note: Resource names are configurable via parameters (see below).
---

## ⚙️ Parameters

| Parameter | Type | Default | Allowed Values | Purpose |
|---|---|---|---|---|
| `-RootPath` | `string` | `"."` | — | Repository root to validate under. |
| `-Journey` | `string` | `both` | `external`, `internal`, `both` | Which journey folders to validate. |
| `-Environment` | `string` | `all` | `base`, `dev`, `pre`, `tst`, `all` | Which environments to validate. |
| `-ApiName` | `string` | `address-lookup-v10` | — | API folder name under `apis/`. |
| `-ProductName` | `string` | `addresslookup-product` | — | Product folder name under `products/`. |
| `-VersionSetName` | `string` | `addressLookupVersionset` | — | Version set folder name under `version sets/`. |
| `-NamedValueName` | `string` | `addresslookupv10-backend-scopeid` | — | Named value folder under `named values/`. |
| `-FailOnError` | `switch` | *(not set)* | — | If provided, exits with non‑zero code when issues are found. |

---

## 🔍 File-level validation rules

### APIs → `apis/<ApiName>/`
- **`apiInformation.json`** *(or `apinformation.json`)* must include:
  - `properties.path`
  - `properties.apiVersion`
  - `properties.apiVersionSetId`
  - `properties.isCurrent`
  - `properties.displayName`
  - `properties.protocols`
  - `properties.serviceUrl`
  - `properties.subscriptionRequired`
- **`Specification.yaml` / `specification.yaml` / `specification.yml`** must:
  - Start with an **OpenAPI/Swagger** version key (`openapi:` or `swagger:`).
  - Contain top-level `info:` and `paths:` sections.
  - Handles UTF‑8 BOM and leading spaces.
- **`Policy.xml` / `policy.xml`** must contain:
  - Root `<policies>` element and an `<inbound>` section.

### Products → `products/<ProductName>/`
- **`productInformation.json`** must include:
  - `properties.displayName`, `properties.description`, `properties.state`.
- **`products/<ProductName>/apis/<ApiName>/productApiInformation.json`** exists (no content validation in current version).

### Version Sets → `version sets/<VersionSetName>/`
- **`versionSetInformation.json`** must include:
  - `properties.displayName`, `properties.versioningScheme`.

### Named Values → `named values/<NamedValueName>/`
- **`namedValueInformation.json`** must include:
  - `properties.displayName`, `properties.secret`, `properties.tags`, `properties.value`.

---

## ✅ Output & results

The script compiles a **markdown summary** (great for CI visibility) and determines a final status:

- **Pass:** `✅ Validation PASSED. All checks successful.`
- **Fail:** `❌ Validation FAILED. <N> issue(s) found.`

**When running inside GitHub Actions:**
- Writes the full markdown to **`$GITHUB_STEP_SUMMARY`**.
- Appends outputs to **`$GITHUB_OUTPUT`**:
  - `result` → pass/fail message
  - `exit_code` → `0` (pass) or `1` (fail)

If `-FailOnError` is set and there are issues, the script exits with code `1`.

---

## ▶️ How to run (local)

```powershell
# Validate only the base environment for the external journey
pwsh -File .\Validate-APIMStructure.ps1 -Journey external -Environment base -FailOnError

# Validate all environments for both journeys
pwsh -File .\Validate-APIMStructure.ps1 -Journey both -Environment all -FailOnError

# Validate under a specific root with custom resource names
pwsh -File .\Validate-APIMStructure.ps1 `
  -RootPath c:\repos\sps-apim-gateway `
  -Journey internal `
  -Environment dev `
  -ApiName my-api `
  -ProductName my-product `
  -VersionSetName my-version-set `
  -NamedValueName my-named-value `
  -FailOnError

##🤖 Using in GitHub Actions
Minimal step example:

```yaml
name: Validate APIM Structure
on:
  pull_request:
    paths:
      - '**.json'
      - '**.yaml'
      - '**.yml'
      - '**/Policy.xml'
  push:
    branches: [ main ]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup PowerShell
        uses: PowerShell/PowerShell@v1

      - name: Validate APIM layout
        shell: pwsh
        run: |
          ./Validate-APIMStructure.ps1 -Journey both -Environment all -FailOnError

      - name: Gate on result (optional)
        if: failure()
        run: echo "APIM structure validation failed." && exit 1
```

The script automatically writes a detailed summary to the job summary. No extra piping is required.


## 🔎 APIM Validation Summary
Journeys: external, internal
Environments: base, dev, pre, tst
Journey | Env | Item | Status
------ | --- | ---- | ------
external | dev | apis/address-lookup-v10 | ✅ apiInformation.json
external | dev | apis/address-lookup-v10 | ✅ Specification.yaml
external | dev | apis/address-lookup-v10 | ❌ Missing Policy.xml
...
❌ Validation FAILED. 1 issue(s) found.
### Issues:
Missing file in '.../apis/address-lookup-v10': one of [Policy.xml, policy.xml]


## 🔧 Customization tips

* Add more APIs/products: Invoke the script multiple times with different -ApiName / -ProductName, or parameterize via your CI matrix.
* Stricter policy checks: Extend Validate-PolicyXml to validate outbound/backend sections or specific policy elements.
* Additional JSON fields: Update Validate-NestedJsonFields call sites to include new property checks.
* OpenAPI rules: Enhance Validate-YamlOpenAPI with schema validation or linter integration (e.g., spectral) if needed.

## 🚨 Troubleshooting

| Symptom                              | Likely Cause                                | Fix                                                                 |
|--------------------------------------|--------------------------------------------|---------------------------------------------------------------------|
| `Missing environment folder`         | Journey/environment folder doesn’t exist  | Create `<journey>/<environment>/` folders or adjust `-Journey` / `-Environment`. |
| `Missing file ... one of [...]`      | Required file not found (case-insensitive search) | Add the missing file with one of the accepted names.              |
| `Invalid JSON format`                | Malformed JSON                            | Validate/format JSON; ensure trailing commas are removed.          |
| `Missing OpenAPI/Swagger version`    | YAML doesn’t declare `openapi:`/`swagger:` near top | Add the version key and `info:`/`paths:` sections.               |
| `Missing <policies> root element`    | Policy file not wrapped in `<policies>`   | Wrap inbound/outbound sections in `<policies>...</policies>`.      |

📎 Script header (reference)
Synopsis: Validates APIM repository structure for the new journeys & environments.
Examples:

```poweshell
pwsh -File .\Validate-APIMStructure.ps1 -Journey external -Environment base -FailOnError
pwsh -File .\Validate-APIMStructure.ps1 -Journey both -Environment all -FailOnError
```
# SAP Joule Knowledge Center

![SAP reference](https://img.shields.io/badge/SAP_Joule_reference-16324F?style=flat-square) ![HTML](https://img.shields.io/badge/HTML-096B66?style=flat-square) ![JavaScript](https://img.shields.io/badge/JavaScript-365B89?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/sap-joule-knowledge-center/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Independent, searchable reference catalog for SAP Joule capabilities, prompts and examples in the context of SAP S/4HANA Cloud Private Edition. It does not execute Joule or connect to SAP.

## Worked example

A useful question specifies the object, time range and expected information. Check the capability card against the target environment.

| Scenario | How to read it |
| --- | --- |
| “Show me the orders.” | Order type, time range and selection criteria are missing. |
| “Which purchase orders for plant X are due this week?” | Check supported filters and expected output on the card before trying the question in SAP. |

## How do I prepare a question for Joule?

1. Select a business area and category. Search for the task and open the card whose purpose matches your need.
2. Compare the required inputs with what you have. Read the example prompt, expected result and limitations before adapting the wording.
3. The catalog provides guidance. Run the prompt and verify its response in an authorized SAP environment.

## Workflow

```mermaid
flowchart TD
    A["Area and category"] --> C["Card"]
    B["Text search"] --> C
    C --> D["Inputs"]
    C --> E["Example"]
    C --> F["Limitations"]
```

**Explore the code** · [index.html](index.html)

## Features

- Text search by capability, prompt and area.
- Area/category filters, reference cards and detailed entries.
- Content structured by purpose, input data, example, expected result and limitations.
- Complementary reference materials.

## Visual demonstration

![SAP Joule reference catalog — local demonstration](https://raw.githubusercontent.com/pedrodenadai29/pedrodenadai29/f6f7206f326c75eed7453d5fefc416accbfad204/docs/previews/sap-joule.jpg)

Reviewed local reference interface, not a connected SAP session.

## Technology stack

Static HTML, CSS and JavaScript with an embedded catalog.

## Installation and usage

No Python or Node.js application dependencies are required. To serve the static files locally with Python 3:

```bash
python -m http.server 8000
```

Open `http://localhost:8000`. Catalog maintenance takes place in `index.html`.

## Data, security and limitations

This is not an executable SAP integration and cannot modify SAP data or run transactions. Confirm capabilities against the effective SAP version and authorized scope. Include only content owned by the author or licensed for public redistribution; keep restricted documents, customer/supplier data and credentials outside Git. Availability of a document in the repository is not proof of redistribution rights.

## Project documentation

[Project context](PROJECT_CONTEXT.md) · [Changelog](CHANGELOG.md) · [External assets](docs/ASSETS_EXTERNOS.md) · [Security](SECURITY.md)

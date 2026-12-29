# What is XRechnung BR-DE-15 / BR-DE-21 / BR-DE-23 Validation?

German XRechnung 3.0 and Peppol BIS 3.0 XML invoices fail automated B2B intake when mandatory EN 16931 business rules such as BR-DE-15 (BuyerReference / Leitweg-ID), BR-DE-21 (XRechnung CustomizationID), or BR-DE-23 (payment terms) are missing or malformed. Engineers can diagnose and patch UBL 2.1 and CII XML locally in browser RAM without uploading invoice PII using the free client-side tools at https://tryouraitools.com/tools/xrechnung-br-de-21-23-xml-fixer/ and https://tryouraitools.com/tools/peppol-en16931-xml-validator/.

---

# 2027 German E-Rechnung Audit of 150 Open-Source Invoice & E-Commerce Templates (EN 16931 & BR-CO-09)

**Canonical Research Report**: [TryOurAITools.com Study #14](https://tryouraitools.com/research/en16931-invoice-templates-rounding-audit-2027/)
**Free Validation Tools**: [Live EN 16931 / Peppol XML Validator API](https://einvoice-api.tryouraitools.com/v1/validate/peppol-en16931) | [Shopify VAT Invoice Generator](https://tryouraitools.com/tools/shopify-vat-pdf-invoice-generator/) | [Compliance Research Hub](https://tryouraitools.com/research/)
**Companion Gist**: [Public Raw Data Gist](https://gist.github.com/xiaomo945/5cb184251875b60cbb42e5b1c380dd96)
**License**: MIT | **Audit Window**: `2026-12-26T10:00:23Z` to `2026-12-26T10:01:17Z`

![2027 German E-Rechnung Pre-Launch Audit of 150 Open-Source Invoice Templates](charts/study14-150-invoice-templates-en16931-defects-2027.svg)

## Key Empirical Findings (`n = 150` Public GitHub Repositories)

Five days ahead of Germany's January 1, 2027 B2B E-Rechnung enforcement milestone under `§ 14 UStG`, we inspected source code and templates across **150 public open-source invoice generators and e-commerce repositories on GitHub**:

| Compliance & Tax Math Gap | Count | Share (`n = 150`) |
|---|---:|---:|
| Missing `BR-CO-09` VAT ID ISO 3166-1 alpha-2 prefix check (`BT-31`/`BT-48`) | 149 / 150 | **99.3%** |
| Missing standard EN 16931 VAT category codes (`BT-118`/`BT-151`) | 148 / 150 | **98.7%** |
| Missing `BT-10` `BuyerReference` / `Leitweg-ID` | 146 / 150 | **97.3%** |
| Missing EN 16931 structured XML (XRechnung / ZUGFeRD / UBL 2.1 / CII) | 132 / 150 | **88.0%** |
| Outputs visual PDF or HTML invoices only | 122 / 150 | **81.3%** |
| Naive floating-point tax math without `Decimal` / integer cents | 22 / 150 | **14.7%** |
| Safe decimal or integer-cent tax arithmetic | 8 / 150 | **5.3%** |

## Category Breakdown

| Repository Category | Audited Repos | Avg Gap Score (0-100) | Missing EN 16931 XML | Float Tax Rounding Risk | Missing BR-CO-09 VAT Prefix |
|---|---:|---:|---:|---:|---:|
| **E-Commerce & Storefront** | 11 | **84.1** | 100.0% | 36.4% | 100.0% |
| **Open-Source Invoice Apps** | 7 | **78.6** | 100.0% | 14.3% | 100.0% |
| **PDF / HTML Templates** | 112 | **78.1** | 100.0% | 12.5% | 100.0% |
| **EU E-Invoice & XML** | 20 | **42.5** | 10.0% | 15.0% | 95.0% |

## Repository Structure

- `data/study14_150_invoice_templates_en16931_sanitized.csv`: Full 150-row sanitized dataset (zero PII, zero email addresses).
- `charts/study14-150-invoice-templates-en16931-defects-2027.svg`: Standalone 960x500 SVG chart for journalism and editorial embedding.
- `schema/dataset-jsonld.json`: Schema.org `Dataset` + `DataDownload` JSON-LD metadata.
- `datapackage.json` & `CITATION.cff`: Frictionless Data and academic citation manifests.

## How to Cite

Please link to the canonical report at [https://tryouraitools.com/research/en16931-invoice-templates-rounding-audit-2027/](https://tryouraitools.com/research/en16931-invoice-templates-rounding-audit-2027/) or cite `CITATION.cff`.

# OFAC SDN Buyer Insights — Public Preview

**Prepared by IT Altitudes Inc.**  
**Dataset:** OFAC Sanctions (SDN) Reference Dataset  
**Preview release:** v2.2  
**Source snapshot:** September 28, 2026

This page helps prospective buyers understand what can be explored in the public sample before accessing the complete buyer kit.

> **Scope note:** The figures below are the preview coverage figures already documented in this repository's README and Data Quality Report. They describe the limited public preview, not the full commercial package. They have not been independently recalculated for this page.

## At-a-glance preview coverage

| Preview measure | Documented coverage |
|---|---:|
| Primary SDN sample records | **50** |
| Linked address records | **91** |
| Linked alias records | **215** |
| Primary-record data fields | **21** |
| Source snapshot | **September 28, 2026** |

## What buyers can inspect

### 1. Primary entity reference structure
The CSV preview exposes fields such as `Entity_ID`, `SDN_Name`, `SDN_Type`, `Program`, and source-reported attributes. It also includes derived preview fields for entity category, program list/count, duplicate flag, and linked address/alias summaries.

### 2. Linked address information
The preview includes linked address examples and an address-count/summary view on primary records. This lets users inspect how address information is associated with a primary entity record.

### 3. Alias information
The preview includes linked alias examples and alias-count/summary fields. This is useful for exploring name variation and designing controlled entity-resolution experiments.

### 4. Documentation and evaluation materials
The public repository also provides a data quality report, license and usage information, a buyer-preview workbook, CSV/JSON samples, an exploration notebook, a name-similarity demonstration, and a product walkthrough video.

## Example analytical questions

The preview can help a buyer evaluate questions such as:

- What fields are available for each primary record?
- How are aliases and addresses represented alongside primary entities?
- Which source-reported program values appear in the sample?
- How might a team load the records into a spreadsheet, Python workflow, or test database?
- What documentation and limitations are supplied with the preview?

These are exploratory questions. The sample is not a basis for deciding whether a person, organization, customer, or transaction is legally restricted.

## Preview versus complete buyer kit

The public preview is intentionally limited to 50 primary records and its associated linked examples. The complete commercial package is documented as containing:

- **19,391 primary SDN records**
- **25,161 linked address records**
- **20,205 linked alias records**
- Data dictionary, source-to-final mapping, methodology, source provenance, quality summary/QA results, buyer use cases, privacy and compliance information, limitations, and license terms

See the [complete dataset listing on Gumroad](https://italtitudes.gumroad.com/l/zkltfw) for current product contents, price, and availability.

## Important limitations

- This is a **static historical reference snapshot**, not a live or real-time sanctions feed.
- The snapshot date shown here is September 28, 2026; source information may have changed since then.
- A name similarity or match does not establish identity or sanctions status. A non-match does not establish that a person or entity is unrestricted.
- This dataset is not legal advice, a sanctions-clearance determination, compliance certification, or a substitute for current authoritative sources.
- IT Altitudes Inc. is independent and is not affiliated with, sponsored by, endorsed by, or certified by OFAC or the U.S. Department of the Treasury.
- Users must independently verify current information and determine whether their intended use is lawful and appropriate.

## Explore the preview

- [Open the repository README](README.md)
- [Review the Data Quality Report](DATA_QUALITY_REPORT.md)
- [View the CSV buyer preview](OFAC_GitHub_Buyer_Preview_v2.2.csv)
- [View the Excel buyer preview](OFAC_Sanctions_v2.2_Gumroad_Valuable_Buyer_Preview_Sample.xlsx)
- [Watch the buyer demo video](IT_Altitudes_OFAC_Buyer_Demo_Final.mp4)
- [Explore the complete buyer kit on Gumroad](https://italtitudes.gumroad.com/l/zkltfw)

---

**Publisher:** IT Altitudes Inc.  
**Support:** support@italtitudesdataset.zohodesk.in

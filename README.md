# Standards and protocols cited in smart-infrastructure solution designs

An open dataset: how many of **1,182 smart-infrastructure and public-sector solution
documents** name each of 27 common standards and communication protocols. The documents
are the sources behind the free reference library at **[lalogo.ai](https://lalogo.ai/en/)**.

Full write-up: <https://lalogo.ai/en/data/standards-in-smart-infrastructure/>

![Most-cited standards and protocols](top-standards.png)

## Correction, 30 December 2026 (version 2)

Version 1 (29 December) counted the English articles. When those articles were written,
Chinese national standard numbers had been replaced with international counterparts (for
example GB/T 28181 became ONVIF and RFC 3261), so version 1 overstated several entries:
it gave ISO/IEC 27001 as 14.6% of documents, EN 50600 as 13.3% and IEC 62676 as 14.0%.
In the original documents the figures are 2.5%, 0.1% and 0%. Version 1 also wrongly said
that names such as ONVIF appeared verbatim in the sources in all cases. **Version 2 counts
the original Chinese documents directly. Please do not use version 1.**

## Files

| File | What it holds |
| --- | --- |
| `standards-overall.csv` | 27 standards and protocols with the number and share of source documents that name each. |
| `standards-by-industry.csv` | The same counts for each of 12 industries. |

## Headline findings

- **H.264** is named in **33.2%** of documents and **RS-485** in **32.8%**.
- **H.265** is named in **12.0%**, so H.264 leads it by almost three to one.
- China's video networking standard **GB/T 28181 (18.4%)** is named more often than **ONVIF (15.8%)**.
- Healthcare is different: **DICOM (30.1%)** and **HL7 (28.7%)** come first.

## Method and limits

Keyword matching on the text of the original Chinese-language documents, once per
document. A mention is not the same as a requirement. The list of 27 terms was chosen by
us, so a standard that is missing from the table was not counted, not absent. The
documents come from the Chinese market and are not a random sample.

## License

Data: **CC BY 4.0**. If you use it, please attribute *lalogo.ai* with a link to
<https://lalogo.ai/en/>.

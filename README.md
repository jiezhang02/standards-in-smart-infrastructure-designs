# Standards and protocols cited in smart-infrastructure solution designs

An open dataset: how often each international standard and communication protocol is
referenced across **13,888 English-language engineering solution-design articles**
(drawn from **1,182 source project documents**) covering smart infrastructure and
public-sector technology — transport, healthcare, education, public safety, urban
infrastructure, energy and water, and more.

The articles themselves are a free reference library at **[lalogo.ai](https://lalogo.ai/en/)**.
This dataset is the counting behind them.

![Most-cited standards and protocols](top-standards.png)

## Files

| File | Rows | What it holds |
| --- | --- | --- |
| `standards-overall.csv` | 393 | Every standard/protocol found, with the number and share of articles that cite it, and the number and share of source documents. |
| `standards-by-industry.csv` | — | The top 15 standards/protocols for each of 12 industries. |

## Headline findings

- **H.264** (video coding) is the most-referenced technical spec: it appears in **29.6% of source documents** — three times as often as its successor H.265.
- Operations and transport protocols dominate the long tail: **SNMP 21.6%**, **RS-485 21.2%**, **ONVIF 18.0%**, **SIP/RFC 3261 15.7%** of documents.
- The most-cited information-security standard is **ISO/IEC 27001** (14.6% of documents).
- Industry shapes the stack: healthcare designs lead with **HL7 (6.2%)** and **DICOM (5.5%)**; public-safety designs cite **H.264** in **11.2%** of articles, more than three times the rate in education.

## Method

Each article's body and key points were scanned for a fixed list of standards and
protocol identifiers (ISO/IEC, IEC, IEEE, ITU-T, RFC, EN, NFPA numbers, and named
protocols such as H.264, SNMP, RS-485, ONVIF, SIP, HL7, DICOM, Modbus, BACnet,
MQTT, LoRaWAN). Identifiers were normalised (spacing, suffixes) and de-duplicated per
article and per source document before counting.

## Important limitation (read before citing)

The source documents are Chinese engineering solution documents, rewritten and
translated into English. **Some of the international standard numbers (ISO/IEC, IEC,
EN) were mapped from the Chinese national (GB) standards cited in the originals, so
the specific standard numbers should be read as indicative, not authoritative.**
The **protocol and technology names** (H.264, H.265, SNMP, RS-485, ONVIF, SIP, RTSP,
HL7, DICOM, Modbus, PoE, IPv6) appear verbatim in the source text and are the most
reliable part of the dataset.

## License

Data: **CC BY 4.0**. If you use it, please attribute *lalogo.ai* with a link to
<https://lalogo.ai/en/>.

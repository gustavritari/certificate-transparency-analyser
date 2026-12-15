# Certificate Transparency Analyser

A Python-based certificate analysis tool developed as part of
a collaborative computer networking project at Linköping
University in 2024.

The project investigates how Certificate Transparency (CT) logs
can be used to identify potentially suspicious domains and
analyse trends in certificate issuance.

As part of the original study, 760,664 certificate log entries
were collected and analysed from Google's Argon2024 CT log.

---

## Background

Certificate Transparency is a system designed to improve the
transparency of TLS certificate issuance through publicly
accessible certificate logs.

These logs provide information about issued certificates,
allowing researchers and security professionals to investigate
certificate usage and identify potentially suspicious patterns.

This project explores three categories of domains:

- Potentially suspicious domains
- Health-related domains
- Economy-related domains

The objective was to investigate patterns within these categories
and their distribution across the collected dataset.

---

## Data Collection

During the original study, certificate log entries were collected
from Google's Argon2024 CT log on May 1 and May 2, 2024.

An existing Go-based certificate log retrieval tool was configured
to collect the data, which was stored in MongoDB.

The collected data was subsequently processed using Python
to extract relevant certificate information and domain names.

This repository also contains scripts developed for experimenting
with certificate decoding and information extraction.

---

## Certificate Processing

The certificate processing scripts explore the extraction of
domain information from encoded certificate data.

The processing workflow involves:

1. Retrieving certificate log entries.
2. Extracting Base64-encoded data.
3. Decoding the data into binary format.
4. Parsing ASN.1 structures using OpenSSL.
5. Extracting Subject Alternative Name (SAN) information.
6. Converting hexadecimal data into readable text.
7. Storing extracted information in JSON format.

---

## Domain Classification

### Suspicious Domain Detection

Potentially suspicious domains are identified by comparing
their names against a reference list of popular domains.

The analysis uses Levenshtein distance, a string metric that
measures the minimum number of insertions, deletions and
substitutions required to transform one string into another.

Domains with an edit distance of one or two from a reference
domain are flagged as potentially suspicious.

This approach aims to identify potential typosquatting and
domain impersonation.

The original study also considered a heuristic scoring system
based on structural characteristics of domain names.

Flagged domains are not necessarily malicious. The classification
identifies potential indicators rather than confirmed attacks.

### Health-Related Domains

Domain names are compared against a predefined list of keywords
associated with healthcare, diseases and COVID-19.

Matching domains are classified as health-related.

### Economy-Related Domains

A similar keyword-based approach is used to identify domains
associated with economic and financial topics.

### Statistical Analysis

The analysis script generates a JSON output containing:

- Number of entries in each category
- Percentage of entries in each category
- Entries matching the classification criteria

---

## Original Study Results

A total of 760,664 certificate log entries were collected
and analysed during the original university project.

| Category | Count | Percentage |
| --- | ---: | ---: |
| Suspicious | 6,357 | 0.8357% |
| Health-related | 3,664 | 0.4817% |
| Economy-related | 1 | 0.00013% |

The analysis identified potentially suspicious domain names
representing less than 1% of the collected dataset.

The study also investigated which popular domains were most
frequently imitated and observed patterns involving email
services, search engines and web hosting services.

These results represent the original research dataset and
are not necessarily reproduced by the data currently included
in this repository.

---

## Project Structure

| File | Description |
| --- | --- |
| `data_analyzer.py` | Domain classification and statistical analysis |
| `manyParser.py` | Base64 decoding and ASN.1 parsing using OpenSSL |
| `parse_asn1_to_json.py` | Extraction of certificate information into JSON |
| `hex_converter.py` | Conversion of hexadecimal certificate information |
| `certificate_data.json` | Extracted certificate data |
| `analyzed_data.json` | Generated analysis results |
| `top-domain-list.txt` | Reference list of popular domains |
| `health-words.txt` | Health-related classification keywords |
| `economic-words.txt` | Economy-related classification keywords |
| `certificate_entry.pem` | Certificate log input data |
| `certificate.der` | Binary certificate data |
| `encoded_certificate.b64` | Base64-encoded certificate data |

---

## Technologies and Concepts

- Python
- Go-based data collection tools
- MongoDB
- OpenSSL
- JSON
- Certificate Transparency
- TLS and X.509 certificates
- ASN.1 and DER encoding
- Base64 and hexadecimal encoding
- Levenshtein distance
- Heuristic-based classification
- Network security
- Statistical analysis

---

## Installation

### Prerequisites

- Python 3
- pip
- OpenSSL
- jq (for extracting data from CT log responses)

Install the required Python dependency:

```bash
pip install Levenshtein
```

### Running the Analysis

From the root directory of the repository, run:

```bash
python3 data_analyzer.py
```

The script reads certificate information from
`certificate_data.json` and uses the provided reference
domain list and classification word lists.

The results are written to `analyzed_data.json`.

The current implementation uses a fixed number of input
entries, which can be adjusted in the analysis script.

---

## Limitations and Future Improvements

The original study and current implementation have several
limitations:

- A limited certificate collection period
- Data collected from a single CT log
- Potential false positives in suspicious domain detection
- Dependence on predefined classification word lists
- Computational cost when processing large datasets
- Limited configurability of the analysis scripts

Potential future improvements include:

- More efficient processing of large datasets
- Improved domain normalisation
- More comprehensive classification criteria
- Configurable analysis parameters
- Automated testing
- Collection and comparison of data from multiple CT logs
- Validation of suspicious domains against independent datasets

---

## Project Status

This repository contains scripts and data from the development
of the original university project.

It is intended to document the certificate processing and
domain classification approaches explored during the study,
rather than serve as a production-ready phishing detection tool.

---

## Authors

- Johanna Lindquist
- Stina Åström
- Jens Viberg
- Gustav Ritari

Developed as part of a collaborative computer networking
project at Linköping University in 2024.

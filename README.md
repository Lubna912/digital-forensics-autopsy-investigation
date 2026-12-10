<div align="center">

<img src="assets/forensic-scanner.svg" alt="Animated forensic evidence scanner" width="100%"/>

![Case](https://img.shields.io/badge/CASE-MOBILE_DEVICE-C9A86A?style=for-the-badge&labelColor=151515)
![Tool](https://img.shields.io/badge/TOOL-AUTOPSY-C9A86A?style=for-the-badge&labelColor=151515)
![Course](https://img.shields.io/badge/COURSE-CYB_445-C9A86A?style=for-the-badge&labelColor=151515)

[🔎 Case Overview](#overview) · [🧩 Investigation Workflow](#workflow) · [🛠️ Skills](#skills-demonstrated) · [🗂️ Evidence Archive](#files)

</div>

---

# Digital Forensics & Incident Response — Mobile Device Analysis

A digital forensics investigation performed with **Autopsy**, analyzing a
mobile device disk image as part of a Digital Forensics and Incident
Response course project.

**Course:** CYB 445 – Digital Forensics and Incident Response

## Overview

<img src="assets/case-section-01.svg" alt="CASE OVERVIEW" width="100%"/>

🔎 **Inside the investigation**

This project walks through a full forensic examination workflow using
Autopsy, an open-source digital forensics platform, starting from case
creation through evidence discovery and keyword-based investigation.

## Workflow

<img src="assets/case-section-02.svg" alt="INVESTIGATION WORKFLOW" width="100%"/>

| Stage | Investigation phase |
| :---: | :--- |
| 01 | 📁 Case creation |
| 02 | 💾 Data source ingestion |
| 03 | 🔍 Evidence review |
| 04 | ✉️ Email & message analysis |
| 05 | 🧩 Keyword search |


1. **Case Creation** – Created a new case in Autopsy and configured case
   and examiner information.
2. **Data Source Ingestion** – Added a mobile device disk image
   (`.E01` forensic image format) as the data source and ran ingest
   modules (hash lookup, file type identification, keyword search,
   picture analyzer, email parser, and more).
3. **Evidence Review** – Browsed the extracted file system structure
   (mobile backup directories, media, mail, SMS) and reviewed recovered
   photos and file metadata (created/modified/accessed timestamps).
4. **Email & Message Analysis** – Located mail data (IMAP/POP mailboxes)
   and SMS message databases, reviewing message content and metadata.
5. **Keyword Search** – Ran keyword searches (e.g. "Insurance") across
   the data source to surface relevant documents and attachments,
   including a discovered text file listing suspicious items and a
   PDF insurance memorandum.

## Skills Demonstrated

<img src="assets/case-section-03.svg" alt="FORENSIC SKILLS" width="100%"/>

![Forensics](https://img.shields.io/badge/🔍_Digital-Forensics-C9A86A?style=flat-square&labelColor=39352C) ![Analysis](https://img.shields.io/badge/Evidence-Analysis-C9A86A?style=flat-square&labelColor=39352C)

- Forensic case management and evidence source configuration
- File system and metadata analysis (MACB timestamps)
- Recovered media/photo review
- Email and SMS artifact analysis
- Keyword search and evidence correlation
- Chain-of-custody style documentation of findings

## Tool Used

<img src="assets/case-section-04.svg" alt="AUTOPSY TOOLKIT" width="100%"/>

<img src="https://img.shields.io/badge/Autopsy-Digital_Forensics-C9A86A?style=for-the-badge&logo=linux&logoColor=F5E8CF&labelColor=151515" alt="Autopsy digital forensics"/>

- **Autopsy** (v4.21 / 4.22) — open-source digital forensics platform

## Files

<img src="assets/case-section-05.svg" alt="EVIDENCE ARCHIVE" width="100%"/>

> **Evidence archive:** 21 investigation screenshots, as documented below.


- `fig01.jpg` – `fig21.jpg`: Screenshots documenting the investigation
  workflow, from case setup through evidence discovery and keyword
  search results.

## Author

<img src="assets/case-section-06.svg" alt="CASE EXAMINER" width="100%"/>

**Lubna Alamri**

# Digital Forensics & Incident Response — Mobile Device Analysis

A digital forensics investigation performed with **Autopsy**, analyzing a
mobile device disk image as part of a Digital Forensics and Incident
Response course project.

**Course:** CYB 445 – Digital Forensics and Incident Response

## Overview

This project walks through a full forensic examination workflow using
Autopsy, an open-source digital forensics platform, starting from case
creation through evidence discovery and keyword-based investigation.

## Workflow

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

- Forensic case management and evidence source configuration
- File system and metadata analysis (MACB timestamps)
- Recovered media/photo review
- Email and SMS artifact analysis
- Keyword search and evidence correlation
- Chain-of-custody style documentation of findings

## Tool Used

- **Autopsy** (v4.21 / 4.22) — open-source digital forensics platform

## Files

- `fig01.jpg` – `fig21.jpg`: Screenshots documenting the investigation
  workflow, from case setup through evidence discovery and keyword
  search results.

## Author

Lubna Alamri

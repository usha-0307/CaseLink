# CASELINK

### Investigative Intelligence & Cross-Case Analysis Platform

CASELINK is a hackathon-built investigative intelligence platform designed to help authorized personnel organize investigations, securely manage evidence, and identify potentially meaningful relationships between cases.

The platform brings fragmented investigative information into one structured workflow:

**Investigations → Evidence → Timeline → Correlation → Cross-Case Connections → Human Verification**

> **Important:** CASELINK is a fictional hackathon prototype using synthetic demonstration data only. It does not connect to real police databases, surveillance systems, CCTV networks, phone records, government systems, or other external law-enforcement infrastructure.

---

## Why CASELINK?

Investigations can involve large amounts of fragmented information: evidence files, witnesses, vehicles, locations, timestamps, CCTV references, notes, and information from other cases.

When this information is scattered across different records, potentially useful relationships can be difficult to identify.

CASELINK provides a centralized workspace where investigators can:

* Create and manage investigations
* Organize evidence by case
* Securely upload and access evidence files
* Record investigative theories and activity
* Compare cases using structured investigative factors
* Discover potentially meaningful cross-case connections
* Review supporting factors behind suggested connections
* Keep humans responsible for final investigative decisions

---

# Main Features

## Secure Authentication & Role-Based Access

CASELINK uses controlled authentication and database-backed authorization for different user roles, including:

* Investigator
* Senior Investigator
* Administrator
* Authorized User

New users can submit an application containing professional and identification information.

Administrators can review submitted applications and approve, reject, or request additional information.

Sensitive identity documents are stored privately and accessed through short-lived secure links.

---

## Investigation Management

Investigators can create and manage database-backed investigations.

Each investigation can contain information such as:

* Case number
* Case title
* Subject
* Incident details
* Priority
* Status
* Location
* Assigned investigator
* Evidence
* Investigation activity
* Investigative theories
* Cross-case connections

Investigations are organized into:

* **All**
* **Active**
* **Dormant**
* **Completed**

Case status changes are controlled by role and recorded for accountability.

---

## Evidence Management

CASELINK provides case-specific evidence workspaces so investigators can manage evidence without mixing information from unrelated investigations.

Supported evidence can include:

* Images
* Videos
* PDFs
* Text and document files
* CCTV-related records
* Witness information
* Phone-related information
* Vehicle information
* Location information
* Other investigative records

Evidence metadata includes information such as:

* Evidence title
* Category
* Description
* Original filename
* MIME type
* File size
* Collection date and time
* Uploader
* Integrity checksum
* Storage reference

### Secure Evidence Handling

Evidence files are stored in private storage rather than public URLs.

The upload workflow includes:

**Validation → Secure Upload → SHA-256 Integrity Check → Metadata Storage → Indexing**

Images, supported videos, and PDFs can be previewed using short-lived signed URLs.

Other document formats remain download-only where appropriate.

Evidence can also be withdrawn with a reason while preserving its history rather than simply deleting the record.

---

## Evidence Lifecycle

Evidence follows a structured workflow:

**Processing → Indexed → Correlated**

This allows newly ingested information to become part of the structured investigative dataset that can be used for search, analysis, timelines, and cross-case correlation.

Historical metadata-only evidence is also supported, allowing older records without an attached file to remain part of an investigation.

---

## Intelligent Matching & Cross-Case Analysis

CASELINK compares structured investigative information across cases to identify potentially meaningful relationships.

Matching factors can include:

* Names
* Aliases
* Phone information
* Vehicles
* Locations
* Coordinates
* Dates and time ranges
* Witnesses
* CCTV
* Weapons
* Modus operandi
* Transport
* Notes
* Keywords
* Timeline overlaps
* Geographic proximity
* Behavioral similarities

The system generates explainable similarity scores rather than simply presenting an unexplained match.

Only meaningful stored connections meeting the project's correlation threshold are presented as meaningful results.

Each connection can include:

* Both case numbers and titles
* Similarity percentage
* Classification
* Matching factors
* Factor weights
* Explanation
* Recorded sources
* Data gaps
* Existing investigator verification

---

## Multi-Case Investigation Board

CASELINK provides a focused investigation board for exploring connected cases.

The board can represent:

* Two connected cases
* Three connected cases
* Larger connected case clusters

Cases are displayed as investigation cards, while relevant evidence appears as structured evidence notes.

Connections are represented using evidence categories such as:

* Modus operandi
* Vehicle
* Location
* Date and time
* Person or witness
* Weapon
* CCTV
* Other evidence

Matching factors are visually connected so investigators can understand **why** two cases were related.

The board also provides a structured connection view so the analysis does not depend solely on visual relationships.

---

## Investigator Profiles

Investigation assignments are connected to professional investigator profiles.

Where permitted, profiles can contain:

* Full name
* Contact information
* Approved role
* Rank or designation
* Unit and agency
* Service start date
* Years of experience
* Specialization
* Awards
* Professional biography
* Assigned case information

Sensitive authentication information and private identity-document information are never exposed through investigator profiles.

---

## Investigative Theories

Authorized investigators can record investigative theories directly against an investigation.

Theories are:

* Stored in the database
* Associated with their author
* Timestamped
* Clearly separated from verified evidence

They are treated as investigative notes and not automatically presented as facts.

---

## Command Center

The CASELINK Command Center provides a database-backed overview of the investigative environment.

It can surface information such as:

* Total investigations
* Evidence records
* Meaningful connections
* Intelligence alerts
* Recent investigative activity

The interface distinguishes between loading, empty, and error states so that missing data is not incorrectly represented as zero data.

---

## Human Verification & Responsible AI

CASELINK is designed as **decision-support software**, not an automated enforcement system.

AI-generated or algorithmically identified relationships are suggestions that require human review.

Investigators can review a connection and provide a verdict such as:

* **Confirm**
* **Reject**
* **Needs More Evidence**

The platform does not automatically determine guilt, make enforcement decisions, or replace investigator judgment.

> **Connection suggestions require investigator verification.**

---

# Design Philosophy

CASELINK follows a dark investigative intelligence aesthetic designed to feel analytical, trustworthy, and professional.

### Visual language

* Midnight navy
* Charcoal
* Cyan accents
* Amber indicators
* Red alerts
* Green confirmations
* Subtle borders and glow
* Compact typography
* Forensic-grid background elements
* Smooth analytical transitions

The interface intentionally avoids consumer-style UI, excessive neon effects, gaming aesthetics, and unnecessary visual clutter.

---

# Synthetic Demonstration Data

The prototype uses fictional investigative data inspired by Chennai and nearby locations.

Example investigative information includes:

* Missing-person investigations
* Burglary
* Theft
* Assault
* Vehicles
* Witnesses
* Locations
* CCTV records
* Evidence identifiers
* Timestamps
* Investigative notes

All demonstration data is synthetic and should not be interpreted as real-world investigative information.

---

# Security & Privacy Principles

CASELINK was designed with privacy and controlled access as core principles.

The application avoids exposing:

* Passwords
* Authentication tokens
* Internal authentication UUIDs
* Private identity-document paths
* Permanent public evidence URLs
* Signed URLs in audit records
* Private storage locations

Evidence and identity documents are kept in private storage and accessed only through controlled, short-lived links where authorized.

---

# Technology Stack

CASELINK is built as a modern web application using technologies including:

* **React**
* **TypeScript**
* **Vite**
* **TanStack Router**
* **Supabase**
* **PostgreSQL**
* **Supabase Storage**
* **Private storage policies**
* **Signed URLs**
* **SHA-256 integrity checks**
* **Git & GitHub**

The project was initially prototyped and accelerated using **Lovable**, with continued development and refinement performed in the local development environment.

---

# Running Locally

### Prerequisites

You will need:

* Node.js
* npm
* Access to the required Supabase project/environment variables

### Installation

```bash
git clone <repository-url>
cd CaseLink
npm install
```

### Start the development server

```bash
npm run dev
```

The application will then be available through the local development URL shown by Vite.

---

# Project Status

CASELINK is a **hackathon prototype** demonstrating how investigative information can be organized, correlated, and presented through a unified intelligence workflow.

The current prototype focuses on:

* Investigation management
* Evidence management
* Secure evidence handling
* Role-based access
* Investigator profiles
* Investigative theories
* Cross-case correlation
* Multi-case investigation boards
* Human verification
* Auditability

It is not intended for deployment in real-world law-enforcement environments without substantial additional security, compliance, validation, infrastructure, and operational review.

---

# What's Next?

Future development could extend CASELINK with:

* More advanced evidence extraction
* Stronger entity resolution
* Improved geographic correlation
* More sophisticated timeline analysis
* Explainable machine-learning models
* Advanced evidence relationship graphs
* Expanded audit and compliance capabilities
* Production-grade infrastructure and monitoring
* Accessibility and mobile improvements

---

# Team

CASELINK was developed collaboratively by a five-member team:

Shreenithi S
Dharshana B
Anirudh H
Keerthana S
Usha Thirumalai

The team collaborated across application development, investigation workflows, evidence management, authentication and authorization, cross-case analysis, UI/UX, database integration, testing, and overall project integration.
---

# Disclaimer

CASELINK is a fictional investigative intelligence prototype created for demonstration and hackathon purposes.

It uses synthetic data only.

It does not connect to real law-enforcement databases, government systems, CCTV infrastructure, telecommunications records, surveillance systems, or external investigative systems.

**CASELINK provides decision support only. Final investigative decisions remain with authorized human personnel.**

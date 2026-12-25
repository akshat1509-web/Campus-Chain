
# CampusChain — Decentralized Academic Credential Verification

**Minting Trust on Algorand.**

A blockchain-based academic credential platform designed to simplify certificate issuance, establish verifiable digital ownership, and enable independent academic credential verification.

<p align="center">
  <a href="https://v0-campus-chain-web3-prototype.vercel.app/">
    <strong>Explore CampusChain</strong>
  </a>
</p>

---

## Overview

Academic credentials are essential for education, employment, and professional development. However, traditional certificate verification often relies on manual processes, institutional databases, and repeated communication between organizations.

These processes can be slow, expensive, and vulnerable to forged or manipulated documents.

**CampusChain** explores a decentralized approach to academic credential management using blockchain technology.

The platform is designed to allow educational institutions to issue digital academic credentials, students to maintain ownership of their credentials, and employers or other institutions to independently verify their authenticity.

Built around the Algorand ecosystem, CampusChain combines ARC-3 NFT standards, decentralized storage, and cryptographic document hashing to establish a transparent credential lifecycle.

## Live Platform

**[CampusChain — Minting Trust on Algorand](https://v0-campus-chain-web3-prototype.vercel.app/)**

The deployed platform presents the institution issuer portal, student dashboard, public verification interface, system architecture, and blockchain analytics.

## The Problem

Traditional academic credential verification faces several challenges:

- **Credential Fraud:** Forged certificates and manipulated academic records can be difficult to identify.
- **Slow Verification:** Manual verification frequently requires direct communication with issuing institutions.
- **Fragmented Records:** Credentials are distributed across different institutional systems.
- **Limited Ownership:** Students may not have a portable, independently verifiable representation of their academic achievements.
- **Verification Costs:** Employers and institutions spend time and resources validating credentials.

CampusChain explores how decentralized infrastructure can address these challenges through cryptographic verification and blockchain-based records.

---

## Core Features

### 1. Institution Issuer Portal

A dedicated interface for educational institutions to manage academic credential issuance.

The documented workflow includes:
- Institution wallet connection.
- Credential issuance interface.
- Student wallet association.
- Issued credential records.
- Blockchain activity monitoring.

### 2. Student Credential Dashboard

A student-facing interface designed to provide access to digitally issued academic credentials.

The documented experience includes:
- Viewing issued academic credentials.
- Accessing credential NFT information.
- Viewing Algorand Asset IDs.
- Sharing credentials.
- QR-based credential sharing.
- Exploring associated blockchain records.

### 3. Public Credential Verification

A public verification interface designed to allow third parties to inspect academic credentials using an Algorand Asset ID.

The proposed verification process uses:
- Blockchain asset identification.
- Issuer information.
- Credential metadata.
- Cryptographic document fingerprints.
- Associated decentralized storage references.

### 4. ARC-3 NFT Credential Model

CampusChain uses Algorand's ARC-3 NFT standard as the documented model for representing academic credentials.

Each credential is intended to have:
- A unique Algorand Standard Asset (ASA).
- Structured JSON metadata.
- An associated IPFS content identifier.
- A SHA-256 document fingerprint.
- Issuer and student wallet associations.

### 5. Cryptographic Document Integrity

SHA-256 hashing is used in the proposed credential workflow to generate a unique fingerprint of an academic certificate.

This fingerprint can be compared against the original document to identify changes.

### 6. Decentralized Storage

IPFS is used as the documented storage layer for academic certificate files and associated metadata.

The architecture describes Pinata as the IPFS pinning service.

### 7. Blockchain Analytics

A dedicated analytics interface presents blockchain-oriented information, including:
- Transaction activity.
- NFT minting statistics.
- Credential verification metrics.
- Blockchain network information.
- Transaction trends.

### 8. Smart Contract Architecture

The platform presents a TEAL smart-contract inspector with documented operations for:
- Credential issuance.
- Credential verification.
- Credential revocation.
- Issuer authorization.

The displayed contract is an architectural demonstration, not a verified production-ready contract implementation.

---

## How CampusChain Works

The platform describes a seven-stage academic credential lifecycle.

```mermaid
flowchart TD
    A[Institution Uploads Certificate]
    B[SHA-256 Document Hashing]
    C[IPFS Decentralized Storage]
    D[ARC-3 Metadata Generation]
    E[Algorand Asset Creation]
    F[Credential Ownership Transfer]
    G[Public Credential Verification]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G

    style A fill:#172554,stroke:#3b82f6,color:#fff
    style B fill:#312e81,stroke:#818cf8,color:#fff
    style C fill:#164e63,stroke:#06b6d4,color:#fff
    style D fill:#164e63,stroke:#06b6d4,color:#fff
    style E fill:#14532d,stroke:#22c55e,color:#fff
    style F fill:#14532d,stroke:#22c55e,color:#fff
    style G fill:#14532d,stroke:#22c55e,color:#fff
```

### Stage-by-Stage Explanation

**01. Certificate Upload**

An authorized educational institution provides the academic certificate that needs to be issued.

**02. SHA-256 Hash Generation**

A cryptographic fingerprint is generated for the certificate to support document integrity verification.

**03. IPFS Storage**

The certificate is intended to be stored on IPFS, producing a content identifier (CID).

**04. ARC-3 Metadata Creation**

Credential information, document hash, and IPFS references are assembled into structured metadata.

**05. Algorand Asset Creation**

An Algorand Standard Asset is intended to represent the academic credential on the blockchain.

**06. Student Ownership**

The credential is designed to be associated with the student's wallet, allowing the student to maintain and share the digital credential.

**07. Independent Verification**

A third party can use the credential's Asset ID and associated metadata to inspect its authenticity and integrity.

---

## System Architecture

CampusChain documents a layered architecture built around decentralized academic credential management.

### 1. Presentation Layer

**Technologies documented:** Next.js 16, React 19, TypeScript, Pera Wallet Connect.

Responsible for:
- Institution issuer portal.
- Student dashboard.
- Public verification interface.
- Wallet connection and user interactions.
- Credential management views.

### 2. Application Layer

**Technologies documented:** Node.js, Algorand JavaScript SDK, Pinata SDK.

The proposed application layer handles:
- Credential metadata assembly.
- IPFS file pinning.
- Transaction construction.
- Input validation.
- Blockchain interaction.

### 3. Consensus Layer

**Technology:** Algorand Blockchain.

The architecture uses Algorand as the decentralized ledger for credential-related asset records and transactions.

### 4. Asset Layer

**Standard:** Algorand Standard Assets and ARC-3.

The asset layer represents academic credentials through structured NFT metadata and associated content references.

### Architecture Overview

```mermaid
flowchart TB
    subgraph UI["Presentation Layer"]
        A[Institution Portal]
        B[Student Dashboard]
        C[Public Verification]
    end

    subgraph APP["Application Layer"]
        D[Credential Processing]
        E[SHA-256 Hashing]
        F[IPFS Metadata Management]
        G[Algorand Transaction Construction]
    end

    subgraph STORAGE["Decentralized Storage"]
        H[IPFS]
        I[ARC-3 JSON Metadata]
    end

    subgraph CHAIN["Blockchain Layer"]
        J[Algorand Network]
        K[Algorand Standard Assets]
        L[Blockchain Indexer]
    end

    A --> D
    B --> D
    C --> L
    D --> E
    D --> F
    F --> H
    F --> I
    D --> G
    G --> J
    J --> K
    K --> L
```

---

## Technology Stack

The deployed platform documents the following technologies as part of its proposed architecture.

| Technology | Purpose |
|---|---|
| Next.js 16 | Frontend application framework |
| React 19 | User interface development |
| TypeScript | Type-safe application development |
| Tailwind CSS 4 | Interface styling |
| Algorand | Blockchain infrastructure |
| Algorand JavaScript SDK | Blockchain interaction |
| ARC-3 | NFT metadata standard |
| Algorand Standard Assets | Digital credential representation |
| Pera Wallet | Wallet connection and signing |
| WalletConnect v2 | Wallet connectivity |
| IPFS | Decentralized file storage |
| Pinata | IPFS pinning |
| SHA-256 | Cryptographic document hashing |
| Web Crypto API | Browser-based cryptographic operations |
| Algorand Indexer v2 | Blockchain data queries |
| Node.js | Application backend architecture |
| TEAL | Algorand smart-contract language |

**Repository note:** The uploaded repository contains exported HTML, JavaScript, CSS, and font assets. It does not include the original Next.js source, backend, dependency manifest, or complete smart-contract source. The table describes the architecture documented by the deployed platform, not a verified inventory of the files in this repository.

---

## Repository Structure

```text
CampusChain/
│
├── css/
│   ├── c65ce215b147aae8_1.css
│   └── ed4c3aff903860e0_7.css
│
├── fonts/
│   ├── 797e433ab948586e-s.p.dbea232f_6.woff2
│   ├── 4fa387ec64143e14-s.c1fdd6c2_4.woff2
│   ├── c41ca59f1c34ba31-s.p.e20f337c_3.woff2
│   ├── b886574ba42c3409-s.1f4af8e6_2.woff2
│   └── bbc41e54d2fcbd21-s.799d8ef8_5.woff2
│
├── js/
│   ├── 83b9b8edcca63e50_8.js
│   ├── b9cfbaaba1fd82be_9.js
│   ├── d57d3b3f3d6e418c_10.js
│   ├── turbopack-96622683c0580890_11.js
│   └── ...
│
├── pages/
│   ├── architecture.html
│   ├── issuer.html
│   ├── student.html
│   ├── verify.html
│   └── analytics.html
│
├── index.html
└── README.md
```

The repository preserves the exported website assets and page hierarchy. The generated JavaScript and CSS filenames should not be changed because the HTML pages reference them.

---

## Getting Started

### Prerequisites

- Git
- Python 3

### Clone the Repository

```bash
git clone https://github.com/akshat1509-web/CampusChain.git

cd CampusChain
```

### Run Locally

Start a local static HTTP server from the repository root:

```bash
python -m http.server 8000
```

Open the following address in your browser:

```text
http://localhost:8000
```

You can access the individual exported pages through:

- Main Platform: `http://localhost:8000/`
- Architecture: `http://localhost:8000/pages/architecture.html`
- Issuer Portal: `http://localhost:8000/pages/issuer.html`
- Student Dashboard: `http://localhost:8000/pages/student.html`
- Credential Verification: `http://localhost:8000/pages/verify.html`
- Analytics: `http://localhost:8000/pages/analytics.html`

This setup serves the exported website. It does not independently run the proposed blockchain, IPFS, wallet, or backend infrastructure.

---

## Project Vision

CampusChain explores a future where academic credentials are portable, cryptographically verifiable, and independently accessible.

By combining blockchain infrastructure, decentralized storage, and cryptographic document integrity, the platform aims to reduce reliance on manual verification processes and improve trust between educational institutions, students, and employers.

The broader vision is to establish a more transparent and accessible academic credential ecosystem.

**One credential. Verifiable ownership. Decentralized trust.**

---

## License

Copyright © 2026 Akshat Kumar Taank. All rights reserved.

No permission is granted to copy, modify, redistribute, or commercially use this source code without prior written consent.

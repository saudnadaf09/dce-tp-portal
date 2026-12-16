# DCE Darbhanga — Training & Placement (TPO) Cell Portal (`v4.3`)

A Role-Based Access Controlled (RBAC) campus placement intake, shortlisting, readiness audit, and export portal built for the **Training & Placement Cell, Darbhanga College of Engineering (DCE Darbhanga)** under DSTTE, Government of Bihar.

---

## Overview

Campus recruitment workflows often get fragmented across spreadsheets, chat threads, and manual eligibility checks. This portal provides a unified web workspace designed around real campus drive execution:

* **Student Drive Intake & Self-Service Lookup:** Students submit academic metrics, resume links, GitHub/LinkedIn profiles, technical stack, and target company/role details, and can inspect or update **only their own record** using their exact University Roll Number.
* **Role-Based Access Control (RBAC):** Batch rosters, filtering, CSV/clipboard exports, readiness audits, analytics, and institutional directory controls are separated from the default student view using independent persistent passcodes.
* **Instant Local-First Storage & Backup:** Runs immediately in the browser with `localStorage` / `sessionStorage`, supports JSON snapshot backup/restore, and includes a storage configuration field for optional cloud integration.

---

## Placement Coordination & Industry Network Advantage

* **Prior Placement Coordinator Experience (GPWC):** Hands-on experience coordinating recruitment drives, preparing students for placement readiness, and managing industry-academia communication.
* **Active Company & HR Network:** Existing company database, direct employer touchpoints, and peer/friend HR connections across multiple organizations that can be brought in as structured leads for formal T&P Cell outreach and verification.

---

## Core Modules

### 1. Student Drive Form & My Status (`tab-student`)

* Captures academic eligibility fields (Full Name, University Roll No, Branch, Batch Year, CGPA, 10th %, 12th/Diploma %, Backlogs).
* Collects contact details and digital proof links (Phone/WhatsApp, Email, Google Drive Resume Link, LinkedIn, GitHub, and optional Portfolio/Coding profile).
* Records core skills, primary domain, manually entered target company and target job profile, application status, and JD/certification notes.
* Provides **Check My Record (By Roll No)** for self-only status lookup and profile updates without exposing peer records.

### 2. Drive Shortlisting & Export (`tab-recruiter`)

* Protected by the **TPO / Admin** access gate.
* Displays key cohort metrics: Total Registered, Shortlisted / Offers, Verified Profiles, and Average CGPA.
* Supports live filtering by keyword search, branch, minimum CGPA, maximum backlogs, and drive status.
* Enables one-click **CSV export**, **candidate email copying**, **resume & profile summary copying**, record deletion, readiness drawer access, and persistent TPO passcode management.

### 3. Volunteer Audit & Analytics (`tab-audit`)

* Protected by a separate **Volunteer Audit** access gate.
* Shows branch-wise distribution and domain/verification breakdowns.
* Includes a **Readiness Audit Drawer** to track resume link accessibility, GitHub/LinkedIn/portfolio completeness, academic eligibility, mock readiness, verification status, and audit remarks.
* Allows updating DCE Darbhanga official leadership and portal links, managing the Volunteer Audit passcode, loading sample records, and exporting/restoring JSON backups.

### 4. About DCE TPO & Developer (`tab-about`)

* Presents institutional background for **Darbhanga College of Engineering (DCE Darbhanga)** (DSTTE, Govt. of Bihar) and portal authorship/attribution.

---

## CSE & Cybersecurity Placement Readiness Checklist (14 / 14 Completed)

* **Resume & Digital Presence**
  * ATS-friendly 1-page resume with quantified impact, tech stack, and clean PDF export.
  * Optimized GitHub profile with pinned repositories, architecture diagrams, setup steps, and live demo links.
  * LinkedIn profile aligned with SDE, SOC Analyst, AppSec, and VAPT roles with open-to-work enabled.
* **Core CSE Fundamentals**
  * Data Structures & Algorithms (arrays, strings, hashing, trees, graphs, recursion, time/space complexity).
  * Core CS subjects (Operating Systems, Computer Networks — TCP/IP, DNS, HTTP/S, DBMS, and OOPs).
  * Scripting & CLI fluency (Linux administration, Bash/PowerShell automation, Python scripting).
* **Cybersecurity Hands-On Proof**
  * OWASP Top 10 & network security labs with remediation notes, packet captures, and log analysis.
  * Technical write-ups / CTF & lab portfolio (3–5 structured walkthroughs with methodology, tools, and fixes).
  * Tool-specific talking points for Wireshark, Burp Suite, Nmap, SIEM/log tools, and Git.
* **Projects & Code Hygiene**
  * Security & cleanliness audit (no hardcoded secrets, `.env.example` included, edge cases tested).
  * 2-minute architecture pitch per project covering problem statement, stack trade-offs, bottlenecks, and scaling.
* **Interview & Aptitude Prep**
  * Timed aptitude & coding assessments (quantitative, logical reasoning, 2-problem 60-minute coding rounds).
  * Peer or mentor mock interviews covering live debugging, system design, and scenario questions.
  * Academic marksheets, certificates, ID proofs, and passport photos organized in one folder.

---

## Outreach & Social Share Copy

### Direct Message for TPO — Mr. Vivekanand Jha

> Vivekanand Sir, sharing the Placement Portal we built today. Based on my experience as a Placement Coordinator, this platform meets all drive requirements and criteria. Requesting your review to adopt it for our upcoming recruitment drives.

### LinkedIn Post

> Built a full Training & Placement Cell Portal designed around real campus drive workflows—combining my past experience as a GPWC Placement Coordinator with hands-on engineering. Ready to put it to work for real drives and student outcomes.

### WhatsApp Status Options

* Built a complete T&P Portal tailored for real campus placement drives—turning past coordination experience into working software.
* From Placement Coordinator to building the actual T&P drive portal—shipping something practical for real campus outcomes.
* New T&P Portal built to streamline campus drives from end to end. Ready to roll it out.

---

## Tech Stack & Project Structure

* **Frontend:** HTML5, Tailwind CSS (CDN), Vanilla JavaScript (ES6+)
* **State & Persistence:** Browser `localStorage` and `sessionStorage` with JSON import/export

```text
.
├── dce-darbhanga-tpo-portal-v4_3_updated.txt
└── README.md

Local Setup & Security Notes
 * Clone or download the repository files and open dce-darbhanga-tpo-portal-v4_3_updated.txt (or serve as index.html) in a modern browser or local static server.
 * Client-side passcodes and storage are suited for rapid standalone demonstrations; for production multi-user institutional hosting, pair with server-side authentication, HTTPS, and access-controlled backend storage.
Attribution & Official Contacts
 * Developer & T&P Cell Volunteer: Saud Nadaf — B.Tech CSE (Cyber Security), DCE Darbhanga (github.com/saudnadaf09)
 * Principal: Prof. (Dr.) Chandan Kumar (8506949851 | dcedbg@rediffmail.com)
 * Training & Placement Officer (TPO): Mr. Vivekanand Jha (8653309746)
 * Joint TPO: Mr. Prafulla Chandra (8797071900)
 * Official College Links: info@dce-darbhanga.org | dce-darbhanga.org | Training & Placement Cell


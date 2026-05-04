# CLARA — CyberSecurity Learning and Response Agent

AI-assisted cybersecurity research and development project — modular agentic architecture, controlled tool use, auditable execution.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![EU co-funded](https://img.shields.io/badge/EU-co--funded-003399.svg)](https://www.fonduri-ue.ro)
[![Status](https://img.shields.io/badge/Status-Research%20%26%20Development-orange.svg)](#about-en)
[![SMIS](https://img.shields.io/badge/SMIS-334596-lightgrey.svg)](#project-information-en)

**[Public research](https://github.com/clara-stm/research)** · **[Web interface (private)](https://github.com/clara-stm/clara-web)** · **[Funding programme](https://www.fonduri-ue.ro)** · **EN below — [RO mai jos](#ro--versiunea-în-română)**

---

## About (EN)

CLARA — **CyberSecurity Learning And Response Agent** — is an AI-assisted cybersecurity research and development project carried out by **AI STM LEARNING S.R.L.** under a POCIDIF / PCIDIF financing contract (SMIS `334596`, contract `390016/28.08.2025`, implementation period `29.08.2025 – 28.08.2027`).

The project investigates how language-model-based reasoning, specialized cybersecurity agents, controlled tool use, and grounded knowledge can support human security operators in interpreting events, correlating evidence, and producing auditable response recommendations. The work is structured around modular components that can be evaluated and validated independently, with traceability and security-by-design as binding constraints rather than retrofits.

CLARA is currently in active research and development. Public materials in this organization summarize technical and research progress without disclosing operational secrets, private datasets, internal evidence, credentials, or proprietary implementation artifacts.

## European Funding Visibility

<p>
  <img src="https://raw.githubusercontent.com/clara-stm/research/main/images/eu-cofinantat.png" alt="Co-financed by the European Union" height="70">
  <img src="https://raw.githubusercontent.com/clara-stm/research/main/images/guvernul-romaniei.png" alt="Government of Romania" height="70">
</p>

CLARA — **CyberSecurity Learning And Response Agent** is implemented by **AI STM LEARNING S.R.L.** and is co-financed by the European Union through the **Program Creștere Inteligentă, Digitalizare și Instrumente Financiare 2021–2027 (POCIDIF/PCIDIF)**, Priority 1, Specific Objective RSO1.1, Action 1.1, call `PCIDIF/155/PCIDIF_P1/OP1/RSO1.1/PCIDIF_A1`, financing contract `390016/28.08.2025`, SMIS code `334596`.

For details on programmes co-financed by the European Union, please visit [www.fonduri-ue.ro](https://www.fonduri-ue.ro).

## Modules and Capabilities (EN)

The contractually delivered software is organized as a web interface (web platform) backed by a modular service layer. The four principal functional areas are:

### Identity, Access and User Management

Account registration with identity verification, email confirmation, secure authentication with two-factor (2FA) support, password recovery via single-use reset link, profile management, notification preferences, and a three-tier role model (Admin, Standard User, Developer). Single Sign-On (SSO) integration is supported through standard protocols (OIDC/OAuth2, SAML) so that organizations can rely on their existing identity infrastructure.

### Central Dashboard

A consolidated view over the security posture: an overall security score, key performance indicators, alert summaries, and shortcuts into investigation and reporting flows. The dashboard is the operator's entry point and is designed for fast access to the information that matters most during triage.

### CLARA Agents — centralized control of three specialized agents

- **Cybersecurity audit agent** — initiation and scheduling of audits, presentation of findings with vulnerabilities and remediation recommendations, and generation of reports tailored to the discovered issues.
- **Network monitoring agent** — graphical visualization of network traffic, definition of alerting rules, and investigation of alerts with timeline views and connection diagrams.
- **Browser-side agent (extension)** — definition and update of web-browsing security policies, with reporting on blocked sites, generated warnings, and trends in web threats.

### Integrated Learning Platform

A catalogue of interactive courses organized by difficulty level and topic, recommendation logic for personalized learning paths based on user profile and goals, and a progression system using points, badges, and levels to support continuous learning in cybersecurity.

In addition to the web platform, the project delivers a **300 GB synthetic dataset package** designed for training, validation, and continuous testing of CLARA capabilities — covering simulated network traffic, system and application logs, simulated attack scenarios, associated compliance and policy sets, and synthetic threat-intelligence-like records. The dataset ships with a delivery manifest, a structure description, a minimal field/relation dictionary, and integrity verification (hashes).

## Repositories

| Repository | Visibility | Description |
| --- | --- | --- |
| [`research`](https://github.com/clara-stm/research) | Public | Bilingual EN/RO public research-dissemination repository: project overview, public architecture documents, public research reports, EU funding visibility, and citation reference. |
| [`clara-web`](https://github.com/clara-stm/clara-web) | Private | Web interface implementation (the contractual software deliverable). Access is restricted; request through the project beneficiary. |
| [`.github`](https://github.com/clara-stm/.github) | Public | This repository — organization-level GitHub configuration and the landing page rendered at [github.com/clara-stm](https://github.com/clara-stm). |

The public research repository is the primary touchpoint for academic collaborators, reception inspectors, and the wider research community. It contains the canonical EU funding visibility block, public research reports, and architecture summaries.

## Project Information (EN)

| Field | Value |
| --- | --- |
| Project title | CLARA (CyberSecurity Learning And Response Agent) — Innovative Cybersecurity Solution |
| Beneficiary | AI STM LEARNING S.R.L. |
| Programme | Program Creștere Inteligentă, Digitalizare și Instrumente Financiare 2021–2027 (POCIDIF/PCIDIF) |
| Priority | P1. Supporting and promoting an attractive and competitive RDI ecosystem in Romania |
| Specific objective | RSO1.1. Developing and enhancing research and innovation capacities and adopting advanced technologies |
| Action | Action 1.1. Support for the private sector and collaboration between public-system actors and the business environment in RDI |
| Call | `PCIDIF/155/PCIDIF_P1/OP1/RSO1.1/PCIDIF_A1` |
| Financing contract | `390016/28.08.2025` |
| SMIS code | `334596` |
| Implementation period | `29.08.2025 – 28.08.2027` |
| Implementation region | South-East Region, Romania |

## Public Disclosure Notice (EN)

Public materials in this organization are research summaries derived from internal project documentation. They intentionally omit sensitive operational details, exact internal storage locations, credentials, private datasets, raw evidence, personal data, and non-public implementation artifacts. The Apache License 2.0 grant on public files does not extend to non-public CLARA materials or to other intellectual property owned by AI STM LEARNING S.R.L. that is not expressly published in a public repository.

## License

Public materials in this organization are made available under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) unless a file states otherwise. Each repository carries its own `LICENSE` file.

---

## RO — Versiunea în română

### Despre proiect

CLARA — **CyberSecurity Learning And Response Agent** — este un proiect de cercetare-dezvoltare în securitate cibernetică, asistat de inteligență artificială, derulat de **AI STM LEARNING S.R.L.** în baza unui contract de finanțare POCIDIF / PCIDIF (cod SMIS `334596`, contract `390016/28.08.2025`, perioada de implementare `29.08.2025 – 28.08.2027`).

Proiectul investighează modul în care raționamentul bazat pe modele de limbaj, agenții specializați de securitate cibernetică, utilizarea controlată a uneltelor și ancorarea în cunoaștere structurată pot sprijini operatorii umani în interpretarea evenimentelor, corelarea dovezilor și formularea unor recomandări auditabile de răspuns. Activitatea este organizată în jurul unor componente modulare care pot fi evaluate și validate independent, cu trasabilitate și securitate prin proiectare ca cerințe de bază, nu ca adăugiri ulterioare.

CLARA se află în prezent în cercetare-dezvoltare activă. Materialele publice ale acestei organizații sintetizează progresul tehnic și de cercetare, fără a divulga secrete operaționale, seturi de date private, dovezi interne, credențiale sau artefacte proprietare de implementare.

### Vizibilitatea finanțării europene

<p>
  <img src="https://raw.githubusercontent.com/clara-stm/research/main/images/eu-cofinantat.png" alt="Cofinanțat de Uniunea Europeană" height="70">
  <img src="https://raw.githubusercontent.com/clara-stm/research/main/images/guvernul-romaniei.png" alt="Guvernul României" height="70">
</p>

Proiectul CLARA — acronim de la **CyberSecurity Learning And Response Agent** — este implementat de **AI STM LEARNING S.R.L.** și este cofinanțat de Uniunea Europeană prin **Programul Creștere Inteligentă, Digitalizare și Instrumente Financiare 2021–2027 (POCIDIF/PCIDIF)**, Prioritatea 1, Obiectivul specific RSO1.1, Acțiunea 1.1, apelul `PCIDIF/155/PCIDIF_P1/OP1/RSO1.1/PCIDIF_A1`, contractul de finanțare `390016/28.08.2025`, cod SMIS `334596`.

Pentru informații detaliate despre programele cofinanțate de Uniunea Europeană, vă invităm să vizitați [www.fonduri-ue.ro](https://www.fonduri-ue.ro).

### Module și capabilități

Software-ul livrat contractual este organizat ca interfață web (platformă web) sprijinită de un strat modular de servicii. Cele patru zone funcționale principale sunt:

#### Identitate, acces și gestionarea utilizatorilor

Înregistrare de conturi cu verificarea datelor de identitate, confirmarea adresei de email, autentificare securizată cu suport pentru autentificare în doi factori (2FA), recuperare a parolei printr-un link unic de resetare, gestionarea profilului, preferințe de notificare și un model de roluri pe trei niveluri (Admin, Utilizator Standard, Dezvoltator). Integrarea Single Sign-On (SSO) este susținută prin protocoale standard (OIDC/OAuth2, SAML), astfel încât organizațiile să poată folosi infrastructura proprie de identitate.

#### Dashboard central

O imagine consolidată a stării de securitate: scor general de securitate, indicatori cheie de performanță, sinteze de alerte și scurtături către fluxurile de investigare și raportare. Dashboardul este punctul de intrare al operatorului și este proiectat pentru acces rapid la informațiile critice în triere.

#### Agenții CLARA — control centralizat al celor trei agenți specializați

- **Agentul de audit de securitate cibernetică** — inițierea și programarea auditărilor, prezentarea rezultatelor cu vulnerabilități și recomandări de remediere și generarea de rapoarte adaptate constatărilor.
- **Agentul de monitorizare a rețelei** — vizualizare grafică a traficului de rețea, definirea regulilor de alertare și investigarea alertelor prin reprezentări de tip timeline și diagrame de conexiuni.
- **Agentul de browser (extensie)** — definirea și actualizarea politicilor de securitate pentru navigarea web, cu raportare privind site-urile blocate, avertismentele generate și tendințele amenințărilor web.

#### Platformă educațională integrată

Catalog de cursuri interactive organizate pe niveluri de dificultate și domenii, mecanism de recomandare pentru trasee de învățare personalizate în funcție de profil și obiective și un sistem de progres bazat pe puncte, insigne și niveluri, pentru susținerea învățării continue în securitate cibernetică.

Pe lângă platforma web, proiectul livrează un **pachet de date sintetice de 300 GB** destinat antrenării, validării și testării continue a capabilităților CLARA — cu trafic de rețea simulat, jurnale de sistem și aplicații, scenarii de atac simulate, seturi asociate de conformitate și politici, precum și înregistrări sintetice de tip threat intelligence. Pachetul include un manifest de livrare, o descriere a structurii, un dicționar minimal de câmpuri și relații și mecanisme de verificare a integrității (hash-uri).

### Depozite

| Depozit | Vizibilitate | Descriere |
| --- | --- | --- |
| [`research`](https://github.com/clara-stm/research) | Public | Depozit bilingv EN/RO de diseminare a cercetării: prezentare proiect, documente publice de arhitectură, rapoarte publice de cercetare, vizibilitatea finanțării europene și referință de citare. |
| [`clara-web`](https://github.com/clara-stm/clara-web) | Privat | Implementarea interfeței web (livrabilul software contractual). Accesul este restricționat; se solicită prin beneficiarul proiectului. |
| [`.github`](https://github.com/clara-stm/.github) | Public | Acest depozit — configurația la nivel de organizație și pagina de prezentare afișată la [github.com/clara-stm](https://github.com/clara-stm). |

Depozitul public de cercetare este principalul punct de contact pentru colaboratori academici, inspectori de recepție și comunitatea de cercetare. Conține blocul canonic de vizibilitate a finanțării europene, rapoarte publice de cercetare și sinteze de arhitectură.

### Informații despre proiect

| Câmp | Valoare |
| --- | --- |
| Titlu proiect | CLARA (CyberSecurity Learning And Response Agent) — Soluție inovatoare de securitate cibernetică |
| Beneficiar | AI STM LEARNING S.R.L. |
| Program | Program Creștere Inteligentă, Digitalizare și Instrumente Financiare 2021–2027 (POCIDIF/PCIDIF) |
| Prioritate | P1. Susținerea și promovarea unui ecosistem de CDI atractiv și competitiv în România |
| Obiectiv specific | RSO1.1. Dezvoltarea și sporirea capacităților de cercetare și inovare și adoptarea tehnologiilor avansate |
| Acțiune | Acțiunea 1.1. Sprijin pentru sectorul privat și pentru colaborarea între actorii din sistemul public și mediul de afaceri în domeniul CDI |
| Apel | `PCIDIF/155/PCIDIF_P1/OP1/RSO1.1/PCIDIF_A1` |
| Contract de finanțare | `390016/28.08.2025` |
| Cod SMIS | `334596` |
| Perioadă de implementare | `29.08.2025 – 28.08.2027` |
| Regiune de implementare | Regiunea Sud-Est, România |

### Notă privind publicarea

Materialele publice ale acestei organizații sunt sinteze de cercetare derivate din documentația internă a proiectului. Ele omit intenționat detalii operaționale sensibile, locații interne exacte, credențiale, seturi de date private, dovezi brute, date personale și artefacte de implementare nepublice. Licența Apache 2.0 aplicată fișierelor publice nu se extinde asupra materialelor CLARA nepublice și nici asupra altor elemente de proprietate intelectuală deținute de AI STM LEARNING S.R.L. care nu sunt publicate explicit într-un depozit public.

### Licență

Materialele publice ale acestei organizații sunt puse la dispoziție sub [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), dacă un fișier nu precizează altfel. Fiecare depozit are propriul fișier `LICENSE`.

---

<sub>Copyright © 2026 AI STM LEARNING S.R.L. and contributors. CLARA is co-financed by the European Union through POCIDIF/PCIDIF — SMIS 334596.</sub>

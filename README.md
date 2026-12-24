<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Muhammad Ali Sheikh. Full-stack and AI developer. Lahore, Pakistan.">
</picture>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/muhammadalisheikhbd)
[![Email](https://img.shields.io/badge/Email-16A6A3?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ali.sheikh.dev@gmail.com)
[![Repositories](https://img.shields.io/badge/Repositories-173B65?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alisheikh55209-png?tab=repositories)

**[Projects](#projects)** &nbsp;·&nbsp; **[Experience](#experience)** &nbsp;·&nbsp; **[Stack](#stack)** &nbsp;·&nbsp; **[Education](#education)** &nbsp;·&nbsp; **[Contact](#contact)**

</div>

I build web and mobile applications from the database up, and lately the machine learning inside them. I am a final-year BS Information Engineering Technology student at the University of Lahore. Alongside my studies I work in business development.

**Now:** building IncidentLenz, my final year project. **Open to:** software engineering internships, and backend, full-stack or applied AI roles.

## Projects

### IncidentLenz: log anomaly detection and incident response

`Flutter` `FastAPI` `PostgreSQL` `scikit-learn` `PyTorch` `Drain`

When software fails, the evidence is buried in the logs. IncidentLenz reads a log file, finds the unusual blocks, and recommends one first action for each, with the reason. A developer makes every decision, and the system never runs a command on a server.

```mermaid
flowchart LR
    A[Upload<br/>web or Android] --> B[Parse<br/>log templates]
    B --> C[Score<br/>ML model]
    C --> D[Recommend<br/>rules + LLM opinion]
    D --> E[Decide<br/>a developer]
    classDef app fill:#DCEBFA,stroke:#173B65,color:#102A43
    classDef ai fill:#D5F2F1,stroke:#16A6A3,color:#102A43
    class A,E app
    class B,C,D ai
```

- Compares a keyword baseline, a random forest and an LSTM on test data that was locked before tuning.
- Shows which log templates raised a score, so a result can be checked.
- Invitation-only accounts, Argon2 password hashes, row level security and a stored history of every decision.

<sub>Final year project, team of two, in active development. The repository is private for now.</sub>

### More work

| Project | What it does | Built with |
|---|---|---|
| **[Server health monitor](https://github.com/alisheikh55209-png/sna-monitor)** | Watches CPU, memory, disk, services, hosts and ports on a Linux server. Raises and clears alerts, keeps history and writes health reports. Has 24 automated tests. | Python, Flask, Bash, Chart.js |
| **[Multi-site HA platform: security hardening](https://github.com/alisheikh55209-png/MultiSite-HA-Platform)** | Took over a classmate's two-site Kubernetes platform and added a firewall, SSH hardening, Fail2ban and default-deny network policies. Original platform by [Wisam Ibrahim](https://github.com/Wisam-Ibrahim/MultiSite-HA-Platform). | K3s, UFW, Fail2ban, Bash |
| **BugIntel** <sub>private</sub> | Bug tracking dashboard with projects, developers, analytics and a 3D sign-in scene. Semester project, team of two. | Next.js, React 19, TypeScript, Django, Supabase |
| **[SpectraAI](https://github.com/alisheikh55209-png/spectra-digital)** ([demo](https://alisheikh55209-png.github.io/spectra-digital/)) | Six-page responsive website for a fictional agency. Web programming final project. | HTML, CSS, JavaScript, Bootstrap |
| **[Team portfolio](https://github.com/alisheikh55209-png/itpm-project-portfolio)** | Portfolio site built by a team of three. I led the team: branches, pull request reviews and merge conflicts. | HTML, CSS, JavaScript, Git |
| **[Hotel booking system](https://github.com/alisheikh55209-png/hotel-booking-system-cpp)** | Console application to book, search, edit and delete reservations, saved to file. | C++ |

## Experience

**Techies Global** · Senior Business Development Manager · *current*<br>
Previously at Cyngro, from November 2023.

**BookVillage** · Support Manager / Automation Engineer · *remote, about 6 months, 2025 to 2026*<br>
Matched subscription exports against tracking sheets to find cancellations, removed duplicate records, and audited book promotions for conflicts.

## Stack

| Area | Tools |
|---|---|
| **Languages** | Python · TypeScript · JavaScript · Dart · SQL · C++ · Bash |
| **Backend** | FastAPI · Django · Flask · REST APIs · token authentication |
| **Web and mobile** | React · Next.js · Tailwind CSS · Flutter |
| **Data and AI** | scikit-learn · PyTorch · TensorFlow/Keras · pandas · LLM integration |
| **Databases** | PostgreSQL · Supabase · MySQL |
| **Systems** | Linux · Git · K3s/Kubernetes · UFW · Fail2ban |
| **Learning** | AWS · Docker · MongoDB · threat modeling |

## Education

**BS Information Engineering Technology**, University of Lahore · *2023 to present, final year*<br>
This semester: Data Mining, System and Network Administration, and the final year project.

<details>
<summary><b>Certificates and workshops</b></summary>
<br>

| Certificate | Issuer | Year |
|---|---|:--:|
| Workshop on Game Development (participation) | University of Lahore | 2026 |
| Encoder-Decoder Architecture | Simplilearn, Google Cloud | 2025 |
| Advanced C++ | Simplilearn | 2025 |
| Ethical Hacking Basics | Simplilearn | 2025 |
| Business Development and Sales Strategies | Alison | 2025 |
| Odoo ERP: Sales Management | Odoo Academy | 2024 |
| Advanced MS Office | Skills Up Academy | 2024 |

</details>

## Contact

Hiring, or building something in this area? Write to **[ali.sheikh.dev@gmail.com](mailto:ali.sheikh.dev@gmail.com)** or message me on **[LinkedIn](https://www.linkedin.com/in/muhammadalisheikhbd)**.

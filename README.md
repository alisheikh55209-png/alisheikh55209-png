<div align="center">

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-3d-still.webp">
  <img src="assets/hero-3d.webp" width="100%" alt="Muhammad Ali Sheikh. Full-stack and AI developer. Lahore, Pakistan.">
</picture>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/muhammadalisheikhbd)
[![Live app](https://img.shields.io/badge/Live%20app-2563EB?style=for-the-badge)](https://incidentlenz-app.onrender.com)
[![Email](https://img.shields.io/badge/Email-16A6A3?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ali.sheikh.dev@gmail.com)
[![Repositories](https://img.shields.io/badge/Repositories-173B65?style=for-the-badge&logo=github&logoColor=white)](https://github.com/alisheikh55209-png?tab=repositories)

**[What I build](#what-i-build)** &nbsp;·&nbsp; **[Final year project](#final-year-project-incidentlenz)** &nbsp;·&nbsp; **[Projects](#more-projects)** &nbsp;·&nbsp; **[Experience](#experience)** &nbsp;·&nbsp; **[Skills](#languages)** &nbsp;·&nbsp; **[Contact](#contact)**

</div>

**I build complete products: the app, the API, the database and the machine learning behind them.** I am a final-year BS Information Engineering Technology student at the University of Lahore, and I built **[IncidentLenz](https://incidentlenz-app.onrender.com)** with a teammate: it finds unusual events in software logs, and it is live.

## What I build

| Area | Work |
|---|---|
| **Full-stack products** | [IncidentLenz](#final-year-project-incidentlenz): a Flutter app for web and Android, a FastAPI service and a PostgreSQL database, in a team of two |
| **Machine learning** | A random forest and an LSTM for log anomaly detection, compared with two keyword baselines on locked test data |
| **Backend and monitoring** | A Flask [server health monitor](https://github.com/alisheikh55209-png/sna-monitor) with a JSON API, alerts, history and 24 automated tests |
| **Infrastructure security** | Firewall, SSH, Fail2ban and network policy [hardening](https://github.com/alisheikh55209-png/MultiSite-HA-Platform/blob/main/SECURITY.md) for a Kubernetes platform |
| **Web front ends** | Dashboards and sites with React, Next.js, TypeScript and Tailwind CSS |

## Final year project: IncidentLenz

**AI based software log anomaly detection and incident response system**

<a href="https://incidentlenz-app.onrender.com"><picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/incidentlenz-app-3d-still.webp">
  <img src="assets/incidentlenz-app-3d.webp" width="100%" alt="The IncidentLenz dashboard on the web and the app on a phone">
</picture></a>

**[Open the live app](https://incidentlenz-app.onrender.com)**. Anyone can request an account, and an administrator approves it. The free server sleeps when idle, so the first request can take about a minute.

When software fails, the evidence is buried in the logs. IncidentLenz reads a log file, finds the unusual blocks, and recommends one first action for each, with the reason. A developer makes every decision, and the system never runs a command on a server.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/incidentlenz-flow-3d-still.webp">
  <img src="assets/incidentlenz-flow-3d.webp" width="100%" alt="How IncidentLenz works: upload, parse, score, recommend, decide">
</picture>

| Part | How it is built |
|---|---|
| **App** | Flutter for web and Android: dashboard, incidents, log search, analytics |
| **API** | FastAPI with token sign-in, Argon2 password hashes, accounts that an administrator approves, password reset codes and automatic emails |
| **Detection** | Drain log templates, then a random forest and an LSTM compared with keyword baselines |
| **Explanation** | Shows which log templates raised a score, so a result can be checked |
| **Recommendation** | A rule table gives the official action. A language model can add an independent second opinion |
| **Hosting** | Live over HTTPS on Render, with the database on Supabase |
| **Data** | PostgreSQL with row level security and a stored history of every decision |

### Results

<img src="assets/incidentlenz-results.svg" width="100%" alt="F1 on locked test data: keyword baseline version 1 0.146, version 2 0.706, LSTM 0.997, random forest 0.998">

| Model | F1 | F1 on unseen sequences | Accuracy |
|---|:--:|:--:|:--:|
| Keyword baseline, version 1 | 0.146 | 0.381 | 77.11% |
| Keyword baseline, version 2 | 0.706 | 0.582 | 98.65% |
| LSTM | 0.997 | 0.986 | 99.98% |
| **Random forest (in use)** | **0.998** | **0.993** | **99.99%** |

The test data was locked before any tuning. Unseen sequences are the harder part of it, because they never appear in training. Anomalies are rare, so accuracy looks high even for a weak model, and I compare the models by F1. These results are for one benchmark log format.

<sub>Screenshots use test data. Team of two, in active development. The source code is private for now.</sub>

## More projects

| Project | What it does | Built with |
|---|---|---|
| **[Server health monitor](https://github.com/alisheikh55209-png/sna-monitor)** | Watches CPU, memory, disk, services, hosts and ports on a Linux server. Raises and clears alerts, keeps history and writes health reports. Has 24 automated tests. | Python, Flask, Bash, Chart.js |
| **[Multi-site HA platform: security hardening](https://github.com/alisheikh55209-png/MultiSite-HA-Platform)** | Took over a classmate's two-site Kubernetes platform and added a firewall, SSH hardening, Fail2ban and default-deny network policies. | K3s, UFW, Fail2ban, Bash |
| **BugIntel** <sub>private</sub> | Bug tracking dashboard with projects, developers, analytics and a 3D sign-in scene. Semester project, team of two. | Next.js, React 19, TypeScript, Django, Supabase |
| **[SpectraAI](https://github.com/alisheikh55209-png/spectra-digital)** ([demo](https://alisheikh55209-png.github.io/spectra-digital/)) | Six-page responsive website for a fictional agency. Web programming final project. | HTML, CSS, JavaScript, Bootstrap |
| **[Team portfolio](https://github.com/alisheikh55209-png/itpm-project-portfolio)** | Portfolio site built by a team of three. I led the team: branches, pull request reviews and merge conflicts. | HTML, CSS, JavaScript, Git |
| **[Hotel booking system](https://github.com/alisheikh55209-png/hotel-booking-system-cpp)** | Console application to book, search, edit and delete reservations, saved to file. | C++ |

## Experience

**BookVillage** · Automation Engineer / Support Manager · *remote, about 6 months, 2025 to 2026*<br>
Matched subscription exports against tracking sheets to find cancellations, removed duplicate records, and audited book promotions for conflicts.

**Techies Global** · Senior Business Development Manager · *current*<br>
Previously at Cyngro, from November 2023.

## Languages

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/languages-3d-still.webp">
  <img src="assets/languages-3d.webp" width="100%" alt="Python, TypeScript, JavaScript, Dart, SQL, C++, Bash, HTML and CSS">
</picture>

I speak English, Urdu and Punjabi.

## Tools

<img src="assets/tools.svg" width="100%" alt="A moving list of the frameworks, databases and tools I use">

| Area | Tools |
|---|---|
| **Backend** | FastAPI · Django · Flask · REST APIs · token authentication |
| **Web and mobile** | React · Next.js · Tailwind CSS · Flutter |
| **Data and AI** | scikit-learn · PyTorch · TensorFlow/Keras · pandas · LLM integration |
| **Databases** | PostgreSQL · Supabase · MySQL |
| **Systems** | Linux · Git · Render · K3s/Kubernetes · UFW · Fail2ban |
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

<a href="mailto:ali.sheikh.dev@gmail.com"><img src="assets/footer.svg" width="100%" alt="Let's build something. ali.sheikh.dev@gmail.com"></a>

Want to build something together? **[Email me](mailto:ali.sheikh.dev@gmail.com)** or message me on **[LinkedIn](https://www.linkedin.com/in/muhammadalisheikhbd)**.

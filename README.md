<div align="center">

# Hi, I'm Álvaro 👋

<img src="assets/terminal.svg" width="760" alt="Terminal: Álvaro López Campos, 2nd-year ASIR student in Madrid / Toledo. Linux, containers, Kubernetes and CI/CD. Learning AWS, Big Data and AI. Open to internships.">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/%C3%A1lvaro-l%C3%B3pez-campos-0015783b0)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:alvaro.lopezcampos99@gmail.com)

</div>

I'm a 2nd-year **ASIR** student (IT systems and network administration) based in Madrid / Toledo, Spain. I build and document small infrastructure projects, and I'm **looking for an internship**.

## Tech I work with

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![K3s](https://img.shields.io/badge/K3s-FFC61C?style=for-the-badge&logo=k3s&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

**Learning:** AWS, Big Data and AI

## Projects

Click a project to see the details.

<details open>
<summary><b>☸️ mini-nortelog-k8s</b>: a fictional logistics company on Kubernetes</summary>
<br>

[![CI](https://github.com/alvarolopezcampos/mini-nortelog-k8s/actions/workflows/ci.yml/badge.svg)](https://github.com/alvarolopezcampos/mini-nortelog-k8s/actions/workflows/ci.yml)

A website, a load-balanced service and a PostgreSQL database on a local three-node cluster, all defined as code.

| What I tested | Result |
|---|---|
| Rebuild everything from scratch | 1 min 14 s |
| Delete a running web pod | Replaced in 11 s |
| Shut down a node | Website and shipping service stayed up |

On every push, the CI pipeline validates the manifests, scans for leaked secrets and deploys to a fresh cluster.

<details>
<summary>See the self-healing test</summary>
<br>
<img src="https://raw.githubusercontent.com/alvarolopezcampos/mini-nortelog-k8s/main/docs/img/p1-autorreparacion.png" alt="Terminal output: a web pod is deleted and its replacement is ready after 11 seconds">
</details>

**[View the repository](https://github.com/alvarolopezcampos/mini-nortelog-k8s)** · [All seven tests](https://github.com/alvarolopezcampos/mini-nortelog-k8s/blob/main/docs/pruebas.md) (in Spanish)

</details>

<details>
<summary><b>🍯 honeypot-club-padel</b>: a CTF-style security lab for beginners</summary>
<br>

Break into a decoy SSH server, then switch sides and trace the attack as the analyst. A script classifies each action and raises live alerts, and the whole lab runs on an isolated Docker network.

**Built with:** Cowrie, Docker, Python, Bash

**[View the repository](https://github.com/alvarolopezcampos/honeypot-club-padel)**

</details>

<details>
<summary><b>📚 k8s-Biblioteca</b>: one Kubernetes app, two environments</summary>
<br>

Development and production share the same base and differ only in replicas, memory limits and settings.

**Built with:** Kubernetes, Kustomize, Make

**[View the repository](https://github.com/alvarolopezcampos/k8s-Biblioteca)**

</details>

<details>
<summary><b>🛵 calima-delivery</b>: a food delivery simulator (team project)</summary>
<br>

A console app with a customer mode for placing orders and a business mode for managing them and checking statistics.

**Built with:** Python, Docker

**[View the repository](https://github.com/RUYA237/calima-delivery)**

</details>

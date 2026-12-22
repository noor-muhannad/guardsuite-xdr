<div align="center">

<img src="assets/overview.svg" width="100%" alt="GuardSuite XDR">

# GuardSuite XDR

**One platform for network and host defense that links alerts into one attack story, double-checks them, and responds.**

[![Portfolio](https://img.shields.io/badge/Portfolio-noor--muhannad.github.io-0b1324?style=flat-square)](https://noor-muhannad.github.io/#systems)
[![Live lab](https://img.shields.io/badge/Try_the_live_lab-4f9cff?style=flat-square)](https://noor-muhannad.github.io/#lab)
![Code](https://img.shields.io/badge/Source_code-private-555?style=flat-square)

</div>

> This repository is a showcase. The source code is private; a live demo is available on request.

## What it does

GuardSuite XDR brings three of my detection systems, host intrusion detection, and a correlation and verification layer into one SOC platform.

- **Three network detectors:** [ScanGuard](https://noor-muhannad.github.io/#systems) for port scans, BotGuard for botnet C2 beacons, and [DNSGuard](https://github.com/noor-muhannad/DNSGuard) for data exfiltration hidden in DNS.
- **Host defense:** an agent on each Windows or Linux host watches files, logs and processes with YARA and Sigma rules, and also sends network telemetry.
- **Correlator:** links alerts from all detectors into multi-stage attack chains, from reconnaissance to command and control to exfiltration.
- **Verifier:** an offline small language model re-checks alerts to cut false positives, and falls back to rules when the model is unavailable.
- **Response:** a graduated policy. Blocking and quarantine run automatically only on confirmed, high-severity alerts and lift after a set time. Isolating a host or disabling an account always waits for the analyst.
- **SOC console:** live asset map, MITRE ATT&CK view, Arabic and English, light and dark themes, and PDF reports per section or for the whole platform.
- **SIEM ready:** alerts are written as JSONL and can be shipped to OpenSearch, with a lighter built-in analytics view that needs no extra stack.

## Architecture

<img src="assets/architecture.svg" width="100%" alt="GuardSuite XDR architecture">

The detection core is written in Go for speed, with the Python version kept as the accuracy reference. The correlator, verifier and web console run in Python.

## See it working

<a href="https://noor-muhannad.github.io/#lab"><img src="assets/live-lab.svg" width="100%" alt="Live lab"></a>

The [live lab on my portfolio](https://noor-muhannad.github.io/#lab) is a small in-browser simulation inspired by GuardSuite XDR: launch a port scan, a C2 beacon, DNS exfiltration or a full multi-stage attack, and watch the detectors, correlator and response react.

## Stack

`Python` · `Go` · `OpenSearch` · `Fluent Bit` · `Ollama` · `SQLite` · `YARA` · `Sigma`

## Author

**Noor Muhannad Ahmed** · AI and cybersecurity researcher · IEEE Member
[Portfolio](https://noor-muhannad.github.io) · [ORCID](https://orcid.org/0009-0005-8126-2452) · [GitHub](https://github.com/noor-muhannad)

© 2026 Noor Muhannad Ahmed. All rights reserved.

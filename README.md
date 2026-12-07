# SOC Interview Q&A Notebook

Interview Q&A and SOC scenarios, written in Arabic and English: phishing types, incident scenarios (phishing, ransomware, web shell, brute force, PowerShell), maldocs, lateral movement and SMB, IR flow (PICERL), web attacks and FIM, Wazuh troubleshooting, SIEM blueprint, detection engineering (decoders, rules, regex), and email authentication (SPF, DKIM, DMARC, Return-Path, domain rotation, MXToolbox) — plus SOC Engineer questions.

- **Live site:** https://0xkillua.github.io/soc-interview-qa/ (GitHub Pages, once enabled)
- **Source:** the Q&A content is based on https://0x4de1.duckdns.org/#/qa, reorganised with a unified SOC explanation (Attack → Telemetry → Detection → Triage → Containment → Eradication → Recovery).
- **Note:** the Wazuh sections are general interview knowledge, not this author's lab — the author's actual home lab runs Splunk, not Wazuh. See the companion notebook: https://0xkillua.github.io/soc-home-lab/

## Contents

- 01 — Phishing types (email, spear, whaling, BEC, smishing, vishing, angler; clone, spoofing, pharming, SEO poisoning, quishing, image-based/HTML smuggling, evil twin)
- 02 — Email authentication: SPF, DKIM, DMARC, Return-Path, From, Sender IP, domain rotation, MXToolbox
- 03 — Incident scenarios A–E: phishing email, ransomware, web shell, brute force, suspicious PowerShell
- 04 — Initial access & maldocs: macros/VBA, olevba/oledump, PDF JavaScript, XXE/SVG
- 05 — Lateral movement, SMB (445), IR flow, memory dump
- 06 — Web attacks & endpoint integrity: web shell, LFI, FIM & file auditing
- 07 — Wazuh troubleshooting, SIEM blueprint, decoders/rules/regex (`/var/ossec/etc/decoders/local_decoder.xml`)
- 08 — SOC Engineer questions (detection engineering, sensor health, parsing, tuning)
- 09 — Analyst quick questions & cheat sheets

## Files

- `index.html` — the whole notebook, self-contained.

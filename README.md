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
- 12–22 (new, overnight enrichment 2026-12-08) — Notion scenarios S1–S10 (from his Notion prep: WAF blocks SQLi score 8 / XSS 23 / command injection 13, empty audit log, 403 spike, DC01 4625 brute force, Sysmon stopped, disk full, Zeek beaconing, MISP IOC hit future-only); Notion interview Q&A Q1–Q20 with model answers + Threat Intelligence appendix (MISP future-only, first choice); detection library of 32 ideas (original 20 + Zeek Z-01–Z-12), correlation ideas, demo rules R-01–R-08 (all draft), proven results in his live lab (D-01 23 events, D-04 207, D-05 16, D-06 2), SPL cheat sheet & alert recipe; SOC Core (triage in 5 steps, severity P1–P4, KPIs MTTD/MTTA/MTTR, 7-step log-analysis methodology, timeline & MACB, order of volatility, frameworks); DFIR deep dive (12 rapid-fire Q&A, NTFS/MFT, registry hives, execution artefacts, memory forensics with Volatility 3, log & network forensics, DFIR scenarios, LSASS IR scenario, playbooks, IR tools); malware analysis 4-step ladder + anti-analysis + worked examples; threat hunting (13 hunting Q&A, Stuxbot hunt, SampleCorp incident); AD attack chain (Kerberoasting, AS-REProasting, GPP, DCSync, Golden Ticket, delegation & coercion, ACLs & PKI ESC1/ESC8); terminology cheat sheets (CIA/DAD, SOC tiers, malware taxonomy, crypto & TLS, networking, OWASP Top 10, lateral movement vs pivoting, Windows Event IDs, Sysmon IDs, EZ Tools); detection engineering (Sigma LSASS example, YARA, Suricata rules, detection lifecycle, HTB SOC Path 15 modules); email flow extension (MUA → MSA → MTA → MX → MDA, defanging, email investigation flow & checklist)

## Files

- `index.html` — the whole notebook, self-contained.

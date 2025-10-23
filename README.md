# Honeynet → Sandbox → SOC Feed (honeynet-sandbox-feed)

One-line: A safe, reproducible pipeline that captures attacker telemetry with honeypots, quarantines and detonates suspicious payloads in an isolated sandbox, enriches & correlates IOCs, and auto-generates SOC-ready detection rules pushed into a SIEM.

Why build this

This project demonstrates hands-on skills employers want: telemetry collection, log pipelines, automation (Python), malware analysis (sandboxing), threat intelligence enrichment, and detection engineering (Sigma / Suricata / YARA). It’s practical, measurable, and resume-ready.

Highlights / capabilities

Deployable honeypots (e.g., Cowrie for SSH, optional web honeypots).

Centralized logging (Elastic Stack or Wazuh) with searchable event store and dashboards.

Automated artifact extraction and quarantining from honeypot captures.

Automated submission to a sandbox (Cuckoo) and JSON report collection.

IOC enrichment (hashes, domains, IPs) and correlation across sources.

Conservative auto-generation of detection rules (Suricata/YARA/Sigma) with confidence scoring.

Test harness (Atomic Red Team / synthetic traffic) to validate detections and measure MTTD/MTTR.

Architecture (simple)
[Internet] ---> [Honeypot VM(s)] --logs--> [Log Shipper: Filebeat/Fluentd] --> [ELK / Wazuh SIEM]
                         |                                     |
                         |-- artifact --> /data/quarantine -----|--> [scripts/watch -> submit_to_cuckoo]
                                                              |
                                                              V
                                                         [Cuckoo Sandbox]
                                                              |
                                                         reports -> /sandbox/reports
                                                              |
                                                      scripts/enrich -> data/iocs.json
                                                              |
                                                    scripts/generate_rules -> SIEM/Suricata

Repo layout
/docs
/configs
/scripts
  - watch_cowrie.py          # tail logs -> quarantine
  - submit_to_cuckoo.py      # submit artifact to sandbox
  - fetch_reports.py         # retrieve and store sandbox results
  - enrich_ioc.py            # TI enrichment & scoring
  - correlate.py             # correlate honeypot + sandbox events
  - generate_rules.py        # produce Suricata/YARA/Sigma rules
/siem
  - dash_exports/
  - logstash.conf
/sandbox
  - reports/
/data
  - artifacts.json
  - iocs.json
README.md

Quickstart (developer-friendly, safe)

NOTE: this README assumes a lab environment. Do not run malware outside of an isolated, air-gapped sandbox. Read the Safety & Legal section below before proceeding.

Clone repo

git clone https://github.com/youruser/honeynet-sandbox-feed.git
cd honeynet-sandbox-feed


Prepare environment (example using Docker Compose for ELK)

Ensure Docker & Docker Compose installed.

Example docker-compose.yml (ELK single-node) can be placed in /siem and started:

cd siem
docker compose up -d


Deploy honeypot (example: Cowrie)

Run Cowrie in a container or VM. Configure Cowrie to log JSON to a path the log shipper can read (e.g., /var/log/cowrie/cowrie.json).

Configure log shipping

Install Filebeat or Fluentd on the honeypot VM and point it to ELK/Wazuh ingest endpoint; use the provided logstash.conf as a starting parser.

Start the capture-to-quarantine watcher

cd repo_root
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python scripts/watch_cowrie.py  # watches cowrie logs and saves artifacts to /data/quarantine


Install (or simulate) sandbox

If using Cuckoo: install on analysis-vm and expose REST API to submit files (local-only). If you cannot run Cuckoo, implement a mock that returns sanitized JSON to test the pipeline.

Submit and analyze

python scripts/submit_to_cuckoo.py --file data/quarantine/suspected.bin
python scripts/fetch_reports.py --task <id>
python scripts/enrich_ioc.py --report sandbox/reports/<taskid>.json
python scripts/generate_rules.py --iocs data/iocs.json


Validate rules in a test sensor (e.g., Suricata in test mode) and verify alerts show up in Kibana.

What each script does

watch_cowrie.py — tails honeypot logs, extracts download artifacts or suspicious payloads, moves them to /data/quarantine and records metadata.

submit_to_cuckoo.py — posts files to Cuckoo REST API and stores task IDs.

fetch_reports.py — polls Cuckoo for completed tasks and saves JSON reports under /sandbox/reports.

enrich_ioc.py — extracts hashes/IPs/domains from reports and enriches via configured TI (VirusTotal/MISP/passive DNS) or local lookup.

correlate.py — links observed honeypot sources to sandbox callbacks, raises confidence for repeated/linked indicators.

generate_rules.py — produces conservative Suricata / YARA / Sigma signatures from high-confidence IOCs and writes rules into /siem/rules/.

Dashboard & demo

Export Kibana dashboards to /siem/dash_exports/. Suggested dashboard panels:

Incoming honeypot events by source IP & geo

Artifact queue status and sandbox task outcomes

Top IOCs and confidence scores

Timeline (honeypot event → quarantine → sandbox → IOC → rule promotion)

Demo idea: Record a single flow: simulated SSH brute force → honeypot logs capture → artifact saved → automatic submission → sandbox report → IOC appears in Kibana → generated Suricata rule triggers on test traffic.

Metrics to measure (put these in metrics.md)

Artifacts captured / week

Percent artifacts successfully analyzed (Cuckoo completion rate)

High-confidence IOCs discovered / week

Time from capture → IOC in SIEM (MTTD, measured in minutes)

Rules generated and validated / week

False positive rate measured during test harness

Safety & legal (required)

ISOLATE: sandbox network must be isolated from production and public networks. Sandbox guests should have controlled network egress or none.

DO NOT deploy captured samples to any public-facing server or share raw samples unless you understand the sharing policy of the TI platform.

Use test harnesses (benign samples, mocks) to validate pipeline before handling real malware.

Maintain a documented safety checklist in docs/safety.md and follow local laws and employer policies regarding malware handling and data privacy.

Deployment notes & tradeoffs

ELK vs Wazuh: ELK is flexible for logs and dashboards; Wazuh adds host monitoring / agent features and rules out-of-the-box — both are acceptable for this MVP.

Cuckoo complexity: full dynamic analysis needs guest VMs and more resources; if constrained, start with static analysis + string extraction and add dynamic detonation when ready.

Public TI APIs: services like VirusTotal often require API keys and have usage limits. Design enrichment to gracefully degrade (use cached or mocked data for development).

How to present on your resume / portfolio

Resume bullet:

Built a honeynet → sandbox → SIEM pipeline (Cowrie + ELK + Cuckoo) that automatically quarantines attacker payloads, detonates them in an isolated sandbox, enriches and correlates IOCs, and auto-generates Sigma/Suricata/YARA detections — validated end-to-end with simulated attacks, reducing simulated MTTD from hours to minutes.

Portfolio page:

Short problem statement, architecture diagram, sample dashboard screenshot, 3 metrics (artifacts/week, MTTD, rules validated), link to demo video, link to repo.

Next steps / optional improvements

Add MISP integration for sharing/consuming intel.

Implement rule testing automation (CI job that runs test traffic against Suricata).

Add a small web UI to triage alerts and approve rule promotions.

Add machine learning for anomaly scoring on honeypot interaction patterns.

License & contribution

Add a LICENSE file (MIT recommended for a personal portfolio).

Contributions: open issues for suggestions; add clear PR guidelines and safety checks before merging code that touches quarantine/sandbox automation.

# SIEM Implementation & Custom Dashboarding
## Objective
The SIEM Implementation & Custom Dashboarding project aimed to establish a centralized security monitoring environment using Wazuh. The primary focus was to deploy Wazuh agents across Windows and Linux endpoints, ingest authentication and account management telemetry, and build a unified custom SOC dashboard 
(`BEKI - Basic SOC Activity Overview`) to monitor key endpoint security activities in real time.

### Skills Learned
- Deploying and verifying Wazuh agents across Windows (`BEKI-WINDOW`) and Linux (`BEKI-Linux`) endpoints reporting to Wazuh Manager.
- Ingesting and querying Windows security logs (failed logons and account management events) and Linux SSH authentication logs in Wazuh.
- Using DQL queries, filters, and time ranges in Threat Hunting and Visualize to isolate relevant security events.
- Building and troubleshooting custom Wazuh dashboard panels (`Metric`, `Over Time`, and `Data Table`) in `BEKI - Basic SOC Activity Overview`.
- Validating dashboard visualizations against underlying `Document Details` and raw event fields.

### Tools Used
- **Wazuh Manager & Dashboard (`192.168.183.128`):** Centralized SIEM platform for log ingestion, rule evaluation, threat hunting, and custom dashboarding (`BEKI - Basic SOC Activity Overview`).
- **Windows Endpoint (`BEKI-WINDOW` / `192.168.183.130`):** Monitored Windows host generating logon failure (`Event ID 4625`) and account management (`Event IDs 4720–4738`) telemetry.
- **Ubuntu Linux Endpoint (`BEKI-Linux` / `192.168.183.129`):** Monitored Linux host generating `sshd` and `PAM` authentication telemetry.
- **Windows PowerShell:** Used to generate controlled failed SSH login attempts against `BEKI-Linux`.

## Steps
### Ref 1: Wazuh SIEM & Endpoint Deployment
<img width="1862" height="804" alt="image" src="https://github.com/user-attachments/assets/206775e3-14c9-43eb-a36e-c431f568ba9c" />

This screenshot shows the Wazuh Manager (`192.168.183.128`) connected to both monitored endpoints—`BEKI-WINDOW` (`192.168.183.130`) and `BEKI-Linux` (`192.168.183.129`)—confirming active agent registration and telemetry forwarding into the SIEM.

### Ref 2: Telemetry & Event Ingestion
#### 2.1 Failed Windows Logon (`Event ID 4625` / `Rule 60122`)
<img width="1861" height="905" alt="image" src="https://github.com/user-attachments/assets/98263ef5-7779-4eee-843e-a670fe04f85f" />

These pictures show `6 hits` of failed Windows authentication attempts (`Event ID 4625` — *"An account failed to log on."*) on `BEKI-WINDOW` around `20:11`



<img width="1861" height="909" alt="image" src="https://github.com/user-attachments/assets/d2e4605e-ab80-42b4-8084-c5df110bf3a0" />

 detected under `Rule 60122` (*Logon Failure - Unknown user or bad password*, Level `5`) and ingested into the Wazuh index for dashboard visualization.
 

 #### 2.2 Windows Account Changes (`Event IDs 4720–4738` / `Rules 60110, 60111, 100100`)
<img width="1853" height="890" alt="image" src="https://github.com/user-attachments/assets/c68594c8-22ef-4621-a6b3-0006ef53abdf" />

This screenshot show `4 hits` of Windows account modification alerts on `BEKI-WINDOW` queried via `data.win.system.eventID`, capturing `Rule 60110` (*User account changed*), `Rule 60111` (*User account disabled or deleted*), and custom `Rule 100100` (*BEKI-Beki Windows Guest account was enabled.*).


<img width="1858" height="898" alt="image" src="https://github.com/user-attachments/assets/4662888f-2a6c-418e-b74d-55c683e73820" />

This picture shows the `Windows Account Changes Over Time` panel inside the custom dashboard, configured as a time-series visualization (`timestamp per 30 minutes` on the X-axis, split series by `data.win.system.eventID`) using the `wazuh-archives*` index pattern and displaying data points for Event IDs `4738` and `4725` to track Windows account modification activity over time.

#### 2.3 Linux Failed SSH Authentication Activity (`sshd` / `Rules 5503, 5760, 100101, 2502, 651`)
<img width="856" height="298" alt="image" src="https://github.com/user-attachments/assets/443c5b40-6b75-48df-899a-ddae88d1120c" />
<img width="1868" height="920" alt="image" src="https://github.com/user-attachments/assets/ee1fdb58-1f17-4deb-ab12-8bb62dfa5518" />

These pictures illustrate simulated failed SSH login attempts from PowerShell (`ssh beki@192.168.183.129` returning `Permission denied`) and the corresponding `36 hits` ingested into Wazuh Threat Hunting (`agent.name: "BEKI-Linux" AND sshd`), showing authentication failures (`Rule 5503`, `Rule 5760`), repeated failure correlation (`Rule 100101`, `Rule 2502`), and automated blocking (`Rule 651`).


<img width="1409" height="648" alt="image" src="https://github.com/user-attachments/assets/02aa5124-149b-41a0-8fde-5736a8537185" />

This picture shows the `Linux Failed SSH Authentication Activity` data table panel inside the custom dashboard, queried with `"Failed password"` and filtered by `agent.name: BEKI-Linux` over a `Last 2 hours` window. It captures repeated failed SSH login attempts (`Dec 1, 2026 @ 19:54:51.764` – `19:55:02.871`) targeting user `beki` (`data.dstuser`) from source IP `192.168.183.1` (`data.srcip`), with each row displaying a count of `1`.

### Ref 3: Custom Dashboard (`BEKI - Basic SOC Activity Overview`)
<img width="1849" height="883" alt="image" src="https://github.com/user-attachments/assets/db0366fb-14ef-4878-b6c8-db1ca0a64435" />

This pictures showcases the custom `BEKI - Basic SOC Activity Overview` dashboard configured over a `Last 2 hours` window, consolidating three core L1 SOC monitoring panels into a single view:
- **Failed Windows Logon:** A `Metric` panel displaying `6` failed Windows authentication counts.
- **Windows Account Changes Over Time:** A time-series visualization (`timestamp per minute`) tracking Windows account changes broken down by Event IDs `4738`, `4722`, and `4725`.
- **Linux Failed SSH Authentication Activity:** A `Data Table` panel detailing failed SSH login attempts on `BEKI-Linux` (`Dec 1, 2026 @ 19:54:51.764` – `19:55:02.871`), including target user (`data.dstuser: beki`) and source IP (`192.168.183.1`).



---
This was a fun and rewarding lab to build from scratch—seeing Windows and Linux logs come together in a single SOC dashboard made everything click. Thanks for reading!

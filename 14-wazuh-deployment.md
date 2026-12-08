# Wazuh 4.14 Deployment & SIEM Integration Guide

An end-to-end guide for deploying **Wazuh 4.14** on a fresh DigitalOcean Ubuntu Droplet, enrolling the `ubuntu-waf` agent, configuring centralized log collection, and implementing custom detection rules for **SafeLine WAF**, **pfSense**, and **Suricata**.

---

## 1. DigitalOcean Droplet & Cloud Firewall Setup

### Droplet Specifications
* **Operating System:** Ubuntu 22.04 LTS or Ubuntu 24.04 LTS
* **Sizing:** Minimum **2 vCPUs, 8 GB RAM**, and **160 GB NVMe SSD** (Wazuh Indexer requires at least 8 GB RAM for stable indexing)


## Phase 1: Provision the DigitalOcean Droplet

1. Create your DigitalOcean account(if you don't have one), then log in to the DigitalOcean Control Panel and click Create -> Droplets. <img width="1361" height="686" alt="image" src="https://github.com/user-attachments/assets/2741e6b3-d92c-41c4-92ad-0bceab0773c6" />
2. Choose an image and size: Select Ubuntu 24.04 LTS (or 22.04 LTS) and Select Basic (or General Purpose) with at least 2 vCPUs and 8 GB RAM (required for the Wazuh Indexer) and 80 GB–160 GB NVMe SSD storage.. <img width="669" height="954" alt="Screenshot 2026-12-06 225749" src="https://github.com/user-attachments/assets/cfcf4120-117a-4db1-95d2-af889d7b5880" />
3. Authentication: Choose SSH Key (recommended) and add your public key or create a password.
4. Hostname: Name the Droplet (e.g., wazuh-siem) and click Create Droplet.
5. Copy the Droplet's Public IPv4 Address.


## Phase 2: Configure the DigitalOcean Cloud Firewall

1. In the DigitalOcean Control Panel, go to Networking -> Firewalls and click Create Firewall.
2. Name the firewall (e.g., wazuh-fw) and configure the Inbound Rules:

| Action | Type | Protocol | Port Range | Allowed Source | 
| :--- | :--- | :--- | :--- | :--- |
| Allow | ICMP | ICMP | | Local IP | 
| Allow | SSH | TCP | 22 | Local IP | 
| Allow | HTTPS | TCP | 443 | Local IP | 
| Allow | Custom | TCP | 1514 | Local IP |
| Allow | Custom | TCP | 1515 | Local IP |
| Allow | Custom | TCP | 55000 | Local IP | 
| Allow | All UDP | TCP | All Ports | Local IP |

3. Under Apply to Droplets, attach wazuh-fw to your wazuh-siem Droplet and click Create Firewall. 
---
## Phase 3: Install Wazuh 4.14 (All-in-One)

SSH into your new Ubuntu Droplet and run the official Wazuh 4.14 all-in-one installation script:

```bash
sudo apt-get update && sudo apt-get upgrade -y
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh sudo bash ./wazuh-install.sh -a
```
(The -a flag installs the Wazuh Indexer, Wazuh Server/Manager, and Wazuh Dashboard on the same node and generates random passwords).
* **Save Credentials:** Record the generated `admin` password printed at the end of the installation. You can also retrieve all generated passwords later from the archive:
  ```bash
  sudo tar -O -xvf wazuh-install-files.tar wazuh-install-files/wazuh-passwords.txt
  ```
## Phase 4: Verify Services & Dashboard Access

1. Confirm all three central services are running: sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard
2. Open `https://<DROPLET_PUBLIC_IP>` in your browser and sign in with `admin`. 
---

## 2. Enrolling the `ubuntu-waf` Agent

To install and enroll a brand-new Wazuh 4.14 agent as ubuntu-waf on your Ubuntu VM

### 1. Add the Official Wazuh 4.14 Repository

```bash
curl -s https://wazuh.com | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://wazuh.com stable main" | tee -a /etc/apt/sources.list.d/wazuh.list
sudo apt-get update
```

### 2. Install and Enroll the Agent (ubuntu-waf)
Pass WAZUH_MANAGER (your DigitalOcean Droplet's Public IP) and WAZUH_AGENT_NAME='ubuntu-waf' during installation so the package configures /var/ossec/etc/ossec.conf and registers the agent name automatically:

```bash
sudo WAZUH_MANAGER="<DROPLET_PUBLIC_IP>" WAZUH_AGENT_NAME="ubuntu-waf" apt-get install wazuh-agent=4.14.11-1 -y

```
### 3. Enable and Start the Agent Service
Enable the service to start on boot, start it immediately, and disable the Wazuh repo afterward (recommended by Wazuh so accidental apt upgrade runs don't mismatch the agent and manager versions):
```bash
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
sudo sed -i "s/^deb/#deb/" /etc/apt/sources.list.d/wazuh.list
sudo apt-get update
```

### 4. Verify Agent Connection
Confirm `ubuntu-waf` connects cleanly to port `1514`:
```bash
sudo tail -n 15 /var/ossec/logs/ossec.log
```
Look for: `Connected to the server (<WAZUH_MANAGER_IP>:1514/tcp)`.

On the Wazuh Manager (DigitalOcean Droplet): Verify ubuntu-waf appears in the active agent list:
```bash
sudo /var/ossec/bin/agent_control -l
```
---

## 2. Centralized Log Collection (`agent.conf`)

Instead of editing `ossec.conf` individually on endpoints, configure log ingestion centrally on the **Wazuh Manager** under the `default` agent group so it automatically pushes to `ubuntu-waf`.

### 1. Edit `/var/ossec/etc/shared/default/agent.conf`
On the **Wazuh Manager**, open the centralized configuration file:
```bash
sudo nano /var/ossec/etc/shared/default/agent.conf
```

Replace its contents with the following `<localfile>` blocks for **SafeLine WAF**, **Suricata**, and **pfSense**:

```xml
<agent_config>

  <localfile>
    <log_format>json</log_format>
    <location>/var/log/safeline/events.log</location>
  </localfile>

  <localfile>
    <log_format>json</log_format>
    <location>/var/log/suricata/eve.json</location>
  </localfile>

  <localfile>
    <log_format>syslog</log_format>
    <location>/var/log/pfsense/pfsense.log</location>
  </localfile>

</agent_config>
```
*(In `nano`, press `Ctrl + O`, `Enter`, then `Ctrl + X` to save and exit).*

### 2. Validate Syntax and Permissions
Run `verify-agent-conf` on the **Wazuh Manager** (must print `OK`) and set proper ownership:
```bash
sudo /var/ossec/bin/verify-agent-conf
sudo chown wazuh:wazuh /var/ossec/etc/shared/default/agent.conf
sudo chmod 660 /var/ossec/etc/shared/default/agent.conf
```

### 3. Verify Log Ingestion on `ubuntu-waf`
Within 1–2 minutes, the manager pushes `agent.conf` and restarts the agent. Confirm on **`ubuntu-waf`** that all three files are being monitored:
```bash
sudo grep -E "safeline|suricata|pfsense" /var/ossec/logs/ossec.log
```
You should see `INFO: (1950): Analyzing file:` entries for each path.

---

## 5. Custom Detection Rules (`local_rules.xml`)

Wazuh's built-in `json` and `pf` decoders handle SafeLine WAF, Suricata, and pfSense logs out of the box—no custom `local_decoder.xml` or `<decoder_exclude>` modifications are needed.

### 1. Configure `/var/ossec/etc/rules/local_rules.xml`
On the **Wazuh Manager**, clear the default placeholder rules and open `local_rules.xml`:
```bash
sudo truncate -s 0 /var/ossec/etc/rules/local_rules.xml
sudo nano /var/ossec/etc/rules/local_rules.xml
```

Paste the complete ruleset below:

```xml
<!-- ===== SafeLine WAF (source: /var/log/safeline/events.log; stock json decoder) ===== -->
<group name="local,safeline,waf,">

  <!-- Base rule matching SafeLine JSON events -->
  <rule id="100200" level="0">
    <decoded_as>json</decoded_as>
    <field name="log_source">safeline-waf</field>
    <description>SafeLine WAF event</description>
  </rule>

  <!-- action 1 = blocked (uses PCRE2 regex because 'action' is a static Wazuh field) -->
  <rule id="100201" level="5">
    <if_sid>100200</if_sid>
    <regex type="pcre2">"action"\s*:\s*"?1"?\b</regex>
    <description>SafeLine blocked $(url_path) from $(src_ip)</description>
    <mitre><id>T1190</id></mitre>
  </rule>

  <!-- action 0 = detected but allowed through -->
  <rule id="100202" level="10">
    <if_sid>100200</if_sid>
    <regex type="pcre2">"action"\s*:\s*"?0"?\b</regex>
    <description>SafeLine detected but did NOT block $(url_path) from $(src_ip)</description>
    <mitre><id>T1190</id></mitre>
  </rule>

  <rule id="100203" level="12">
    <if_sid>100202</if_sid>
    <field name="rule_id">m_timeout</field>
    <description>SafeLine engine timed out: request passed uninspected</description>
  </rule>

  <rule id="100204" level="10" frequency="20" timeframe="60">
    <if_matched_sid>100201</if_matched_sid>
    <same_source_ip />
    <description>SafeLine: 20+ blocks from one source in 60s (scan or attack burst)</description>
    <mitre><id>T1595</id></mitre>
  </rule>

</group>

<!-- ===== pfSense (source: /var/log/pfsense/pfsense.log; stock decoder "pf", parent rule 87701) ===== -->
<group name="local,pfsense,firewall,">

  <!-- DNS to pfSense on the attacker interface is blocked by design; must precede 100300 -->
  <rule id="100303" level="0">
    <if_sid>87701</if_sid>
    <field name="interface">^em2$</field>
    <dstport>^53$</dstport>
    <description>DNS to pfSense blocked on the ATTACKER interface (by design)</description>
  </rule>

  <!-- Blocked traffic on the attacker interface -->
  <rule id="100300" level="5">
    <if_sid>87701</if_sid>
    <field name="interface">^em2$</field>
    <description>pfSense blocked $(protocol) $(srcip) to $(dstip):$(dstport) on the ATTACKER interface</description>
  </rule>

  <!-- Port scan correlation -->
  <rule id="100301" level="10" frequency="8" timeframe="10">
    <if_matched_sid>100300</if_matched_sid>
    <same_source_ip />
    <description>pfSense: 8+ blocks from $(srcip) in 10s (possible port scan)</description>
    <mitre><id>T1046</id></mitre>
  </rule>

  <!-- Suppress known benign broadcast noise -->
  <rule id="100302" level="0">
    <if_sid>87701</if_sid>
    <srcip>192.168.1.152</srcip>
    <description>Known benign broadcast noise (home network device)</description>
  </rule>

</group>

<!-- ===== Suricata (source: /var/log/suricata/eve.json; stock parent rule 86601) ===== -->
<group name="local,suricata,">

  <rule id="100100" level="10">
    <if_sid>86601</if_sid>
    <field name="alert.severity">^1$</field>
    <description>Suricata high-severity alert: $(alert.signature)</description>
    <mitre><id>T1190</id></mitre>
  </rule>

  <rule id="100400" level="6">
    <if_sid>86601</if_sid>
    <field name="alert.severity">^2$</field>
    <description>Suricata medium-severity alert: $(alert.signature)</description>
  </rule>

  <!-- Suppress known protocol-anomaly noise -->
  <rule id="100402" level="0">
    <if_sid>86601</if_sid>
    <field name="alert.signature_id">^2200121$|^2221036$</field>
    <description>Suricata protocol-anomaly noise (suppressed)</description>
  </rule>

</group>

<!-- ===== Cross-source correlation ===== -->
<group name="local,correlation,">

  <rule id="100500" level="12" timeframe="30" ignore="120">
    <if_sid>100201</if_sid>
    <if_matched_sid>100100</if_matched_sid>
    <same_field>src_ip</same_field>
    <description>Confirmed attack from $(src_ip): Suricata high-severity alert and SafeLine block within 30s</description>
    <mitre><id>T1190</id></mitre>
  </rule>

  <rule id="100501" level="12" timeframe="30" ignore="120">
    <if_sid>100100</if_sid>
    <if_matched_sid>100201</if_matched_sid>
    <same_field>src_ip</same_field>
    <description>Confirmed attack from $(src_ip): SafeLine block and Suricata high-severity alert within 30s</description>
    <mitre><id>T1190</id></mitre>
  </rule>

</group>
```

### 2. Validate Ruleset and Restart Wazuh Manager
Set file ownership, test the entire ruleset configuration, and restart the manager:
```bash
sudo chown wazuh:wazuh /var/ossec/etc/rules/local_rules.xml
sudo chmod 660 /var/ossec/etc/rules/local_rules.xml
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
```

---

## 6. End-to-End Verification

Confirm the agent is active and events are flowing properly:

1. **Check Agent Status (on Wazuh Manager):**
   ```bash
   sudo /var/ossec/bin/agent_control -l
   ```
   Verify `ubuntu-waf` displays as **Active**.

2. **Monitor Real-Time Alerts (on Wazuh Manager):**
   ```bash
   sudo tail -f /var/ossec/logs/alerts/alerts.log
   ```

3. **Verify in Wazuh Dashboard:**
   Navigate to **Threat Hunting** (or **Security Events**) in the web UI and filter by `agent.name: ubuntu-waf` to confirm incoming telemetry from SafeLine WAF, pfSense, and Suricata.

---

## 7. Testing Rules with `wazuh-logtest`

Use `/var/ossec/bin/wazuh-logtest` on the **Wazuh Manager** to verify that your decoders and custom rules trigger accurately without waiting for live attacks.

Launch the interactive test utility:
```bash
sudo /var/ossec/bin/wazuh-logtest
```
Paste each single-line sample payload below and press `Enter` (press `Ctrl + C` when finished).

### 1. SafeLine WAF Block Test (Triggers Rule `100201`)
```json
{"log_source":"safeline-waf","src_ip":"203.0.113.45","url_path":"/api/v1/login","action":1,"rule_id":"m_sqli_01"}
```
* **Expected Output:** Matches `json` decoder -> triggers rule `100200` (level 0) -> triggers **`100201` (level 5)**: *SafeLine blocked /api/v1/login from 203.0.113.45*.

### 2. SafeLine WAF Unblocked / Engine Timeout Test (Triggers Rule `100202` -> `100203`)
```json
{"log_source":"safeline-waf","src_ip":"203.0.113.45","url_path":"/admin","action":0,"rule_id":"m_timeout"}
```
* **Expected Output:** Triggers rule `100202` (level 10) -> escalates to **`100203` (level 12)**: *SafeLine engine timed out: request passed uninspected*.

### 3. pfSense Attacker Interface Block Test (Triggers Rule `100300`)
```text
Dec  7 03:45:12 pfsense filterlog[12345]: 5,,,1000000103,em2,match,block,in,4,0x0,,64,12345,0,none,6,tcp,60,198.51.100.22,192.168.10.50,54321,443,0,S,123456789,,64240,,mss;sackOK;TS;nop;wscale
```
* **Expected Output:** Matches stock `pf` decoder -> triggers parent rule `87701` -> triggers **`100300` (level 5)**: *pfSense blocked TCP 198.51.100.22 to 192.168.10.50:443 on the ATTACKER interface*.

### 4. Suricata High-Severity Alert Test (Triggers Rule `100100`)
```json
{"timestamp":"2026-12-07T03:45:15.123456+0000","event_type":"alert","src_ip":"203.0.113.45","src_port":49152,"dest_ip":"192.168.10.50","dest_port":80,"proto":"TCP","alert":{"action":"allowed","gid":1,"signature_id":2010935,"rev":3,"signature":"ET EXPLOIT Possible SQL Injection Attempt","category":"Web Application Attack","severity":1}}
```
* **Expected Output:** Matches `json` decoder -> triggers stock Suricata rule `86601` -> triggers **`100100` (level 10)**: *Suricata high-severity alert: ET EXPLOIT Possible SQL Injection Attempt*.

---

## Appendix: Troubleshooting Common Issues

### 1. `ERROR: Failure to read rule 100201. Field 'action' is static.`
* **Cause:** In Wazuh's rule syntax, `action` is a reserved static XML tag (`<action>`) populated only by decoders, so `<field name="action">` fails validation during `wazuh-analysisd -t`.
* **Fix:** Match the JSON key-value pair directly using PCRE2 regex inside the rule instead of `<field name="action">`:
  ```xml
  <regex type="pcre2">"action"\s*:\s*"?1"?\b</regex>
  ```

### 2. `ERROR: Invalid decoder name: 'bsd_kernel'` / `Error loading the rules: 'ruleset/rules/0310-openbsd_rules.xml'`
* **Cause:** Adding `<decoder_exclude>ruleset/decoders/0180-openbsd_decoders.xml</decoder_exclude>` in `/var/ossec/etc/ossec.conf` removes the `bsd_kernel` decoder required by Wazuh's built-in OpenBSD ruleset.
* **Fix:** Keep the stock OpenBSD and pfSense decoders enabled (do not exclude `0180-openbsd_decoders.xml`), as Wazuh's built-in `pf` decoder (rule `87701`) parses pfSense `filterlog` entries natively without custom decoders.

### 3. Agent Enrollment (`agent-auth`) Times Out or Fails Authentication
* **Cause:** Either the DigitalOcean Cloud Firewall is blocking TCP ports `1514`/`1515`, or a stale key remains in `/var/ossec/etc/client.keys` from an earlier manager installation.
* **Fix:**
  1. Verify inbound TCP ports **1514** and **1515** are open from `ubuntu-waf`'s IP in DigitalOcean Networking -> Firewalls.
  2. Wipe `client.keys` on `ubuntu-waf` before running `agent-auth`:
     ```bash
     sudo systemctl stop wazuh-agent
     sudo truncate -s 0 /var/ossec/etc/client.keys
     sudo /var/ossec/bin/agent-auth -m <WAZUH_MANAGER_IP> -A ubuntu-waf
     sudo systemctl start wazuh-agent
     ```

### 4. Centralized `agent.conf` Changes Not Applying to `ubuntu-waf`
* **Cause:** An XML syntax error in `/var/ossec/etc/shared/default/agent.conf` or restrictive file ownership prevents `wazuh-remoted` from pushing the configuration to agents.
* **Fix:** Validate the file and reset ownership on the Wazuh Manager:
  ```bash
  sudo /var/ossec/bin/verify-agent-conf
  sudo chown wazuh:wazuh /var/ossec/etc/shared/default/agent.conf
  sudo chmod 660 /var/ossec/etc/shared/default/agent.conf
  ```

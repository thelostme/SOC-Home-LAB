# SOC Data Pipeline: Wazuh, Suricata, n8n, and Email Alerting

A comprehensive Security Operations Center (SOC) lab built on Linux KVM that integrates endpoint detection (Wazuh + Sysmon), network intrusion detection (Suricata), and automated response workflows (n8n).

## Architecture Overview
```
┌─────────────────────────────────────────────────────────┐
│          KVM Virtual Network (10.0.0.0/24)              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Attacker (Kali)  ──   Suricata IDS    ────┐            │
│  10.0.0.50              │                  │            │
│                         │                  │            │
│  Windows Endpoint ──   Wazuh Agent  ────→ Wazuh Server  │
│  10.0.0.20             (Sysmon)           10.0.0.10     │
│  (Sysmon)                                  │            │
│                                            │            │
│  Ubuntu Target ────────────────────────────┤            │
│  10.0.0.40                                 │            │
│                                            ↓            │
│                                    n8n Webhook          │
│                                    10.0.0.30:5678       │
│                                    ↓       ↓            │
│                                  Email   Block IPs      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Network Configuration

| Device | IP | Role |
|--------|---------|------|
| Gateway | 10.0.0.1 | Network Router |
| Wazuh Server | 10.0.0.10 | SIEM, Manager, Dashboard |
| Windows Endpoint | 10.0.0.20 | Sysmon + Wazuh Agent |
| Rocky Linux | 10.0.0.30 | n8n (Workflow Automation) |
| Ubuntu Server | 10.0.0.40 | Attack Target |
| Kali (Base Machine) | 10.0.0.50 | Suricata IDS |

**Network Name:** `SOC_Isolated_Net`  
**Subnet Mask:** `255.255.255.0`

## Prerequisites

### Host Machine
- Linux (Kali preferred)
- Hardware virtualization enabled (VT-x or AMD-V)
- KVM/QEMU installed: `sudo apt install virt-manager`
- Minimum 16GB RAM, 100GB disk space

### Verify Virtualization Support
```bash
lscpu | grep -i "Virtualization"
# Intel: Should show "Virtualization: VT-x"
# AMD: Should show "Virtualization: AMD-V"
```

## Installation Steps

### Phase 1: KVM & Virtualization Setup

Install KVM:
```bash
sudo apt install virt-manager
```

### Phase 2: Virtual Network Design

Create isolated network `SOC_Isolated_Net` (10.0.0.0/24) in virt-manager:
- Mode: NAT
- IPv4 Configuration: 10.0.0.0/24
- Enable DHCP or use static IPs

### Phase 3: Wazuh All-in-One Deployment

Download Wazuh OVA/ISO from [wazuh.com](https://wazuh.com)

Assign static IP to Wazuh Server:
```bash
sudo nano /etc/systemd/network/20-eth0.network
```

Configure:
```ini
[Match]
Name=eth0

[Network]
Address=10.0.0.10/24
Gateway=10.0.0.1
DNS=8.8.8.8
```

Apply changes:
```bash
sudo systemctl restart systemd-networkd
```

Default credentials: `admin:admin`

### Phase 4: Windows Agent & Sysmon Setup

**Windows 10 VM (10.0.0.20):**

1. Install Wazuh Agent via Wazuh Dashboard
2. Download Sysmon: https://github.com/swiftonsecurity/sysmon-config
3. Install with config:
```cmd
sysmon -accepteula -i sysmonconfig-export.xml
```

### Phase 5: File Integrity Monitoring + VirusTotal Integration

Edit Windows agent config:
```
C:\Program Files (x86)\ossec-agent\ossec.conf
```

Add FIM monitoring to `<syscheck>` block, then restart agent.

**VirusTotal Integration:**

Add to Wazuh Manager `/var/ossec/etc/ossec.conf`:
```xml
<integration>
  <name>virustotal</name>
  <api_key>YOUR_VT_API_KEY</api_key>
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```

Restart manager:
```bash
sudo systemctl restart wazuh-manager
```

### Phase 6: Rocky Linux VM & n8n Installation

Create Rocky Linux VM (10.0.0.30)

**Install Docker:**
```bash
sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin
sudo systemctl start docker
sudo systemctl enable docker
```

**Deploy n8n:**
```bash
mkdir ~/n8n && cd ~/n8n
nano docker-compose.yml
```

docker-compose.yml:
```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    container_name: n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_HOST=10.0.0.30:5678
      - N8N_PORT=5678
      - N8N_PROTOCOL=http
      - WEBHOOK_URL=http://10.0.0.30:5678/
    volumes:
      - n8n_data:/home/node/.n8n
volumes:
  n8n_data:
```

Start n8n:
```bash
docker compose up -d
docker ps
```

Access at: `http://10.0.0.30:5678`

### Phase 7: Suricata Installation & Configuration

**On Kali Linux:**
```bash
sudo apt install suricata
sudo systemctl enable suricata
```

Add Slowloris detection rule to `/var/lib/suricata/rules/suricata.rules`:
```
alert tcp any any -> $HTTP_SERVERS 80 (msg:"Slowloris Attack Detected"; \
flow:established,to_server; content:"GET"; depth:3; \
threshold:type threshold, track by_src, count 50, seconds 10; \
classtype:denial-of-service; sid:9000001; rev:3;)
```

Restart Suricata:
```bash
sudo systemctl restart suricata
```

**Install Wazuh Agent on Kali:**
```bash
# Download from Wazuh Dashboard
sudo systemctl start wazuh-agent
sudo systemctl enable wazuh-agent
```

Configure agent to read Suricata logs (`/var/ossec/etc/ossec.conf`):
```xml
<localfile>
  <log_format>json</log_format>
  <location>/var/log/suricata/eve.json</location>
</localfile>
```

Restart agent:
```bash
sudo systemctl restart wazuh-agent
```

### Phase 8: n8n Workflow Configuration

#### Step 1: Webhook Trigger
- Create new workflow in n8n
- Add Webhook node (POST method)
- Copy the production URL

#### Step 2: Configure Wazuh Integration

Edit Wazuh Manager (`/var/ossec/etc/ossec.conf`):
```xml
<integration>
  <name>shuffle</name>
  <hook_url>YOUR_N8N_WEBHOOK_URL</hook_url>
  <level>3</level>
  <alert_format>json</alert_format>
</integration>
```

Restart Wazuh:
```bash
sudo systemctl restart wazuh-manager
```

#### Step 3: Parse Alerts (Code Node)
```javascript
return $input.all().map(item => {
  const body = item.json.body;
  const data = body.all_fields?.data;
  const agent = body.all_fields?.agent;
  return {
    json: {
      rule_id: body?.rule_id ?? null,
      signature_id: data?.alert?.signature_id ?? null,
      signature: data?.alert?.signature ?? null,
      wazuh_severity: body.all_fields?.rule?.level ?? null,
      suricata_severity: data?.alert?.severity ?? null,
      src_ip: data?.src_ip ?? null,
      dest_ip: data?.dest_ip ?? null,
      dest_port: data?.dest_port ?? null,
      proto: data?.proto ?? null,
      category: data?.alert?.category ?? null,
      action: data?.alert?.action ?? null,
      agent_name: agent?.name ?? null,
      agent_ip: agent?.ip ?? null,
      wazuh_timestamp: body?.timestamp ?? null,
      suricata_timestamp: data?.timestamp ?? null
    }
  };
});
```

#### Step 4: Switch Node
Route alerts based on severity:
- **Route 1:** `signature_id` exists → Execute IP block + Email
- **Route 2:** `wazuh_severity >= 5` → Email alert

#### Step 5: Email Notification

**Gmail Setup:**
1. Go to myaccount.google.com → Security
2. Enable 2-Step Verification
3. Search "App Passwords"
4. Select Mail, Other (type "n8n")
5. Copy 16-character password

**n8n Credentials:**
- Credentials → New → SMTP
- Host: `smtp.gmail.com`
- Port: `465`
- Username: Your Gmail
- Password: 16-char app password

**Email Content:**

Subject:
```
Wazuh Alert: {{ $json.rule_description }}
```

Body:
```
Alert: {{ $json.signature }}
Category: {{ $json.category }}
Action: {{ $json.action }}

Attacker IP: {{ $json.src_ip }}
Target IP: {{ $json.dest_ip }}:{{ $json.dest_port }}
Protocol: {{ $json.proto }}

Agent: {{ $json.agent_name }} ({{ $json.agent_ip }})
Wazuh Severity: {{ $json.wazuh_severity }}
Suricata Severity: {{ $json.suricata_severity }}

Time: {{ $json.suricata_timestamp }}
Rule ID: {{ $json.rule_id }}
Signature ID: {{ $json.signature_id }}
```

#### Step 6: IP Blocking (SSH Node)

**n8n SSH Credentials:**
- Host: `10.0.0.40` (Ubuntu)
- Port: `22`
- Username: `root`
- Auth: Password
- Password: Ubuntu root password

Ensure SSH is running on Ubuntu:
```bash
sudo systemctl start ssh
sudo systemctl enable ssh
```

**n8n Execute Command:**
```bash
iptables -I INPUT -s {{ $json.src_ip }} -j DROP
```

## Testing the Workflow

### Launch Slowloris Attack from Kali

```bash
slowhttptest -c 500 -H -g -o slowhttp -i 10 -r 200 -t GET \
  -u http://10.0.0.40 -x 24 -p 3
```

**Verify:**
1. Apache running on Ubuntu: `sudo systemctl start apache2`
2. Check Wazuh dashboard for Suricata alerts
3. Verify email received
4. Check iptables on Ubuntu: `sudo iptables -L`

## Features

- **Host-based Detection:** Windows endpoint monitoring with Sysmon + Wazuh Agent
- **Network-based Detection:** Suricata IDS monitoring for Slowloris/DoS attacks
- **Centralized Logging:** Wazuh SIEM aggregates all alerts
- **Automated Response:** n8n workflows execute automatic IP blocking
- **Email Alerting:** Real-time notifications with rich alert context
- **File Integrity Monitoring:** FIM detects unauthorized file changes
- **VirusTotal Integration:** Automatic hash scanning of suspicious files

## Workflow Summary

```
Attack Detected (Slowloris)
         ↓
Suricata IDS Alert
         ↓
Wazuh Agent Collects (eve.json)
         ↓
Wazuh Manager Correlates
         ↓
n8n Webhook Receives
         ↓
Parse Alert Fields
         ↓
Switch: Route by Severity
         ├→ Execute Block Command (SSH)
         └→ Send Email Notification
         ↓
Attacker IP Dropped
Alert Email Sent
```

## Troubleshooting

### Wazuh Agent Not Showing in Dashboard
- Check agent status: `sudo systemctl status wazuh-agent`
- Verify network connectivity: `ping google.com`
- Check agent logs: `/var/ossec/logs/ossec.log`

### Suricata Not Detecting Attacks
- Verify rules are loaded: `suricata-ctl rule-list`
- Check eve.json output: `tail -f /var/log/suricata/eve.json`
- Confirm traffic is reaching Kali (monitor interface)

### n8n Webhook Not Receiving Alerts
- Verify webhook URL in Wazuh manager config
- Check n8n webhook logs in browser console
- Test webhook manually: `curl -X POST http://10.0.0.30:5678/webhook/YOUR_WEBHOOK`

### Email Not Sending
- Verify SMTP credentials are correct
- Check Gmail app-specific password (not regular password)
- Ensure port 465 is accessible
- Check n8n execution logs

### IP Not Being Blocked
- Verify SSH credentials to Ubuntu
- Test SSH connectivity: `ssh root@10.0.0.40`
- Check iptables rules: `sudo iptables -L`
- Verify Ubuntu firewall allows SSH

## Future Improvements

1. **AI Alert Analysis:** Integrate Google Gemini node to generate human-readable summaries
2. **MITRE ATT&CK Mapping:** Add automatic technique classification
3. **Multi-layer Response:** Block at network level (firewall rules) + host level
4. **Custom Dashboards:** Build Wazuh dashboards for executive reporting
5. **Slack Integration:** Send alerts to Slack channels by severity
6. **Database Logging:** Store alerts in InfluxDB/Elasticsearch for long-term analysis
7. **Threat Intelligence:** Integrate with abuse.ch/AlienVault OTX for IP reputation

## References

- Wazuh Documentation: https://documentation.wazuh.com
- Suricata Rules: https://suricata.io/
- n8n Documentation: https://docs.n8n.io
- Sysmon Config: https://github.com/swiftonsecurity/sysmon-config
- slowhttptest: https://github.com/shekyan/slowhttptest

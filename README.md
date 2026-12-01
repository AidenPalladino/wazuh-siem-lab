# Wazuh SIEM Home Lab: Detecting an SSH Brute-Force

| | |
|---|---|
| **Type** | Home lab (blue team / detection) |
| **Tools** | Wazuh (manager, indexer, dashboard), Wazuh agent, Hydra, VirtualBox |
| **Environment** | Two isolated VMs on a Host-Only network, attack on localhost (127.0.0.1) |

## Summary

I set up a Wazuh SIEM, added a second VM to it as a monitored endpoint, then ran an SSH brute-force attack against that endpoint and watched Wazuh catch it. I wanted to follow a detection the whole way through: an attack happens on a host, the agent sends the logs to the manager, the manager's rules flag it, and it lands on the dashboard as an alert. Everything ran in VMs on a private network, and the attack only hit the machine's own loopback address, so nothing left the lab.

## The setup

Two VirtualBox machines, both on a Host-Only network so they can reach each other but not the internet:

- **Wazuh server.** Ubuntu Server running the all-in-one Wazuh install, which puts the manager, indexer, and dashboard on one box. IP `192.168.56.102`.
- **Kali endpoint.** My existing Kali VM, where I installed the agent and later ran the attack. IP `192.168.56.101`.

I installed Wazuh with the official all-in-one script:

```
sudo bash wazuh-install.sh -a
```

That brings up the manager, the indexer, and the dashboard together. When it finished I opened the dashboard at `https://192.168.56.102` and logged in. It uses a self-signed certificate, so the browser warns you it isn't trusted. That's expected for a private box with no real certificate, so I clicked through.

The overview page is the summary an analyst would start from: alert counts by severity, and tiles for threat hunting, MITRE ATT&CK, file integrity monitoring, and vulnerability detection.

![Wazuh dashboard overview](screenshots/01-dashboard-overview.png)

## Connecting the endpoint

To monitor Kali I installed the Wazuh agent on it. The dashboard's **Deploy new agent** wizard writes the install command for you once you pick the OS (Linux, DEB, amd64 for Kali) and give it the server address, `192.168.56.102`, so the agent knows where to report.

I ran that command on Kali and started the service:

```
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Back on the dashboard the agent registered and came up active:

![Kali endpoint connected and active in Wazuh](screenshots/02-agent-active.png)

The green status means the agent is alive and sending logs. The card has the rest: agent `001`, Kali GNU/Linux, IP `192.168.56.101`, with a recent keep-alive. The agents summary says the same thing, one agent active and none disconnected:

![Agents by status, one active Kali endpoint](screenshots/03-agents-status.png)

Kali needed one extra step. It writes SSH events to the systemd journal, but Wazuh's built-in SSH rules read the older `/var/log/auth.log`, which Kali doesn't create on its own. I installed `rsyslog` so that file exists:

```
sudo apt install rsyslog -y
sudo systemctl enable --now rsyslog
```

Without it the attack still runs, but the default SSH rules have no file to read and nothing fires.

## The attack

With the endpoint reporting, I generated the attack. First I started SSH on Kali so there was a service to hit:

```
sudo systemctl enable --now ssh
```

Then I wrote a short list of fake passwords. None are real, so every attempt fails, which is what I want. I'm trying to produce failed logins, not get in:

```
nano passwords.txt
```

Then I pointed Hydra at a fake account on localhost:

```
hydra -l fakeuser -P passwords.txt ssh://127.0.0.1
```

Hydra ran through the list and found nothing valid. Using `127.0.0.1` keeps it on Kali's own loopback, so no traffic leaves the VM and no real account is involved.

![Hydra running the SSH brute-force against localhost](screenshots/04-hydra-attack.png)

## The detection

Each failed login got written to `/var/log/auth.log`, the agent sent those lines to the manager, and the rules fired. The attack is easy to spot on the dashboard:

![Wazuh detecting the brute-force attack](screenshots/05-brute-force-detected.png)

What's on the screen:

- The alert graph is flat until the attack, then spikes the moment Hydra runs. That spike is the failed logins coming in close to real time.
- 45 authentication failures logged from the run.
- The MITRE ATT&CK panel tags the activity as Password Guessing, Brute Force, and SSH. I didn't label any of that. Wazuh read it from the logs and mapped it to the same framework SOC teams use.

Each failure comes in as a low-level alert. Once enough of them stack up from one source, Wazuh raises a higher-level "sshd: Multiple authentication failures" alert. That step from "one failed login" to "this host is being brute-forced" is the correlation a SOC depends on, so analysts aren't reading every single event by hand.

## Lessons learned

- How to stand up a full SIEM (manager, indexer, dashboard) and connect an endpoint to it with an agent.
- Where SSH failures land on a Linux host, and why the log source matters. Kali's journal versus `/var/log/auth.log` was the difference between an alert firing and nothing happening.
- How Wazuh turns raw log lines into leveled alerts and maps them to MITRE ATT&CK on its own.
- What a brute-force looks like from the defender's side: a flat baseline, a spike, then a correlated alert.
- Why Host-Only networking and a loopback target keep this safe and legal to run at home.

## Safety notes

- Both machines are VMs on a Host-Only network with no route to the internet.
- The attack targeted `127.0.0.1` with a fake username and throwaway passwords. No real system or account was involved.
- The `192.168.56.x` addresses are private VirtualBox IPs that only exist on my host.

This lab goes with my [SSH Brute-Force Detector](https://github.com/AidenPalladino/detection-labs/tree/main/SSH-Bruteforce-Detector) project. Same attack, caught here by a full SIEM instead of a standalone script.

# David Lashock Jr.

**Systems administration, identity, and endpoint management**

I've worked in IT operations for 14+ years. I currently lead IT for a private school, where I own identity, endpoints, networking, and infrastructure projects. Earlier roles include sole on-site IT engineer for three data centers and senior escalation engineer at a managed service provider with 85+ client environments.

At home I run 30+ containers on a Dell PowerEdge server, and I use my own Okta org for single sign-on to some of them.

## Certifications

- [Okta Certified Professional](https://www.credly.com/badges/163af78c-9755-4fcc-b3dd-3426328f4218) (2026)
- Certified EdTech Leader, CETL (2026)
- ITIL 4 Foundation (2023)

## Skills

| Area | Tools and experience |
|---|---|
| **Identity and access** | Okta (OIDC SSO, custom domain, MCP server), Entra ID (Conditional Access, MFA, SSPR), Active Directory, Group Policy, Google Workspace SSO |
| **Endpoint management** | Intune, SCCM/MECM, Mosyle, WSUS, Win32 app packaging, BitLocker, FileVault, across Windows, macOS, iOS/iPadOS, and ChromeOS |
| **Cloud and email** | Google Workspace, Microsoft 365, Exchange, tenant-to-tenant migrations, SPF/DKIM/DMARC |
| **Security** | Phishing and account compromise response, email authentication, staff security training |
| **Servers and recovery** | Windows Server, Linux, Hyper-V, Citrix, Remote Desktop Services, Veeam, ShadowProtect, disaster recovery |
| **Networking** | Extreme Networks, UniFi, MikroTik, VLANs, site-to-site VPN, DNS, DHCP |
| **Automation** | PowerShell, Python, Bash, GAM7, Microsoft Graph, Claude Code |
| **Containers and monitoring** | Docker, Unraid, NGINX Proxy Manager, Prometheus, Grafana, Alertmanager, GitHub Actions |

## Projects

### [GAM Admin Tool](https://github.com/dlashock/GAM_CLI_Tool)

A Python desktop app that puts a graphical interface on GAM7, the command-line tool for Google Workspace administration. It handles users, groups, email settings, calendars, and reports, for one account or in bulk from a CSV, with progress tracking and error logging.

### [Get-DeviceLogons](https://github.com/dlashock/intune-device-logons)

A PowerShell tool that uses Microsoft Graph to show who has signed in to an Intune-managed device, or which devices a person has used recently. It's read-only and works in any tenant with Intune-managed Windows devices.

### Okta single sign-on for self-hosted apps

My own Okta org on a custom domain, with OpenID Connect sign-in for my Unraid server dashboard and Audiobookshelf. I also run Okta's official MCP server with API scopes limited to least privilege, so an AI assistant can look up users, account status, and configured apps.

### [Claude Code container](https://github.com/dlashock/claude-code-box)

A small Docker image that runs Claude Code on my home server. GitHub Actions rebuilds it every week and publishes it to GitHub Container Registry, and Dependabot tracks base image and action updates.

### Home lab

30+ containers on Unraid behind an NGINX reverse proxy with TLS. Prometheus, Grafana, and Alertmanager cover monitoring, with alerts by email and SMS. Pi-hole filters DNS for the network, and a self-hosted UniFi OS Server manages the wireless.

### Programming projects

- [Pokedex](https://github.com/dlashock/Pokedex): Go command-line app that uses the PokéAPI, with a thread-safe cache and unit tests
- [AI-Agent](https://github.com/dlashock/AI-Agent): Python coding agent built on Gemini that reads, writes, and runs files inside one working directory
- [Static_Site_Generator](https://github.com/dlashock/Static_Site_Generator): Python tool that converts Markdown to HTML pages, with unit tests
- [Maze_Solver](https://github.com/dlashock/Maze_Solver): Python app that draws a random maze and solves it with depth-first search

## Automation at work

Most of my scripting is for Google Workspace, Active Directory, and Intune: bulk password resets, license groups, scheduled offboarding, and archiving files for people who have left. Scripts that change accounts have a dry-run mode and write logs.

I use AI tools for much of the code. I decide what the script needs to do, read through the result, and test it before it runs on real accounts.

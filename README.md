<div align="center">

# Kubo

### Visual Linux server management over SSH. Nothing installed on the server.

**Kubo is a free desktop app for Windows, macOS and Linux that manages a Linux server over SSH and draws it.**
Open ports, firewall, live connections, SSH access, sudo rights, Docker networks, services and websites become
diagrams you can read in seconds. A problem shows up in red before you have typed a command.

No agent, no web panel, no account, no cloud. Your data stays on your computer, encrypted.

[**⬇ Download Kubo**](https://github.com/Lightminedust/Kubo/releases/latest) &nbsp;·&nbsp;
[Website](https://kubo.gemmi-e.com) &nbsp;·&nbsp;
[Source code](https://github.com/Lightminedust/kubo-app) &nbsp;·&nbsp;
Windows · macOS · Linux &nbsp;·&nbsp; Java included &nbsp;·&nbsp; English · Français

<img src="images/network-port-map.png" alt="Kubo network map of a Linux server: a MongoDB database and a process named kdevtmpfsi listening on port 4444 are flagged as exposed to the internet" width="92%">

</div>

---

## New in Kubo 2.0.0

Select a port to see which programs call it, where requests go next and how much traffic they carry.
Open a Docker Compose project to edit ports, volumes or environment variables on the diagram.
Before applying changes, review the diff and see which containers will restart.

![Docker Compose project with container dependencies and published ports](images/docker-project.png)

- **Databases.** Explore PostgreSQL, MySQL, MariaDB, MongoDB and Redis. Follow relationships between tables, run queries and transfer data.
- **Access.** Trace a key or token to its owner and see who else can read it. Limit a guest's SSH key to a command, a port or a date.
- **Git.** Connect a server to GitHub, review changes, commit, push and merge branches.
- **SSH.** Kubo keeps your windows open while it reconnects. It won't automatically replay commands that change the server.

[Download 2.0.0](https://github.com/Lightminedust/Kubo/releases/tag/v2.0.0) · [Nouveautés en français](https://github.com/Lightminedust/kubo-app/blob/v2.0.0/app/src/main/resources/com/kubo/library/fr/news.txt)

## Why Kubo

Most server tools give you tables. A table lists port 4444 between port 443 and port 5432, and you have to know
that it should not be there. Kubo draws the server as it is connected, so the odd one stands out.

| You want to know | Kubo shows |
| --- | --- |
| What the internet can really reach | Each listening port sorted by how far it is reachable: exposed, open, trusted, shielded by the firewall, local only |
| Who is talking to your server, and to whom it talks | Live connections in and out, per program, with the country and owner of each address and a ban button |
| Who can sign in over SSH, and how | Each account with its keys, password, sudo rights and every path to root: sudo, the docker group, the disk group |
| What the firewall really lets through | UFW, firewalld, nftables or iptables rules drawn against what is listening, with Docker's bypass shown |
| Why a website does not answer | The path of a request: domain, Nginx, certificate, location, upstream, program. The broken step turns red |
| How containers are wired | Docker networks, published ports, mounts and volumes, container by container |
| Whether the server is healthy | One board: disks, services, apps, scheduled tasks, sign-ins, exposure, security updates, with the fix next to each |

Kubo runs on your computer and sends ordinary Linux commands through SSH: `ss`, `ufw`, `systemctl`,
`docker`, `journalctl`. It parses the answers and draws them. Every command is listed as it is sent.

---

## Find what does not belong

Kubo is not an antivirus. It shows what the server says, in a way that makes the wrong thing hard to miss.

<img src="images/network-port.png" alt="Traffic and dependencies of a single port" width="49%"> <img src="images/firewall.png" alt="Kubo firewall view: UFW rules drawn against the programs that listen behind them" width="49%">

- **A database open to the internet.** MongoDB, PostgreSQL, MySQL, Redis, Elasticsearch and others are flagged the
  moment they listen on a public address, including when Docker publishes them past the firewall.
- **A program that nobody installed.** Listeners named like known Linux malware (kinsing, kdevtmpfsi, xmrig and
  others) and ports used by backdoors and attack tools (4444, 1337, 31337, 6667) are flagged as exposed.
- **A firewall rule that opens too much.** Every rule is drawn with the program it lets through.
- **Traffic you did not expect.** The connections view shows each address calling in, how often, and from where.

<img src="images/ssh-access-map.png" alt="Kubo SSH access map: an account's keys, its password, and its paths to root through sudo and the docker group" width="49%"> <img src="images/sudo-root-shell.png" alt="Kubo sudo editor flagging a sudo rule that gives a root shell through vim" width="49%">

- **A sudo rule that gives root by accident.** `sudo vim /etc/nginx/nginx.conf` opens a root shell; Kubo says so on
  the rule.
- **Root without sudo.** Membership of the `docker` or `disk` group is root. Kubo draws it as a path to root.
- **An account with no password, or passwords accepted over SSH**, and which accounts sign in with a password only.

<img src="images/network-connections.png" alt="Kubo connections view: addresses calling the server per port, with country, owner and ban status" width="92%">

---

## Who it is for

- **People who run their own server without being sysadmins.** A VPS for a website, a bot, a game server, a
  Raspberry Pi. You can type commands, but you are afraid of breaking something. Kubo shows the server first,
  simulates changes, asks before acting, and refuses the ones that would lock you out.
- **Developers who deploy their own apps.** Nginx sites, pm2 apps, systemd services, Docker Compose stacks,
  cron jobs and GitHub repositories on the server, in one window.
- **DevOps and sysadmins.** A fast read of a server you do not know yet: what listens, what is exposed, who has
  root, what will not survive a reboot. Every command Kubo runs is in the log.

---

## Everything on one server

<img src="images/server-overview.png" alt="Server health, resources and applications" width="92%">

| Screen | What it does |
| --- | --- |
| **Server** | Health checks, CPU, memory, disks, RAID, load and changes since your last visit |
| **Keys and tokens** | Owners, permissions and access to server credentials |
| **Network** | Port map, firewall, connections, Nginx sites and new sites, fail2ban bans, certificates, route diagnosis |
| **Users** | Accounts, SSH keys, sudo rules, groups, sign-in history, failed attempts, sshd settings |
| **Docker** | Containers, networks, images, volumes, Compose stacks, logs, a shell inside a container |
| **Services** | systemd units sorted by trouble: failed, lost at reboot, should be up. Limits, journal, new services |
| **Apps** | pm2 and supervisor apps, their logs and their ports |
| **Tasks** | cron and systemd timers on a timeline, with missed and failed runs |
| **Files** | The whole filesystem as a tree, editor, permissions, drag and drop upload, download |
| **Packages** | apt updates, security first, every change simulated before it runs |
| **Databases** | PostgreSQL, MySQL, MariaDB, MongoDB and Redis, including databases in containers and on remote hosts |
| **GitHub** | Review local changes, commit, push, pull, merge and explore the history graph |
| **Kubernetes**, **Machines** | kubectl, k3s or microk8s workloads; Proxmox and libvirt virtual machines |
| **Shell** | A terminal that logs what it sends. `nano`, `htop`, `tail -f` open as Kubo screens |

<img src="images/docker-map.png" alt="Kubo Docker networks: containers on each network, their published ports and mounts" width="49%"> <img src="images/nginx-route.png" alt="Kubo Nginx route: from domain to program, with the failing upstream in red" width="49%">
<img src="images/services.png" alt="Kubo systemd services sorted by state" width="49%"> <img src="images/file-manager.png" alt="Kubo file manager showing the server's folders as a tree" width="49%">

<img src="images/databases-map.png" alt="Databases and connected applications" width="49%"> <img src="images/github-map.png" alt="Git repositories with changes to commit, push or pull" width="49%">

---

## Private by design

Kubo holds SSH access to your server. It is built to deserve it.

- **Nothing on the server.** No agent, no daemon, no package, no open port. Uninstalling Kubo leaves the server
  as it was.
- **No account, no cloud, no telemetry.** Kubo talks to your server over SSH and asks GitHub for the latest release
  at startup. The update check can be turned off.
- **Encrypted on your computer.** Saved servers, trusted host keys and the key list are sealed with AES-256-GCM,
  under a key guarded by Windows DPAPI or by this computer's id. Session logs are sealed with a key worked out
  from the server's machine id and your SSH key, never written anywhere.
- **Commands, never output.** The log keeps every command Kubo sent, not what came back.
- **Root only when you ask.** One button asks for sudo; the window title reads `Kubo_root` while it is on.
- **A changed host key is refused.**
- **Checkable.** The [source](https://github.com/Lightminedust/kubo-app) is published and the release jar is
  reproducible from the tagged source. Each release lists the SHA-256 of every file.

---

## Install

| System | File |
| --- | --- |
| Windows 10, 11 | `Kubo-Setup.exe`, `Kubo-2.0.0.msi`, or `Kubo-windows-portable.zip` |
| macOS Apple Silicon | `Kubo-macos-aarch64.dmg` |
| macOS Intel | `Kubo-macos-x86_64.dmg` |
| Debian, Ubuntu, Mint | `kubo_2.0.0_amd64.deb` |
| Fedora, RHEL, Rocky, Alma, openSUSE | `kubo-2.0.0-1.x86_64.rpm` |
| Any Linux desktop | `Kubo-linux-x86_64.tar.gz` |

All on the **[releases page](https://github.com/Lightminedust/Kubo/releases/latest)**. Java is included.
The Windows installer and the macOS packages are not signed yet: on Windows choose **More info → Run anyway**.

Then type `user@host`, pick a password or a private key (OpenSSH, PEM or PuTTY `.ppk`), and connect.

**The server:** any mainstream Linux with SSH: Debian, Ubuntu, Raspberry Pi OS, RHEL, Rocky, Alma, Fedora, Arch,
openSUSE. The Packages screen needs apt.

---

## FAQ

**Is Kubo free?**
Yes. Kubo is free to use. The source code is published so its claims can be checked; the licence is
proprietary.

**Does Kubo install anything on my server?**
No. No agent, no web panel, no package. It sends the same shell commands you would type, over SSH.

**How is Kubo different from Cockpit, Webmin or Portainer?**
Those run on the server: Cockpit and Webmin install a web interface and open a port, Portainer runs as a container.
Kubo runs on your computer and reaches the server over the SSH you already have. It also draws the server
(ports, connections, access, root paths) where those tools mostly list it.

**How is Kubo different from an SSH client like PuTTY or Termius?**
An SSH client gives you a terminal. Kubo gives you the server's state as diagrams, with a terminal included.

**Do I need root?**
No. Kubo reads what your account can read and says what it could not, such as "needs root". When you want more,
the root button asks for your sudo password for that session.

**Can Kubo tell if my server is hacked?**
It shows the signs it can read: unknown programs listening, known malware names, backdoor ports, exposed
databases, unexpected connections, accounts without a password, unsafe sudo rules. It is not an antivirus and
does not scan files.

**Does Kubo send my data anywhere?**
Kubo connects to your server over SSH. It checks GitHub for updates unless you disable that option.
Downloads require approval. Opening My GitHub uses your local GitHub CLI to fetch account data.

**Does it work with Docker, Nginx, pm2, systemd, UFW?**
Yes. Also firewalld, nftables, iptables, fail2ban, Let's Encrypt certificates, cron, Redis, PostgreSQL, MySQL,
Kubernetes (kubectl, k3s, microk8s), Proxmox and libvirt.

**Which languages?**
English and French.

**Is this the IPFS Kubo?**
No. This Kubo is a desktop app for Linux server management, made by Gemmie. It is unrelated to the IPFS
implementation also named Kubo (formerly go-ipfs).

---

## About

Kubo is made by **Gemmie** and designed by one developer who manages Linux servers. AI tools helped with the
visual style and some of the more complex Linux commands.
Source: [github.com/Lightminedust/kubo-app](https://github.com/Lightminedust/kubo-app) ·
Website: [kubo.gemmi-e.com](https://kubo.gemmi-e.com) ·
Bugs and ideas: [open an issue](https://github.com/Lightminedust/Kubo/issues) ·
Contact: [gemmi-e.com/contact](https://gemmi-e.com/contact)

The pictures on this page come from Kubo's own preview renders, on a sample server with planted problems.

*If Kubo is useful to you, a ⭐ on this repository helps other people find it.*

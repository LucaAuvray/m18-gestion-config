<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="assets/en/banner-mobile.svg">
  <img src="assets/en/banner.svg" alt="Configuration management: four servers described in git, applied and tested from a web UI" width="100%">
</picture>

### Servers that stop drifting, and proof that they are compliant.

![Ansible](https://img.shields.io/badge/Ansible-0d3140?logo=ansible&logoColor=5eead4&style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-0d3140?logo=docker&logoColor=5eead4&style=for-the-badge)
![Debian](https://img.shields.io/badge/Debian_13-0d3140?logo=debian&logoColor=5eead4&style=for-the-badge)
![Proxmox](https://img.shields.io/badge/Proxmox-0d3140?logo=proxmox&logoColor=5eead4&style=for-the-badge)

[Français](README.md) · **English**

[At a glance](#at-a-glance) · [The solution](#the-solution) · [Preview](#preview) · [Tests](#tests) · [Installation](#installation) · [Known limits](#known-limits)

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/en/stats-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/en/stats-dark.svg">
    <img src="assets/en/stats-light.svg" alt="4 Debian servers managed, 23 read-only tests, 0 changes when the base is replayed" width="100%">
  </picture>
</p>

</div>

> Some project files are in French: task names, test messages, `TESTS.md` and the test report.

## At a glance

| Item | Detail |
|:--|:--|
| **Context** | "M18" practical project of the BTS SIO (SISR option, French IT diploma), on my lab Proxmox |
| **Period** | Repository active from 27 November to 4 December 2026 (8 commits) |
| **Stack** | Ansible, Semaphore UI, Ansible Vault, Gotify, Docker Compose, Debian 13 |
| **Skills** | Automation, server hardening, testing, backup and restore, alerting, documentation |
| **Status** | Working in the lab: a school project, not a production system |

## The problem

When several servers are configured by hand, each one ends up slightly different and nobody can say why. A mistake leaves no trace, adding a machine is slow and risky, and nothing proves that a server is in the intended state.

## The solution

The intended state of the servers is written in this repository. A controller reads it, applies the configuration over SSH, and a set of tests checks the result. Semaphore provides a web interface to run, schedule and review everything, and Gotify sends a message for every task, whether it succeeded or failed.

```mermaid
flowchart TD
    G["GitHub repository<br/>playbooks, roles, tests"]
    C["Controller ctrl<br/>Ansible + Semaphore"]
    N["4 Debian 13 servers<br/>web-01, web-02, web-03, db-01"]
    A["Gotify<br/>a message for every task"]
    G --> C
    C --> N
    C --> A
    classDef git fill:#8250df,stroke:#5a32a3,color:#ffffff
    classDef core fill:#0e7490,stroke:#0a5568,color:#ffffff
    classDef host fill:#1f6feb,stroke:#0b4fb3,color:#ffffff
    class G git
    class C,A core
    class N host
    linkStyle default stroke:#8b949e,stroke-width:2px
```

| Before | With this repository |
|:--|:--|
| Manual configuration, server by server | One playbook, replayed identically: the second run reports `changed=0` |
| Drift goes unnoticed | A dry run shows the gap before anything is fixed |
| Adding a server: a procedure to remember | One line in the inventory and one SSH host key, then the base and web playbooks run from Semaphore (this is how `web-03` was added) |
| "It should work" | 23 read-only tests, replayable at any time |

What the repository contains:

| File | Role |
|:--|:--|
| `hosts.ini`, `known_hosts` | Inventory of the 4 servers and their verified SSH host keys |
| `site.yml` | Common base: hardened SSH, `ufw` firewall, automatic updates |
| `web.yml` | nginx and the home page of the web servers |
| `roles/pare_feu`, `roles/maj_auto` | The two roles written for this project |
| `group_vars/db/vault.yml` | Database secret, encrypted with Ansible Vault |
| `tests.yml`, `TESTS.md` | The test suite and its table (manual command, expected result) |

## Preview

Dry run of the base from Semaphore (task #7, 23 seconds): no gap on the three nodes managed at the time.

- `db-01`: 45 tasks ok, 0 changes, 0 failures
- `web-01`: 46 tasks ok, 0 changes, 0 failures
- `web-02`: 46 tasks ok, 0 changes, 0 failures

A drift created by hand (the page of `web-02` replaced by `PIRATE`), seen by the dry run before being fixed:

```diff
-PIRATE
+Bonjour depuis web-02
```

A failure the dry run cannot see: port 8080 opened by hand on `web-02`. The dry run answers `changed=0`; the test fails with a message that shows the observed value:

```console
T13 ECHEC : ports ouverts ['22', '80', '8080'], attendus ['22', '80']
```

(`ECHEC` is French for "failure"; "ports ouverts … attendus" means "open ports … expected".)

## Tests

The suite (`tests.yml`) has **23 identifiers**, one per assertion, **read-only**: it observes and changes nothing. Every failure message shows the expected and the observed value. Families: SSH (T01 to T07), firewall (T10 to T13), automatic updates (T20 to T22), web (T30 to T33), database (T40, T41), system (T50 to T52).

Two ways to use it:

| Use | When |
|:--|:--|
| **Unit**: one component, one node (tags `ssh`, `pare_feu`, `maj_auto`, `web`, `db`, `systeme`) | After a targeted change |
| **Non-regression**: replay everything, then the dry run (expected: `changed=0`) | After every change |

Example of a unit test, the firewall of `web-01` only:

```bash
ansible-playbook tests.yml --tags pare_feu --limit web-01 --vault-password-file .vault_pass
```

The full table is in [`TESTS.md`](TESTS.md) (in French). The written test report (dated campaigns, provoked failures, anomalies, limits) is in [`docs/RAPPORT-TESTS.md`](docs/RAPPORT-TESTS.md) (in French).

## Documentation

All documents are in French.

| Document | Content |
|:--|:--|
| [Technical documentation](docs/DOC-TECHNIQUE.md) | Architecture, repository, Semaphore setup, procedures, backup, troubleshooting |
| [User guide](docs/DOC-UTILISATEUR.md) | Run a task, read a result, react to an alert |
| [Design choices](docs/DOSSIER-DE-CHOIX.md) | Requirements, alternatives, legal, ethical and environmental aspects, risks |
| [Solution research](docs/RECHERCHE-SOLUTIONS.md) | Tool comparison, including those not feasible here |
| [Logs](docs/JOURNAUX.md) | Where the traces are and what they show |
| [Test report](docs/RAPPORT-TESTS.md) | Dated campaigns, provoked failures, limits |

## Technical choices

| Choice | What it brings |
|:--|:--|
| Ansible | No agent to install on the servers: SSH and Python are enough. The described state is applied without redoing what is already right |
| Semaphore UI (MIT licence) | Light web interface, a single container with SQLite, built-in scheduling and alerts |
| Ansible Vault | The secret is encrypted **inside** the repository; the vault password is not (`.vault_pass` is git-ignored) |
| Gotify | Self-hosted notifications, supported natively by Semaphore |
| External role `devsec.hardening` | A recognised SSH hardening, instead of settings copied by hand |
| Access through an SSH tunnel only | Semaphore and Gotify listen on the controller's `127.0.0.1` only |

## Difficulties

1. **A blind dry run.** I opened port 8080 by hand on a server. `site.yml --check` answered `changed=0`: the `pare_feu` role says "these rules exist", not "only these rules exist". The tests, which compare against a closed list of ports, caught it. The two tools complement each other.
2. **A private key pasted without its marker lines.** Semaphore answered `parsing private key: ssh: no key found`. The `BEGIN` and `END` lines were missing (328 characters instead of 399). The key structure was checked without ever reading the secret, then the key was entered again in full.
3. **Arguments entered as JSON.** `["--check","--diff"]` in a single field is read as one argument. The interface wants one argument per field.
4. **An emptied cache.** The Semaphore container was recreated: its collection cache disappeared, and the next task failed on a connection reset to Galaxy. A rerun was enough. The intermittence of Galaxy itself is not explained.

## What I take from it

A test that has never failed proves nothing. I provoked failures (nginx stopped, an extra open port) to watch the tests turn red, then repaired with the tool. Out of 23 tests, three have been seen failing; the other twenty are written and green, but not yet demonstrated this way.

## Known limits

- No continuous monitoring: alerts cover Semaphore tasks, not server availability between two tasks.
- No centralised log: each server keeps its own logs.
- The `pare_feu` role is additive: it does not remove a rule added by hand.
- Semaphore schedules read cron in UTC: 03:00 means 04:00 in Paris in winter.
- The lab's vault password is short, an accepted choice for an environment destroyed after the presentation. In production: a long passphrase.
- Tested on 4 servers only.

## Installation

About 30 minutes with 4 Debian machines already available. The repository contains my inventory and my SSH host keys: replace them with yours (step 3).

### Requirements

| Item | Detail |
|:--|:--|
| Controller | `ansible-core` 2.22.0 (also tested with 2.20.11) |
| Servers | Debian 13, an `ansible` account with an SSH key and passwordless `sudo` |
| Docker | Compose v2, only for Semaphore and Gotify |

### Command-line deployment

1. **Get the repository.**

   ```bash
   git clone https://github.com/LucaAuvray/m18-gestion-config.git && cd m18-gestion-config
   ```

2. **Install the collections** (versions pinned in `collections/requirements.yml`).

   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ```

3. **Describe your machines.** Replace the addresses in `hosts.ini`, then rebuild `known_hosts` with your servers' host keys, checked against the fingerprints each machine displays.

   ```bash
   ssh-keyscan -t ed25519 <server-address> >> known_hosts
   ```

4. **Create your own vault.** The provided file is encrypted with my key and unreadable for you: delete it and recreate it. The vault password stays out of git.

   ```bash
   rm group_vars/db/vault.yml
   printf '%s' '<vault-password>' > .vault_pass && chmod 600 .vault_pass
   ansible-vault create group_vars/db/vault.yml --vault-password-file .vault_pass
   ```

   Content to type in the editor: `vault_db_password: "<secret>"`.

5. **Dry run, then apply.**

   ```bash
   ansible-playbook site.yml --check --diff --vault-password-file .vault_pass
   ansible-playbook site.yml --vault-password-file .vault_pass
   ansible-playbook web.yml  --vault-password-file .vault_pass
   ```

6. **Check.** The test suite must finish without failure, and a new run of the base must change nothing.

   ```bash
   ansible-playbook tests.yml --vault-password-file .vault_pass
   ansible-playbook site.yml --check --diff --vault-password-file .vault_pass
   ```

   Expected result: `failed=0` on every node, then `changed=0`.

> [!WARNING]
> `.vault_pass` must never be committed: it is already listed in `.gitignore`.

### Add Semaphore (web interface)

Semaphore replays the same playbooks from the GitHub repository. A `compose.yaml` file, next to a `.env` that holds `SEMAPHORE_ADMIN_PASSWORD` and `SEMAPHORE_ACCESS_KEY_ENCRYPTION`:

```yaml
services:
  semaphore:
    image: semaphoreui/semaphore:v2.20.23
    restart: unless-stopped
    ports:
      - "127.0.0.1:3000:3000"
    volumes:
      - semaphore-data:/var/lib/semaphore
    environment:
      SEMAPHORE_DB_DIALECT: sqlite
      SEMAPHORE_DB_PATH: /var/lib/semaphore
      SEMAPHORE_ADMIN: admin
      SEMAPHORE_ADMIN_NAME: Admin
      SEMAPHORE_ADMIN_EMAIL: admin@localhost
      SEMAPHORE_ADMIN_PASSWORD: ${SEMAPHORE_ADMIN_PASSWORD}
      SEMAPHORE_ACCESS_KEY_ENCRYPTION: ${SEMAPHORE_ACCESS_KEY_ENCRYPTION}
volumes:
  semaphore-data:
```

Generate the encryption key, then start:

```bash
head -c32 /dev/urandom | base64
docker compose up -d
```

Then, in the interface: a repository, an SSH key, the vault, an inventory, then one template per playbook. For a dry run, enter `--check` and `--diff` in **two separate argument fields**.

**Alerts.** Add the variables `SEMAPHORE_GOTIFY_ALERT: "true"`, `SEMAPHORE_GOTIFY_URL` and `SEMAPHORE_GOTIFY_TOKEN` (token of a Gotify application) to `semaphore`, then tick *Allow alerts for this project* in Dashboard, SETTINGS. The *TEST ALERTS* button sends a test message. Semaphore notifies successes **and** failures.

### Troubleshooting

| Symptom | Cause and fix |
|:--|:--|
| Host key rejected with plain SSH | Message `Host key verification failed`. `ssh` reads `~/.ssh/known_hosts`, not the repository's. Ansible uses the repository's `known_hosts` (see `group_vars/all.yml`). |
| Semaphore cannot read the SSH key | Message `ssh: no key found`. The private key was pasted without its `-----BEGIN` and `-----END` lines. Enter it again in full. |
| Semaphore cannot find the playbook | The `--check` and `--diff` arguments were entered as a JSON array in a single field. Enter one argument per field. |
| Red task, failure towards Galaxy | Message `Connection reset by peer`. The container was recreated and its collection cache is empty. Rerun the task. |
| Dry run of a brand-new machine fails on `ufw` | Expected: `ufw` is not installed yet, so it cannot be simulated. Apply the real base, then run the dry run again. |
| `ansible` command not found over non-interactive SSH | Message `command not found`. `~/.local/bin` is not in `PATH`: `export PATH=$HOME/.local/bin:$PATH`. |
| A schedule fires one hour late (or early) | Semaphore reads cron in UTC, not Paris time. |

<br>

<div align="center">

<sub>Made in Brest by <a href="https://github.com/LucaAuvray">Luca Auvray</a> · BTS SIO SISR · <a href="https://lauvray.info">lauvray.info</a></sub>

</div>

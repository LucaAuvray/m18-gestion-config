<div align="center">

<picture>
  <source media="(max-width: 600px)" srcset="assets/banner-mobile.svg">
  <img src="assets/banner.svg" alt="Gestion de configuration : quatre serveurs décrits dans git, appliqués et testés depuis le web" width="100%">
</picture>

### Des serveurs qui ne dérivent plus, et la preuve qu'ils sont conformes.

![Ansible](https://img.shields.io/badge/Ansible-0d3140?logo=ansible&logoColor=5eead4&style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-0d3140?logo=docker&logoColor=5eead4&style=for-the-badge)
![Debian](https://img.shields.io/badge/Debian_13-0d3140?logo=debian&logoColor=5eead4&style=for-the-badge)
![Proxmox](https://img.shields.io/badge/Proxmox-0d3140?logo=proxmox&logoColor=5eead4&style=for-the-badge)

**Français** · [English](README.en.md)

[En bref](#en-bref) · [La solution](#la-solution) · [Aperçu](#aperçu) · [Tests](#tests) · [Installation](#installation) · [Limites](#limites-connues)

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/stats-mobile.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
    <img src="assets/stats-light.svg" alt="4 serveurs Debian gérés, 23 tests en lecture seule, 0 changement au rejeu du socle" width="100%">
  </picture>
</p>

</div>

## En bref

| Rubrique | Détail |
|:--|:--|
| **Contexte** | Projet d'AP « M18 » du BTS SIO option SISR, sur mon Proxmox de labo |
| **Période** | Dépôt actif du 27 novembre au 4 décembre 2026 (8 commits) |
| **Stack** | Ansible, Semaphore UI, Ansible Vault, Gotify, Docker Compose, Debian 13 |
| **Compétences** | Automatisation, durcissement de serveurs, tests, sauvegarde et restauration, alertes, documentation |
| **Statut** | Fonctionnel dans le labo : un projet d'école, pas une production |

## Le problème

Quand on configure plusieurs serveurs à la main, chacun finit par être un peu différent, et personne ne sait dire pourquoi. Une erreur ne laisse pas de trace, ajouter une machine prend du temps et reste risqué, et rien ne prouve qu'un serveur est dans l'état voulu.

## La solution

L'état voulu des serveurs est écrit dans ce dépôt. Un contrôleur lit le dépôt, applique la configuration en SSH, et une série de tests vérifie le résultat. Semaphore donne une interface web pour tout lancer, planifier et relire, et Gotify envoie un message à chaque tâche, réussie ou en échec.

```mermaid
flowchart TD
    G["Dépôt GitHub<br/>playbooks, rôles, tests"]
    C["Contrôleur ctrl<br/>Ansible + Semaphore"]
    N["4 serveurs Debian 13<br/>web-01, web-02, web-03, db-01"]
    A["Gotify<br/>message à chaque tâche"]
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

| Avant | Avec ce dépôt |
|:--|:--|
| Configuration à la main, serveur par serveur | Un playbook, rejoué à l'identique : le deuxième passage donne `changed=0` |
| Une dérive passe inaperçue | Une simulation montre l'écart avant toute correction |
| Ajouter un serveur : une procédure à retenir | Une ligne dans l'inventaire et une empreinte SSH, puis le socle et le web se déploient depuis Semaphore (c'est ainsi que `web-03` a été ajouté) |
| « Ça doit marcher » | 23 tests en lecture seule, rejouables à tout moment |

Ce que contient le dépôt :

| Fichier | Rôle |
|:--|:--|
| `hosts.ini`, `known_hosts` | Inventaire des 4 serveurs et empreintes SSH vérifiées |
| `site.yml` | Socle commun : SSH durci, pare-feu `ufw`, mises à jour automatiques |
| `web.yml` | nginx et page d'accueil des serveurs web |
| `roles/pare_feu`, `roles/maj_auto` | Les deux rôles écrits pour ce projet |
| `group_vars/db/vault.yml` | Secret de la base, chiffré avec Ansible Vault |
| `tests.yml`, `TESTS.md` | Le lot de tests et son tableau (commande manuelle, résultat attendu) |

## Aperçu

La simulation du socle depuis Semaphore (tâche #7, 23 secondes) : aucun écart, sur les trois nœuds alors gérés.

- `db-01` : 45 tâches ok, 0 changement, 0 échec
- `web-01` : 46 tâches ok, 0 changement, 0 échec
- `web-02` : 46 tâches ok, 0 changement, 0 échec

Une dérive provoquée à la main (la page de `web-02` remplacée par `PIRATE`), vue par la simulation avant d'être corrigée :

```diff
-PIRATE
+Bonjour depuis web-02
```

Une panne que la simulation ne voit pas : un port 8080 ouvert à la main sur `web-02`. La simulation répond `changed=0` ; le test, lui, échoue avec un message qui donne la valeur observée :

```console
T13 ECHEC : ports ouverts ['22', '80', '8080'], attendus ['22', '80']
```

## Tests

Le lot (`tests.yml`) contient **23 identifiants**, un par assertion, en **lecture seule** : il observe et ne modifie rien. Chaque message d'échec donne l'attendu et l'observé. Familles : SSH (T01 à T07), pare-feu (T10 à T13), mises à jour automatiques (T20 à T22), web (T30 à T33), base de données (T40, T41), système (T50 à T52).

Deux usages :

| Usage | Quand |
|:--|:--|
| **Unitaire** : un composant, un nœud (étiquettes `ssh`, `pare_feu`, `maj_auto`, `web`, `db`, `systeme`) | Après un changement ciblé |
| **Non-régression** : tout rejouer, puis la simulation (attendu : `changed=0`) | Après chaque changement |

Exemple de test unitaire, le pare-feu de `web-01` seulement :

```bash
ansible-playbook tests.yml --tags pare_feu --limit web-01 --vault-password-file .vault_pass
```

Le tableau complet est dans [`TESTS.md`](TESTS.md). Le rapport rédigé (campagnes datées, pannes provoquées, anomalies, limites) est dans [`docs/RAPPORT-TESTS.md`](docs/RAPPORT-TESTS.md).

## Documentation

| Document | Contenu |
|:--|:--|
| [Documentation technique](docs/DOC-TECHNIQUE.md) | Architecture, dépôt, configuration de Semaphore, procédures, sauvegarde, dépannage |
| [Guide de l'utilisateur](docs/DOC-UTILISATEUR.md) | Lancer une tâche, lire un résultat, réagir à une alerte |
| [Dossier de choix](docs/DOSSIER-DE-CHOIX.md) | Spécifications, alternatives, volets juridique, éthique et environnemental, risques |
| [Recherche de solutions](docs/RECHERCHE-SOLUTIONS.md) | Comparaison d'outils, y compris ceux non réalisables ici |
| [Journaux](docs/JOURNAUX.md) | Où sont les traces et ce qu'elles montrent |
| [Rapport de tests](docs/RAPPORT-TESTS.md) | Campagnes datées, pannes provoquées, limites |

## Choix techniques

| Choix | Ce que ça apporte |
|:--|:--|
| Ansible | Aucun agent à installer sur les serveurs : SSH et Python suffisent. L'état décrit est appliqué sans refaire ce qui est déjà bon |
| Semaphore UI (licence MIT) | Interface web légère, un seul conteneur avec SQLite, planification et alertes intégrées |
| Ansible Vault | Le secret est chiffré **dans** le dépôt ; le mot de passe du coffre n'y est pas (`.vault_pass` est ignoré par git) |
| Gotify | Notifications auto-hébergées, gérées nativement par Semaphore |
| Rôle externe `devsec.hardening` | Durcissement SSH reconnu, plutôt que des réglages recopiés à la main |
| Accès uniquement par tunnel SSH | Semaphore et Gotify n'écoutent que sur `127.0.0.1` du contrôleur |

## Difficultés rencontrées

1. **Une simulation aveugle.** J'ai ouvert le port 8080 à la main sur un serveur. `site.yml --check` a répondu `changed=0` : le rôle `pare_feu` dit « ces règles existent », pas « seulement celles-là ». Ce sont les tests, qui comparent à une liste fermée de ports, qui l'ont vu. Les deux outils se complètent.
2. **Une clé privée collée sans ses lignes de repère.** Semaphore répondait `parsing private key: ssh: no key found`. Il manquait les lignes `BEGIN` et `END` (328 caractères au lieu de 399). La structure de la clé a été contrôlée sans jamais lire le secret, puis la clé a été ressaisie en entier.
3. **Des arguments saisis en JSON.** `["--check","--diff"]` dans une seule entrée est lu comme un seul argument. L'interface veut un argument par entrée.
4. **Un cache vidé.** Le conteneur Semaphore a été recréé : son cache de collections est parti, et la tâche suivante a échoué sur une connexion refusée vers Galaxy. Une relance a suffi. L'intermittence de Galaxy, elle, n'est pas expliquée.

## Ce que j'en retiens

Un test qui n'a jamais échoué ne prouve rien. J'ai provoqué des pannes (nginx arrêté, port ouvert en trop) pour voir les tests passer au rouge, puis réparer avec l'outil. Sur 23 tests, trois ont été vus échouer ; les vingt autres sont écrits et verts, mais pas encore démontrés de cette façon.

## Limites connues

- Pas de supervision continue : les alertes couvrent les tâches Semaphore, pas la disponibilité des serveurs entre deux tâches.
- Pas de journal centralisé : chaque serveur garde ses journaux.
- Le rôle `pare_feu` est additif : il n'enlève pas une règle ajoutée à la main.
- Les planifications de Semaphore lisent le cron en UTC : 03:00 correspond à 04:00 à Paris en hiver.
- Le mot de passe du coffre du labo est court, un choix assumé pour un environnement détruit après la présentation. En production : une phrase de passe longue.
- Testé sur 4 serveurs seulement.

## Installation

Environ 30 minutes avec 4 machines Debian déjà prêtes. Le dépôt contient mon inventaire et mes empreintes SSH : les remplacer par les vôtres (étape 3).

### Prérequis

| Élément | Détail |
|:--|:--|
| Contrôleur | `ansible-core` 2.22.0 (testé aussi avec 2.20.11) |
| Serveurs | Debian 13, compte `ansible` avec clé SSH et `sudo` sans mot de passe |
| Docker | Compose v2, seulement pour Semaphore et Gotify |

### Déploiement en ligne de commande

1. **Récupérer le dépôt.**

   ```bash
   git clone https://github.com/LucaAuvray/m18-gestion-config.git && cd m18-gestion-config
   ```

2. **Installer les collections** (versions figées dans `collections/requirements.yml`).

   ```bash
   ansible-galaxy collection install -r collections/requirements.yml
   ```

3. **Décrire vos machines.** Remplacer les adresses de `hosts.ini`, puis recréer `known_hosts` avec les empreintes de vos serveurs, relues et comparées à celles affichées par chaque machine.

   ```bash
   ssh-keyscan -t ed25519 <adresse-du-serveur> >> known_hosts
   ```

4. **Créer votre coffre.** Le fichier fourni est chiffré avec ma clé et illisible pour vous : le supprimer et le recréer. Le mot de passe du coffre reste hors de git.

   ```bash
   rm group_vars/db/vault.yml
   printf '%s' '<mot-de-passe-du-coffre>' > .vault_pass && chmod 600 .vault_pass
   ansible-vault create group_vars/db/vault.yml --vault-password-file .vault_pass
   ```

   Contenu à saisir dans l'éditeur : `vault_db_password: "<secret>"`.

5. **Simuler, puis appliquer.**

   ```bash
   ansible-playbook site.yml --check --diff --vault-password-file .vault_pass
   ansible-playbook site.yml --vault-password-file .vault_pass
   ansible-playbook web.yml  --vault-password-file .vault_pass
   ```

6. **Vérifier.** Le lot de tests doit se terminer sans échec, et un nouveau passage du socle ne doit plus rien changer.

   ```bash
   ansible-playbook tests.yml --vault-password-file .vault_pass
   ansible-playbook site.yml --check --diff --vault-password-file .vault_pass
   ```

   Résultat attendu : `failed=0` sur chaque nœud, puis `changed=0`.

> [!WARNING]
> `.vault_pass` ne doit jamais être commité : il est déjà listé dans `.gitignore`.

### Ajouter Semaphore (interface web)

Semaphore rejoue les mêmes playbooks depuis le dépôt GitHub. Fichier `compose.yaml`, à côté d'un `.env` qui contient `SEMAPHORE_ADMIN_PASSWORD` et `SEMAPHORE_ACCESS_KEY_ENCRYPTION` :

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

Générer la clé de chiffrement, puis démarrer :

```bash
head -c32 /dev/urandom | base64
docker compose up -d
```

Ensuite, dans l'interface : un dépôt, une clé SSH, le coffre, un inventaire, puis un modèle par playbook. Pour une simulation, saisir `--check` et `--diff` dans **deux entrées d'arguments séparées**.

**Alertes.** Ajouter à `semaphore` les variables `SEMAPHORE_GOTIFY_ALERT: "true"`, `SEMAPHORE_GOTIFY_URL` et `SEMAPHORE_GOTIFY_TOKEN` (jeton d'une application Gotify), puis cocher *Allow alerts for this project* dans Dashboard, SETTINGS. Le bouton *TEST ALERTS* envoie un message de test. Semaphore notifie les succès **et** les échecs.

### Dépannage

| Symptôme | Cause et solution |
|:--|:--|
| Empreinte refusée en SSH direct | Message `Host key verification failed`. `ssh` lit `~/.ssh/known_hosts`, pas celui du dépôt. Ansible, lui, utilise le `known_hosts` du dépôt (voir `group_vars/all.yml`). |
| Semaphore n'arrive pas à lire la clé SSH | Message `ssh: no key found`. La clé privée a été collée sans ses lignes `-----BEGIN` et `-----END`. La ressaisir en entier. |
| Semaphore ne trouve pas le playbook | Les arguments `--check` et `--diff` ont été saisis comme un tableau JSON dans une seule entrée. Saisir un argument par entrée. |
| Tâche rouge, échec vers Galaxy | Message `Connection reset by peer`. Le conteneur a été recréé et son cache de collections est vide. Relancer la tâche. |
| Simulation d'une machine neuve en échec sur `ufw` | Attendu : `ufw` n'est pas encore installé, donc non simulable. Appliquer le socle réel, puis resimuler. |
| Commande `ansible` introuvable en SSH non interactif | Message `command not found`. `~/.local/bin` n'est pas dans le `PATH` : `export PATH=$HOME/.local/bin:$PATH`. |
| La planification part une heure trop tard (ou tôt) | Semaphore lit le cron en UTC, pas en heure de Paris. |

<br>

<div align="center">

<sub>Fait à Brest par <a href="https://github.com/LucaAuvray">Luca Auvray</a> · BTS SIO SISR · <a href="https://lauvray.info">lauvray.info</a></sub>

</div>

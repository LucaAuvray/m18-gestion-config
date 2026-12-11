# M18 : documentation technique

> Rédigée le 2026-12-11, relue contre l'état réel de `ctrl` et de la base de Semaphore le même jour (lecture seule). Public : un administrateur qui doit installer, exploiter, dépanner ou reprendre le système.
> Marquage : **[testé]** = rejoué dans ce projet ; **[non testé]** = déduit de la documentation officielle, à essayer avant de s'y fier. Aucun secret ni adresse IP dans ce document ; l'utilisation au quotidien est dans `DOC-UTILISATEUR.md`.

## 1. Vue d'ensemble

Un **contrôleur** (`ctrl`) lit un dépôt git et applique la configuration, en SSH, sur quatre **nœuds** Debian 13. Une interface web (Semaphore) lance et planifie les exécutions ; un serveur de notifications (Gotify) reçoit un message à chaque tâche.

```
        GitHub (dépôt public m18-gestion-config)
                         |
                         v
  PC admin --tunnel SSH--> ctrl : Ansible, Semaphore (3000), Gotify (8080)
                         |  SSH (clé), port 22
          +--------------+--------------+----------------+
          v              v              v                v
       web-01         web-02         web-03           db-01
```

| Composant | Rôle | Version |
|---|---|---|
| Debian | système de `ctrl` et des 4 nœuds | 13 (support complet jusqu'au 2028-08-09, LTS jusqu'au 2030-06-30) |
| `ansible-core` | moteur, installé avec `pipx` sur `ctrl` | 2.22.0 (2.20.11 dans l'image de Semaphore) |
| Collections | `devsec.hardening`, `community.general`, `ansible.posix` | 11.0.0, 14.0.1, 2.2.2 (figées dans `collections/requirements.yml`) |
| Semaphore UI | interface, planificateur, alertes | v2.20.23 (Docker, base SQLite) |
| Gotify | notifications auto-hébergées | 3.2.0 (Docker) |
| Docker | exécute Semaphore et Gotify | 29.10.1 |

## 2. Machines et accès

| Machine | Rôle | Accès |
|---|---|---|
| `ctrl` (VM 210) | contrôleur | SSH par l'hôte de rebond `pmx2`, compte `ansible` |
| `web-01`, `web-02`, `web-03` | serveurs web (nginx) | SSH par clé depuis `ctrl`, compte `ansible` avec `sudo` |
| `db-01` | serveur « base de données » : le dépôt n'y gère que le socle et un secret chiffré (T40), aucun moteur de base géré par le dépôt | idem |

- Les adresses sont dans `hosts.ini` du dépôt (non reprises ici).
- Ports : les nœuds n'écoutent que sur **22** (SSH) ; les serveurs web aussi sur **80**. Sur `ctrl`, **3000** (Semaphore) et **8080** (Gotify) ne sont liés qu'à `127.0.0.1` : on y accède par **tunnel SSH**, jamais directement.
- Pare-feu `ufw` sur chaque nœud : tout refusé en entrée sauf SSH et les ports du groupe (`group_vars/web.yml` : 80).

## 3. Le dépôt `m18-gestion-config`

| Fichier ou dossier | Rôle |
|---|---|
| `ansible.cfg` | `inventory = hosts.ini` |
| `hosts.ini` | inventaire : groupes `web` (3 nœuds) et `db` (1 nœud), `ansible_user=ansible` |
| `known_hosts` | empreintes SSH des 4 nœuds, utilisées par Ansible et Semaphore |
| `group_vars/all.yml` | `ansible_ssh_common_args` (utilise le `known_hosts` du dépôt), interpréteur Python |
| `group_vars/web.yml` | `pare_feu_ports: ["80"]` |
| `group_vars/db/vars.yml`, `vault.yml` | variable `db_password` ; secret chiffré par Ansible Vault |
| `site.yml` | socle commun : `devsec.hardening.ssh_hardening`, `pare_feu`, `maj_auto` |
| `web.yml` | nginx installé, page d'accueil `Bonjour depuis <nœud>`, démarré et activé au boot |
| `roles/pare_feu`, `roles/maj_auto` | rôles écrits pour le projet (ufw ; `unattended-upgrades`) |
| `collections/requirements.yml` | versions des collections |
| `tests.yml`, `TESTS.md` | lot de 23 tests en lecture seule et son tableau |
| `README.md`, `README.en.md`, `assets/`, `docs/` | présentation du projet et rapport de tests |

Le fichier `.vault_pass` (mot de passe du coffre) est **ignoré par git** ; il reste sur `ctrl`, droits 600.

## 4. Sur `ctrl`

| Élément | Emplacement |
|---|---|
| Dépôt de travail | `~/m18-gestion-config` (remote `origin` : GitHub, par clé SSH) |
| Mot de passe du coffre | `~/m18-gestion-config/.vault_pass` (600) |
| Pile Docker | `~/semaphore/compose.yaml` et `~/semaphore/.env` (600) |
| Données de Semaphore | volume Docker `semaphore_semaphore-data` (base SQLite, mode WAL) |
| Données de Gotify | volume Docker `semaphore_gotify-data` |
| Clés SSH | `~/.ssh/id_ed25519` (accès aux nœuds, étiquette `m18-ansible`) et `~/.ssh/github_m18` (accès à GitHub) |

Le fichier `.env` contient quatre variables (noms seulement) : `SEMAPHORE_ACCESS_KEY_ENCRYPTION`, `SEMAPHORE_ADMIN_PASSWORD`, `GOTIFY_DEFAULTUSER_PASS`, `SEMAPHORE_GOTIFY_TOKEN`. **Il n'est dans aucun dépôt** ; il fait partie de la sauvegarde de `ctrl`.

Ansible en ligne de commande, depuis `~/m18-gestion-config` (dans une session SSH non interactive, ajouter `export PATH=$HOME/.local/bin:$PATH`) :

```bash
ansible-playbook site.yml --check --diff --vault-password-file .vault_pass   # simulation
ansible-playbook site.yml --vault-password-file .vault_pass                  # socle
ansible-playbook web.yml  --vault-password-file .vault_pass                  # web
ansible-playbook tests.yml --vault-password-file .vault_pass                 # tests
```

## 5. Configuration de Semaphore (projet `M18`)

État relu dans la base le 2026-12-11.

| Objet | Contenu |
|---|---|
| Dépôt `m18-gestion-config` | `https://github.com/LucaAuvray/m18-gestion-config.git`, branche `main`, clé `public` (dépôt public, pas de clé) |
| Inventaire `m18` | type fichier, `hosts.ini`, clé SSH `ansible-ssh` |
| Clés (Key Store) | `ansible-ssh` (SSH, accès aux nœuds), `coffre-vault` (login et mot de passe, coffre Ansible), `public` (aucune) |
| Utilisateur | un seul compte `admin` |
| Alertes | activées pour le projet (Dashboard, SETTINGS, *Allow alerts for this project*) |

Modèles de tâche :

| Id | Nom | Playbook | Arguments | Coffre attaché |
|---|---|---|---|---|
| 1 | Simulation (check + diff) | `site.yml` | `--check` et `--diff` (deux entrées séparées) | oui |
| 2 | Appliquer le socle | `site.yml` | aucun | oui |
| 3 | Serveurs web (nginx) | `web.yml` | aucun | **non** (inutile : `web.yml` ne vise que le groupe `web`, sans secret) |
| 4 | Tests (lecture seule) | `tests.yml` | aucun | oui |

Planifications (le cron est lu en **UTC** : 03:00 UTC = 04:00 à Paris en hiver, 05:00 en été) :

| Nom | Modèle | Cron | État |
|---|---|---|---|
| Simulation nocturne | 1 | `0 3 * * *` | active |
| Tests nocturnes | 4 | `10 3 * * *` | active (première exécution à constater le 2026-12-12) |

Alertes : trois variables de `compose.yaml` (`SEMAPHORE_GOTIFY_ALERT`, `SEMAPHORE_GOTIFY_URL` = `http://gotify:80`, `SEMAPHORE_GOTIFY_TOKEN`). Semaphore envoie un message à chaque tâche, **succès comme échec** [testé].

## 6. Procédures d'exploitation

### Changer un réglage
1. Modifier le dépôt sur `ctrl` (ou en local puis `git pull`), `git diff`.
2. Lancer **Simulation** : lire l'écart.
3. `git commit` puis `git push`.
4. Lancer **Appliquer le socle** (ou **Serveurs web**).
5. Lancer **Tests** puis **Simulation** : attendu `failed=0` puis `changed=0` [testé].

### Ajouter un serveur web [testé : web-03]
1. Créer la machine (clone du modèle Debian 13), compte `ansible`, clé de `ctrl` autorisée, snapshot de départ.
2. Dans le dépôt : une ligne dans `[web]` de `hosts.ini` ; l'empreinte `ed25519` du nœud dans `known_hosts`, comparée à l'empreinte affichée par la machine.
3. `ansible-inventory --graph` et `ansible <nœud> -m ping`.
4. Commit, push, puis dans Semaphore : Simulation (la tâche `ufw` échoue sur une machine neuve : **attendu**), Appliquer le socle, Serveurs web, Simulation (attendu `changed=0`).

### Corriger une dérive [testé]
Simulation (`--diff` montre l'écart) puis le modèle concerné. Piège : la simulation **ne voit pas** une règle de pare-feu ajoutée en trop ; c'est le test T13 qui la voit. Suppression à faire à la main avec le module `ufw` (`delete: true`), puis Tests.

### Sauvegarder `ctrl` [testé]
Sur `pmx2` : `vzdump 210 --mode stop --compress zstd --storage local` (arrêt propre du contrôleur, environ 30 secondes), copie de l'archive hors de `pmx2`, contrôle `zstd -t` et somme SHA-256 identique des deux côtés.
Les nœuds ne sont pas sauvegardés : ils se reconstruisent avec Ansible.

### Restaurer
- **Contrôleur** : `qmrestore <archive> <id> --storage local-lvm --unique 1`, puis `qm set <id> --onboot 0` si l'original tourne encore. **Ne jamais démarrer les deux ensemble** (même adresse). Contrôles faits en restauration d'essai : clés, `.vault_pass`, `.env`, `compose.yaml`, dépôt, base de Semaphore (`integrity_check` ok) [testé].
- **Nœud** : retour au snapshot (`qm rollback <id> <nom>`) puis Semaphore rejoue socle et web ; mêmes chiffres qu'à la première installation [testé sur web-03].
- Si Semaphore ou son conteneur est recréé : le cache des collections est perdu, la première tâche télécharge depuis Galaxy ; en cas d'échec réseau, relancer [constaté].

### Mettre à jour
- **Collections et Ansible** : versions figées volontairement. Pour changer : modifier `collections/requirements.yml` ou la version d'`ansible-core`, simuler, appliquer, tester **[non testé]**.
- **Semaphore, Gotify** : changer le numéro de version de l'image dans `compose.yaml`, puis `docker compose up -d`, après un snapshot de `ctrl` **[non testé]**. Les données sont dans des volumes.
- **Debian des nœuds** : `unattended-upgrades` applique les correctifs de sécurité chaque jour ; tests nocturnes à 04:10 (heure de Paris en hiver).

## 7. Sécurité

| Sujet | Mesure |
|---|---|
| Authentification | SSH par clé uniquement, root et mot de passe refusés, 2 essais, pas de redirection (tests T01 à T07) |
| Réseau | pare-feu `ufw`, liste fermée de ports (T10 à T13), Semaphore et Gotify non exposés |
| Secrets | coffre Ansible (fichier chiffré dans git, mot de passe hors git), Key Store de Semaphore chiffré en base (clé `SEMAPHORE_ACCESS_KEY_ENCRYPTION`), `.env` en 600 hors git |
| Traçabilité | historique git, tâches Semaphore, journaux des nœuds (journald persistant, SSH en `VERBOSE`) |
| Point faible assumé | mot de passe du coffre court (labo) : à remplacer par une phrase de passe longue en production |

## 8. Dépannage

| Symptôme | Cause et solution |
|---|---|
| `Host key verification failed` (SSH direct) | `ssh` lit `~/.ssh/known_hosts`, pas celui du dépôt ; Ansible utilise le `known_hosts` du dépôt |
| Tâche Semaphore : `ssh: no key found` | clé privée stockée sans lignes `BEGIN` et `END` : la ressaisir en entier |
| Tâche Semaphore : `the playbook: ["--check","--diff"] could not be found` | arguments saisis en JSON : un argument par entrée |
| Tâche rouge, `Connection reset by peer` vers Galaxy | cache des collections vide après recréation du conteneur : relancer |
| Simulation d'une machine neuve en échec sur `ufw` | attendu (paquet absent) : appliquer le socle puis resimuler |
| Test T13 rouge | un port est ouvert en trop : le repérer (`sudo ufw status`), le retirer |
| `ansible-inventory: command not found` en SSH non interactif | `export PATH=$HOME/.local/bin:$PATH` |
| `docker` : permission refusée | le compte `ansible` doit utiliser `sudo docker` |
| Planification décalée d'une heure | le cron est lu en UTC |
| Port 3000 déjà occupé sur le PC | un autre programme utilise le port local du tunnel : choisir un autre port local |
| Après un redémarrage de `pmx2` | les VM de M18 ont le démarrage automatique ; vérifier que Semaphore répond (page de connexion) |

## 9. Limites connues

Pas de supervision continue ni de journal centralisé ; rôle `pare_feu` additif ; un seul contrôleur et un seul hyperviseur ; sauvegarde manuelle ; dépendance à Galaxy après recréation du conteneur ; échec d'un nœud = arrêt de ses tests suivants. Détail et mesures dans `RAPPORT-TESTS.md`, `JOURNAUX.md` et `DOSSIER-DE-CHOIX.md`.

## 10. Glossaire

| Terme | Sens |
|---|---|
| Playbook | fichier YAML qui décrit l'état voulu et les tâches pour l'atteindre |
| Rôle | ensemble réutilisable de tâches (`pare_feu`, `maj_auto`) |
| Inventaire | liste des machines et de leurs groupes |
| Idempotence | rejouer ne change que ce qui diffère (`changed=0` si tout est conforme) |
| Simulation | `--check --diff` : montre les changements sans les faire |
| Coffre (Vault) | fichier chiffré contenant des secrets |
| Dérive | écart entre l'état réel d'une machine et l'état décrit dans le dépôt |
| Galaxy | service qui distribue les collections Ansible |

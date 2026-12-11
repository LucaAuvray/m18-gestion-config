# Rapport de tests : projet M18 (gestion de configuration Ansible + Semaphore)

> Rédigé le 2026-12-11 à partir des journaux du projet, de `TESTS.md` et des tâches Semaphore relues en base. Heures en UTC sauf mention contraire.
> Règle de ce rapport : ce qui a été **vu** est séparé de ce qui est **supposé**. Une ligne « non vérifié » est un résultat, pas un oubli.

## 1. Objet et périmètre

Prouver que la plateforme de gestion de configuration répond au besoin : **mettre et garder en état conforme quatre serveurs Debian** (`web-01`, `web-02`, `web-03`, `db-01`) depuis un dépôt git, avec une interface web (Semaphore), des secrets chiffrés (Ansible Vault) et des alertes (Gotify).

Hors périmètre : le réseau physique (switch, routeur), la performance sous charge, la sécurité au-delà des réglages listés dans le lot de tests.

## 2. Environnement testé

| Élément | Version ou valeur |
|---|---|
| Hyperviseur | Proxmox, hôte `pmx2` (VM KVM) |
| Machines | 4 nœuds Debian 13 (1 vCPU, 1 Go de RAM, 10 Go de disque), contrôleur `ctrl` (VM 210) |
| Ansible | `ansible-core` 2.22.0 sur `ctrl` (pipx) ; 2.20.11 dans l'image de Semaphore |
| Collections | `devsec.hardening` 11.0.0, `community.general` 14.0.1, `ansible.posix` 2.2.2 |
| Interface | Semaphore UI v2.20.23 (Docker, SQLite) |
| Alertes | Gotify 3.2.0 (même réseau Docker que Semaphore) |
| Dépôt | `github.com/LucaAuvray/m18-gestion-config`, branche `main`, dernier commit `854e87f` |

Remarque : les tests ont tourné avec **deux versions d'Ansible** (2.22.0 en ligne de commande, 2.20.11 dans Semaphore) et ont donné le même résultat (tâche #24 verte).

## 3. Stratégie

| Niveau | But | Outil | Quand |
|---|---|---|---|
| Unitaire | Une brique, un nœud | `tests.yml --tags ssh|pare_feu|maj_auto|web|db|systeme` | Après un changement ciblé |
| Non-régression | Tout, partout | `tests.yml` entier, puis `site.yml --check --diff` (attendu `changed=0`) | Après **chaque** changement |
| Acceptation | Le besoin est-il couvert ? | Scénarios joués de bout en bout (§6) | Une fois par fonction |
| Panne provoquée | Un test échoue-t-il **quand il le doit** ? | Panne volontaire, puis test, puis réparation | Pour les tests clés (§5) |
| Automatique | Détection sans humain | Planifications Semaphore (§7) | Chaque nuit |

Principes retenus : tests en **lecture seule** (ils observent, ne modifient rien) ; **un identifiant = une assertion** ; le message d'échec donne la **valeur observée** (ex. `T04 ECHEC : attendu 'maxauthtries 6', trouve 'maxauthtries 2'`) ; le résultat attendu est écrit **avant** de lancer.

**Critère d'acceptation globale** : lot de tests entier vert (`failed=0` sur les 4 nœuds) **et** simulation `site.yml --check --diff` à `changed=0`.

## 4. Le lot de tests (23 identifiants)

Détail des commandes manuelles équivalentes : `TESTS.md`. Résultat attendu écrit dans le dépôt.

| Famille | Identifiants | Nœuds | Ce qui est vérifié |
|---|---|---|---|
| SSH | T01 à T07 | tous | Root refusé, mot de passe refusé, clé seule, 2 essais, pas de redirection (ports, agent, X11) |
| Pare-feu | T10 à T13 | tous | Actif, entrant refusé par défaut, SSH ouvert, **liste fermée** des ports (web : 22 et 80 ; db : 22) |
| Mises à jour auto | T20 à T22 | tous | Minuteur activé et en marche, passage quotidien configuré |
| Web | T30 à T33 | web | nginx actif et activé au boot, page locale correcte, page servie à travers le pare-feu |
| Base | T40, T41 | db-01 | Secret du coffre Vault déchiffrable (valeur jamais affichée), port 80 inaccessible depuis `ctrl` |
| Système | T50 à T52 | tous | Aucun service en échec, nom de machine conforme, disque à moins de 85 % |

## 5. Résultats

### 5.1 Campagnes du lot complet

| Date | Tâche | Contexte | Résultat |
|---|---|---|---|
| 2026-12-04 | validation à blanc (Claude, `ctrl`) | avant premier commit | 23 identifiants distincts, `failed=0` (db-01 ok=22, web ok=26) |
| 2026-12-04 | #20 | premier lancement Semaphore | vert, `failed=0` |
| 2026-12-04 | #21 | **panne** nginx arrêté sur web-01 | **rouge**, `web-01 failed=1` sur T30 |
| 2026-12-04 | #23 | après réparation | vert |
| 2026-12-04 | #24 | nouvelle version des messages, Ansible 2.20.11 | vert (db-01 ok=22, web ok=26) |
| 2026-12-04 | #26 | **panne** port 8080 ouvert à la main sur web-02 | **rouge**, `T13 ECHEC : ports ouverts ['22', '80', '8080'], attendus ['22', '80']` |
| 2026-12-04 | #27 | après réparation manuelle | vert |
| 2026-12-11 | #35 | 1er essai avec alertes | **rouge pour une autre raison** : Galaxy injoignable (§8), pas un défaut de configuration |
| 2026-12-11 | #36 | relance | vert |
| 2026-12-11 | #37 | panne volontaire 8080 sur web-02 | **rouge**, `T13 ECHEC` (`web-02 ok=8 failed=1`) |
| 2026-12-11 | #38 | après réparation | vert ; pare-feu de web-02 revenu à 22 et 80 |

### 5.2 Un test sait-il échouer ? (preuve par la panne)

| Test | Vu au rouge ? | Comment |
|---|---|---|
| T30 | **oui** | nginx arrêté sur web-01 (#21) |
| T13 | **oui, deux fois** | port 8080 ouvert à la main (#26, #37) |
| T04 | oui, **en simulation** | échec forcé en lecture seule (`-e`, valeur attendue modifiée), message conforme |
| **Les 20 autres** | **non** | écrits et verts, mais **jamais vus rouges** |

Conséquence honnête : un test qui ne s'est jamais vu échouer n'est pas prouvé. Les 20 autres sont fiables par construction (ils lisent l'état réel et le comparent), pas par démonstration.

### 5.3 Simulation contre tests : ce que chacun voit

| Panne | `site.yml --check --diff` | `tests.yml` |
|---|---|---|
| nginx arrêté sur web-01 | non essayée | **voit** (T30) |
| Port 8080 ouvert à la main sur web-02 | **ne voit rien** (#25, `changed=0` sur 4 nœuds) | **voit** (T13) |
| Page modifiée à la main (`PIRATE`) sur web-02 | **voit** (#10 : `-PIRATE` / `+Bonjour depuis web-02`, `changed=2`) | T32 la verrait (non rejoué) |

Explication : la simulation ne voit que ce que le dépôt **décrit**. Le rôle `pare_feu` dit « ces règles existent », pas « seulement celles-là ». Les tests comparent l'état réel à une liste fermée. **Les deux se complètent.**

## 6. Tests d'acceptation (scénarios de bout en bout)

| Scénario | Date | Preuve | Résultat |
|---|---|---|---|
| Idempotence : rejouer le socle ne change rien | 2026-11-27 | `changed=0` après le 2e passage | conforme |
| Simulation depuis Semaphore | 2026-12-04 | #7 : db-01 ok=45, web-01 ok=46, web-02 ok=46, `changed=0`, `failed=0`, 23 s | conforme |
| Dérive détectée puis corrigée (10a) | 2026-12-04 | #10 simulation (`-PIRATE` / `+Bonjour…`), #11 correction `changed=2`, #12 simulation `changed=0` ; somme de la page identique à l'état de départ | conforme |
| Ajout d'un nœud : `web-03` (10b) | 2026-12-04 | #13 simulation `web-03 failed=1` (paquet `ufw` absent, attendu), #14 socle `changed=12`, #15 web `changed=3`, #16 simulation `changed=0` ; `web-03` identique à `web-01` sur `sshd -T`, `ufw`, `nginx`, timer | conforme |
| Retour arrière par snapshot puis reconstruction par Semaphore (10c) | 2026-12-04 | #17 `changed=12`, #18 `changed=3`, #19 `changed=0` : mêmes chiffres que l'ajout initial, impossibles si la machine avait gardé sa configuration ; clé d'hôte inchangée | conforme (état vierge prouvé **indirectement**, l'« avant » n'a pas été observé) |
| Secret chiffré : Vault | 2026-12-04 | T40 vert, mot de passe du coffre hors dépôt (`.vault_pass` ignoré par git) | conforme |
| Sauvegarde et **restauration** de `ctrl` | 2026-12-04 | `vzdump` en 29 s ; archive 1 428 695 697 octets, `zstd -t` OK ; copie sur le PC avec **SHA-256 identique** ; restauration en VM 215 : clés, `.vault_pass`, `.env`, `compose.yaml` présents, dépôt au commit `c127728`, base Semaphore intègre (`integrity_check` ok, dernière tâche #19) ; VM 215 supprimée | conforme |
| Redémarrage de l'hyperviseur : démarrage automatique | 2026-12-04 | `pmx2` redémarré à 08:05:36 ; CT et VM (dont 211 à 213) repartis dans l'ordre | conforme ; **l'origine du redémarrage n'est pas établie** |
| Alertes Gotify | 2026-12-11 | message de test reçu ; #35 (échec) et #37 (échec T13) → message d'erreur ; #36 et #38 (succès) → message de succès ; 6 `POST /message` dans les journaux de Gotify | conforme : **succès et échec notifient** |

## 7. Tests automatiques planifiés

| Planification | Rythme (UTC) | Heure de Paris (hiver) | État |
|---|---|---|---|
| Simulation nocturne | `0 3 * * *` | 04:00 | 7 exécutions vues, toutes vertes (#28 à #34) |
| Tests nocturnes | `10 3 * * *` | 04:10 | créée le 2026-12-11 : **première exécution pas encore observée** |

À l'heure d'été, ces horaires glisseront d'une heure : le planificateur lit le cron en UTC.

## 8. Anomalies et erreurs rencontrées

| Quand | Ce qui s'est passé | Cause | Correction |
|---|---|---|---|
| 2026-12-04 | Simulation depuis Semaphore, tâches #1 à #3 : `parsing private key: ssh: no key found`, avant toute connexion aux nœuds | Clé privée stockée dans Semaphore sans ses lignes `BEGIN` et `END` (328 caractères au lieu de 399) ; la façon dont les lignes ont été perdues n'est **pas établie** | Clé ressaisie complète et contrôlée en structure (sans jamais lire le secret) |
| 2026-12-04 | Tâche #6 : `the playbook: ["--check","--diff"] could not be found` | L'interface de Semaphore 2.20 prend **un argument par entrée** ; ils avaient été saisis comme un tableau JSON dans une seule entrée (consigne initiale erronée : la doc décrit le format de stockage, pas la saisie) | `--check` et `--diff` saisis séparément ; tâche #7 verte |
| 2026-12-04 | Message d'échec `Assertion failed`, sans identifiant | Message par défaut d'`assert` | `fail_msg` explicite avec valeur observée (tests réécrits, commit `3327f2c`) |
| 2026-12-04 | Premier `--syntax-check` jugé valide à tort | Un `:` non protégé dans le nom de T52 (YAML) | Corrigé et relu (code retour 0) |
| 2026-12-04 | Prévision `changed=1` pour la dérive 10a, résultat `changed=2` | Le handler « Recharger nginx » est notifié même en `--check` | Prévision corrigée |
| 2026-12-04 | `web-03` : simulation en échec | `ufw` absent d'une machine neuve, non simulable | Attendu et annoncé ; le socle réel passe (#14) |
| 2026-12-11 | Tâche #35 rouge | Conteneur Semaphore recréé : cache des collections vidé, Galaxy injoignable (« Connection reset by peer ») | Relance #36 verte ; l'intermittence de Galaxy n'est **pas expliquée** (2 délais dépassés puis HTTP 200 depuis `ctrl`) |

## 9. Limites connues et non vérifié

1. **Arrêt par nœud** : au premier échec d'un nœud, Ansible ne joue pas ses tests suivants. On voit la panne, pas la liste complète des défauts.
2. **20 tests sur 23 jamais vus rouges** (§5.2).
3. Le lot vérifie l'**état**, pas le **contenu** d'une sauvegarde, ni la sécurité au-delà des réglages listés.
4. Le rôle `pare_feu` est **additif** : une règle en trop n'est pas supprimée par `site.yml` (piste d'un rôle déclaratif non retenue : un `ufw reset` à chaque passage casserait le `changed=0`).
5. La planification nocturne ne lance que `site.yml` : elle **ne verrait pas** une dérive de la page nginx (il faudrait planifier aussi `web.yml` en simulation).
6. T41 (port 80 inaccessible depuis `ctrl`) passe quand la connexion est coupée : un délai dépassé ne prouve pas à lui seul que c'est le pare-feu (l'hypothèse « blocages UFW vus dans le journal de db-01 » est déduite).
7. **Pas de supervision continue** de la disponibilité, **pas de journal centralisé** : les alertes ne couvrent que les tâches Semaphore.
8. Dépendance à Galaxy après recréation du conteneur Semaphore (cause de l'incident #35).
9. Aucun test de charge ni de montée en nombre de nœuds (4 nœuds seulement).

## 10. Conclusion

**Verdict : conforme au besoin, avec des limites déclarées.** À la date de ce rapport, le dernier passage complet est vert (#38 : lot de tests, `failed=0`) et la simulation est à `changed=0` (#34 pour la dernière planifiée). Les fonctions demandées (déploiement depuis git, simulation, détection de dérive, ajout et reconstruction d'un nœud, secret chiffré, sauvegarde et restauration, alertes) ont chacune une preuve datée.

Point fort : deux pannes provoquées (nginx arrêté, port ouvert) ont été **détectées par un test et réparées par l'outil** ; l'une d'elles (port ouvert) a montré que la simulation seule ne suffit pas.

Prochaines vérifications prévues : première alerte de la planification `Tests nocturnes` (2026-12-12).

## Annexe : fichiers de preuve

| Fichier | Contenu |
|---|---|
| `TESTS.md` (dépôt) | Tableau des tests et pannes provoquées |
| `tests.yml` (dépôt) | Les assertions |

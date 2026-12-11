# M18 : journalisation, indicateurs et alertes

Relevé du 2026-12-11 (lecture seule). Toutes les heures sont en **UTC** (Paris = UTC+1 en hiver).

## 1. Où sont les traces

| Où | Quoi | Comment le lire | Conservation constatée |
|---|---|---|---|
| Semaphore (`ctrl`) | Sortie complète de chaque tâche (Ansible), statut, auteur, durée | Interface : Dashboard, HISTORY, clic sur la tâche | Tout est gardé : 38 tâches, 11 953 lignes (base SQLite, depuis le 2026-12-04) |
| Semaphore (`ctrl`) | Journal d'activité (création de planification, début et fin de tâche) | Interface : Dashboard, onglet ACTIVITY | 130 événements |
| Gotify (`ctrl`) | Une alerte par tâche terminée (succès ou échec) | `http://localhost:8080` par tunnel SSH | Volume Docker `gotify-data` |
| Nœuds (`web-0x`, `db-01`) | Connexions SSH (`sshd` en `VERBOSE` : clé utilisée, adresse source) | `sudo journalctl -u ssh` | Journal **persistant** (`/var/log/journal`, 24 Mo, 2 démarrages) |
| Nœuds | Commandes `sudo` (qui, depuis où, quelle commande) | `sudo journalctl _COMM=sudo` | idem |
| Nœuds | Paquets bloqués par le pare-feu (`UFW BLOCK`, niveau bas) | `sudo journalctl -k \| grep "UFW BLOCK"` | idem |
| `web-0x` | Accès et erreurs nginx | `/var/log/nginx/access.log`, `error.log` | fichiers, rotation Debian par défaut (non vérifiée) |
| `ctrl` | Sorties des conteneurs Semaphore et Gotify | `sudo docker logs semaphore-semaphore-1` | `json-file` sans plafond (voir §4) |

`rsyslog` et `auditd` sont inactifs sur les nœuds : tout passe par `journald`.

## 2. Indicateurs (mesurés sur 7 jours, nœuds `web-01`, `web-02`, `db-01`)

| Indicateur | web-01 | web-02 | db-01 |
|---|---|---|---|
| Connexions SSH acceptées (clé de `ctrl`) | 38 | 38 | 25 |
| Connexions SSH refusées | 0 | 0 | 0 |
| Commandes `sudo` | 674 | 660 | 574 |
| Paquets bloqués par `ufw` | 23 (port 5355) | 23 (port 5355) | 68 (45 sur le port 80, 23 sur le 5355) |

Lecture (déduite, non prouvée) : les 45 blocages du port 80 sur `db-01` correspondent probablement au test T41 (« le port 80 doit être fermé ») ; le port 5355 est probablement du bruit de découverte de noms (LLMNR). Les `sudo` viennent surtout des exécutions d'Ansible.

Indicateurs côté Semaphore : tableau de bord, onglet STATS ; simulation chaque nuit : tâches #28 à #34, toutes en succès.

## 3. Alertes

- Canal : Gotify (`gotify/server:3.2.0`) sur `ctrl`, branché sur Semaphore par `SEMAPHORE_GOTIFY_*` ; le jeton est dans le `.env` de `ctrl` (droits `600`, hors Git).
- Déclencheur : toute tâche d'un projet avec « Allow alerts for this project » cochée. **Succès et échecs envoient un message** (6 envois constatés sur 6 essais) : un message « SUCCESS » chaque nuit sert de preuve de vie, **l'absence de message est un signal**.
- Planifications : `Simulation nocturne` (`0 3 * * *`) et `Tests nocturnes` (`10 3 * * *`), en UTC. Premier déclenchement réel : à constater.
- Sévérité : deux niveaux seulement (SUCCESS / ERROR). Pas de gradation selon la criticité : limite connue.

### Exemple d'un incident retrouvé dans les traces (port 8080 ouvert sur `web-02`)

| Source | Ce qu'on y lit |
|---|---|
| Gotify | `Task: Tests (lecture seule)`, `Execution #: 37`, `Status: ERROR` |
| Semaphore, tâche #37 | `T13 ECHEC : ports ouverts ['22', '80', '8080'], attendus ['22', '80']`, `web-02 failed=1` |
| `web-02`, `journalctl _COMM=sudo` | l'appel au module `ufw` à l'heure de la panne (ordre des événements que Semaphore ne donne pas) |
| Après réparation | tâche #38 `success`, `T13 OK : ports ouverts ['22', '80']` |

## 4. Limites et améliorations possibles (non faites)

1. **Pas de journal centralisé** : chaque nœud garde ses traces. Si un nœud est détruit, ses journaux le sont aussi.
2. **Aucune rétention réglée** : `journald` et Semaphore gardent tout, avec les limites par défaut ; les journaux Docker de `ctrl` n'ont pas de plafond (`max-size`). Corriger demande de recréer les conteneurs, donc de passer par Galaxy.
3. **Alertes à deux niveaux** : pas de distinction entre une panne critique et un avertissement.
4. **Alerte sur l'infrastructure elle-même** : si `ctrl` ou Gotify tombe, personne n'est prévenu (seule l'absence du message nocturne le révèle).
5. **Galaxy** : un lancement après recréation du conteneur Semaphore dépend de `galaxy.ansible.com`, accès intermittent constaté le 2026-12-11 (voir le rapport d'incident).
6. Mot de passe de l'administrateur Gotify court (8 caractères), accepté pour le labo (accès par tunnel SSH seulement).

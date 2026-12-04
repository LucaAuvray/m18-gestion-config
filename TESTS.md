# Lot de tests M18

Tous les tests sont en **lecture seule** : ils observent, ils ne modifient rien. Ils sont écrits dans `tests.yml`
(une assertion par identifiant) et se lancent depuis le contrôleur ou depuis Semaphore (modèle « Tests (lecture seule) »).

## Deux façons de les utiliser

| Type | But | Commande |
|---|---|---|
| **Unitaire** : un composant, un nœud | Vérifier une brique isolée | `ansible-playbook tests.yml --tags pare_feu --limit web-01 --vault-password-file .vault_pass` |
| **Non-régression** : tout, partout | Après **chaque** changement, vérifier que rien d'ancien n'a cassé | `ansible-playbook tests.yml --vault-password-file .vault_pass` puis `ansible-playbook site.yml --check --diff --vault-password-file .vault_pass` (attendu : `changed=0`) |

Étiquettes (`--tags`) : `ssh`, `pare_feu`, `maj_auto`, `web`, `db`, `systeme`.

## Tableau des tests

| Id | Nœuds | Ce qu'on vérifie | Commande manuelle équivalente | Résultat attendu |
|---|---|---|---|---|
| T01 | tous | Connexion root par SSH refusée | `sudo sshd -T \| grep ^permitrootlogin` | `permitrootlogin no` |
| T02 | tous | Mot de passe SSH refusé | `sudo sshd -T \| grep ^passwordauthentication` | `passwordauthentication no` |
| T03 | tous | Clé publique seule acceptée | `sudo sshd -T \| grep ^authenticationmethods` | `authenticationmethods publickey` |
| T04 | tous | 2 essais d'authentification au plus | `sudo sshd -T \| grep ^maxauthtries` | `maxauthtries 2` |
| T05 | tous | Redirection de ports SSH interdite | `sudo sshd -T \| grep ^allowtcpforwarding` | `allowtcpforwarding no` |
| T06 | tous | Redirection d'agent SSH interdite | `sudo sshd -T \| grep ^allowagentforwarding` | `allowagentforwarding no` |
| T07 | tous | X11 interdit | `sudo sshd -T \| grep ^x11forwarding` | `x11forwarding no` |
| T10 | tous | Pare-feu actif | `sudo ufw status verbose` | `Status: active` |
| T11 | tous | Entrant refusé par défaut | `sudo ufw status verbose` | `Default: deny (incoming), allow (outgoing), disabled (routed)` |
| T12 | tous | SSH autorisé | `sudo ufw status` | une ligne `22/tcp ALLOW` |
| T13 | tous | Aucun autre port ouvert que ceux décrits dans le dépôt | `sudo ufw status \| grep ALLOW` | web : 22 et 80 ; db : 22 seulement |
| T20 | tous | Minuteur des mises à jour activé | `systemctl is-enabled apt-daily-upgrade.timer` | `enabled` |
| T21 | tous | Minuteur en marche | `systemctl is-active apt-daily-upgrade.timer` | `active` |
| T22 | tous | Passage quotidien configuré | `cat /etc/apt/apt.conf.d/20auto-upgrades` | deux lignes `"1"` |
| T30 | web | nginx en marche | `systemctl is-active nginx` | `active` |
| T31 | web | nginx démarre au boot | `systemctl is-enabled nginx` | `enabled` |
| T32 | web | La page locale est la bonne | `curl -s http://127.0.0.1/` | `Bonjour depuis <nom du nœud>` |
| T33 | web | La page est servie à travers le pare-feu | `curl -s http://172.2.20.61/` (depuis `ctrl`) | `Bonjour depuis web-01` |
| T40 | db | Le coffre Vault se déchiffre, secret non vide | (fait par `tests.yml`, la valeur n'est jamais affichée) | `T40 OK` |
| T41 | db | Le port 80 n'est pas joignable | `curl -s -m 3 -o /dev/null http://172.2.20.63/ ; echo $?` (depuis `ctrl`) | `28` (délai dépassé) |
| T50 | tous | Aucun service systemd en échec | `systemctl --failed --no-legend` | aucune ligne |
| T51 | tous | Nom de machine = nom dans l'inventaire | `hostname` | `web-01`, etc. |
| T52 | tous | Disque racine : plus de 15 % libre | `df -h /` | `Use%` sous 85 % |

## Ce que ces tests ne couvrent pas (limites connues)

- Ils vérifient l'**état**, pas le **contenu** de la sauvegarde ni la sécurité du système au-delà de ce qui est listé.
- **Arrêt par nœud** : au premier échec d'un nœud, Ansible ne joue pas ses tests suivants. On voit la panne, pas la liste complète des défauts de ce nœud.
- **Un identifiant = une assertion** : `T01` à `T07` tournent dans une même boucle, les autres sont des tâches séparées.

# M18 : recherche de solutions (étape 11b-2)

Relevé du 2026-12-11. Objectif : savoir **comparer plusieurs solutions** en 30 minutes, y compris celles qu'on ne peut pas réaliser pendant l'épreuve, et justifier un choix. Les faits viennent de GitHub (API, licences, dernières versions) et de pages officielles ou citées en bas ; ce qui n'est pas vérifié est marqué **[à vérifier]**.

## 1. La méthode (à refaire de tête le jour J)

1. **Reformuler le besoin** avec le cahier des charges : quoi configurer, sur combien de machines, avec quelles contraintes (temps : 60 min de manipulation, ressources, sécurité, traçabilité).
2. **Choisir 4 ou 5 critères** parmi ceux du §2 et les pondérer selon le besoin.
3. **Lister au moins 3 solutions par fonction**, dont une **non réalisable** dans l'épreuve (expliquer pourquoi : durée, ressources, compétence, licence).
4. **Remplir une matrice** (comme au §3) : pas de note inventée, des faits ; mettre « je ne sais pas » plutôt qu'un chiffre.
5. **Dessiner sur papier** l'architecture de chaque option (qui parle à qui, par quel port, où sont les secrets), puis la retenue en détail (modèle des schémas : fiches 11b-3).
6. **Dire le choix et ses limites** à l'oral : ce qu'on gagne, ce qu'on abandonne.

## 2. Critères utiles

| Critère | Question à se poser |
|---|---|
| Réalisable en 60 min | Installation et premier résultat tiennent-ils dans l'épreuve ? |
| Architecture | Un agent sur chaque machine ou accès à distance sans agent (SSH) ? Un serveur central indispensable ? |
| Prise en main | Langage (YAML, DSL propre, Python), documentation, communauté |
| Licence et pérennité | Libre au sens strict ou « source disponible » ? Qui maintient ? Dernière version ? |
| Sécurité | Où sont les secrets ? Qui s'authentifie comment ? Surface exposée |
| Traçabilité | Journal des exécutions, historique, alertes |
| Coût ressources | RAM, disque, énergie (dossier de choix : volet environnemental) |
| Dépendances externes | Internet requis à l'exécution ? Données envoyées chez un tiers (volet juridique, RGPD) ? |

## 3. Les matrices

### A. Gestion de configuration (qui applique l'état voulu sur les machines)

| Solution | Architecture | Licence et état (relevé 2026-12-11) | Pour M18 |
|---|---|---|---|
| **Ansible** (retenu) | sans agent, SSH + Python sur la cible (doc Ansible, connu ; non relue ici) ; YAML | GPL-3.0 ; dernière version 2.22.1 (2026-11-30) ; `ctrl` est en 2.22.0 | prise en main rapide, déjà éprouvé sur 4 VM |
| **Puppet** | agent sur chaque machine + serveur (modèle « pull ») ; langage propre (DSL) | dépôt Apache-2.0 mais la dernière version publiée sur `puppetlabs/puppet` est la 7.34.0 (2024-10-22) ; Perforce a réservé les binaires à des offres sous EULA (articles 2024-2025 ci-dessous) | lourd à installer (serveur + agents), licence des binaires à vérifier : **non réalisable en 60 min** |
| **OpenVox** (fork communautaire de Puppet) | idem Puppet | Apache-2.0 ; version 9.5.0 (2026-11-19) ; projet jeune (220 étoiles) | alternative libre à Puppet, mêmes contraintes d'architecture |
| **Chef** | client sur chaque machine (+ serveur, ou mode local) ; Ruby | code Apache-2.0 mais **binaires sous licence Progress avec clé de téléchargement** ; Chef Infra Server open source en fin de vie en **novembre 2026** (annonce Progress) | licence et pérennité défavorables ; Cinc = distribution communautaire libre |
| **Salt** | maître + agents (« minions ») ; **`salt-ssh` existe sans minion** (doc officielle) mais est plus lent et exige Python | Apache-2.0 ; version 3008.6 (2026-12-01) ; propriété de Broadcom, rumeur de suppressions de postes (une seule source : SDxCentral) **[à vérifier]** | possible mais plus lourd qu'Ansible pour 4 machines |
| **Scripts shell / cron** | aucun outil, SSH à la main | n/a | rapide à écrire, **pas d'idempotence**, pas de simulation (`--check`), pas d'historique : à citer comme solution de repli |
| **Puppet Bolt** | sans agent (SSH ou WinRM, doc officielle) | outil d'orchestration, pas un gestionnaire d'état complet | à mentionner comme contre-exemple « Puppet sans agent » |

### B. Interface et orchestration (qui lance, planifie, trace)

| Solution | Architecture | Licence et état | Pour M18 |
|---|---|---|---|
| **Semaphore UI** (retenu) | un conteneur, base SQLite ou PostgreSQL | MIT ; v2.20.23 (2026-11-10), **c'est notre version** | léger (un conteneur), a servi pour planifier, tracer, alerter |
| **AWX** | architecture lourde (plusieurs services) ; installation de production via l'opérateur Kubernetes ; le mode Docker Compose est signalé comme abandonné par un message du forum du projet (date et calendrier **[à vérifier]**) | Apache-2.0 ; dépôt actif (commits 2026-12-10) mais **dernière version publiée : 24.6.1 (2024-07-02)** | **non réalisable en 60 min** (Kubernetes) ; pérennité des versions à surveiller |
| **Rundeck Community** | un serveur Java | Apache-2.0 ; v6.4.0 (2026-12-09) ; version payante « Runbook Automation » par PagerDuty ; fonctions entreprise (haute disponibilité, SSO) payantes selon un site tiers **[à vérifier]** | plus généraliste qu'Ansible-centré ; moins direct pour des playbooks |
| **Ansible Automation Platform** | produit commercial de Red Hat | payant | **non réalisable** (licence) : à citer comme solution d'entreprise |
| **Ligne de commande + cron** | `ansible-playbook` lancé à la main | n/a | simple, mais pas d'interface, pas de journal centralisé, pas d'alerte |

### C. Secrets

| Solution | Principe | Licence et état | Pour M18 |
|---|---|---|---|
| **Ansible Vault** (retenu) | fichiers chiffrés dans Git, mot de passe de coffre | fait partie d'Ansible (GPL-3.0) | simple ; le mot de passe de coffre est un point faible (8 caractères, accepté pour le labo) |
| **Key Store de Semaphore** (retenu) | secrets chiffrés dans la base de Semaphore (clé d'accès `SEMAPHORE_ACCESS_KEY_ENCRYPTION`) | MIT (avec Semaphore) | évite les secrets en clair dans le dépôt |
| **SOPS** | chiffre les valeurs d'un fichier YAML (clés age, GPG ou cloud) | MPL-2.0 ; v3.13.3 (2026-07-23) | bonne alternative à Vault pour des fichiers Git |
| **HashiCorp Vault** | serveur de secrets (API, rotation, journal d'audit) | **Business Source License**, détenteur IBM (fichier `LICENSE` du dépôt) : « source disponible », pas libre au sens strict | **non réalisable en 60 min** (serveur, scellement) ; licence à discuter |
| **OpenBao** | fork libre de Vault | MPL-2.0 ; v2.7.3 (2026-11-19) | même remarque techniquement, licence libre |

### D. Alertes et supervision

| Solution | Rôle | Licence et état | Pour M18 |
|---|---|---|---|
| **Gotify** (retenu) | serveur de notifications auto-hébergé | licence MIT (fichier `LICENSE` du dépôt) ; image `gotify/server` 3.2.0 (publiée le 2026-12-04) | reste dans le labo, aucune donnée chez un tiers |
| **Telegram, Slack, e-mail** (canaux natifs de Semaphore) | alertes chez un tiers ou par SMTP | services externes | simples mais **données et jetons chez un tiers** (volet juridique, RGPD) |
| **Zabbix** | supervision complète (agents, seuils, tableaux de bord) | AGPL-3.0 | **non réalisable en 60 min** (serveur, base, agents) ; comble le manque de supervision continue |
| **Prometheus + Grafana** | métriques et graphiques | Prometheus Apache-2.0 (v3.16.0, 2026-11-05) ; Grafana AGPL-3.0 (v13.4.0, 2026-12-08) | plus lourd à monter ; à citer |
| **Uptime Kuma** | surveillance de disponibilité (ping, HTTP, TCP) simple | MIT ; v2.5.13 (2026-12-01) | **bonne piste réaliste** pour combler la supervision continue (un conteneur) |

### E. Tests

| Solution | Pour M18 |
|---|---|
| **Playbook d'assertions** (retenu : `tests.yml`, 23 identifiants) | prouvé (pannes détectées), lisible, sans dépendance |
| **Molecule, Testinfra, InSpec** | outils de test dédiés **[à vérifier : non relevés aujourd'hui]** ; à citer comme évolution |

## 4. Solutions « non réalisables » à savoir présenter

Pour chacune : ce que c'est, ce qu'elle apporterait, **pourquoi pas en 60 minutes**.

- **AWX** : interface complète, mais installation Kubernetes (ressources et temps), pérennité des versions incertaine.
- **Puppet/OpenVox, Chef** : modèle agent + serveur à installer partout, licence des binaires pour Puppet et Chef.
- **HashiCorp Vault / OpenBao** : serveur de secrets, nécessite scellement, politiques, sauvegarde.
- **Zabbix** : supervision complète, mais serveur, base de données et agents à déployer.
- **Journal centralisé** (limite 1 de `JOURNAUX.md`) : syslog ou Loki, hors de la durée d'une épreuve.

## 5. Ce que ces recherches changent pour M18

- Choix confirmé par les faits : Ansible (sans agent, SSH, GPL) + Semaphore (MIT, version à jour, un conteneur) tient dans 60 minutes, contrairement à AWX ou à un serveur Puppet.
- **Écart à combler** avec une solution réaliste : un contrôle de disponibilité continu (par exemple Uptime Kuma, un conteneur) répondrait à la « supervision continue » du barème. Non installé : à décider.
- À surveiller : `ctrl` est en Ansible 2.22.0 alors que 2.22.1 existe (2026-11-30) ; non mis à jour volontairement (versions épinglées).

## 6. Sources

- Ansible, Semaphore, Salt, OpenVox, Puppet, Chef, Rundeck, AWX, Vault, OpenBao, SOPS, Zabbix, Prometheus, Grafana, Uptime Kuma : API GitHub (`repos/<proprietaire>/<projet>` et `releases/latest`), consultée le 2026-12-11.
- Licence de Vault : fichier `LICENSE` de https://github.com/hashicorp/vault
- Puppet et OpenVox : https://www.devclass.com/development/2024/12/18/community-plans-to-fork-puppet-unhappy-with-perforce-changes-to-open-source-project/1628823 ; https://voxpupuli.org/blog/2025/05/19/perforce-eula/ ; https://thenewstack.io/openvox-the-community-driven-fork-of-puppet-has-arrived/
- Chef (licence des binaires, fin de vie de l'Infra Server) : https://docs.chef.io/license ; https://www.chef.io/blog/chef-infra-server-transitions-to-chef-360-platform
- Salt SSH : https://github.com/saltstack/salt/blob/master/doc/topics/ssh/index.rst ; Broadcom et effectifs : https://www.sdxcentral.com/news/vmware-layoffs-hit-open-source-division-report/ (source unique, non recoupée)
- Puppet Bolt : https://help.puppet.com/bolt/current/Default.htm
- AWX, abandon de Docker Compose : https://forum.ansible.com/t/upcoming-changes-to-the-awx-project/34200 (lu seulement à travers un résumé de recherche, non ouvert)
- Rundeck : https://docs.rundeck.com/docs/administration/license.html
- Alertes Semaphore et Gotify : documentation officielle consultée le 2026-12-11 (voir `JOURNAUX.md`).

## 7. Limites de ce relevé

Aucun prix, aucune mesure de ressources et aucun test d'installation des solutions non retenues n'ont été faits. Les architectures d'Ansible, de Puppet, de Chef et de Salt sont décrites d'après les documentations officielles ou des connaissances générales, sauf Salt SSH et Bolt (vérifiés). Les points marqués **[à vérifier]** doivent être confirmés avant l'oral.

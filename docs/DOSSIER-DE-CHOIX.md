# M18 : dossier de choix

> Rédigé le 2026-12-11. Il répond au bloc « Concevoir » de la grille (contexte juridique, choix argumentés, préoccupations éthiques et environnementales, limites de responsabilité, qualité et disponibilité).
> Règle : un fait vérifié porte sa source ; une mesure dit ce qu'elle mesure et ce qu'elle ne mesure pas ; ce qui est supposé est écrit « supposé ». Le projet est un **labo d'école** : sans utilisateurs réels, les volets juridique et éthique sont traités **comme si le système était déployé chez un client**, et le texte le précise.

## 1. Le besoin et le contexte

Quatre serveurs Debian (trois web, une base) doivent être **configurés de façon identique et prouvable**, sans intervention manuelle machine par machine : socle de sécurité (SSH, pare-feu, mises à jour), services applicatifs, secrets protégés, traces des changements, alertes, retour arrière.

Contexte réel : un Proxmox de formation (`pmx2`), un contrôleur `ctrl`, quatre nœuds, un dépôt git public. Utilisateurs : l'administrateur (moi). Contexte transposé pour l'analyse : une petite structure (quelques dizaines de postes) qui change de prestataire informatique et veut des serveurs reproductibles et auditables.

## 2. Spécifications retenues

| N° | Exigence | Mesure d'acceptation (test) |
|---|---|---|
| S1 | État voulu écrit dans un dépôt versionné, appliqué sans action manuelle sur les nœuds | `site.yml` rejoué : `changed=0` |
| S2 | Aucun mot de passe SSH, pas de root, accès par clé seule, durcissement documenté | T01 à T07 |
| S3 | Seuls les ports décrits sont ouverts (liste fermée) | T10 à T13 |
| S4 | Mises à jour de sécurité automatiques | T20 à T22 |
| S5 | Services web actifs au démarrage et servis à travers le pare-feu | T30 à T33 |
| S6 | Secrets hors de Git en clair (Vault, Key Store) | T40, revue du dépôt |
| S7 | Dérive détectable avant correction (simulation) | tâches #10 à #12 |
| S8 | Ajout et reconstruction d'un nœud reproductibles | #13 à #19 |
| S9 | Sauvegarde du contrôleur et restauration prouvée | `vzdump` + restauration en VM séparée |
| S10 | Alerte à chaque tâche, succès et échec | Gotify (#35 à #38) |
| S11 | Contrainte : logiciels libres, auto-hébergés, aucune donnée chez un tiers | choix du §3 |

Ces exigences sont les mêmes que celles de `TESTS.md` et de `RAPPORT-TESTS.md`, qui en donnent les résultats.

## 3. Choix et alternatives

Détail des matrices et des sources : `RECHERCHE-SOLUTIONS.md`. Ici, la décision et sa justification.

| Fonction | Choix | Alternatives étudiées | Pourquoi |
|---|---|---|---|
| Configuration | **Ansible** | Puppet, Chef, Salt, scripts shell | Sans agent (SSH et Python suffisent), YAML lisible, mêmes outils sur 4 nœuds sans serveur central supplémentaire. Les scripts n'offrent ni idempotence ni simulation |
| Interface | **Semaphore UI** | AWX, Rundeck, ligne de commande | Un conteneur, licence MIT, version à jour ; AWX n'a plus de version publiée depuis 2024-07-02 et son installation passe par Kubernetes |
| Secrets | **Ansible Vault** et Key Store de Semaphore | SOPS, HashiCorp Vault, OpenBao | Aucun serveur de plus à exploiter ; Vault de HashiCorp est « source disponible » (licence BSL), pas libre |
| Alertes | **Gotify** auto-hébergé | Telegram, Slack, e-mail | Les messages restent dans le labo, jeton et contenus chez aucun tiers |
| Tests | **Playbook d'assertions** | Molecule, Testinfra, InSpec | Aucune dépendance, un test = un identifiant, déjà éprouvé par des pannes |

**Solutions non réalisables ici, et pourquoi** : AWX (ressources et Kubernetes), Puppet/OpenVox (serveur et agents, licence des binaires Puppet), HashiCorp Vault (scellement, politiques, licence), Zabbix (serveur, base, agents), journal centralisé (syslog ou Loki). Elles seraient justifiées au-delà d'une dizaine de machines ou avec un besoin d'audit centralisé.

## 4. Contexte juridique

### 4.1 Données personnelles (RGPD)

- Le système ne stocke pas de données métier. Il **produit des journaux** qui contiennent des **adresses IP** et des **noms de comptes** (connexions SSH, blocages du pare-feu, historique des tâches Semaphore). Pour la CNIL, l'adresse IP est une donnée personnelle ([CNIL, adresse IP](https://www.cnil.fr/fr/ladresse-ip-est-une-donnee-caractere-personnel-pour-lensemble-des-cnil-europeennes)).
- **Conservation** : la CNIL recommande de conserver les journaux de traçabilité **de six mois à un an** en général, plus longtemps seulement avec une justification documentée ([recommandation sur la journalisation, 2021](https://www.cnil.fr/fr/la-cnil-publie-une-recommandation-relative-aux-mesures-de-journalisation)). **Ici aucune durée n'est fixée** (voir `JOURNAUX.md`) : c'est un écart à corriger avant tout usage réel.
- **Sécurité du traitement** (article 32 du RGPD) : les mesures retenues y répondent en partie (clé seule, pare-feu, mises à jour, secrets chiffrés, traçabilité des changements). Il manque un journal centralisé et un contrôle d'accès différencié (un seul compte administrateur).
- **Minimisation** : seul ce qui sert à la sécurité est journalisé ; je n'ai pas ajouté de collecte supplémentaire.
- **Transferts** : les alertes ne quittent pas le réseau du labo. Un canal tiers (Telegram, Slack) aurait envoyé des noms de machines et des résultats d'exécution chez un prestataire ; non retenu.

### 4.2 Licences

| Logiciel | Licence | Conséquence pour M18 |
|---|---|---|
| Ansible | GPL-3.0 | Usage interne : aucune obligation de redistribution. Si je livrais une version modifiée d'Ansible, il faudrait publier le code |
| Semaphore UI, Gotify | MIT | Usage libre, mention de la licence à conserver |
| `devsec.hardening` | Apache-2.0 | Usage libre, avec mention de la licence |
| Debian 13 | licences libres (DFSG) | sans objet |
| Alternatives écartées | HashiCorp Vault : BSL ; Zabbix, Grafana : AGPL-3.0 | BSL limite certains usages concurrents ; AGPL impose le partage du code modifié si le service est offert à des tiers |

Mon propre dépôt n'a **pas de fichier de licence** : par défaut, personne n'a le droit de le réutiliser. À décider (voir §10).

### 4.3 Accès aux systèmes et périmètre

L'accès ou le maintien frauduleux dans un système de traitement automatisé de données est puni de **trois ans d'emprisonnement et 100 000 € d'amende** ([article 323-1 du code pénal, Légifrance](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000047052655)), cinq ans et 150 000 € si des données sont modifiées ou le fonctionnement altéré. Conséquences pratiques retenues :
- M18 **ne gère que ses propres machines** ; le routeur, le switch et les hôtes partagés du groupe ne sont jamais touchés sans accord explicite ;
- chaque action sur un équipement est journalisée (journal du projet, suivi de l'infrastructure) ;
- les secrets d'un autre projet ne sont pas recopiés dans M18.

### 4.4 Limites de responsabilité

- L'outil **applique ce qui est écrit** : une erreur dans le dépôt se propage à tous les nœuds. D'où la simulation avant application, la relecture du `git diff`, et les tests après.
- Aucun engagement de disponibilité n'est pris : un seul hyperviseur, un seul contrôleur (voir §7).
- Un prestataire qui reprendrait ce système doit pouvoir le **rejouer seul** : c'est la raison d'être du dépôt, des fiches et des rapports.

## 5. Volet éthique

- **Transparence et traçabilité** : tout changement passe par git (qui, quand, pourquoi) et par une tâche Semaphore ; rien n'est modifié « à la main » sans trace. Les pannes provoquées sont déclarées comme telles dans les rapports.
- **Honnêteté des preuves** : les rapports distinguent ce qui a été vu de ce qui est supposé (20 tests sur 23 n'ont jamais été vus au rouge ; la cause de l'intermittence de Galaxy n'est pas établie).
- **Surveillance** : les journaux enregistrent l'activité des administrateurs. Dans une vraie structure, il faut en informer les personnes concernées, limiter l'accès aux journaux et en fixer la durée (§4.1).
- **Dépendance et souveraineté** : outils libres et auto-hébergés ; aucune donnée chez un éditeur ; mais une dépendance résiduelle à Galaxy (collections Ansible) à la recréation du conteneur Semaphore.
- **Sécurité par défaut** : accès par clé seule, aucun service exposé hors du contrôleur, secrets chiffrés. Le mot de passe du coffre du labo est court (8 caractères) : choix assumé et documenté pour un environnement détruit après la présentation, **inacceptable en production**.

## 6. Volet environnemental et durabilité

Ce qui a été **mesuré** (2026-12-11, lecture seule) :

| Mesure | Résultat | Ce que ça mesure, et pas |
|---|---|---|
| Puissance du processeur de `pmx2` | environ **16,1 W** sur 20 secondes (compteur RAPL « package-0 ») | Le processeur seul, pour **toute** la machine (7 VM et 6 CT actifs, dont ceux d'autres projets). Ni l'alimentation, ni les disques, ni la part de M18 : **non mesurées** |
| RAM utilisée par un nœud | environ **240 Mo sur 967 Mo** | Un instant donné ; charge presque nulle (load 0,00 à 0,08) |
| Disque d'un nœud | environ **940 Mo sur 9,7 Go** (10 %) | un instant donné |
| Contrôleur | Semaphore 55 Mo, Gotify 14 Mo | Mémoire des conteneurs, processeur à 0,07 % et 0 % |
| Mémoire allouée à M18 | 6 Go (contrôleur 2 Go, 4 nœuds à 1 Go) sur 13 Go alloués aux VM actives | Allocation, pas consommation |

Lecture honnête :
- **Réemploi** : tout tourne sur un matériel déjà présent (pas d'achat), en machines virtuelles mutualisées plutôt qu'en serveurs physiques dédiés.
- **Sobriété** : les services de M18 sont légers. Les **nœuds sont surdimensionnés** : environ 240 Mo utilisés pour 1 Go alloués ; 512 Mo suffiraient probablement (supposé, non testé).
- **Automatisation nocturne** : deux tâches de quelques dizaines de secondes (simulation de 23 s mesurée à la tâche #7) ; l'effet énergétique est négligeable, non chiffré.
- **Durabilité logicielle** : Debian 13 reçoit le support complet jusqu'au **9 août 2028** et le support long terme jusqu'au **30 juin 2030** ([Debian, version « trixie »](https://www.debian.org/releases/trixie/)) ; les versions des collections et de Semaphore sont **épinglées** pour que le système se rejoue à l'identique.
- **Stockage** : l'archive de sauvegarde du contrôleur pèse 1,43 Go ; les snapshots Proxmox occupent le pool commun (45,9 % utilisé). Les archives et snapshots de répétition sont à supprimer après la présentation.
- **Fin de vie** : le labo est détruit après la présentation ; le dépôt, lui, reste.
- **Non évalué** : l'empreinte de fabrication du matériel, l'impact des services tiers (GitHub, Galaxy).

## 7. Qualité de service et disponibilité

| Aspect | Ce qui existe | Preuve | Écart |
|---|---|---|---|
| Sauvegarde | `vzdump` du contrôleur, copie sur le PC, somme SHA-256 identique | restauration en VM séparée, base Semaphore intègre | manuelle, pas planifiée ; nœuds non sauvegardés (reconstruits par Ansible) |
| Journalisation | journald persistant, SSH en `VERBOSE`, journal du pare-feu | `JOURNAUX.md` | pas de centralisation, pas de durée fixée |
| Alertes | message Gotify à chaque tâche (succès et échec) ; simulation à 04:00 et tests à 04:10 (heure de Paris en hiver) | #35 à #38 ; simulation de nuit vue verte (#28 à #34) | première nuit des tests non constatée ; rien ne surveille `ctrl` ni Gotify lui-même ; deux niveaux seulement |
| Mode dégradé | si Semaphore tombe : mêmes playbooks en ligne de commande depuis `ctrl` ; les nœuds restent configurés même sans contrôleur | architecture sans agent | si `ctrl` est perdu, restauration depuis la sauvegarde |
| Reprise | retour arrière par snapshot et reconstruction par Semaphore ; restauration de `ctrl` | #17 à #19 ; test de restauration | reprise vérifiée une seule fois, pas périodiquement |
| Redémarrage | démarrage automatique des machines | constaté lors du redémarrage de `pmx2` le 2026-12-04 | cause de ce redémarrage non établie |

## 8. Risques

| Risque | Gravité | Mesure en place | Risque résiduel |
|---|---|---|---|
| Perte de `ctrl` (point unique) | haute | sauvegarde testée, dépôt sur GitHub | restauration manuelle ; clé du coffre dans la sauvegarde |
| Mot de passe du coffre faible | haute en production | choix assumé pour le labo | à remplacer par une phrase de passe longue |
| Dérive que la simulation ne voit pas (règle de pare-feu en trop) | moyenne | test T13 à liste fermée | rôle additif ; correction manuelle |
| Panne de Galaxy après recréation du conteneur | faible | relancer la tâche | cause non expliquée ; une copie locale des collections supprimerait la dépendance |
| Mise à jour automatique qui casse un service | moyenne | tests de non-régression nocturnes | détection a posteriori |
| Hyperviseur unique, redémarrages imprévus déjà vus | moyenne | démarrage automatique, snapshots | pas de haute disponibilité |
| Absence de supervision continue | moyenne | alertes de tâches | un serveur éteint entre deux tâches passe inaperçu (piste : un contrôle de disponibilité simple) |

## 9. Maquette et recette

La maquette est l'infrastructure réelle du labo. Les tests d'acceptation sont ceux de `TESTS.md` ; les résultats datés, les pannes provoquées et les limites sont dans `RAPPORT-TESTS.md`. Le schéma d'architecture est dans les fiches papier (fiches 1 et 2) et dans la maquette 3D.

## 10. Décisions ouvertes (à trancher par Luca)

1. **Licence du dépôt** : en choisir une (par exemple MIT) ou assumer « tous droits réservés ».
2. **Durée de conservation des journaux** : fixer une durée (la recommandation CNIL est de six mois à un an) et l'appliquer, ou la déclarer comme hors périmètre du labo.
3. **Usage d'outils d'IA pendant la réalisation** : à déclarer ou non selon les règles de l'épreuve (non tranché ; ce dossier ne le mentionne pas).
4. **Supervision continue** : installer un contrôle de disponibilité simple, ou la garder comme limite déclarée.
5. **Dimensionnement des nœuds** : réduire la mémoire à 512 Mo (à tester) ou conserver 1 Go.

## 11. Sources et limites

- [CNIL, adresse IP donnée personnelle](https://www.cnil.fr/fr/ladresse-ip-est-une-donnee-caractere-personnel-pour-lensemble-des-cnil-europeennes), consultée le 2026-12-11.
- [CNIL, recommandation relative à la journalisation](https://www.cnil.fr/fr/la-cnil-publie-une-recommandation-relative-aux-mesures-de-journalisation) et sa [fiche « Tracer les opérations »](https://cnil.fr/fr/securite-tracer-les-operations), consultées par résumé de recherche (**texte officiel non relu ici**).
- [Légifrance, article 323-1 du code pénal](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000047052655), peines lues par résumé de recherche (**à relire sur le site avant l'oral**).
- [Debian, version « trixie »](https://www.debian.org/releases/trixie/), dates de support.
- Licences et versions : API GitHub du 2026-12-11 (voir `RECHERCHE-SOLUTIONS.md`).
- Mesures : `free`, `df`, `docker stats`, compteur `intel-rapl` de `pmx2`, le 2026-12-11, une seule prise de mesure.

Limites : aucun texte juridique n'a été relu en entier ; la mesure d'énergie est instantanée, partielle et ne sépare pas M18 du reste de l'hôte ; l'annexe II.E du référentiel (environnement technologique) n'a pas été vue.

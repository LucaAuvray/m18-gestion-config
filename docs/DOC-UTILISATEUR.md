# M18 : guide de l'utilisateur

> Rédigé le 2026-12-11. Public : la personne qui **exploite** les serveurs au quotidien (pas besoin de connaître Ansible). Pour l'installation et les détails techniques : `DOC-TECHNIQUE.md`.
> Les libellés de l'interface sont ceux de Semaphore v2.20.23, en anglais ; les noms de modèles sont ceux du projet. Aucun mot de passe ni adresse dans ce guide : demandez-les à l'administrateur.

## 1. À quoi sert le système

Il garde **quatre serveurs** (`web-01`, `web-02`, `web-03`, `db-01`) dans l'état décrit dans un dépôt. Vous pouvez, depuis une page web :
- **simuler** un changement pour voir ce qui changerait, sans rien toucher ;
- **appliquer** la configuration ;
- **vérifier** que tout est conforme (23 tests) ;
- être **prévenu** dans Gotify (page web, accessible par tunnel) quand une tâche réussit ou échoue.

Chaque nuit, une simulation (04:00) et les tests (04:10), heure de Paris en hiver, tournent sans vous.

## 2. Se connecter

Les pages ne sont pas exposées sur le réseau : on y accède par un **tunnel SSH** ouvert depuis votre poste.

1. Ouvrir le tunnel (une commande, à laisser tourner) :
   ```
   ssh -N -J <hôte-de-rebond> -L 127.0.0.1:3000:127.0.0.1:3000 ansible@<adresse-de-ctrl>
   ```
2. Ouvrir `http://127.0.0.1:3000` dans le navigateur : page de connexion de Semaphore.
3. Pour les notifications, un second tunnel : même commande avec le port `8080` à la place de `3000`, puis `http://127.0.0.1:8080` (Gotify).

> Si le port 3000 est déjà pris sur votre poste par un autre programme, choisissez un autre port local, par exemple `-L 127.0.0.1:3100:127.0.0.1:3000`, et ouvrez `http://127.0.0.1:3100`.

## 3. Les quatre actions de Semaphore

Menu de gauche, **Task Templates** : quatre modèles. Le bouton de lancement du modèle démarre une tâche.

| Modèle | Ce qu'il fait | Modifie les serveurs ? |
|---|---|---|
| **Simulation (check + diff)** | montre ce qui changerait | **non** |
| **Appliquer le socle** | applique SSH durci, pare-feu, mises à jour automatiques | oui |
| **Serveurs web (nginx)** | installe nginx et la page d'accueil des 3 serveurs web | oui |
| **Tests (lecture seule)** | vérifie les 23 contrôles, ne change rien | **non** |

Les cases **Dry Run** et **Diff** de la fenêtre de lancement permettent de simuler un modèle qui applique. En cas de doute, **cochez Dry Run**.

## 4. Lire un résultat

Une tâche est **verte** (`success`) ou **rouge** (`error`). Ouvrez-la : la dernière partie, **PLAY RECAP**, résume chaque serveur.

```
db-01    : ok=45  changed=0  unreachable=0  failed=0  ...   (extrait : d'autres compteurs suivent)
```

| Valeur | Sens |
|---|---|
| `ok` | tâches réussies |
| `changed` | tâches qui ont **modifié** quelque chose (en simulation : qui **modifieraient**) |
| `unreachable` | serveur injoignable (réseau, SSH) |
| `failed` | tâches en échec |

**Cas normal** : `failed=0`, et `changed=0` quand tout est déjà conforme. Un `changed` supérieur à zéro en simulation signale une **dérive** : lisez le détail (`-` ligne retirée, `+` ligne ajoutée).

**Un test en échec** donne un message lisible, par exemple : `T13 ECHEC : ports ouverts ['22', '80', '8080'], attendus ['22', '80']`. Le tableau de tous les tests est dans `TESTS.md` du dépôt.

## 5. Que faire quand une alerte arrive

Une notification Gotify arrive à **chaque** tâche : succès ou échec. Seule l'**erreur** demande une action.

| Alerte | Action |
|---|---|
| Succès | rien à faire |
| Erreur d'une simulation ou des tests | ouvrir la tâche, lire le test ou le serveur en échec (§4), puis voir le tableau ci-dessous |
| Erreur « Connection reset by peer » vers Galaxy | problème de réseau passager : **relancer** la tâche |
| Aucune alerte la nuit | vérifier que Semaphore répond ; si la page de connexion ne s'affiche pas, prévenir l'administrateur |

| Test ou symptôme | Cause probable | Que faire |
|---|---|---|
| T13 (port en trop) | quelqu'un a ouvert un port à la main | prévenir l'administrateur : le retrait se fait en ligne de commande |
| T30 (nginx arrêté) | le service web est tombé | lancer **Serveurs web (nginx)**, puis **Tests** |
| Simulation avec `changed` | un fichier a été modifié à la main | lire le `diff`, puis lancer le modèle qui applique, puis **Tests** |
| Un serveur `unreachable` | serveur éteint, réseau ou SSH | vérifier que la machine est démarrée ; sinon prévenir l'administrateur |

## 6. Faire une modification (réservé aux personnes autorisées)

L'ordre est toujours le même :

1. **Simulation** : lire ce qui changerait.
2. Si c'est conforme à l'attente, enregistrer la modification dans le dépôt (git, avec un message clair).
3. **Appliquer le socle** ou **Serveurs web (nginx)**.
4. **Tests** : tout doit être vert.
5. **Simulation** : doit afficher `changed=0`.

Ne modifiez **jamais** un serveur à la main : le système le défait à la prochaine application, et le test de la dérive le signale.

## 7. Ajouter un serveur

Procédure détaillée dans `DOC-TECHNIQUE.md` (§6) et dans les fiches papier. En résumé : créer la machine, l'ajouter à la liste des serveurs du dépôt, relever son empreinte SSH, puis lancer **Simulation**, **Appliquer le socle**, **Serveurs web**, **Tests**. Sur une machine neuve, la première simulation signale un échec sur le pare-feu : c'est **normal**.

## 8. À ne pas faire

- Ne pas modifier un serveur à la main.
- Ne pas copier un mot de passe, une clé ou le contenu de `.env` ailleurs que dans le coffre prévu.
- Ne pas restaurer une sauvegarde en gardant l'original allumé (même adresse réseau).
- Ne pas toucher au routeur, au commutateur ni aux autres machines du réseau : ils ne sont pas gérés par ce système.

## 9. En cas de problème

1. Relevez le **nom de la tâche**, son **numéro** (`#38`, par exemple) et le **message** affiché.
2. Consultez la table de dépannage de `DOC-TECHNIQUE.md` (§8).
3. Si le problème persiste, prévenez l'administrateur avec ces trois informations.

Limites à connaître : aucune supervision continue (un serveur éteint entre deux tâches passe inaperçu jusqu'à la prochaine) ; un seul contrôleur ; sauvegarde manuelle.

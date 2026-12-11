# 📝 Rendu de l'équipe

> Chaque section est rédigée par le(s) titulaire(s) du rôle, **dans une PR relue par un autre
> membre**. Réponses courtes et précises : 3 à 6 lignes, avec une commande ou un extrait de
> code quand c'est utile. Le post-mortem est rédigé ensemble.

**Équipe** : … · **Dépôt** : … · **Release** : `v1.0.0`

---

## 1. Rôle API — @yannrkt

**Q1.** Pourquoi `POST /upload` renvoie-t-il `202 Accepted` et pas `200 OK` ? Que doit faire le client ensuite ?

> Le traitement du fichier est asynchrone. Le code HTTP 202 indique que
> la demande est acceptee, mais que le traitement n'est pas termine.
> Le client recupere le job_id et interroge GET /status/<job_id>
> jusqu'a obtenir le statut final DONE ou FAILED.

**Q2.** Dans quel ordre l'API écrit-elle dans S3, DynamoDB et SQS ? Que se passerait-il si on envoyait le message SQS **avant** d'écrire `PENDING` ?

> L'API stocke le fichier dans S3, cree une entree PENDING dans
> DynamoDB, puis publie le message dans SQS.
> Si le message etait publie avant PENDING, le worker pourrait traiter
> le fichier avant la creation de son statut. L'API pourrait ensuite
> ecraser le resultat DONE par PENDING : c'est une condition de concurrence.

**Q3.** Comment l'API obtient-elle ses identifiants AWS en compose, puis en Swarm ? Pourquoi garder un « repli » sur les variables d'environnement ?

> En Compose, les identifiants AWS sont fournis par les variables
> d'environnement. En Swarm, l'API privilegie la lecture des fichiers
> secrets dans /run/secrets. Le repli sur les variables d'environnement
> permet de conserver la compatibilite avec Compose et les tests locaux,
> sans inscrire les identifiants directement dans le code.

**Q4.** Comparez `docker history` de votre image avant / après le multi-stage. Qu'est-ce qui a disparu de l'image finale, et pourquoi la taille ne baisse-t-elle pas autant qu'espéré ?

> Le build multi-stage elimine de l'image finale les outils de compilation,
> les paquets de developpement de l'image complete et le cache pip.
> La taille du contenu passe de 463 Mo a 68,7 Mo, soit -85,2 %.
> L'image conserve Python et les dependances necessaires, notamment boto3
> et botocore. Le script d'evaluation mesure une taille de 195 Mo.

## 2. Rôle Worker — @Juliuscix

**Q1.** Que se passe-t-il si le worker plante **entre** `receive_message` et `delete_message` ? Le fichier est-il perdu ? Peut-il être traité deux fois ?

> Rien n'est perdu : le fichier reste dans S3 et le message reste dans SQS, simplement invisible pendant le *visibility timeout*. À l'expiration, SQS le relivre à un worker. Il peut donc être traité **deux fois** (livraison « au moins une fois »). Ce n'est pas grave ici car le traitement est **idempotent** : même fichier ⇒ mêmes stats et même SHA-256, et `put_item` sur le même `job_id` écrase simplement l'item.

**Q2.** Quelle différence faites-vous entre une erreur « définitive » (→ `FAILED`) et une erreur « passagère » (→ retry puis DLQ) ? Donnez un exemple de chaque.

> Une erreur **définitive** ne se corrigera pas en réessayant : on écrit `status=FAILED` avec `error` et on supprime le message. Exemple : fichier absent de S3 (`NoSuchKey` ⇒ `PermanentError`). Une erreur **passagère** ou inconnue peut réussir plus tard : on remet la visibilité à 0 pour un nouvel essai, et après `maxReceiveCount=3` réceptions SQS l'envoie en DLQ. Exemple : Floci/DynamoDB momentanément injoignable, ou message JSON illisible (mis de côté en DLQ pour examen). Dans tous les cas le worker ne plante pas (`try/except` dans `handle()`).

**Q3.** Pourquoi un long polling (`WaitTimeSeconds=10`) plutôt qu'une boucle `receive_message` + `sleep(1)` ?

> Avec le long polling, SQS garde la requête ouverte jusqu'à 10 s et répond **dès qu'un message arrive** : latence quasi nulle, et beaucoup moins d'appels à vide (1 appel / 10 s au lieu de 1 / s quand la queue est vide, donc moins de CPU, de réseau et, sur un vrai AWS, de facturation). La boucle `sleep(1)` ajoute jusqu'à 1 s de latence et martèle l'API pour rien. Avec un `WaitTimeSeconds` de 10 s, l'arrêt sur `SIGTERM` reste sous 15 s.

**Q4.** Avec 2 replicas du worker en Swarm, comment SQS évite-t-il qu'un même message soit traité par les deux en même temps ? Montrez-le avec une requête PromQL.

> Quand un replica reçoit un message, SQS le rend **invisible** aux autres consommateurs pendant le *visibility timeout* : l'autre replica reçoit donc d'autres messages. Les jobs se répartissent entre les replicas, et la somme correspond au nombre d'uploads :
>
> ```promql
> sum by (instance) (rate(jobs_processed_total[1m]))
> ```
>
> Sous `./scripts/load.sh 200 8`, on voit deux courbes (une par replica `tasks.worker`), et `sum(increase(jobs_processed_total[5m]))` ≈ `sum(increase(uploads_total[5m]))` : aucun job n'est compté en double.

## 3. Rôle Plateforme — @…

**Q1.** Pourquoi le worker n'est-il **pas** sur le réseau `front` ? Quel risque concret cela évite-t-il ?

> …

**Q2.** Named volume ou bind mount : lequel avez-vous utilisé pour quoi, et pourquoi ?

> …

**Q3.** Pourquoi `docker stack deploy` a-t-il besoin d'une registry, alors que `docker compose` non ?

> …

**Q4.** Les Docker secrets n'existent qu'en mode Swarm. Où se trouve le secret dans le conteneur, et en quoi est-ce mieux qu'une variable d'environnement ?

> …

## 4. Rôle CI & Ops — @…

**Q1.** Pourquoi scanner l'image **avant** de la pousser sur GHCR, et pas après ?

> …

**Q2.** Pourquoi la protection de `main` exige-t-elle le job `ci-ok` plutôt que directement `e2e` ? (Indice : que vaut un job *sauté* pour GitHub ?)

> …

**Q3.** Pourquoi Prometheus utilise-t-il `tasks.api` en Swarm et pas `api` ?

> …

**Q4.** Collez une capture (ou la requête PromQL) du panel Grafana le plus utile pendant `./scripts/load.sh`, et expliquez ce qu'il montre.

> …

## 5. Questions d'équipe

**E1.** Décrivez le rolling update de l'API (version affichée par `/healthz` avant/après) et le rollback sur l'image cassée : commandes, durée, y a-t-il eu une coupure ?

> …

**E2.** Quelle modification du contrat (`docs/CONTRAT.md`) avez-vous dû négocier entre rôles ? Lien vers l'issue ou la PR.

> …

**E3.** Quelle review vous a fait trouver un vrai problème ? Lien vers le commentaire.

> …

**E4.** Si vous deviez passer de 1 à 3 nœuds Swarm, que faudrait-il changer (registry, volumes, Floci…) ?

> …

## 6. Post-mortem d'incident (séquence 4)

| | |
|---|---|
| Issue | #… |
| PR de correction | #… |
| Détecté à / résolu à | … / … |

**Résumé** (2 lignes, compréhensible par un non-technicien) :

> …

**Chronologie** :

| Heure | Événement |
|---|---|
| | |

**Cause racine** (les « 5 pourquoi ») :

> …

**Ce qui a bien marché / ce qui a mal marché** :

> …

**Actions pour que ça ne se reproduise pas** (avec un responsable chacune) :

- [ ] …

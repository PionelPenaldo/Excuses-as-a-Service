# REPONSES.md : Exercice 01, Containerize Excuses-as-a-Service

## 1. Couches et cache

Chaque instruction du Dockerfile produit une couche, et Docker met chaque couche en cache tant que ses entrées n'ont pas changé. Dès qu'une couche est invalidée, toutes les couches suivantes sont reconstruites.

- **Changent rarement (donc en cache)** : `FROM node:24-alpine`, `WORKDIR /app`, `COPY package*.json ./` et `RUN npm ci` (les dépendances ne changent que quand on modifie `package.json` / `package-lock.json`).
- **Changent à chaque commit** : `COPY . .` (le code source) et `RUN npm run build` (qui dépend du code). `CMD` et `EXPOSE` ne changent presque jamais, mais ils viennent après ces couches.

On copie `package*.json` avant `COPY . .` pour que la couche `npm ci` reste en cache quand seul le code change. Sans cela, `COPY . .` invaliderait le cache, et `npm ci` serait rejoué à chaque build (environ 12 s sur l'appli, bien plus sur un gros projet).

## 2. `.dockerignore`

Il exclut des fichiers du **contexte de build** (le dossier envoyé au démon Docker). Si je le supprimais, `COPY . .` copierait tout dans l'image :

- `node_modules` : build plus lent et image plus lourde (573 Mo contre 396 Mo dans le cours), avec le risque d'embarquer des modules installés pour un autre système que celui de l'image ;
- `dist` : un ancien build local pourrait se retrouver dans l'image ;
- `.git` : tout l'historique du dépôt serait envoyé ;
- `.env` : **les secrets** (mots de passe, jetons) partiraient dans l'image, donc potentiellement publiés avec elle sur GHCR ;
- `coverage` et autres fichiers inutiles.

Le résultat serait un build plus lent, une image plus grosse et plus sale, et un risque de fuite de secrets.

## 3. Image vs conteneur

- Une **image** est un modèle en lecture seule qui décrit tout ce qu'il faut pour exécuter le programme (système, runtime, dépendances, code). Elle ne change jamais une fois construite.
- Un **conteneur** est une instance en cours d'exécution de cette image : un processus isolé, avec son propre système de fichiers et son propre réseau.

Comme un moule à tarte : on peut en tirer autant de conteneurs qu'on veut depuis une seule image `excuses`, et les jeter sans abîmer l'image.

Un conteneur arrêté n'est pas supprimé : il reste (visible avec `docker ps -a`) et peut être relancé avec `docker start` ou détruit avec `docker rm`. Avec l'option `--rm`, il est supprimé automatiquement à l'arrêt. L'image se supprime à part, avec `docker rmi`.

## 4. `npm ci` vs `npm install`

On utilise `npm ci` dans le Dockerfile parce qu'il installe **exactement** les versions figées dans `package-lock.json`, ce qui rend le build reproductible. Si `package.json` et le lockfile ne sont pas synchronisés, il refuse d'installer au lieu de corriger silencieusement. `npm install`, lui, peut modifier le lockfile et installer des versions différentes selon les machines ou les dates.

`package.json` ne contient que des plages de versions (par exemple `^10.0.0`) : deux installations à des dates différentes peuvent donner des versions différentes, y compris des dépendances indirectes. `package-lock.json` garantit les versions exactes de **toutes** les dépendances, directes et transitives. C'est l'équivalent d'un `deno.lock`.

## 5. La taille

Une image de 400 Mo est un problème en production parce que :

- chaque `docker push` vers GHCR envoie davantage de données (même si seules les nouvelles couches sont transférées) ;
- Render doit télécharger l'image à chaque déploiement : plus elle est grosse, plus le démarrage est lent, ce qui retarde les mises en ligne et les retours arrière, surtout sur une instance gratuite qui se réveille à froid ;
- le stockage et la bande passante coûtent plus cher ;
- la surface d'attaque augmente : l'image embarque des outils inutiles en production (compilateur TypeScript, devDependencies comme Jest ou ESLint, cache npm) qui peuvent contenir des failles.

Le build multi-étapes règle ce problème : l'image finale ne garde que les dépendances de production et le code compilé (`dist/`), avec environ 269 Mo au lieu de 396 Mo dans le cours.

## 6. `localhost`

Dans un conteneur, `localhost` désigne **le conteneur lui-même**, pas la machine hôte ni un autre conteneur. En local (hors Docker), Postgres tourne sur ma machine, donc `localhost:5432` fonctionne. Dans le conteneur de l'appli, il n'y a pas de Postgres sur `localhost`, d'où l'erreur `ECONNREFUSED` visible dans `docker logs excuses`.

Il faut utiliser à la place **le nom du conteneur de la base sur le réseau Docker**, ici `db`, avec les deux conteneurs sur `excuses-net` : `DATABASE_URL=postgres://postgres:<mdp>@db:5432/excuses`. Le DNS interne de Docker résout le nom `db` vers l'adresse du conteneur.

---

## Questions de prédiction (à garder pour l'oral)

- **A1, pourquoi `package-lock.json` plutôt que `package.json` seul ?** Parce que le lockfile fige les versions exactes de toutes les dépendances, ce qui rend l'installation reproductible.
- **A2, comment un second conteneur joint `db` sans port publié ?** Les deux conteneurs sont sur le même réseau Docker (`excuses-net`) et le DNS de Docker résout le nom `db`. Le `-p` ne sert qu'à joindre le conteneur depuis la machine hôte. `select 1` répond `1`.
- **A3, que se passe-t-il si `DATABASE_URL` contient `localhost` ?** L'appli ne répond pas : `localhost` désigne le conteneur de l'appli lui-même, d'où `ECONNREFUSED`.
- **A4, pourquoi `npm ci --omit=dev` ?** Pour n'installer que les dépendances de production dans l'image finale. Les devDependencies (compilateur, tests, lint) sont inutiles au runtime et alourdissent l'image.
- **A5, pourquoi `docker push` échoue avec une majuscule ?** GHCR exige des noms en minuscules (`invalid reference format`). **Pourquoi Render refuse une image privée ?** Parce qu'il n'a pas d'identifiants pour la tirer, et un paquet GHCR naît privé : il faut le passer en public.

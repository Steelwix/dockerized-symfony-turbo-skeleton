# Dockerized Symfony Turbo Skeleton

Squelette Symfony 7.4 avec PHP 8.4, MariaDB, Redis, Mailpit, Webpack Encore,
Stimulus et Symfony UX Turbo (`@hotwired/turbo`). PHP et Node tournent dans des
conteneurs : Docker Compose est le seul prérequis de développement.

## Premier démarrage

Depuis la racine du dépôt, avec Docker Desktop démarré :

Les conteneurs utilisent par défaut l’UID/GID `1000`. Sur Linux ou WSL, si le
dépôt appartient à un autre UID/GID, exporte les tiens dans le terminal avant
les commandes Compose :

```bash
export LOCAL_UID="$(id -u)"
export LOCAL_GID="$(id -g)"
```

Puis construis et démarre les services :

```bash
docker compose build php node
docker compose up -d database redis mailpit
docker compose run --rm php composer install
docker compose run --rm node npm ci
docker compose run --rm node npm run dev
docker compose up -d php nginx
```

`compose.override.yaml` transmet cet UID/GID aux conteneurs PHP et Node. Cela
évite les erreurs de permissions sur `var/cache`, `var/log`, `vendor` et
`node_modules`. Sur un système où l’UID/GID est différent, garde ces variables
exportées dans le terminal avant les commandes Compose.

L’ordre est nécessaire : l’installation npm référence les assets de Symfony UX
Turbo dans `vendor/`, donc `composer install` doit être fait avant `npm ci`.
`npm run dev` compile les assets avec Encore en mode développement. Le service
de compilation s’arrête ensuite avec le code `0`, ce qui est normal. Le code
compilé est écrit dans `public/build/`.

L’application est disponible sur <http://localhost:8080> et Mailpit sur
<http://localhost:8025>. Le conteneur MariaDB est accessible depuis l’hôte sur
le port `3307`; depuis les autres conteneurs, l’adresse est `database:3306`.

## Développement des assets

Après une modification JavaScript ou CSS, relance une compilation de
développement :

```bash
docker compose run --rm node npm run dev
```

Pour recompiler automatiquement pendant le travail :

```bash
docker compose run --rm node npm run watch
```

Pour générer les assets optimisés et versionnés d’une livraison :

```bash
docker compose run --rm node npm run build
```

`npm run build` utilise le mode production d’Encore. Le service `node` défini
dans Compose lance `npm run dev`; ne le redémarre pas après le build de
production dans le même répertoire, car il réécrirait les assets en mode dev.

## Commandes utiles

```bash
docker compose ps
docker compose logs -f php nginx
docker compose exec php php bin/console about
docker compose exec php php bin/console cache:clear
docker compose down
```

Les données MariaDB restent dans le volume `database_data` après `docker compose
down`. Pour les supprimer aussi, utiliser `docker compose down -v`.

## Variables d’environnement

Symfony charge les fichiers dans cet ordre : `.env`, `.env.local`, `.env.dev`,
puis `.env.dev.local` (pour l’environnement `dev`). Les fichiers locaux
spécifiques à la machine, comme `.env.local` et `.env.dev.local`, sont ignorés
par Git. Les variables déjà définies dans l’environnement du processus ont la
priorité sur celles des fichiers dotenv.

Les valeurs de développement par défaut sont dans `.env` et `.env.dev`. Mets
les réglages propres à ta machine dans `.env.dev.local`; n’y place pas de secrets
dans un fichier suivi par Git. Compose n’utilise pas automatiquement ces fichiers
pour sa propre interpolation : ils sont chargés par Symfony dans le conteneur.

## Production

Le Compose actuel est prévu pour le développement : il monte le dépôt dans les
conteneurs et démarre les outils locaux. Aucun `compose.prod.yaml` n’est fourni.
Avant un déploiement, prépare une configuration de production versionnée qui
retire ces choix de développement. Elle peut être autonome ou résulter d’une
séparation claire entre configuration commune et fichiers par environnement;
ne superpose pas aveuglément le Compose de développement. En production, fournis
`APP_ENV=prod`, `APP_DEBUG=0`, `APP_SECRET`, `DATABASE_URL` et `MAILER_DSN` via
l’environnement de l’hébergement ou son gestionnaire de secrets, jamais dans
Git.


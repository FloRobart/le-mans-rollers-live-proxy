# Le Mans Rollers Live — Proxy

Le reverse proxy Traefik du serveur : le seul point d'entrée sur les ports 80 et 443. `le-mans-rollers-live-wrapper` le déploie avec le reste de l'écosystème.

Ce dépôt déclare tout ce qui est exposé : les routes, et ce qui leur est commun (HTTPS, certificats Let's Encrypt, options TLS, en-têtes de sécurité et limite de requêtes). Traefik n'a aucun accès à l'API Docker, et les autres dépôts n'ont aucun label Traefik.

⚠️ Deux Traefik ne peuvent pas écouter sur les ports 80 et 443 d'une même machine : ce proxy suppose un serveur sans autre reverse proxy, celui d'Éconoris compris.

# Table des matières

- [Le Mans Rollers Live — Proxy](#le-mans-rollers-live--proxy)
- [Table des matières](#table-des-matières)
- [Structure](#structure)
- [Mettre en service](#mettre-en-service)
- [Exposer un service](#exposer-un-service)
- [Limite de requêtes](#limite-de-requêtes)
- [Mettre à jour Traefik](#mettre-à-jour-traefik)
- [Sécurité](#sécurité)

# Structure

```
le-mans-rollers-live-proxy/
├── docker-compose.yml          ← Traefik
├── .env.example                ← réglages de cette machine
└── dynamic/
    ├── routes.yml              ← tout ce qui est exposé : domaines et services
    ├── rate-limit.yml          ← limite de requêtes par IP
    ├── security-headers.yml    ← en-têtes appliqués à toutes les routes
    └── tls.yml                 ← options TLS de toutes les routes
```

Deux services sont exposés :

| Domaine | Service |
|---|---|
| `api.le-mans-rollers-live.florobart.fr` | L'API |
| `app.le-mans-rollers-live.florobart.fr` | La version web de l'application. La version mobile appelle seulement l'API. |

# Mettre en service

Il n'y a rien à lancer depuis ce dépôt : tout passe par `le-mans-rollers-live-wrapper`, dont le README décrit la mise en service.

Le réglage de cette machine se trouve dans `env/proxy/.env` du wrapper. `LETSENCRYPT_EMAIL` doit y être rempli.

Compose crée le réseau `traefik-net` avec IPv6. Sans IPv6 sur ce réseau, Docker relaierait les visiteurs IPv6 en IPv4 et leur adresse serait perdue : ils partageraient tous la même limite de requêtes.

# Exposer un service

1. Dans le `docker-compose.yml` du dépôt, le service rejoint son propre réseau interne :

    ```yaml
    services:
      le-mans-rollers-live-api:
        networks:
          - le-mans-rollers-live-api-net

    networks:
      le-mans-rollers-live-api-net:
        name: le-mans-rollers-live-api-net
        internal: true
    ```

2. Dans `docker-compose.override.yml` du wrapper, Traefik rejoint ce réseau :

    ```yaml
    services:
      traefik:
        networks:
          - le-mans-rollers-live-api-net
    ```

3. Dans `dynamic/routes.yml` de ce dépôt, déclarer son routeur et son service. Traefik joint le service par son nom (voir la route de l'API).

Il n'y a rien d'autre à déclarer : le certificat `le`, les en-têtes de sécurité et la limite de requêtes s'appliquent par défaut.

⚠️ **Ne pas écrire de clé `tls` dans un routeur.** Traefik n'applique le certificat par défaut qu'aux routes sans aucune configuration TLS : la route servirait un certificat invalide. Si la route doit préciser son TLS, utiliser `tls.certResolver: le`.

**Le service ne publie aucun port.** Un port publié contourne Traefik, donc le HTTPS et la limite de requêtes, et Docker l'ouvre même si le pare-feu du serveur le bloque.

Si un service est arrêté, sa route reste déclarée : le visiteur reçoit une erreur `502` ou `503`.

# Limite de requêtes

Chaque adresse IP a droit à **100 requêtes par seconde en continu, avec des pics jusqu'à 300**. Au-delà, Traefik répond `429`. En IPv6, toutes les adresses d'un même `/64` comptent pour une seule.

Cette limite est plus large que celle d'Éconoris : le jour de la course, des centaines de spectateurs partagent la même adresse (Wi-Fi de l'épreuve, opérateurs mobiles). Le calcul est expliqué dans `dynamic/rate-limit.yml`.

L'API applique en plus sa propre limite, `REQUEST_LIMIT_PER_SECOND` dans `env/api/.env` du wrapper. Plus basse, c'est elle qui limite en premier : **la relever le jour de la course**.

# Mettre à jour Traefik

L'image est figée sur une version et un digest, donc **les correctifs de sécurité ne s'installent pas seuls**. Dependabot ([.github/dependabot.yml](.github/dependabot.yml)) vérifie chaque mois les nouvelles versions et ouvre une pull request vers `dev` qui change la version et le digest dans les deux services de `docker-compose.yml`. Pour une faille urgente, suivre [les releases de Traefik](https://github.com/traefik/traefik/releases) sans attendre Dependabot.

Pour mettre à jour à la main, changer la version et le digest des deux lignes `image: traefik:…` de `docker-compose.yml`, toujours ensemble. Une fois la mise à jour publiée sur `main`, lancer le `deploy.sh` du wrapper.

# Sécurité

- **Traefik n'a aucun accès à l'API Docker.** Le socket Docker n'est monté dans aucun conteneur.
- **Un conteneur ne peut pas se déclarer une route.** Seul `dynamic/routes.yml` expose un service.
- **Traefik est le seul lien entre les services exposés.** Une base de données n'a jamais sa place sur un réseau de Traefik.
- **Le HSTS couvre les sous-domaines** : tout nouveau sous-domaine doit être en HTTPS dès le départ.

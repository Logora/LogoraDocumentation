---
id: batch-api
title: Récupération des données par lot (API)
description: Récupérez vos données Logora en batch via l'API et les exports CSV
---

> 📖 **Référence complète de l'API** : la liste de toutes les routes, paramètres et réponses est disponible sur **[https://app.logora.fr/docs/index.html](https://app.logora.fr/docs/index.html)**.

L'API Logora vous permet de récupérer automatiquement les données de votre espace de débat (commentaires, votes, débats, utilisateurs…) par requêtes programmées, puis de les traiter selon vos besoins (sauvegarde, analyse, croisement avec vos systèmes).

Il existe deux approches complémentaires :

- **L'API REST** : interrogez les ressources directement par requêtes HTTP (idéal pour du contact régulier et ciblé).
- **Les exports CSV** : depuis votre espace d'administration, générez un fichier complet des données, à télécharger ensuite (idéal pour une extraction complète en une fois).

#### Avant de commencer

- Rendez-vous sur votre [Espace d'administration](https://admin.logora.fr) (onglet *Configuration > Général*).
- Récupérez votre **clé d'API** (`API_KEY`) et votre **clé secrète** (`API_SECRET`) : elles servent à l'authentification.

---

### 1. Authentification

Deux méthodes sont disponibles.

#### 1.1. Par clé d'API (la plus simple)

Transmettez votre clé d'API en paramètre `api_key` à chaque requête :

```
GET https://app.logora.fr/api/v1/messages?api_key=API_KEY
```

#### 1.2. Par jeton OAuth 2.0

Demandez un jeton avec le scope souhaité :

```bash
curl -d grant_type=client_credentials -d client_id=API_KEY -d client_secret=API_SECRET -d scope=public \
  https://app.logora.fr/oauth/token

// Réponse
=> {"access_token":"...","token_type":"Bearer","expires_in":7200}
```

Le jeton `Bearer` est valable 2 heures et doit être ajouté à l'en-tête `Authorization` de vos requêtes :

```
Authorization: Bearer ACCESS_TOKEN
```

> Les routes de récupération de données (`messages`, `groups`, `consultations`, `votes`, `users`, etc.) acceptent soit le jeton OAuth, soit la clé d'API (`api_key`). Pour la gestion des comptes utilisateurs (anonymisation, suppression), consultez l'article [Gestion des utilisateurs](./data).

---

### 2. Récupérer les données par requêtes

**URL de base** : `https://app.logora.fr/api/v1/`

Les principales ressources consultables :

| Ressource | Route | Contenu |
| --- | --- | --- |
| Commentaires | `GET /messages` | messages, réponses, scores, auteurs |
| Débats | `GET /groups` | débats et leurs métadonnées |
| Consultations | `GET /consultations` | consultations ouvertes |
| Votes | `GET /votes` | votes des participants |
| Utilisateurs | `GET /users` | profils des inscrits |
| Propositions | `GET /proposals` | propositions (consultations) |
| Signalements | `GET /reports` | signalements et actions de modération |

**Filtrer** : chaque ressource accepte des filtres, par exemple `created_at_gte` / `created_at_lte` pour limiter à une période :

```
GET /api/v1/messages?created_at_gte=2026-01-01&created_at_lte=2026-12-31&api_key=API_KEY
```

**Paginer** : utilisez `page` et `per_page` pour parcourir l'ensemble des résultats (par défaut `page=1`, `per_page=10`) :

```
GET /api/v1/messages?page=1&per_page=100&api_key=API_KEY
```

Pour récupérer *toutes* les données, bouclez sur les pages jusqu'à épuisement. Le nombre total d'éléments et de pages est renvoyé dans les en-têtes de réponse `total` et `total-pages`. Les filtres et paramètres disponibles dépendent de chaque route : la liste complète est détaillée dans la [documentation de l'API](https://app.logora.fr/docs/index.html).

> **Astuce** : certaines routes exposent des statistiques agrégées via `GET /stats/{resource}` (par jour, semaine ou mois), utiles pour un tableau de bord sans reconstruire les totaux côté client.

#### Classer par activité récente

Les routes `GET /sources` (articles), `GET /groups` (débats) et `GET /consultations` acceptent le paramètre `most_active`. Il classe les éléments par nombre de contributions acceptées et non supprimées sur une période, du plus actif au moins actif : les commentaires, réponses comprises, ou les propositions pour les consultations. Les éléments sans contribution sur la période sont exclus, quelle que soit leur date de publication.

La période se donne avec `from_date` et `to_date` (dates ou horodatages ISO 8601), comme pour les routes de statistiques. Sans ces paramètres, c'est la journée en cours.

Exemple : les 10 articles les plus commentés sur les 48 heures précédant le 3 novembre 2026 à 8 h (UTC) :

```
GET /api/v1/sources?most_active=true&from_date=2026-11-01T08:00:00Z&to_date=2026-11-03T08:00:00Z&per_page=10
Authorization: Bearer ACCESS_TOKEN
```

Les horodatages sans décalage horaire sont lus en UTC. Une date au format `AAAA-MM-JJ` en `to_date` inclut toute la journée. Une borne invalide renvoie une erreur `400`. La route `GET /sources` demande un jeton OAuth avec le scope `public`.

Chaque article renvoyé par `GET /sources`, avec ou sans `most_active`, expose aussi `rejected_comments_count` : le nombre total de commentaires rejetés depuis la création de l'article, réponses comprises, selon la même définition que `/stats/messages?filter=group_id&group_type=Source&status=rejected` : un commentaire supprimé n'est plus compté. Cette valeur couvre toute la durée de vie de la source et ne dépend pas de `from_date` ni de `to_date` ; elle est stockée sur la source et évite d'agréger tout l'historique à chaque appel.

---

### 3. Exporter l'ensemble des données en CSV

> :warning: L'export CSV n'est **pas disponible via l'API** : il se lance uniquement depuis votre **espace d'administration**.

Pour une extraction complète et ponctuelle, rendez-vous dans votre [espace d'administration](https://admin.logora.fr) et utilisez la fonction d'export :

- Choisissez la ressource à exporter, parmi `Message`, `User`, `Consultation`, `Proposal`, `Group`, `DebateSuggestion`, `Moderator::Report`.
- Appliquez éventuellement des filtres (par exemple une période avec `created_at_gte`).
- Lancez l'export : le fichier CSV est généré en arrière-plan puis téléchargeable depuis la même page. Le lien de téléchargement est valable deux semaines.

Pour une récupération *régulière* et automatisée, privilégiez plutôt l'API REST (section 2) ; l'export CSV de l'espace d'administration convient aux extractions complètes ponctuelles.

---

### 4. Bonnes pratiques

- **Programmez vos appels** : pour une récupération régulière (quotidienne, hebdomadaire), lancez vos requêtes depuis votre propre serveur, en filtrant sur la période écoulée (`created_at_gte`) plutôt qu'en re-téléchargeant tout.
- **Respectez les quotas** : espacez les appels ; en cas de gros volume, préférez l'export CSV de l'espace d'administration à de nombreuses requêtes paginées.
- **Sécurité** : conservez vos clés d'API et secrets côté serveur, ne les exposez jamais dans le navigateur.

Pour plus de détails, consultez la [documentation de notre API](https://app.logora.fr/docs/index.html).
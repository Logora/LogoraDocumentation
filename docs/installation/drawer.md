---
id: drawer
title: Intégration en tiroir
description: Intégrer Logora en format tiroir pour rester sur la même page
---

Cet article de documentation est complémentaire à l'installation "classique" via Javascript ou côté serveur. 

L'espace de débat peut être intégré sous forme de tiroir qui s'ouvre par la droite de l'écran ([démo](https://demo.logora.fr/drawer.html)).

Il faut quoi qu'il en soit d'abord installer l'espace de débat de manière [classique](javascript-sdk).

#### Installation

Insérez le script qui gère l'intégration en tiroir dans vos pages, dans la balise head.

```html
  <!DOCTYPE html>
  <html>
    <head>
      <script src="https://cdn.logora.com/drawer.js"></script>
    </head>
  </html>
```
  
#### Enregistrement automatique de l'article

Lorsque le tiroir s'ouvre sur la page de commentaires d'un article (par exemple `/commentaires/:articleUid`, ou le chemin défini dans la configuration des routes), Logora enregistre automatiquement l'article s'il n'existe pas encore, avec les métadonnées de la page (balises meta, données structurées ou `logora_config.source`), avant d'afficher les commentaires. Vous n'avez pas besoin d'enregistrer l'article vous-même avant d'ouvrir le tiroir.

Les règles d'enregistrement restent les mêmes que pour les autres modules :

- la date de publication (`published_date`) est obligatoire ;
- l'article doit avoir moins de 18 mois, ou respecter la date d'expiration `pageExpirationDate` si elle est configurée ;
- l'URL de la page (`source_url`) doit appartenir à un domaine autorisé.

L'enregistrement n'a lieu que lorsque le tiroir s'ouvre sur les commentaires d'un article : aucune requête n'est faite pour les autres pages (débat, consultation, profil…). Si l'enregistrement échoue ou si l'article ne remplit pas ces conditions, le tiroir affiche quand même les commentaires si l'article est déjà enregistré. Plusieurs scripts Logora présents sur la même page ne déclenchent qu'un seul enregistrement par article.

Un appel préalable d'enregistrement côté client reste possible, mais n'est plus nécessaire. Si vous le retirez, assurez-vous que vos pages exposent leur date de publication (balises meta, données structurées ou `logora_config.source`).

#### Utilisation avancée (optionnel)

Deux événements sont disponibles pour gérer le tiroir :

- *logora:drawer:display* qui prend en argument le chemin de la page de l'espace de débat :

```js
  const event = new CustomEvent("logora:drawer:display", { detail: { initialPath: "/debat/mon-debat" }});
  window.dispatchEvent(event);
```

- *logora:drawer:close* qui permet de fermer le tiroir
```js
  const event = new CustomEvent("logora:drawer:close");
  window.dispatchEvent(event);
```
#### Désactiver l’affichage du tiroir pour un embed Logora spécifique
Si vous souhaitez désactiver l’affichage du tiroir pour un embed Logora spécifique, vous pouvez ajouter l’attribut data-disable-drawer directement sur la balise ``` <div> ``` de l’embed. Cela permet d’empêcher le chargement du tiroir pour ce composant uniquement. Par exemple :
```html
<div class="logora_embed" data-object-id="logora_config" data-disable-drawer></div>
```
Cet attribut désactive le tiroir pour cet embed, tout en laissant le comportement par défaut actif sur les autres instances. Cela peut être utile si, par exemple, vous souhaitez afficher les commentaires avec la navigation en tiroir sur la page article, mais préférez montrer d’autres modules comme les débats sur une page dédiée plutôt que dans le tiroir.

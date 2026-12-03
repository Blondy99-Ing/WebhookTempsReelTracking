# FLEETRA V1 — Service de synchronisation GPS et alertes

> **Composant Node.js de l'ancienne plateforme FLEETRA.** Ce service relie les données opérationnelles GPS aux dashboards Laravel du backoffice interne et du portail partenaires.

## Pourquoi ce service existe

Les positions GPS et les alertes sont enregistrées dans une base de données opérationnelle. Les deux interfaces métier doivent refléter les évolutions sans recalculer et recharger intégralement leurs dashboards à chaque consultation.

**WebhookTempsReelTracking** est un service de **synchronisation quasi temps réel par polling incrémental** : il détecte les nouveaux enregistrements et déclenche les mises à jour appropriées dans les applications Laravel.

### Périmètre fonctionnel dans l'écosystème

FLEETRA V1 associe également les échéances de leasing aux **règles de coupure moteur en cas d'impayé**. Cette logique est documentée dans [PartenaireTrackingWeb](https://github.com/Blondy99-Ing/PartenaireTrackingWeb) et **ne doit pas être attribuée au bridge Node.js** décrit ici : sa responsabilité reste la propagation des positions et alertes GPS.

## Architecture de FLEETRA V1

| Composant | Rôle | Dépôt |
| --- | --- | --- |
| **Backoffice interne** | Supervision et statistiques globales | [ProxymTrackingWeb](https://github.com/Blondy99-Ing/ProxymTrackingWeb) |
| **Portail partenaires** | Flottes, alertes et activités des partenaires | [PartenaireTrackingWeb](https://github.com/Blondy99-Ing/PartenaireTrackingWeb) |
| **Service de synchronisation** (ce dépôt) | Détection et acheminement des événements GPS | [WebhookTempsReelTracking](https://github.com/Blondy99-Ing/WebhookTempsReelTracking) |
| **Service de recouvrement** (développé par une autre équipe) | API financière : contrats, échéances, paiements, pénalités et statistiques ; intégrée au portail partenaire | [recouvrement](https://github.com/Proxymobility01/recouvrement) |

```text
               Base GPS (MySQL)
                  /       \
                 v         v
       Bridge partenaires  Bridge interne
                 |         |
    lots locations/alerts  notifications refresh
                 |         |
                 v         v
    PartenaireTrackingWeb  ProxymTrackingWeb
          Laravel             Laravel
                 |         |
                 +---- Redis + SSE ----> dashboards
```

### Service financier distinct

L'API [recouvrement](https://github.com/Proxymobility01/recouvrement) repose sur Django REST Framework, PostgreSQL, Redis et Keycloak. Elle échange avec le **portail partenaire Laravel** pour les contrats, les échéances et les paiements. **Elle n'est pas un troisième flux de ce bridge Node.js** : ce dépôt reste dédié aux positions GPS, alertes et demandes de rafraîchissement du backoffice et du portail.

L'intégration financière et le service GPS peuvent correspondre à des étapes différentes de l'évolution du produit.

### Relation avec les coupures automatiques pour impayés

L'ancienne FLEETRA comprend également, dans le **portail partenaire Laravel**, des traitements de coupure moteur fondés sur les impayés de leasing, après consultation du service Django Recouvrement. Les services `LeaseCutoff*` et `LeaseApiClientService` appartiennent à [PartenaireTrackingWeb](https://github.com/Blondy99-Ing/PartenaireTrackingWeb).

**Frontière de responsabilité :** ce dépôt Node.js assure la synchronisation des **positions GPS et alertes** avec les tableaux de bord. Il ne constitue **ni le calculateur financier des impayés, ni le planificateur de coupures**, et sa présence dans le même écosystème ne démontre pas une communication directe avec le service Django.

Patrick Blondy BIKA SAM a assuré l'intégration du service de recouvrement à FLEETRA V1 et participé à la conception de ce service, sans en avoir développé le code Django.

## Deux circuits distincts

### 1. Portail partenaires — `src/`

Le processus principal lit les nouvelles lignes des tables `locations` et `alerts` selon leurs identifiants croissants. Il les transforme en événements envoyés par lots vers le webhook Laravel du portail partenaire :

- `location.batch` — lot de positions ;
- `alert.batch` — lot d'alertes.

Le contrôleur Laravel affecte ensuite les mises à jour aux partenaires concernés et actualise leur cache de dashboard.

### 2. Backoffice interne — `src/DashboardInterne/`

Ce processus observe les changements globaux et demande au backoffice interne de rafraîchir les informations de flotte, les statistiques et les alertes. Pour une nouvelle alerte, il peut émettre une notification `alert_new` distincte, que Laravel utilise pour informer le dashboard.

## Mécanismes techniques observés

- **Polling incrémental** basé sur le dernier identifiant traité.
- **Traitement par lots** avec limite configurable.
- **Curseurs persistés** dans un fichier d'état pour reprendre le suivi.
- **Avancement conditionnel des curseurs** après réussite de la transmission ou du rafraîchissement attendu.
- **Nouvelle tentative / backoff** en cas d'erreur HTTP.
- **Verrou de processus** pour éviter plusieurs instances concurrentes d'un même traitement.
- **Journalisation structurée** avec Pino.

La gestion des erreurs améliore la résilience, mais ne remplace pas à elle seule des garanties d'idempotence, une supervision opérationnelle et des tests de bout en bout.

## Stack et structure

- **Runtime :** Node.js (CommonJS).
- **Base de données :** MySQL via `mysql2`.
- **HTTP :** Axios.
- **Logs :** Pino / Pino Pretty.
- **Configuration :** variables d'environnement via `dotenv`.

| Emplacement | Responsabilité |
| --- | --- |
| [src/index.js](src/index.js) | Démarrage du circuit partenaires |
| [src/poller.js](src/poller.js) | Lecture et transmission des lots de positions / alertes |
| [src/webhook.js](src/webhook.js) | Client HTTP avec gestion des tentatives |
| [src/cursor.js](src/cursor.js) | Alignement des curseurs |
| [src/state.js](src/state.js) | Persistance des états |
| [src/DashboardInterne/](src/DashboardInterne/) | Circuit de rafraîchissement du backoffice |
| [package.json](package.json) | Commandes disponibles et dépendances |

## Exécution en environnement autorisé

Les scripts de lancement sont documentés dans [package.json](package.json) : `start:partner`, `start:interne` et `start:all`.

**Ne pas lancer ce service sur des données ou des endpoints de production sans autorisation.** Il nécessite des paramètres de connexion à la base GPS et aux webhooks Laravel. Aucune valeur de secret, URL interne ou donnée client n'est fournie ici.

## Limites et présentation du projet

Ce composant n'est pas un serveur WebSocket GPS : il détecte des changements à intervalle rapproché dans la base, puis envoie des événements HTTP. Il a été conçu pour être intégré aux deux applications Laravel, pas pour fonctionner comme une application autonome complète.

## Responsabilité du développement

**Responsable du développement de FLEETRA V1 : Patrick Blondy BIKA SAM.**

J'ai assuré la responsabilité du développement de l'ensemble de l'ancienne plateforme FLEETRA, couvrant les trois composants complémentaires : **backoffice interne (ProxymTrackingWeb)**, **portail partenaires (PartenaireTrackingWeb)** et **service Node.js de synchronisation GPS et alertes (WebhookTempsReelTracking)**.

Cette responsabilité porte sur la réalisation technique globale et la cohérence des composants. Elle ne signifie pas nécessairement que chaque ligne de code a été écrite personnellement et n'affecte pas les droits de propriété intellectuelle du produit.

**Concernant le service de recouvrement (Django) :** j'ai **participé à sa conception** et **assuré son intégration avec l'ancienne plateforme FLEETRA**, principalement via le portail partenaire et ses échanges API. **Je n'ai pas développé le service de recouvrement lui-même.** Celui-ci est un composant distinct, réalisé par d'autres développeurs. Ma responsabilité du développement global de FLEETRA V1 mentionnée ci-dessus concerne les trois composants FLEETRA (backoffice, portail partenaire et synchronisation GPS), **pas** le code source du service de recouvrement.

Produit professionnel : vérifier les autorisations de publication et préserver les secrets et informations de déploiement.

**Il s'agit de la génération FLEETRA V1, distincte de la nouvelle plateforme.**

<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/C.A.-Common-Security-Configuration">English</a></p>

# Configuration de la sécurité des API

Ce document explique la section `Security` des fichiers `JbtiEvolution.OraklLearn.API/appsettings.json` et `JbtiEvolution.OraklLearn.AdminAPI/appsettings.json`. Il s'adresse aux personnes qui administrent ou déploient les applications sans être des spécialistes de la sécurité.

<br>

> **Avis important :** Tous les exemples de configuration de ce document sont destinés à exécuter les services dans Visual Studio. Pour les déploiements Docker, reportez-vous à `docker-compose.yml` et aux fichiers d'environnement dans `env` et `secrets.env` générés par le [CLI OL](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/7.-Guide-CLI-OraklLearn).
>
> Ce document ne confirme ni ne garantit qu'un paramètre de sécurité est adapté à la production. Vous êtes responsable d'engager des spécialistes de la sécurité qualifiés pour valider vos paramètres de sécurité, votre charge de travail déployée et toute autre configuration avant d'utiliser le système en production.

<br>

La sécurité se divise en plusieurs mécanismes complémentaires :

- conserver les clés qui protègent les cookies et les jetons d'authentification ;
- En-têtes HTTP envoyés aux navigateurs ;
- Des règles CORS qui limitent les sites autorisés à appeler l'API depuis un navigateur ;
- le rôle d'application Entra ID requis pour accéder à l'application ;

- limiter le nombre de demandes ;
- protéger les téléchargements d'images à distance.

<br>

## Configuration et valeurs secrètes

Les valeurs sensibles qui doivent remplacer les exemples suivants sont stockées séparément :

- les fichiers `appsettings.secrets.json` contiennent les valeurs sensibles utilisées localement par chaque application ;
- le répertoire des artéfacts du CLI OL dont; `.secrets.env` contient les fichiers secrets chargés par Docker Compose;
- ces fichiers remplacent les valeurs génériques correspondantes, notamment les chaines de connexion, les clés Azure Storage, les secrets Entra ID, les clés Service Bus, etc.

Les fichiers secrets ne doivent jamais être ajoutés à un référentiel de code, une archive de diffusion publique ou une image Docker. Ils doivent rester dans un endroit protégé, avec un accès limité au personnel ou aux processus de déploiement autorisés. Dans la mesure du possible, il est préférable d'utiliser une voute de secrets (Azure Key Vault).

Les valeurs `__override__value__` dans les fichiers de configuration sont des marqueurs indiquant qu'une valeur doit être fournie dans le fichier secret.

## Aperçu

| Sous-section | Objectif principal | Risque réduit |
|:---|:---|:---|
| Security.<br>AuthenticationStorage | Conserver les clés des cookies et le cache des jetons | Déconnexions accidentelles, incapacité à décrypter les cookies, renouvellements inutiles de jetons |
| Security.Headers | Ajouter des protections comprises par les navigateurs | Interception HTTP, détournement de clics, fuite d'URL, chargement de scripts non planifiés |
| Security.Cors | Autoriser uniquement certains sites Web à appeler l'API | Lecture des réponses d'un site Web malveillant |
| Security.Roles | Exiger un rôle dans le jeton Entra ID | Accès par un utilisateur authentifié mais non autorisé |
| Security.ApiRateLimit | Limiter le taux de demandes | Abus, surcharge et consommation excessive de ressources |
| Security.ImageDownloader | Images de contrôle téléchargées depuis Internet | SSRF, téléchargements illimités et contenus déguisés en image |

## Différences API et AdminAPI (pour les projets Visual Studio)

La section `Security` est partagée par les deux services, mais certaines valeurs doivent rester différentes car l'API et AdminAPI sont des applications distinctes avec des responsabilités différentes.

| Paramètre | JbtiEvolution.OraklLearn.API| JbtiEvolution.OraklLearn.AdminAPI |
|:---|:---|:---|
| Répertoire des cookies d'authentification | `data/portal/data-protection-keys` | `data/admin/data-protection-keys` |
| Répertoire de cache de jetons MSAL | `data/portal/msal-token-cache` | `data/admin/msal-token-cache` |
| Nom du cookie d'authentification | `OraklLearn.API` | `OraklLearn.Admin` |
| Nom de la demande de protection des données | `JbtiEvolution.OraklLearn.api` | `JbtiEvolution.OraklLearn.adminapi` |
| Rôle Entra ID requis | `user.all` | `admin.all` |
| Politique d'autorisation par défaut | S'applique aux points de terminaison utilisant la stratégie d'autorisation par défaut | S'applique également comme stratégie de secours, de sorte que les points de terminaison sans stratégie d'autorisation explicite sont protégés par le rôle d'administrateur requis |
| Origine CORS locale | `https://localhost:44363` | `https://localhost:51314` |
| CSP `connect-src` | `'self' data: blob:` plus le serveur configuré et les origines du Blob | `'self'` plus le serveur configuré et les origines du Blob |

Les paramètres `Headers` restants, `ApiRateLimit` et la limite `ImageDownloader` sont actuellement les mêmes dans les deux fichiers `appsettings.json`. Les valeurs de production doivent toujours être fournies via la configuration secrète ou de déploiement appropriée pour chaque service.

## Stockage des authentifications

Cette sous-section indique où l'API stocke les données requises pour l'authentification après un redémarrage. Il sert également à partager des informations d'authentification entre plusieurs instances d'une même application Web, par exemple plusieurs répliques derrière un équilibreur de charge. Il ne stocke pas les mots de passe.


Toutes les instances d'une même application doivent donc utiliser les mêmes emplacements persistants accessibles en lecture et en écriture. Cela permet à une instance de créer ou de protéger un cookie et à une autre instance de le lire et de le déchiffrer par la suite. Sans ce partage, l'utilisateur peut être déconnecté chaque fois qu'une requête est acheminée vers une instance différente.

Les clés de protection des données servent notamment à crypter et signer le cookie de session API ou AdminAPI. Ils permettent donc à l'application de reconnaître une session existante après chaque requête et après un redémarrage, à condition que les mêmes clés soient accessibles.

Le cache MSAL contient les jetons d'accès obtenus par l'API ou AdminAPI pour appeler les services en aval protégés, notamment le service Catalogue lorsqu'il nécessite une authentification Entra ID. Le cache permet de réutiliser un jeton d'accès encore valide au lieu d'en demander un nouveau à chaque appel. Cela améliore la continuité des appels entre les services, réduit les requêtes envoyées à Entra ID et permet à différentes instances de la même application de partager ces jetons lorsqu'elles utilisent le stockage partagé.

| Clé | Type | Descriptif |
|:---|:---:|:---|
| Security.AuthenticationStorage.<br>AuthenticationCookiesDirectory | text | Répertoire contenant les clés ASP.NET Core Data Protection utilisées pour chiffrer et signer les cookies d'authentification. Si ces clés sont perdues, les utilisateurs devront se reconnecter. |
| Security.AuthenticationStorage.<br>MSALTokenCacheDirectory | text | Répertoire contenant le cache local des jetons MSAL utilisé pour appeler les API en aval. Le perdre nécessite l’obtention de nouveaux tokens, mais cela ne remplace pas les clés des cookies. |

#### Exemple pour l'API


```json
"AuthenticationStorage": {
  "AuthenticationCookiesDirectory": "data/portal/data-protection-keys",
  "MSALTokenCacheDirectory": "data/portal/msal-token-cache"
}
```

#### Exemple pour l'AdminAPI

```json
"AuthenticationStorage": {
  "AuthenticationCookiesDirectory": "data/admin/data-protection-keys",
  "MSALTokenCacheDirectory": "data/admin/msal-token-cache"
}
```

En production avec plusieurs instances d'API, les deux répertoires doivent être persistants et accessibles par toutes les instances de la même application. Un volume Docker différent pour chaque réplique n'est pas suffisant : une réplique pourrait créer des cookies que les autres ne pourraient pas déchiffrer. Le stockage partagé garantit la continuité des sessions et permet également aux instances de réutiliser le même cache de jetons MSAL.

L'API et AdminAPI utilisent intentionnellement des noms d'application de protection des données différents. Ils ne partagent donc pas leurs cookies, même s'ils utilisent le même fournisseur Entra ID.

## En-têtes HTTP

Cette sous-section configure les en-têtes de réponse destinés aux navigateurs. Il s'applique à l'API, aux fichiers statiques et aux pages de secours.

| Clé | Type | Descriptif |
|:---|:---:|:---|
| Security.Headers.Enabled | booleen | Active le middleware qui ajoute des en-têtes de sécurité aux réponses HTTP. Si la valeur est `false`, les protections de cette sous-section ne sont plus ajoutées. |
| Security.Headers.EnforceHttps | booleen | Empêche le fonctionnement HTTP normal en redirigeant chaque requête non HTTPS vers son équivalent HTTPS. Cela protège les cookies et les données en transit. Utilisez `true` lorsque l'application elle-même termine en TLS ou lorsque les en-têtes d'un reverse-proxy sont correctement configurés. |
| Security.Headers.EnableHsts | booleen | Ajoute `Strict-Transport-Security` aux réponses HTTPS. Le navigateur se souvient alors qu'il doit utiliser HTTPS pour les visites futures, réduisant ainsi les attaques de rétrogradation vers HTTP. HSTS est ajouté uniquement lorsque la demande est considérée comme HTTPS. |
| Security.Headers.<br>HstsMaxAgeSeconds | entier | Indique pendant combien de secondes le navigateur doit appliquer HSTS. Avec `31536000`, une visite HTTPS oblige les visites suivantes à utiliser HTTPS pendant un an. Une durée longue rend une erreur de configuration plus difficile à corriger rapidement. |
| Security.Headers.<br>HstsIncludeSubDomains | booleen | Ajoute `includeSubDomains` au HSTS. Tous les sous-domaines devront alors automatiquement utiliser HTTPS. Ne l'activez pas si un sous-domaine légitime fonctionne toujours uniquement via HTTP. |
| Security.Headers.HstsPreload` | booleen | Adds `preload` à l'en-tête HSTS. Cette directive indique que le domaine peut être éligible à la liste de préchargement du navigateur, mais elle ne l'ajoute pas automatiquement. Activez-le uniquement lorsque le domaine et tous ses sous-domaines sont disponibles en permanence via HTTPS. |
| Security.Headers.<br>ContentSecurityPolicy` | text | Définit les sources autorisées pour les scripts, les styles, les images, les polices, les médias, les connexions et les cadres. Le navigateur bloque les ressources qui ne correspondent pas à cette politique, ce qui limite notamment l'exécution des scripts injectés. La valeur doit être testée avec l'interface web car une source manquante peut empêcher une fonctionnalité de fonctionner. |
| Security.Headers.<br>AllowedServerOrigins | text[] | Liste des serveurs supplémentaires auxquels l'application JavaScript peut se connecter via `fetch` ou XMLHttpRequest. Ces valeurs sont ajoutées à `connect-src`. Chaque origine doit correspondre à un serveur réellement utilisé ; une origine trop large permettrait des connexions vers des services non planifiés. |
| Security.Headers.<br>AllowedBlobOrigins | text[] | Liste des domaines Azure Blob autorisés pour les connexions et pour le chargement d’images ou de médias. Le code ajoute ces valeurs à `connect-src`, `img-src` et `media-src`, afin que les fichiers stockés dans Blob Storage puissent être affichés ou lus par l'interface. |
| Security.Headers.<br>ReferrerPolicy | text | Contrôle les informations sur la page actuelle que le navigateur peut transmettre lorsqu'il ouvre une autre page ou charge une ressource. Avec `no-referrer`, aucune adresse de page n'est transmise, protégeant ainsi les chemins et paramètres potentiellement sensibles. |
| Security.Headers.<br>PermissionsPolicy | text | Limite les fonctionnalités sensibles que les pages et les cadres intégrés peuvent utiliser. Par exemple, `camera=()` bloque la caméra, `microphone=()` bloque le microphone et `geolocation=()` bloque la géolocalisation. Cette règle ne remplace pas HTTPS ni la demande d’autorisation du navigateur. |

#### Exemple pour l'API

```json
"Headers": {
  "Enabled": true,
  "EnforceHttps": true,
  "EnableHsts": true,
  "HstsMaxAgeSeconds": 31536000,
  "HstsIncludeSubDomains": true,
  "HstsPreload": true,
  "ContentSecurityPolicy": "connect-src 'self' data: blob:; default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com/ajax/libs/font-awesome/ https://maxcdn.bootstrapcdn.com/font-awesome/; img-src 'self' data: blob:; media-src 'self' data: blob:; font-src 'self' https://cdnjs.cloudflare.com/ajax/libs/font-awesome/ https://maxcdn.bootstrapcdn.com/font-awesome/; frame-ancestors 'none';",
  "AllowedServerOrigins": [
    "http://localhost:*",
    "https://localhost:*"
  ],
  "AllowedBlobOrigins": [
    "https://orakllearn.blob.core.windows.net"
  ],
  "ReferrerPolicy": "no-referrer",
  "PermissionsPolicy": "camera=(), microphone=(), geolocation=()"
}
```


L'AdminAPI utilise les mêmes paramètres d'en-tête, sauf que son CSP configuré commence par `connect-src 'self';` au lieu de `connect-src 'self' data: blob:;`. Son origine CORS locale est également différente : `https://localhost:51314` au lieu de `https://localhost:44363`.

#### Exemple pour l'AdminAPI

```json
"Headers": {
  "Enabled": true,
  "EnforceHttps": true,
  "EnableHsts": true,
  "HstsMaxAgeSeconds": 31536000,
  "HstsIncludeSubDomains": true,
  "HstsPreload": true,
  "ContentSecurityPolicy": "connect-src 'self'; default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline' https://cdnjs.cloudflare.com/ajax/libs/font-awesome/ https://maxcdn.bootstrapcdn.com/font-awesome/; img-src 'self' data: blob:; media-src 'self' data: blob:; font-src 'self' https://cdnjs.cloudflare.com/ajax/libs/font-awesome/ https://maxcdn.bootstrapcdn.com/font-awesome/; frame-ancestors 'none';",
  "AllowedServerOrigins": [
    "http://localhost:*",
    "https://localhost:*"
  ],
  "AllowedBlobOrigins": [
    "https://orakllearn.blob.core.windows.net"
  ],
  "ReferrerPolicy": "no-referrer",
  "PermissionsPolicy": "camera=(), microphone=(), geolocation=()"
}
```

Explication simplifiée du CSP actuel :

- `default-src 'self'` autorise par défaut uniquement le domaine propre de l'application ;
- `script-src 'self'` bloque le JavaScript d'autres domaines ;
- `style-src ... 'unsafe-inline'` autorise les styles locaux, les styles en ligne existants et Font Awesome ;
- `img-src 'self' data: blob:` permet les images locales et les aperçus générés par l'application ;
- `frame-ancestors 'none'` empêche un autre site d'afficher l'application dans une iframe ;
- les origines configurées dans `AllowedBlobOrigins` sont automatiquement ajoutées aux règles image et média.

`EnforceHttps` signifie : « si quelqu'un arrive via HTTP, redirigez-le vers HTTPS. » Il doit normalement rester `true` pour protéger les échanges entre le navigateur et l'application.

Il existe cependant deux manières courantes d'installer l'application :


- Sans `reverse-proxy`, l'API reçoit directement la connexion HTTPS. Il peut donc vérifier lui-même que la requête est sécurisée.
- Avec un reverse-proxy, tel qu'Azure Application Gateway, Nginx ou une entrée Kubernetes, le reverse-proxy reçoit la connexion HTTPS et la transmet parfois à l'API via HTTP sur le réseau interne. Pour l'API, la connexion interne apparaît alors comme HTTP, même si le navigateur utilise correctement HTTPS.

Dans le second cas, le `reverse-proxy` doit transmettre les informations du protocole d'origine avec l'en-tête `X-Forwarded-Proto: https`, et l'API doit faire confiance à cet en-tête avant d'exécuter ce middleware. Le projet traite les en-têtes transmis avant les en-têtes de sécurité. Si cette configuration est manquante ou incorrecte, l'API peut croire que toutes les requêtes sont HTTP et les rediriger en permanence vers la même URL HTTPS. Cela crée une boucle de redirection et rend le site inaccessible.

Les en-têtes HSTS sont envoyés uniquement dans les réponses HTTPS ; ils ne sont pas inclus dans les réponses HTTP. L’activation de `HstsPreload=true` n’ajoute pas automatiquement le domaine à la liste de préchargement HSTS des navigateurs. Avant de soumettre un domaine pour inclusion, vérifiez que le domaine et tous ses sous-domaines sont prêts à utiliser HTTPS.

## CORS

CORS est une règle appliquée par les navigateurs. Il détermine quels sites Web peuvent appeler l'API à partir de JavaScript et lire la réponse.

CORS ne remplace pas l'authentification. Il empêche principalement un site Web non autorisé de lire les réponses dans le navigateur.

### Définition CSRF

CSRF signifie « contrefaçon de demande intersite ». Il s’agit d’une attaque dans laquelle un site Web malveillant tente de faire une requête à l’application au nom d’un utilisateur déjà connecté. Par exemple, une page malveillante pourrait tenter de modifier un profil ou de supprimer des données en utilisant automatiquement le cookie de session du navigateur.


CORS et CSRF sont deux protections différentes : CORS contrôle quels sites peuvent lire les réponses API, tandis que la protection CSRF vérifie qu'une requête modifiant des données a bien été initiée par l'application attendue. Si l'authentification utilise des cookies et que les requêtes cross-origin sont autorisées, une protection CSRF spécifique doit être prévue en plus de `AllowCredentials`.

| Clé | Type | Descriptif |
|:---|:---:|:---|
| Security.Cors.<br>AllowedOrigins | text[] | Liste exacte des origines autorisées. Une origine contient le protocole, le domaine et éventuellement le port, mais jamais un chemin, un text de requête dans l'URL ou un `/` de fin. |
| Security.Cors.<br>AllowedMethods | text[] | Méthodes HTTP autorisées pour ces origines. `OPTIONS` est requis pour les demandes de contrôle en amont CORS. |
| Security.Cors.<br>AllowedHeaders | text[] | En-têtes que le navigateur est autorisé à envoyer, notamment lors d'une requête de contrôle en amont. |
| Security.Cors.<br>AllowCredentials | booleen | Indique si le navigateur peut envoyer des cookies, des certificats ou d'autres informations d'identification lors d'un appel entre deux domaines différents. Lorsque cette valeur est `true`, l'API peut reconnaître le cookie de session envoyé par l'application cliente. Il doit rester `false` si l'API utilise uniquement des jetons Bearer dans l'en-tête `Authorization`, car les cookies d'origine croisée sont alors inutiles. |

#### Exemple pour l'API

```json
"Cors": {
  "AllowedOrigins": [
    "https://localhost:44363"
  ],
  "AllowedMethods": [ "GET", "POST", "PUT", "DELETE", "OPTIONS" ],
  "AllowedHeaders": [ "Authorization", "Content-Type", "If-Match", "Language" ],
  "AllowCredentials": false
}
```

#### Exemple pour l'AdminAPI

```json
"Cors": {
  "AllowedOrigins": [
    "https://localhost:51314"
  ],
  "AllowedMethods": [ "GET", "POST", "PUT", "DELETE", "OPTIONS" ],
  "AllowedHeaders": [ "Authorization", "Content-Type", "If-Match", "Language" ],
  "AllowCredentials": false
}
```

Valeur correcte : `https://portal.example.com`.

Valeurs incorrectes : `https://portal.example.com/`, `https://portal.example.com/app`, `*` ou une URL contenant des informations d'identification.

`AllowCredentials` doit rester `false` lorsque les clients utilisent l'en-tête `Authorization: Bearer ...`. Activez-le uniquement si les cookies d'origine croisée sont vraiment requis et qu'une protection CSRF est fournie. `OrakLearn` ne nécessite pas son activation.

## Rôles


Cette sous-section indique le rôle d'application Entra ID requis par la stratégie d'autorisation par défaut. Un utilisateur peut être correctement authentifié et néanmoins être refusé s'il n'a pas ce rôle dans la revendication `roles` de son jeton.

| Clé | Type | Descriptif |
|:---|:---:|:---|
| `Security.<br>Roles.<br>DefaultRole` | text | Nom du rôle Entra ID requis pour les points de terminaison protégés par la stratégie par défaut. Pour l'API, la valeur attendue est généralement `user.all` ; pour l'AdminAPI, `admin.all`. |

#### Exemple pour l'API

```json
"Roles": {
  "DefaultRole": "user.all"
}
```

#### Exemple pour l'AdminAPI

```json
"Roles": {
  "DefaultRole": "admin.all"
}
```

Le rôle doit exister dans l'enregistrement de l'application Entra ID et être attribué aux utilisateurs ou groupes concernés. Il ne suffit pas de se connecter avec Entra ID si le rôle requis est manquant.

Pour créer un rôle d'application dans Microsoft Entra ID, ouvrez **Entra ID > Inscriptions d'application**, sélectionnez l'application qui représente l'API, puis accédez à **Gérer > Rôles d'application > Créer un rôle d'application**. Définissez un nom d'affichage, une valeur technique stable telle que `user.all` ou `admin.all`, puis attribuez le rôle aux utilisateurs ou groupes autorisés dans l'application d'entreprise. La valeur technique créée dans Entra ID doit être identique à `Security:Roles:DefaultRole`.

Consultez la [documentation officielle de Microsoft pour ajouter des rôles d'application et les obtenir à partir d'un jeton](https://learn.microsoft.com/fr-ca/entra/identity-platform/howto-add-app-roles-in-apps) pour des étapes détaillées et des exemples de portail Azure. De plus, le [CLI OL](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/7.-Guide-CLI-OraklLearn) effectue automatiquement ces opérations de configuration.

Le code accepte les deux noms de réclamation utilisés par les gestionnaires de jetons : `roles` et `http://schemas.microsoft.com/ws/2008/06/identity/claims/role`.

## ApiRateLimit

La limitation de débit protège l'API contre un trop grand nombre d'appels effectués à proximité. Chaque utilisateur ou locataire dispose d'un budget distinct pour les lectures et les mutations.

`GET` les requêtes sont considérées comme des lectures. Les requêtes `POST`, `PUT`, `PATCH` et `DELETE` sont considérées comme des mutations.

| Clé | Type | Descriptif |
|:---|:---:|:---|
| Security.ApiRateLimit.<br>ReadRequestsPerMinute | entier | Nombre maximum de jetons de lecture disponibles pendant une période. La validation autorise les valeurs de `1` à `5120`. |
| Security.ApiRateLimit.<br>MutationRequestsPerMinute | entier | Nombre maximum de demandes de mutation sur une période. La validation autorise les valeurs de `1` à `1024`. |
| Security.ApiRateLimit.<br>QueueLimit | entier | Nombre maximum de requêtes pouvant attendre un jeton lorsque le budget est épuisé. `0` signifie un rejet immédiat. La validation autorise les valeurs de `0` à `32`. |
| Security.ApiRateLimit.<br>ReplenishmentPeriodSeconds | entier | Durée, en secondes, avant que le budget ne soit réapprovisionné. |
| Security.ApiRateLimit.<br>RetryAfterSeconds | entier | Valeur envoyée dans l'en-tête `Retry-After` avec la réponse HTTP `429 Too Many Requests`. |
| Security.ApiRateLimit.<br>SharedStorageDirectory | text | Lors de l'exécution dans des conteneurs, utilisez un montage partagé afin que les données de calcul de limite de débit utilisateur soient accessibles à chaque instance. |

#### Exemple pour l'API

```json
"ApiRateLimit": {
  "ReadRequestsPerMinute": 120,
  "MutationRequestsPerMinute": 20,
  "QueueLimit": 0,
  "ReplenishmentPeriodSeconds": 60,
  "RetryAfterSeconds": 60,
  "SharedStorageDirectory": "C:\\app\\data\\portal\\rate-limit"
}
```

#### Exemple pour l'AdminAPI

```json
"ApiRateLimit": {
  "ReadRequestsPerMinute": 120,
  "MutationRequestsPerMinute": 20,
  "QueueLimit": 0,
  "ReplenishmentPeriodSeconds": 60,
  "RetryAfterSeconds": 60,
  "SharedStorageDirectory": "C:\\app\\data\\admin\\rate-limit"
}
```

Avec cet exemple, un utilisateur peut effectuer jusqu'à 120 lectures et 20 mutations par période de 60 secondes. Une requête supplémentaire est rejetée avec HTTP 429 et il est conseillé de réessayer après 60 secondes.

La clé utilisée pour le budget combine normalement le locataire Entra ID et l'identité de l'utilisateur. Pour une demande anonyme ou sans revendication utilisable, le code utilise le nom d'identité, l'adresse IP ou `unknown` comme solution de secours.

## Téléchargeur d'images

Cette sous-section limite les images `raster` téléchargées à partir d'URL distantes. C'est important car une URL fournie par un utilisateur pourrait être utilisée pour tenter de joindre un service interne ou pour envoyer un fichier très volumineux.


Un format raster est une image composée de points colorés appelés pixels. PNG, JPEG, GIF, BMP et WebP sont des exemples de formats raster. En revanche, SVG est un format vectoriel : il décrit l'image avec du code et des formes. Le module accepte les formats raster reconnus par leur signature binaire et rejette le contenu qui ne correspond pas à une image prise en charge.

`ImageDownloader` est utilisé pour télécharger et valider des images raster à distance, notamment lors de la génération ou de la préparation du livre. Il est également utilisé lorsque le générateur doit relire une image mise en cache à partir de son URL. Le module ne télécharge pas de fichiers audio : il accepte uniquement les ressources qui réussissent les vérifications du format d'image.

| Clé | Type | Descriptif |
|:---|:---:|:---|
| `Security.<br>ImageDownloader.<br>MaxImageBytes` | long | Taille maximale acceptée pour une image téléchargée, en octets. La validation autorise une valeur comprise entre `1` et `1073741824` octets. |

#### Exemple pour l'API

```json
"ImageDownloader": {
  "MaxImageBytes": 10485760
}
```

#### Exemple pour l'AdminAPI

```json
"ImageDownloader": {
  "MaxImageBytes": 10485760
}
```

`10485760` octets correspondent à environ 10 Mio.

Le code effectue plus de contrôles que la seule taille :


- seules les URL HTTPS absolues sur le port 443 sont acceptées ;
- les adresses privées, locales, de bouclage, de liaison locale, de multidiffusion et réservées sont rejetées ;
- La résolution DNS est vérifiée avant la connexion et à nouveau lorsque le socket est ouvert pour réduire le risque de rebinding DNS ;
- s'il est fourni, `Content-Type` doit commencer par `image/` ;
- la taille est vérifiée à l'aide de `Content-Length` lorsqu'elle existe et lors de la lecture du flux lorsqu'elle n'existe pas ou n'est pas fiable ;
- la signature binaire doit correspondre à une image raster PNG, JPEG, GIF, BMP ou WebP ;
- Les contenus SVG, HTML, XML ou autres contenus arbitraires ne sont pas acceptés comme image raster.

## Recommandations de déploiement

- Gardez `Security.Headers.Enabled`, `EnableHsts` et `EnforceHttps` activés en production lorsque l'architecture HTTPS est correctement configurée.
- Remplacez toutes les valeurs `__override__value__` avant de démarrer l'API.
- Ne publiez jamais `AccountKey`, `ClientSecret`, des texts de connexion ou d'autres secrets dans un référentiel Git ou dans cette documentation.
- Définissez `AllowedOrigins` sur une liste explicite de domaines connus. N'utilisez pas d'origine générique ni de caractère générique.

- Vérifiez que `AllowedBlobOrigins` correspond exactement aux domaines réellement utilisés par Blob Storage.
- Partagez des répertoires d'authentification entre les répliques de la même API ou utilisez un stockage distribué approprié.
- Tester les modifications du CSP dans un environnement de staging : une politique trop stricte peut empêcher l'interface de charger ses scripts, styles, images ou médias.
- Ajustez les limites de débit en fonction de la charge réelle et surveillez les réponses HTTP 429.
- Gardez une limite d'image raisonnable : l'augmenter augmente également la mémoire que les téléchargements et les décodeurs d'images peuvent consommer.

## Fichiers de référence

- Enregistrement de la configuration : `JbtiEvolution.OraklLearn.Security/Configuration/SecuritySettingsExtensions.cs`
- Options d'en-tête : `JbtiEvolution.OraklLearn.Security/Configuration/SecurityHeadersSettings.cs`
- Options CORS : `JbtiEvolution.OraklLearn.Security/Configuration/CorsSettings.cs`
- Options de limite de débit : `JbtiEvolution.OraklLearn.Security/Configuration/ApiRateLimitSettings.cs`
- Options de téléchargement d'images : `JbtiEvolution.OraklLearn.Security/Configuration/ImageDownloaderSettings.cs`
- Options d'authentification-stockage : `JbtiEvolution.OraklLearn.Security/Configuration/AuthenticationStorageOptions.cs`


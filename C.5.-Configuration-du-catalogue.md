<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/C.5.-Catalog-configuration">English</a></p>

# Documentation de configuration
Tous les paramètres pris en charge pour le projet *Catalog* `JbtiEvolution.OraklLearn.Catalog` se trouvent dans le fichier `appsettings.json`.

## AzureAd

Le code source a été testé avec *Azure Entra ID*. Toutes les valeurs se rapportent à l'intégration à l'aide d'un Entra ID *App Registration*.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| AzureAd.Instance | text | URL de base de l’autorité Microsoft Entra ID/Azure AD. Cette valeur ne doit pas être modifiée. | https://login.microsoftonline.com/ |
| AzureAd.Domain | text | Domaine locataire Azure AD. | `<domain-in-azure>` |
| AzureAd.TenantId | text | Identifiant du locataire Azure AD. | `<tenant-id>` |
| AzureAd.ClientId | text | ID client d’application enregistré dans Azure AD. | `client-id>` |
| AzureAd.Audience | text | Public attendu pour les jetons d’authentification API. Cette valeur est la même que `TenantId`. | `<client-id>` |
| AzureAd.Scope | text | Portée de l'API utilisée pour l'autorisation. La valeur est définie sur *Inscriptions d'application > Exposer une API > URI d'ID d'application*. | `<scope>` |


Reportez-vous à la documentation Microsoft pour obtenir des conseils sur la gestion de [l'enregistrement de l'application](https://learn.microsoft.com/fr-ca/entra/identity-platform/quickstart-configure-app-access-web-apis?source=recommendations). Le module Catalogue implémente le flux OpenID Connect (OIDC) [On-Behalf-Of](https://learn.microsoft.com/fr-ca/entra/identity-platform/v2-oauth2-on-behalf-of-flow) (OBO). Les applications **WebApi** et **AdminApi** doivent disposer d'un accès par délégation à l'application **Catalog**. À l'aide d'Entra ID, la délégation doit être configurée dans l'enregistrement de l'application **Catalogue**.

#### Exemple

```json
"AzureAd": {
  "Instance": "https://login.microsoftonline.com/",
  "Domain": "<AZURE_AD_DOMAIN>",
  "TenantId": "<AZURE_AD_TENANT_ID>",
  "ClientId": "<AZURE_AD_CLIENT_ID>",
  "Audience": "<AZURE_AD_AUDIENCE>",
  "Scope": "<AZURE_AD_SCOPE>"
}
```


## OpenID

Parmi toutes les revendications OpenID, seul un ensemble minimum est disponible lorsque Microsoft Entra ID est utilisé comme émetteur OpenID Connect.<br><br>Le service back-end du catalogue n'est pas accessible directement par les utilisateurs. Au lieu de cela, le services `API` et `AdminAPI` se connectent au service de catalogue au nom de l'utilisateur. Le service de catalogue reçoit un jeton d'accès en aval du service appelant.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| OpenId.UserIdentityIdClaim | text | Nom de la revendication ajouté au jeton d'accès par l'émetteur OpenID pour identifier l'utilisateur connecté. Avec Microsoft Entra ID, `preferred_username` est couramment utilisé comme nom d'utilisateur lisible par l'homme, tel qu'une adresse e-mail ou un UPN.  | preferred_username |

#### Références de l'ID Microsoft Entra

- [Référence des revendications du jeton d'identification](https://learn.microsoft.com/fr-ca/entra/identity-platform/id-token-claims-reference)
- [Référence des revendications du jeton d'accès](https://learn.microsoft.com/fr-ca/entra/identity-platform/access-token-claims-reference)

#### Exemple

```json
"OpenId": {
  "UserIdentityIdClaim": "preferred_username"
}
```


## Hôtes autorisés

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| AllowedHosts | text | Hôtes autorisés par l'application ASP.NET Core. `*` autorise tous les hôtes. | * |

#### Exemple

```json
"AllowedHosts": "*"
```


## Stockage Catalogue

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| CatalogStorage.AccountName | text | Le nom du compte de stockage. | |
| CatalogStorage.AccountKey | text | Clé d'accès extraite de la ressource du compte de stockage Azure. |  |
| CatalogStorage.CatalogContainer| text | Nom du conteneur d’objets blob dans lequel le contenu de l’index, du livre et de l’examen est stocké. |  |

#### Exemple


```json
"CatalogStorage": {
  "AccountName": "orakllearn",
  "AccountKey": "<STORAGE_ACCOUNT_KEY>",
  "CatalogContainer": "catalog"
}
```


## Catalogue

Paramètres utilisés par les mécanismes liés au catalogue.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Catalog.BookIndexBlobName | text | Le nom du fichier d'index du livre. | index/book-index.json |
| Catalog.ExamIndexBlobName | text | Le nom du fichier d’index d’examen. | index/exam-index.json |
| Catalog.BucketLockingMaxDuration| text | Durée (en millisecondes) pendant laquelle l'application attendra pendant que le cache est en cours de modification, pour éviter les collisions multithreading. Définir cette valeur trop élevée peut entraîner une latence et un comportement inattendu. | 5000 |
| Catalog.CacheSyncInterval| text | Délai en secondes entre chaque actualisation du cache et persistance du fichier dans le stockage. Notez que ce délai représente le temps estimé nécessaire à l'actualisation d'un index après que l'indexeur a ajouté ou supprimé une entrée d'index. | 10 |

#### Exemple

```json
"Catalog": {
  "BookIndexBlobName": "indexes/book-index.json",
  "ExamIndexBlobName": "indexes/exam-index.json",
  "BucketLockingMaxDuration": 5000,
  "CacheSyncInterval": 10
}
```

## Sécurité


Veuillez vous référer à la documentation [Configuration commune de la sécurité](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/C.A.-Configuration-commune-s%C3%A9curit%C3%A9) pour plus de détails sur les paramètres disponibles. Implémentez uniquement la section des paramètres conformément aux exigences suivantes. Les paramètres de sécurité communs supplémentaires seront ignorés.

```json
  "Security": {
    "ApiRateLimit": { },
    "ImageDownloader": { }
  }
```


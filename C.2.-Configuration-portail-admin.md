<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/C.2.-Admin-portal-configuration">English</a></p>

# Documentation de configuration
Tous les paramètres pris en charge pour le projet *AdminApi* `JbtiEvolution.OraklLearn.AdminAPI` se trouvent dans le fichier `appsettings.json`.

## Paramètres de l'application

| Clé | Type | Descriptif | Par défaut |
|---|---|---|---|
| AppSettings.LogoutRedirectUrl | text | URL absolue utilisée une fois la déconnexion terminée. |  |
| AppSettings.GetUserProfileMaxConcurrency | entier | Nombre maximal d'opérations de récupération de profil parallèles à partir du stockage. Augmentez soigneusement pour éviter l’étranglement. | 14 |

#### Exemple

```json
"AppSettings": {
  "LogoutRedirectUrl": "https://admin.orakllearn.example.com/",
  "GetUserProfileMaxConcurrency": 14
}
```


## AzureAd

Le code source a été testé avec *Azure Entra ID*. Toutes les valeurs se rapportent à l'intégration à l'aide d'un Entra ID *App Registration*.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| AzureAd.Instance | text | URL de base de l’autorité Microsoft Entra ID/Azure AD. Cette valeur ne doit pas être modifiée. | https://login.microsoftonline.com/ |
| AzureAd.Domain | text | Domaine locataire Azure AD. | `<domain-in-azure>` |
| AzureAd.TenantId | text | Identifiant du locataire Azure AD. | `<tenant-id>` |
| AzureAd.ClientId | text | ID client d’application enregistré dans Azure AD. | `client-id>` |
| AzureAd.CallbackPath | text | Chemin de rappel OIDC ou URL de rappel absolue dans cette application. Utilisez l’URL publique lorsque AdminAPI est atteint via Azure Application Proxy.` |
| AzureAd.Audience | text | Public attendu pour les jetons d’authentification API. Cette valeur est la même que `TenantId`. | `<client-id>` |
| AzureAd.Scope | text | Portée de l'API utilisée pour l'autorisation. La valeur est définie sur *Inscriptions d'application > Exposer une API > URI d'ID d'application*. | `<scope>` |

Reportez-vous à la documentation Microsoft pour obtenir des conseils sur la gestion de [l'enregistrement de l'application](https://learn.microsoft.com/fr-ca/entra/identity-platform/quickstart-configure-app-access-web-apis?source=recommendations)

#### Exemple

```json
"AzureAd": {
  "Instance": "https://login.microsoftonline.com/",
  "Domain": "<AZURE_AD_DOMAIN>",
  "TenantId": "<AZURE_AD_TENANT_ID>",
  "ClientId": "<AZURE_AD_CLIENT_ID>",
  "CallbackPath": "https://admin.orakllearn.example.com/signin-oidc",
  "Audience": "<AZURE_AD_AUDIENCE>",
  "Scope": "<AZURE_AD_SCOPE>"
}
```


## OpenID

Parmi toutes les revendications OpenID, un ensemble minimum de revendications est disponible lors de l'utilisation de Microsoft Entra ID comme émetteur OpenID Connect.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| OpenId.UserIdentityIdClaim | text | Nom de la revendication ajouté au jeton d'accès par l'émetteur OpenID pour identifier l'utilisateur connecté. Avec Microsoft Entra ID, `preferred_username` est couramment utilisé comme nom d'utilisateur lisible par l'homme, comme une adresse e-mail ou un UPN.  | preferred_username |
| OpenId.UserDisplayNameClaim | text | Nom de revendication ajouté au jeton d'accès par l'émetteur OpenID qui contient le nom d'affichage de l'utilisateur connecté. Avec Microsoft Entra ID, cela correspond généralement au nom d’affichage complet de l’utilisateur. | name |

#### Références de l'ID Microsoft Entra

- [Référence des revendications du jeton d'identification](https://learn.microsoft.com/fr-ca/entra/identity-platform/id-token-claims-reference)
- [Référence des revendications du jeton d'accès](https://learn.microsoft.com/fr-ca/entra/identity-platform/access-token-claims-reference)

#### Exemple

```json
"OpenId": {
  "UserIdentityIdClaim": "preferred_username",
  "UserDisplayNameClaim": "name"
}
```


## Stockage

| Clé | Type | Descriptif | Par défaut |
|---|---|---|---|
| Stockage.AccountName | text | Le nom du compte de stockage. |  |
| Stockage.AccountKey | text | Clé d'accès extraite de la ressource du compte de stockage Azure. |  |
| Stockage.ProfileContainer | text | Nom du conteneur Blob pour les profils utilisateur et système. |  |
| Stockage.CatalogContainer | text | Nom du conteneur blob pour stocker les livres et les examens, y compris le contenu multimédia. |  |
| Stockage.TracingContainer | text | Nom du conteneur blob pour les données de suivi des transactions. |  |
| Stockage.RevisionProjectContainer | text | Nom du conteneur blob pour les projets de révision créés par les utilisateurs lors de la pratique des examens. |  |
| Storage.ExamEditorCachingContainer | text | Nom du conteneur Blob pour les données d’édition d’examen mises en cache par l’utilisateur. |  |
| Storage.BookEditorCachingContainer | text | Nom du conteneur blob pour les données d’édition de livres mises en cache par l’utilisateur. |  |

#### Exemple

```json
"Storage": {
  "AccountName": "orakllearn",
  "AccountKey": "<STORAGE_ACCOUNT_KEY>",
  "ProfileContainer": "profile",
  "CatalogContainer": "catalog",
  "TracingContainer": "transaction-tracing",
  "RevisionProjectContainer": "exam-revision-project",
  "ExamEditorCachingContainer": "exam-editor-caching",
  "BookEditorCachingContainer": "book-editor-caching"
}
```


## Indexeur

| Clé | Type | Descriptif | Par défaut |
|---|---|---|---|
| Indexeur.QueueName | text | Nom de file d'attente pour les messages pilotés par événements qui conservent les données d'indexation et de relation. Lorsqu'un utilisateur est supprimé, toutes les relations avec le contenu et le contenu publié sont supprimées ou supprimées selon les options sélectionnées par l'administrateur. | indexation |
| Indexeur.ConnectionString | text | text de connexion ayant le droit `send`. |  |

#### Exemple


```json
  "Indexer": {
    "QueueName": "indexing",
    "ConnectionString": "<CONNECTION_STRING>"
  }
```


## Mutex

Veuillez vous référer à la documentation de l'[Intégrité des données](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/1.4.-Int%C3%A9grit%C3%A9-des-donn%C3%A9es) pour plus de détails sur les paramètres.


## Sécurité

Veuillez vous référer à la documentation [Configuration commune de la sécurité](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/C.A.-Configuration-commune-s%C3%A9curit%C3%A9) pour plus de détails sur les paramètres disponibles. Implémentez uniquement la section des paramètres conformément aux exigences suivantes. Les paramètres de sécurité communs supplémentaires seront ignorés.

```json
  "Security": {
    "ApiRateLimit": { },
    "ImageDownloader": { }
  }
```


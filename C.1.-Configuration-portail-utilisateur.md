<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/C.1.-User-Portal-Configuration">English</a></p>

# Documentation de configuration

Tous les paramètres pris en charge pour le générateur de projet `JbtiEvolution.OraklLearn.Api` se trouvent dans le fichier `appsettings.json`.

## ApplicationInsights
| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ApplicationInsights.ConnectionString | text | text contenant toutes les informations requises pour initialiser la surveillance Azure Application Insights. | `<ConnectionString>` |

#### Exemple

```json
"ApplicationInsights": {
  "ConnectionString": "<APPLICATION_INSIGHTS_CONNECTION_STRING>"
}
```

## Journalisation

### Niveau de journalisation
| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| Journalisation.LogLevel.Default | text | Journalisation .Net | Informations |
| Journalisation.LogLevel.Microsoft.AspNetCore | text | Journalisation .Net | Avertissement |

#### Exemple

```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning"
  }
}
```


## Paramètres API
Les paramètres liés à l'API n'appartenant pas à une section dédiée sont définis ici. Cette section couvre diverses variables.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ApiSettings.LogoutRedirectUrl | text | URL pour rediriger l'utilisateur après la déconnexion. | _/portail.html |
| ApiSettings.BookContentSasMinutes | entier | Durée en minutes pour les URL SAS générées utilisées pour accéder au contenu du livre. Cette valeur est utilisée pour tous les types de contenu par modules tels que la visionneuse, l'éditeur, le module d'examen et autres. | 1440 |
| ApiSettings.BookCachingCopierMaxMinutes | entier | Durée maximale, en minutes, autorisée pour copier un fichier dans le cache. Cette valeur est combinée à `BookCachingCopierParallelism`. | 2 |
| ApiSettings.BookCachingCopierParallelism | entier | Lorsqu'un utilisateur ouvre un livre pour le modifier, tout le contenu multimédia est copié dans le cache utilisateur. Cette valeur définit le nombre maximum d'opérations de copie pouvant être exécutées en parallèle. Utilisez une valeur raisonnable pour éviter de générer trop de requêtes HTTP sur les ressources Azure. Cette valeur est combinée à`BookCachingCopierMaxMinutes`. | 20 |
| ApiSettings.BookEditorUploadUrlSasMinutes | entier | Durée en minutes pour le téléchargement des URL SAS utilisées par l'éditeur du livre. Il est utilisé pour télécharger des images. | 5 |
| ApiSettings.ProfileEventHistory| entier | Nombre d'événements de profil les plus récents renvoyés à l'utilisateur. | 40 |
| ApiSettings.AdminPortalUrl | text | L'URL utilisée pour accéder au site du portail d'administration. | `https://admin.server.com` |

#### Exemple

```json
"ApiSettings": {
  "LogoutRedirectUrl": "/promo/index.html",
  "BookContentSasMinutes": 1440,
  "BookCachingCopierMaxMinutes": 2,
  "BookCachingCopierParallelism": 20,
  "BookEditorUploadUrlSasMinutes": 5,
  "ProfileEventHistory": 40,
  "AdminPortalUrl": "https://admin.orakllearn.example.com"
}
```

## Paramètres du gestionnaire d'examen

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ExamManagerSettings.MaxExamsCountPolicy | entier | Nombre maximum d'examens autorisés lorsqu'un utilisateur crée un *Projet de révision* à partir du module *Étudier pour un examen*. | 3 |

#### Exemple

```json
"ExamManagerSettings": {
  "MaxExamsCountPolicy": 3
}
```


## Paramètres de révision

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| RevisionSettings.BlockSize | entier | Spécifie le nombre de questions renvoyées à l'interface utilisateur à un moment où un utilisateur s'entraîne à un *Projet de révision*. Le renvoi des questions par blocs améliore les performances côté client lorsque l'utilisateur clique sur *Question suivante* et contribue à réduire le décalage. Le bloc suivant est automatiquement chargé lorsque l'utilisateur approche de la fin du bloc en cours. | 4 |

#### Exemple

```json
"RevisionSettings": {
  "BlockSize": 4
}
```


### Niveaux d'effort

Liste des seuils et des ratios de niveau d'effort utilisés lors du traitement des révisions. `Max` et `Ratio` déterminent le nombre de questions présentées à l'utilisateur lors d'une session d'exercices pratiques.

Lorsque l'utilisateur sélectionne un niveau d'effort pour un examen, `Max` définit le nombre cible de questions pour la session. Si le projet de révision contient un nombre inhabituellement élevé de questions pour le niveau sélectionné, `Ratio` est utilisé pour calculer un nombre de questions ajusté. Le nombre final de questions est le plus grand entre `Max` et la valeur basée sur le ratio, arrondie au multiple de 5 le plus proche. Cela garantit que la taille de la session reste alignée sur le niveau d'effort sélectionné tout en tenant compte du nombre total de questions disponibles.

Remarque : Seul un nombre fixe de 3 niveaux est pris en charge. Tous les niveaux supplémentaires seront ignorés.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| RevisionSettings.EffortLevels | tableau | |  |
| RevisionSettings.EffortLevels[0].Max | entier | Nombre de questions pour le niveau d'effort 1. | 25 |
| RevisionSettings.EffortLevels[0].Ratio | numéro | Ratio appliqué pour le niveau d'effort 1. | 0,1 |
| RevisionSettings.EffortLevels[1].Max | entier | Nombre de questions pour le niveau d'effort 2. | 45 |
| RevisionSettings.EffortLevels[1].Ratio | numéro | Ratio appliqué pour le niveau d'effort 2. | 0,18 |
| RevisionSettings.EffortLevels[2].Max | entier | Nombre de questions pour le niveau d'effort 3. | 65 |
| RevisionSettings.EffortLevels[2].Ratio | numéro | Ratio appliqué pour le niveau d'effort 3. | 0,25 |

#### Exemple

```json
"EffortLevels": [
  {
    "Max": 25,
    "Ratio": 0.1
  },
  {
    "Max": 45,
    "Ratio": 0.18
  },
  {
    "Max": 65,
    "Ratio": 0.25
  }
]
```


## AzureAd

Le code source a été testé avec *Azure Entra ID*. Toutes les valeurs se rapportent à l'intégration à l'aide d'un Entra ID *App Registration*.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| AzureAd.Instance | text | URL de base de l’autorité Microsoft Entra ID/Azure AD. Cette valeur ne doit pas être modifiée. | https://login.microsoftonline.com/ |
| AzureAd.Domain | text | Domaine locataire Azure AD. | `<domain-in-azure>` |
| AzureAd.TenantId | text | Identifiant du locataire Azure AD. | `<tenant-id>` |
| AzureAd.ClientId | text | ID client d’application enregistré dans Azure AD. | `client-id>` |
| AzureAd.CallbackPath | text | Chemin de rappel OpenID Connect utilisé après l’authentification. Utilisez l’URL publique lorsque AdminAPI est atteint via Azure Application Proxy. | /signin-oidc |
| AzureAd.Audience | text | Public attendu pour les jetons d’authentification API. Cette valeur est la même que `TenantId`. | `<client-id>` |
| AzureAd.Scope | text | Portée de l'API utilisée pour l'autorisation. La valeur est définie sur *Inscriptions d'application > Exposer une API > URI d'ID d'application*. | `<scope>` |
| AzureAd.ClientSecret | text | Secret utilisé pour l’accès au flux d’informations d’identification client. L'API demande un nouveau jeton d'accès pour se connecter à une API back-end en aval, telle que le catalogue de livres et d'examens. | `<secret>` |

Reportez-vous à la documentation Microsoft pour obtenir des conseils sur la gestion de [l'enregistrement de l'application](https://learn.microsoft.com/fr-ca/entra/identity-platform/quickstart-configure-app-access-web-apis?source=recommendations)

#### Exemple

```json
"AzureAd": {
  "Instance": "https://login.microsoftonline.com/",
  "Domain": "<AZURE_AD_DOMAIN>",
  "TenantId": "<AZURE_AD_TENANT_ID>",
  "ClientId": "<AZURE_AD_CLIENT_ID>",
  "CallbackPath": "/signin-oidc",
  "Audience": "<AZURE_AD_AUDIENCE>",
  "Scope": "<AZURE_AD_SCOPE>",
  "ClientSecret": "<AZURE_AD_CLIENT_SECRET>"
}
```


## OpenID

Parmi toutes les revendications OpenID, un ensemble minimum de revendications est disponible lors de l'utilisation de Microsoft Entra ID comme émetteur OpenID Connect.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| OpenId.UserIdentityIdClaim | text | Nom de la revendication ajouté au jeton d'accès par l'émetteur OpenID pour identifier l'utilisateur connecté. Avec Microsoft Entra ID, `preferred_username` est couramment utilisé comme nom d'utilisateur lisible par l'homme, comme une adresse e-mail ou un UPN.  | preferred_username |
| OpenId.UserDisplayNameClaim | text | Nom de revendication ajouté au jeton d'accès par l'émetteur OpenID qui contient le nom d'affichage de l'utilisateur connecté. Avec Microsoft Entra ID, cela correspond généralement au nom d’affichage complet de l’utilisateur. | name |
| OpenId.TenantIdClaim| text | Nom de la revendication qui fournit l'ID d'organisation unique. Dans le contexte Azure, cela correspond à l’ID de locataire unique au monde. | http://schemas.microsoft.com/<br>identity/claims/tenantid |
| OpenId.UserObjectIdClaim | text | Nom de la revendication qui fournit l'ID utilisateur unique. | http://schemas.microsoft.com/<br>identity/claims/objectidentifier |
| OpenId.FirstNameClaim | text | Nom de la revendication qui fournit le prénom de l'utilisateur. | http://schemas.xmlsoap.org/<br>ws/2005/05/identity/claims/surname |
| OpenId.LastNameClaim | text | Nom de la revendication qui fournit le nom de famille de l'utilisateur. | http://schemas.xmlsoap.org/<br>ws/2005/05/identity/claims/givenname |
| OpenId.PublicPages | tableau(text) | Lorsqu'un utilisateur demande une page, le jeton d'accès OpenID est validé pour déterminer si la page appartient à une zone sécurisée. Les pages publiques sont accessibles sans authentification. | / <br> /portal.html <br> /index.html <br> /promo |
| OpenId.ProtectedPages | tableau(text) | Lorsqu'un utilisateur demande une page protégée, le jeton d'accès OpenID est validé avant que l'accès ne soit accordé. Si le jeton est valide, l'utilisateur peut accéder à la page ; sinon, une authentification est requise. | /about.html <br> /bookeditor.html <br> /bookreader.html <br> /exameditor.html <br> /examrevision.html <br> /generator.html <br> /settings.html |

#### Références de l'ID Microsoft Entra

- [Référence des revendications du jeton d'identification](https://learn.microsoft.com/fr-ca/entra/identity-platform/id-token-claims-reference)
- [Référence des revendications du jeton d'accès](https://learn.microsoft.com/fr-ca/entra/identity-platform/access-token-claims-reference)

#### Exemple

```json
"OpenId": {
  "UserIdentityIdClaim": "preferred_username",
  "UserDisplayNameClaim": "name",
  "PublicPages": [
    "/",
    "/index.html",
    "/promo"
  ],
  "ProtectedPages": [
    "/about.html",
    "/bookeditor.html",
    "/bookreader.html",
    "/exameditor.html",
    "/examrevision.html",
    "/generator.html",
    "/settings.html"
  ]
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


## Catalogue des livres et des examens
Il existe une instance dédiée chargée de gérer le catalogue global, comprenant tous les livres et examens accessibles à tous. Cette API est exposée via le service API, qui agit comme un proxy et appelle l'instance de catalogue et de moteur de recherche.<br><br>
Cette API peut également être utilisée par des systèmes externes, c'est pourquoi elle est hébergée dans une instance distincte du projet API principal.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Catalogue.BaseUrl | text |L'adresse utilisée pour se connecter à l'API du catalogue back-end. | `https://...`|
| Catalogue.Scopes | Tableau(text) | Liste des étendues OpenID requises pour l’API du catalogue backend. |  |

#### Exemple

```json
"Catalog": {
  "BaseUrl": "https://catalog.orakllearn.example.com",
  "Scopes": [
    "<CATALOG_API_SCOPE>"
  ]
}
```

## Stockage

Tous les contenus, traces et autres données sont stockés dans un conteneur Azure Blob Storage dédié. Cette section contient la configuration requise pour se connecter au stockage.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Stockage.AccountName | text | Le nom du compte de stockage. | |
| Stockage.AccountKey | text | Clé d'accès extraite de la ressource du compte de stockage Azure. |  |
| Stockage.ProfileContainer | text | Nom du conteneur Blob pour les profils utilisateur et système. |  |
| Stockage.TracingContainer | text | Nom du conteneur blob pour les données de trace de transaction, y compris les détails de demande, de réponse et de trace.<br><br>Lorsqu'un utilisateur déclenche un message basé sur un événement, une transaction est créée avec tous les détails de traitement requis. Le générateur traite la transaction et le WebApi lit son état et ses données pour afficher les résultats dans l'interface Web. |  |
| Stockage.CatalogContainer | text | Nom du conteneur blob pour stocker les livres et les examens, y compris le contenu multimédia. |  |
| Stockage.RevisionProjectContainer | text | Nom du conteneur Blob pour les projets de révision créés par les utilisateurs lors de la pratique des examens, stockés dans un conteneur Azure Blob Storage dédié. |  |
| Storage.ExamEditorCachingContainer | text | Nom du conteneur Blob pour les données de l’édition d’examen mises en cache, stockées dans un conteneur Azure Blob Storage dédié. |  |
| Storage.BookEditorCachingContainer | text | Nom du conteneur Blob pour les données d’édition de livre mises en cache, stockées dans un conteneur Azure Blob Storage dédié. |  |

#### Exemple

```json
"Storage": {
  "AccountName": "orakllearn",
  "AccountKey": "<STORAGE_ACCOUNT_KEY>",
  "ProfileContainer": "profile",
  "TracingContainer": "transaction-tracing",
  "CatalogContainer": "catalog",
  "RevisionProjectContainer": "exam-revision-project",
  "ExamEditorCachingContainer": "exam-editor-caching",
  "BookEditorCachingContainer": "book-editor-caching"
}
```


## ServiceBus

### Files d'attente
Les files d'attente définies dans **Azure Service Bus** sont utilisées pour distribuer le trafic de messagerie en fonction du temps de traitement et de la charge de travail attendus.

Vous pouvez configurer chaque file d'attente en fonction de votre propre topologie et de vos exigences de traitement. Le tableau ci-dessous fournit la configuration recommandée pour répartir correctement la charge de travail.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ServiceBus:Files d'attente | tableau | Liste des configurations de file d’attente Azure Service Bus. |  |
|  |
| ServiceBus.Queues[0].QueueName | text | Nom de file d’attente pour les messages événementiels de longue durée. | slow |
| ServiceBus.Queues[0].ConnectionString | text | text de connexion ayant le droit `send`. |  |
| ServiceBus.Queues[0].IsDefault | booléen | Indique si cette file d'attente est la file d'attente par défaut pour les messages non spécifiés dans `ClassMap`. Une seule file d'attente peut être définie par défaut. | vrai |
|  |
| ServiceBus.Queues[1].QueueName | text | Nom de la file d’attente pour les messages événementiels en cours d’exécution modérés. | moderated |
| ServiceBus.Queues[1].ConnectionString | text | text de connexion ayant le droit `send`. |  |
| ServiceBus.Queues[1].IsDefault | booléen |  | faux |
|  |
| ServiceBus.Queues[2].QueueName | text | Nom de file d’attente pour les messages événementiels à exécution rapide. | fast |
| ServiceBus.Queues[2].ConnectionString | text | text de connexion ayant le droit `send`. |  |
| ServiceBus.Queues[2].IsDefault | booléen |  | faux |

#### Exemple

```json
"Queues": [
  {
    "QueueName": "slow",
    "ConnectionString": "<SERVICEBUS_SLOW_CONNECTION_STRING>",
    "IsDefault": true
  },
  {
    "QueueName": "indexing",
    "ConnectionString": "<SERVICEBUS_INDEXING_CONNECTION_STRING>",
    "IsDefault": false
  }
]
```


### Carte de classe

`ClassMap` définit les règles qui acheminent les messages événementiels vers la file d'attente liée appropriée. Il n’est pas obligatoire de documenter chaque message. Si un message n'est pas défini dans `ClassMap`, la file d'attente par défaut est utilisée. Le tableau ci-dessous fournit la configuration de mappage recommandée pour répartir correctement la charge de travail.

Un ID de message doit être préfixé par `JbtiEvolution.OraklLearn.Types.Messaging.`.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ServiceBus:ClassMap | tableau | Liste des cartes |  |
|  |
| ServiceBus.ClassMap[0].ClassType | text |  | JbtiEvolution.OraklLearn.Types.Messaging.BookGeneratorMessageV1 |
| ServiceBus.ClassMap[0].QueueName | text |  | slow |
|  |
| ServiceBus.ClassMap[1].ClassType | text |  | JbtiEvolution.OraklLearn.Types.Messaging.FinetunePromptMessageV1 |
| ServiceBus.ClassMap[1].QueueName | text |  | fast |
|  |
| ServiceBus.ClassMap[2].ClassType | text |  | JbtiEvolution.OraklLearn.Types.Messaging.ExamReviewMessageV1 |
| ServiceBus.ClassMap[2].QueueName | text |  | fast |
|  |
| ServiceBus.ClassMap[3].ClassType | text |  | JbtiEvolution.OraklLearn.Types.Messaging.SpellingCheckMDMessageV1 |
| ServiceBus.ClassMap[3].QueueName | text |  | fast |
|  |
| ServiceBus.ClassMap[4].ClassType | text |  | JbtiEvolution.OraklLearn.Types.Messaging.BookRegeneratorMessageV1 |
| ServiceBus.ClassMap[4].QueueName | text |  | slow |

#### Exemple

```json
"ClassMap": [
  {
    "ClassType": "JbtiEvolution.OraklLearn.Types.Messaging.BookGeneratorMessageV1",
    "QueueName": "slow"
  },
  {
    "ClassType": "JbtiEvolution.OraklLearn.Types.Messaging.FinetunePromptMessageV1",
    "QueueName": "fast"
  }
]
```


# ModelPolicies

## ContentWriterRequest
L'éditeur de livres propose une fonctionnalité qui génère automatiquement des titres, du contenu et/ou des références externes. Pour fonctionner efficacement, le processeur d’écriture a besoin de suffisamment de données pour comprendre le contexte.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.ContentWriterRequest.ChapterCount.Minimum | entier | Nombre minimum de chapitres existants requis avant d'exécuter le rédacteur. Cela fournit suffisamment d’informations contextuelles. | 4 |
| ModelPolicies.ContentWriterRequest.ChapterCount.Maximum | entier | Nombre maximum de chapitres existants requis avant d'exécuter le rédacteur. | 30 |
| ModelPolicies.ContentWriterRequest.ContentLength.Minimum | entier | Longueur minimale du contenu que l'écrivain doit générer. Cela fournit suffisamment d’informations contextuelles. | 100 |
| ModelPolicies.ContentWriterRequest.ContentLength.Maximum | entier | Longueur maximale du contenu que le rédacteur peut générer. | 15000 |
| ModelPolicies.ContentWriterRequest.ExtRefsMinContentLength | entier | Longueur minimale du contenu requise pour inclure des références externes. Les références externes ne peuvent être déterminées que si suffisamment de texte est fourni. | 350 |

#### Exemple

```json
"ContentWriterRequest": {
  "ChapterCount": {
    "Minimum": 4,
    "Maximum": 30
  },
  "ContentLength": {
    "Minimum": 100,
    "Maximum": 80000
  },
  "ExtRefsMinContentLength": 350
}
```


## Livre

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.TitleLength.Minimum | entier | Longueur minimale autorisée du titre du livre. | 30 |
| ModelPolicies.Book.TitleLength.Maximum | entier | Longueur maximale autorisée du titre de livre. | 120 |
| ModelPolicies.Book.SummaryLength.Minimum | entier | Longueur minimale autorisée du résumé du livre. | 100 |
| ModelPolicies.Book.SummaryLength.Maximum | entier | Longueur maximale autorisée du résumé du livre. | 6000 |

#### Exemple

```json
"Book": {
  "TitleLength": {
    "Minimum": 30,
    "Maximum": 120
  },
  "SummaryLength": {
    "Minimum": 100,
    "Maximum": 6000
  }
}
```


### Étiquettes


| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.Tags.Length.Minimum | entier | Longueur minimale autorisée pour chaque étiquette de livre. | 2 |
| ModelPolicies.Book.Tags.Length.Maximum | entier | Longueur maximale autorisée pour chaque étiquette de livre. | 35 |
| ModelPolicies.Book.Tags.Count.Minimum | entier | Nombre minimum d'étiquettes autorisées par livre. | 1 |
| ModelPolicies.Book.Tags.Count.Maximum | entier | Nombre maximum d'étiquettes autorisées par livre. | 10 |

#### Exemple

```json
"Tags": {
  "Length": {
    "Minimum": 2,
    "Maximum": 35
  },
  "Count": {
    "Minimum": 1,
    "Maximum": 10
  }
}
```


### Chapitres

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.Chapters.TitleLength.Minimum | entier | Longueur minimale autorisée du titre du chapitre. | 5 |
| ModelPolicies.Book.Chapters.TitleLength.Maximum | entier | Longueur maximale autorisée du titre de chapitre. | 120 |
| ModelPolicies.Book.Chapters.Count.Minimum | entier | Nombre minimum de chapitres autorisés dans un livre. | 1 |
| ModelPolicies.Book.Chapters.Count.Maximum | entier | Nombre maximum de chapitres autorisés dans un livre. | 8 |
| ModelPolicies.Book.Chapters.ContentLength.Minimum | entier | Longueur minimale autorisée du contenu du chapitre. | 100 |
| ModelPolicies.Book.Chapters.ContentLength.Maximum | entier | Longueur maximale autorisée du contenu du chapitre. | 15000 |

#### Exemple

```json
"Chapters": {
  "TitleLength": {
    "Minimum": 5,
    "Maximum": 120
  },
  "Count": {
    "Minimum": 1,
    "Maximum": 8
  },
  "ContentLength": {
    "Minimum": 100,
    "Maximum": 40000
  }
}
```


### Synopsis

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.Synopsys.Length.Minimum | entier | Longueur minimale autorisée des éléments de synthèse. | 3 |
| ModelPolicies.Book.Synopsys.Length.Maximum | entier | Longueur maximale autorisée des éléments de synthèse. | 80 |
| ModelPolicies.Book.Synopsys.Count.Minimum | entier | Nombre minimum d'éléments de synthèse autorisés. | 1 |
| ModelPolicies.Book.Synopsys.Count.Maximum | entier | Nombre maximum d'éléments de synthèse autorisés. | 10 |

#### Exemple

```json
"Synopsys": {
  "Length": {
    "Minimum": 3,
    "Maximum": 80
  },
  "Count": {
    "Minimum": 1,
    "Maximum": 10
  }
}
```


### Sections

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.Sections.TitleLength.Minimum | entier | Longueur minimale autorisée du titre de section. | 5 |
| ModelPolicies.Book.Sections.TitleLength.Maximum | entier | Longueur maximale autorisée du titre de section. | 120 |
| ModelPolicies.Book.Sections.Count.Minimum | entier | Nombre minimum de sections autorisées. | 1 |
| ModelPolicies.Book.Sections.Count.Maximum | entier | Nombre maximum de sections autorisées. | 5 |

#### Exemple

```json
"Sections": {
  "TitleLength": {
    "Minimum": 5,
    "Maximum": 120
  },
  "Count": {
    "Minimum": 1,
    "Maximum": 5
  }
}
```


## Quiz

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.Quizzes.QuestionCount.Minimum | entier | Nombre minimum de questions de quiz autorisées. | 2 |
| ModelPolicies.Book.Quizzes.QuestionCount.Maximum | entier | Nombre maximum de questions de quiz autorisées. | 10 |
| ModelPolicies.Book.Quizzes.QuestionLength.Minimum | entier | Longueur minimale autorisée des questions du quiz. | 20 |
| ModelPolicies.Book.Quizzes.QuestionLength.Maximum | entier | Longueur maximale autorisée des questions du quiz. | 200 |
| ModelPolicies.Book.Quizzes.AnswerCount.Minimum | entier | Nombre minimum de réponses autorisées par question du quiz. | 2 |
| ModelPolicies.Book.Quizzes.AnswerCount.Maximum | entier | Nombre maximum de réponses autorisées par question du quiz. | 6 |
| ModelPolicies.Book.Quizzes.AnswerLength.Minimum | entier | Longueur minimale autorisée des réponses au quiz. | 1 |
| ModelPolicies.Book.Quizzes.AnswerLength.Maximum | entier | Longueur maximale autorisée des réponses au quiz. | 80 |

#### Exemple

```json
"Quizzes": {
  "QuestionCount": {
    "Minimum": 2,
    "Maximum": 10
  },
  "QuestionLength": {
    "Minimum": 20,
    "Maximum": 200
  },
  "AnswerCount": {
    "Minimum": 2,
    "Maximum": 6
  },
  "AnswerLength": {
    "Minimum": 1,
    "Maximum": 80
  }
}
```


### Références externes

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ModelPolicies.Book.ExternalReferences.TitleLength.Minimum | entier | Longueur minimale autorisée du titre de référence externe. | 5 |
| ModelPolicies.Book.ExternalReferences.TitleLength.Maximum | entier | Longueur maximale autorisée du titre de référence externe. | 60 |
| ModelPolicies.Book.ExternalReferences.ParutionDateLength.Minimum | entier | Longueur minimale autorisée de la date de publication. | 2 |
| ModelPolicies.Book.ExternalReferences.ParutionDateLength.Maximum | entier | Longueur maximale autorisée de la date de publication. | 15 |
| ModelPolicies.Book.ExternalReferences.AuthorLength.Minimum | entier | Longueur minimale autorisée du nom d'auteur. | 2 |
| ModelPolicies.Book.ExternalReferences.AuthorLength.Maximum | entier | Longueur maximale autorisée du nom d'auteur. | 25 |
| ModelPolicies.Book.ExternalReferences.AuthorCount.Minimum | entier | Nombre minimum d'auteurs autorisé. | 0 |
| ModelPolicies.Book.ExternalReferences.AuthorCount.Maximum | entier | Nombre maximum d'auteurs autorisés. | 4 |
| ModelPolicies.Book.ExternalReferences.PublisherLength.Minimum | entier | Longueur minimale autorisée du nom d'éditeur. | 3 |
| ModelPolicies.Book.ExternalReferences.PublisherLength.Maximum | entier | Longueur maximale autorisée du nom d'éditeur. | 30 |

#### Exemple

```json
"ExternalReferences": {
  "TitleLength": {
    "Minimum": 5,
    "Maximum": 120
  },
  "ParutionDateLength": {
    "Minimum": 2,
    "Maximum": 15
  },
  "AuthorLength": {
    "Minimum": 2,
    "Maximum": 25
  },
  "AuthorCount": {
    "Minimum": 0,
    "Maximum": 4
  },
  "PublisherLength": {
    "Minimum": 3,
    "Maximum": 50
  }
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


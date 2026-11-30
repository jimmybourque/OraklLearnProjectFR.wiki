<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/C.4.-Indexer-configuration">English</a></p>

# Documentation de configuration

Tous les paramètres pris en charge pour le projet *Indexer* `JbtiEvolution.OraklLearn.Indexer` se trouvent dans le fichier `appsettings.json`.

## ApplicationInsights
| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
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
|:---|:---:|:---|:---|
| Logging.LogLevel.Default | text | Journalisation .Net | Information |
| Logging.LogLevel.Microsoft | text | Journalisation .Net | Warning |
| Logging.LogLevel.Azure | text | Ressources Azure | Warning |

#### Exemple

```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft": "Warning",
    "Azure": "Warning"
  }
}
```

## Stockage

Tous les contenus, traces et autres données sont stockés dans un conteneur Azure Blob Storage dédié. Cette section contient la configuration requise pour se connecter au stockage.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Storage.AccountName | text | Le nom du compte de stockage. | |
| Storage.AccountKey | text | Clé d'accès extraite de la ressource du compte de stockage Azure. |  |
| Storage.CatalogContainer| text | Nom du conteneur blob pour stocker les livres et les examens, y compris le contenu multimédia. Notez que les fichiers de contenu multimédia sont stockés dans le dossier racine, tandis que les fichiers d'index sont stockés dans le chemin `/indexes`. |  |
| Storage.ProfileContainer| text | Nom du conteneur blob pour stocker les profils utilisateur. |  |
| Storage.IndexerContainer| text | Nom du conteneur blob dans lequel sont stockés les journaux de tâches d’intégrité et les fichiers de catalogue supprimés par la tâche d’intégrité des données. <br><br>Il est recommandé de configurer un blob [politique de cycle de vie](https://learn.microsoft.com/fr-ca/azure/storage/blobs/lifecycle-management-policy-configure?tabs=azure-portal) pour les fichiers supprimés. Ces fichiers sont conservés en cas de dysfonctionnement de la tâche d'intégrité des données, y compris les fichiers dans la corbeille. Une période de conservation de 30 jours est généralement appropriée ; sinon, choisissez une durée qui correspond le mieux à vos besoins. <br><br>Veillez à configurer la stratégie pour les chemins corrects : `/archives` est utilisé pour les fichiers supprimés, tandis que `/reports` contient les journaux générés une fois la tâche d'intégrité des données terminée. |  |

#### Exemple

```json
"Storage": {
  "AccountName": "orakllearn",
  "AccountKey": "<STORAGE_ACCOUNT_KEY>",
  "CatalogContainer": "catalog",
  "ProfileContainer": "profile",
  "IndexerContainer": "indexer"
}
```

## ServiceBus
La file d'attente définie dans **Azure Service Bus** utilisée pour recevoir des messages pour la gestion du catalogue global.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| ServiceBus.<br>DataIntegrityAllowedMinutes | entier | Durée maximale, en minutes, pendant laquelle un message peut attendre le mutex d'intégrité des données. Passé ce délai, le message sera traité ultérieurement. | 5 |
| ServiceBus.QueueName | text | Nom de la file d'attente que l'index écoute pour les messages pilotés par événements. <br><br>Le service d'indexation reçoit des messages et peut envoyer des messages supplémentaires si nécessaire pour maintenir l'intégrité des données. Par exemple, lorsqu'un livre n'est pas publié, l'accès doit être révoqué pour tous les profils liés à ce livre. | indexation |
| ServiceBus.ConnectionString | text | text contenant toutes les informations requises de la connexion ayant les droits `listen` et `send`. |  |

#### Exemple

```json
"ServiceBus": {
  "DataIntegrityAllowedMinutes": 5,
  "ConnectionString": "<SERVICEBUS_CONNECTION_STRING>",
  "QueueName": "indexing"
}
```



## Indexeur
Paramètres liés au mécanisme d'indexation.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| Indexer.BookIndexBlobName | text | Le nom du fichier d'index pour les livres. | indexes/book-index.json |
| Indexer.ExamIndexBlobName | text | Le nom du fichier d'index pour les examens. | indexes/exam-index.json |

#### Exemple

```json
"Indexer": {
  "BookIndexBlobName": "indexes/book-index.json",
  "ExamIndexBlobName": "indexes/exam-index.json"
}
```


##Mutex


Veuillez vous référer à la documentation de l'[Intégrité des données](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/1.4.-Int%C3%A9grit%C3%A9-des-donn%C3%A9es) pour plus de détails sur les paramètres.


## Intégrité

La tâche d'intégrité des données utilise une planification pour déterminer le moment où une vérification d'intégrité est exécutée. Avant le début de la vérification, le mutex décrit ci-dessus doit être dans l'état verrouillé afin que toutes les instances actives soient conscientes du verrouillage et puissent appliquer les restrictions requises.

### Tâche

Paramètres de planification pour la tâche en arrière-plan d’intégrité des données.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| Intégrité.Tâches.Planifications | tableau | Liste des planifications utilisées pour exécuter automatiquement la tâche d'intégrité des données. Chaque nom de programme doit être unique. Les noms en double sont rejetés lors du démarrage de l'application. |  |

### Tâches.Planifications
Chaque élément de `Integrity.Task.Schedules` définit un calendrier d'exécution.

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| Integrity.Task.Schedules[].Name | text | Un nom de planification unique utilisé pour identifier la planification. Les comparaisons ne sont pas sensibles à la casse. |  |
| Integrity.Task.Schedules[].Enabled | booleen | Indique si la planification est active. Les horaires désactivés sont ignorés. | true |
| Integrity.Task.Schedules[].Kind | text | Le type de planification. Les valeurs prises en charge sont `Daily`, `Weekly` et `Monthly`. |  |
| Integrity.Task.Schedules[].Time | text | L'heure d'exécution locale au format `HH:mm:ss`. | 00:00:00 |
| Integrity.Task.Schedules[].TimeZone | text | L'identifiant de fuseau horaire utilisé pour interpréter `Time`. Exemples : `UTC`, `America/Montreal`, `Europe/Paris`. | UTC |
| Integrity.Task.Schedules[].DaysOfWeek | text[] | Jours de la semaine pendant lesquels la tâche s'exécute lorsque `Kind` est défini sur `Weekly`. Les valeurs prises en charge sont `Monday`, `Tuesday`, `Wednesday`, `Thursday`, `Friday`, `Saturday` et `Sunday`. |  |
| Integrity.Task.Schedules[].DayOfMonth | entier | Jour du mois au cours duquel la tâche s'exécute lorsque `Kind` est défini sur `Monthly`. Les valeurs prises en charge vont de `1` à `31`. |  |
| Integrity.Task.Schedules[].UseLastDayIfMonthShorter | booleen | Lorsque `Kind` est défini sur `Monthly`, indique si la tâche doit s'exécuter le dernier jour du mois si `DayOfMonth` n'existe pas ce mois-là. | true |

### Règles de planification des tâches

- `Daily` les planifications utilisent `Time` et `TimeZone`.
- `Weekly` les planifications utilisent `Time`, `TimeZone` et `DaysOfWeek`.
- `Monthly` les planifications utilisent `Time`, `TimeZone`, `DayOfMonth` et éventuellement `UseLastDayIfMonthShorter`.
- Les noms de planification doivent être uniques dans toutes les entrées dans `Integrity.Task.Schedules`.

#### Exemple

```json
"Integrity": {
  "CheckMinuteInterval": 1,
  "Task": {
    "Schedules": [
      {
        "Name": "DataIntegrityDaily",
        "Enabled": true,
        "Kind": "Daily",
        "Time": "17:58:00",
        "TimeZone": "America/Montreal"
      },
      {
        "Name": "DataIntegrityMonthlyFirstDay",
        "Enabled": true,
        "Kind": "Monthly",
        "Time": "04:00:00",
        "TimeZone": "America/Montreal",
        "DayOfMonth": 1,
        "UseLastDayIfMonthShorter": true
      },
      {
        "Name": "disabled",
        "Enabled": false,
        "Kind": "Monthly",
        "Time": "04:00:00",
        "TimeZone": "America/Montreal",
        "DayOfMonth": 1,
        "UseLastDayIfMonthShorter": true
      },
      {
        "Name": "DataIntegrityWeekly",
        "Enabled": true,
        "Kind": "Weekly",
        "Time": "03:30:00",
        "TimeZone": "America/Montreal",
        "DaysOfWeek": [ "Monday", "Wednesday", "Friday" ]
      }
    ]
  }
}
```


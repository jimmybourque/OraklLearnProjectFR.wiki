<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/C.3.-Generator-configuration">English</a></p>

# Documentation de configuration

Tous les paramètres pris en charge pour le projet *WebApi* `JbtiEvolution.OraklLearn.Generator.Host` se trouvent dans le fichier `appsettings.json`.

## ApplicationInsights
| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| ApplicationInsights.ConnectionString | text | text contenant toutes les informations requises pour initialiser la surveillance Azure Application Insights. | `<ConnectionString >` |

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
| Journalisation.LogLevel.Default | text | Journalisation .Net | Information |
| Journalisation.LogLevel.Microsoft.AspNetCore | text | Journalisation .Net | Warning |

#### Exemple

```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning"
  }
}
```

## Générateur
Paramètres liés aux mécanismes de génération de livres et d’examens. Selon les modèles d'IA que vous utilisez, il est recommandé de lire la documentation officielle de chaque modèle pour s'assurer que ces paramètres sont compatibles. Sinon, des erreurs ou un comportement inattendu du générateur pourraient survenir.
<br><br>

Les paramètres répertoriés ci-dessous sont configurés pour OpenAI à l'aide des modèles définis dans la section `Inference`.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Generator.<br>AudioWordTimestamp<br>MaxMbChunkSize | entier | Taille maximale, en Mo, d'un fichier audio traité en une seule opération lors de la génération d'horodatages de mots. Le lecteur de livre utilise le fichier généré pour mettre en évidence le mot en cours de lecture par l'audio. | 25 |
| Generator.<br>ChapterParalellismTop | entier | Nombre maximum de chapitres pouvant être générés en parallèle. Cela permet d’éviter de dépasser les limites de taux d’abonnement de votre fournisseur d’IA. | 10 |
| Generator.<br>AudioBlocTargetTextLength | entier | Nombre cible de caractères pour chaque bloc audio de synthèse vocale. Le modèle d'IA a une limite sur la quantité de texte pouvant être traitée en même temps, de sorte que le générateur divisera les lignes en blocs en fonction de cette valeur cible. Cette valeur doit être inférieure à `AudioMaxTextLength`. | 3000 |
| Generator.<br>AudioMaxTextLength | entier | Nombre maximum de caractères acceptés par une requête de synthèse vocale. | 4096 |
| Generator.<br>SynopsysCountMax | entier | Nombre maximum d'éléments de synopsis générés pour une structure de livre. | 5 |
| Generator.TryTolerance | entier | Nombre maximum de tentatives de génération d'un livre avant l'échec de l'opération. Utilisez ce paramètre avec prudence : chaque nouvelle tentative redémarre le processus de génération à partir de zéro.<br><br>L'utilisateur est facturé uniquement pour les jetons de profil associés à une tentative réussie. Cependant, le coût financier réel inclut toutes les tentatives infructueuses ainsi que celles qui réussissent.<br><br>Ce mécanisme vise à fournir aux utilisateurs un processus de livraison plus résilient.  | 2 |
| Generator.ContentMaxTokens | entier | Nombre maximum de jetons utilisés pour les demandes de génération de contenu long et de révision de contenu. | 13000 |
| Generator.DefaultMaxTokens | entier | Nombre maximum par défaut de jetons utilisés par les requêtes AI lorsqu'aucun paramètre spécifique au contexte n'est défini. | 4000 |
| Generator.TagsTokens | entier | Nombre maximum de jetons utilisés pour générer des étiquettes de livre. Ces étiquettes sont utilisées par le catalogue pour l'indexation. | 200 |
| Generator.<br>ChapterResumeTokens | entier | Nombre maximum de jetons utilisés pour générer un résumé de chapitre utilisé pour la génération d'images. | 2000 |
| Generator.BookTitleTokens | entier | Nombre maximum de jetons utilisés pour générer un titre de livre. | 300 |
| Generator.BookResumeTokens | entier | Nombre maximum de jetons utilisés pour générer un résumé de livre. | 800 |
| Generator.MaleVoice | text | Voix de synthèse vocale utilisée lorsque l'option de voix masculine est sélectionnée. | onyx |
| Generator.FemaleVoice | text | Voix de synthèse vocale utilisée lorsque l'option voix féminine est sélectionnée. | nova |
| Generator.RandomVoices | tableau(text) | Voix de synthèse vocale disponibles lorsque l'option de voix aléatoire est sélectionnée. | alloy, nova, onyx, shimmer, fable, echo |
| Generator.RandomVoices[] | text | Voix de synthèse vocale disponible pour une sélection aléatoire. |  |
| Generator.<br>GargageCollectorChapterCount | entier | Nombre de chapitres audio générés après lesquels le garbage collection est déclenché. Cette opération est gourmande en CPU, mais elle force la libération des objets mémoire inutilisés. Le générateur étant conçu pour fonctionner dans un conteneur, l'utilisation de la mémoire est un facteur majeur dans les coûts d'hébergement. <br><br> Une valeur trop faible peut accroître la sollicitation du récupérateur de mémoire et augmenter la demande en processeur. | 4 |
| Generator.<br>MaxProcessingAudioThrottle | entier | Nombre maximum d'opérations de génération audio pouvant s'exécuter en parallèle. Les fournisseurs d'IA appliquent des limites de débit, et ce paramètre permet d'éviter de dépasser vos limites d'abonnement. | 4 |
| Generator.<br>MaximumProcessingDurationMinutes | entier | Temps maximum, en minutes, accordé à un processeur pour accomplir sa tâche. |
| Generator.<br>DefaultMaxMessageAgeSeconds | entier | Valeur par défaut utilisée lorsqu'aucun `ProcessorLimits` n'est défini pour un processeur spécifique. Les messages reçus par le générateur sont rejetés s'ils sont plus anciens que le nombre de minutes spécifié. |
| Generator.<br>DefaultBookImageUrl | text | Chemin de stockage public de l'image du livre par défaut utilisé lorsqu'aucune image générée ou définie par l'utilisateur n'est disponible. L'image doit être située dans le conteneur du compte Azure Storage dédié aux fichiers de contenu. | common/images/front-book-magicbox.png |
| Generator.<br>SectionQuizQuestionCount | entier | Nombre maximum de questions générées pour un quiz de section. | 10 |
| Generator.<br>SectionQuizAnswerCount | entier | Nombre de réponses générées pour chaque question du quiz de section. | 4 |
| Generator.<br>PercentToleranceQuestionCount | entier | Pourcentage maximum de questions d'examen générées qui peuvent être supprimées lors de la validation avant l'échec de la génération de l'examen.<br><br>Gardez à l'esprit que les questions générées peuvent être incohérentes. Le générateur garantit que la structure et le format de chaque question sont valides et rejette les questions invalides sans interrompre le processus. Seules les questions valides sont utilisées pour générer l'examen. | 10 |
| Generator.<br>ResourceMonitorInterval | entier | Intervalle, en secondes, entre les événements de trace de surveillance des ressources pendant le traitement d'un message. Ces traces sont incluses dans le fichier de transaction et l'intervalle détermine la fréquence à laquelle le fichier est mis à jour avec de nouvelles informations.<br><br>Une valeur élevée peut entraîner des données de diagnostic manquantes si une erreur fatale se produit. Une valeur faible peut ajouter de la latence et augmenter la quantité d'informations de trace, puisque chaque mise à jour est également enregistrée dans le fichier de transaction. | 30 |
| Generator.<br>MaxWordsIntroConclusion | entier | Nombre maximum de mots utilisés lors de la réécriture d'une introduction ou d'une conclusion. | 500 |


#### Exemple

```json
"Generator": {
  "AudioWordTimestampMaxMbChunkSize": 25,
  "ChapterParalellismTop": 10,
  "AudioBlocTargetTextLength": 3000,
  "AudioMaxTextLength": 4096,
  "SynopsysCountMax": 5,
  "TryTolerance": 2,
  "ContentMaxTokens": 13000,
  "DefaultMaxTokens": 4000,
  "TagsTokens": 200,
  "ChapterResumeTokens": 2000,
  "BookTitleTokens": 300,
  "BookResumeTokens": 800,
  "MaleVoice": "onyx",
  "FemaleVoice": "nova",
  "RandomVoices": [ "alloy", "nova", "onyx", "shimmer", "fable", "echo" ],
  "GargageCollectorChapterCount": 4,
  "MaxProcessingAudioThrottle": 4,
  "MaximumProcessingDurationMinutes": 60,
  "DefaultMaxMessageAgeSeconds": 60,
  "DefaultBookImageUrl": "common/images/front-book-magicbox.png",
  "SectionQuizQuestionCount": 10,
  "SectionQuizAnswerCount": 4,
  "PercentToleranceQuestionCount": 10,
  "ResourceMonitorInterval": 30,
  "MaxWordsIntroConclusion": 500
}
```

### Limites du processeur

Définit les limites de traitement quotidiennes appliquées à chaque processeur pour un utilisateur. La clé du processeur doit correspondre au nom de la classe du processeur. Les compteurs de limites sont stockés dans le conteneur de stockage de profils.<br><br>Les limites sont facultatives et ne doivent être définies que lorsqu'une restriction doit être appliquée. Les clés du processeur correspondent aux noms de classe définis dans l'espace de noms `JbtiEvolution.OraklLearn.Generator.Host.Processing`.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Generator.ProcessorLimits | tableau<object> | Liste des limites d'utilisation du processeur. |  |
| Generator.ProcessorLimits[].Key | text | Nom de la classe de processeur à laquelle la limite s'applique. |  |
| Generator.ProcessorLimits[].Daily | entier | Nombre maximum d'exécutions autorisées pour le processeur au cours d'une journée. |  |
| Generator.ProcessorLimits[].Historique | entier | Nombre d'exécutions de processeur conservées dans l'historique utilisateur lors de l'évaluation de la limite. |  |

#### Exemple

```json
"ProcessorLimits": [
  {
    "Key": "BookGeneratorProcessor",
    "Daily": 30,
    "History": 30
  },
  {
    "Key": "ContentWriterProcessor",
    "Daily": 400,
    "History": 30
  }
]
```

### Paramètres du processeur
Définit les paramètres facultatifs pour les processeurs individuels. La clé du processeur doit correspondre au nom de la classe du processeur.<br>

**Cette section n'est pas encore entièrement documentée. Veuillez vous référer au code source pour comprendre l'objectif et les considérations de chaque paramètre.**<br><br>
Si aucun paramètre de processeur n'est défini pour la clé de processeur, `DefaultMaxMessageAgeSeconds` est utilisé comme valeur par défaut pour déterminer la durée de vie (TTL) du message.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Generator.ProcessorSettings | tableau<object> | Liste des paramètres spécifiques au processeur. |  |
| Generator.ProcessorSettings[].Key | text | Nom de la classe de processeur à laquelle les paramètres s'appliquent. |  |
| Generator.ProcessorLimits[].<br>MaxMessageAgeSeconds | entier | Rejette les messages reçus par le générateur s'ils sont plus anciens que le nombre de minutes spécifié. | |
| Generator.ProcessorSettings[].Parameters | objet | Dictionnaire des noms et valeurs des paramètres spécifiques au processeur. |  |

#### Exemple

```json
"ProcessorSettings": [
  {
    "Key": "ContentWriterProcessor",
    "MaxMessageAgeSeconds": 60,
    "Parameters": {
      "MinimumChapterCount": "4",
      "MinimumSuccessRate": "0.75",
      "MaximumExternalReferences": "7"
    }
  },
  {
    "Key": "BookGeneratorProcessor",
    "MaxMessageAgeSeconds": 1200,
    "Parameters": {
      "MaximumExternalReferences": "7"
    }
  }
]
```

### Examen
Paramètres utilisés lors de la génération des examens.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Generator.Exam.MatrixCategoriesXCount | entier | Nombre de catégories affichées sur l'axe horizontal d'une question à catégorie matricielle. | 2 |
| Generator.Exam.MatrixCategoriesYCount | entier | Nombre de catégories affichées sur l'axe vertical d'une question à catégorie matricielle. | 4 |
| Generator.Exam.FlowMinStages | entier | Nombre minimum d'étapes générées pour une question de flux. | 3 |
| Generator.Exam.FlowMaxStages | entier | Nombre maximum d'étapes générées pour une question de flux. | 4 |
| Generator.Exam.LineLinkCount | entier | Nombre de liens générés pour une question de mots liés. | 4 |

#### Scores
Le score attribué à chaque type de question dans un examen généré.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Generator.Exam.Scores.Choices | entier | Score pour une question à choix multiples. | 3 |
| Generator.Exam.Scores.Select | entier | Score pour une question à choix unique. | 2 |
| Generator.Exam.Scores.Text | entier | Score pour une question de texte libre. | 5 |
| Generator.Exam.Scores.FindError | entier | Score pour une question de trouve l'erreur. | 3 |
| Generator.Exam.Scores.Flow | entier | Score pour une question de flux. | 4 |
| Generator.Exam.Scores.LineLink | entier | Score pour une question de mots liés. | 4 |
| Generator.Exam.Scores.MatrixCategory | entier | Score pour une question de catégorie matricielle. | 4 |
| Generator.Exam.Scores.WordBox | entier | Score pour une question de type boîte à mots. | 4 |
| Generator.Exam.Scores.YesNo | entier | Score pour une question oui/non. | 1 |
| Generator.Exam.Scores.Scrambled | entier | Score pour une question brouillée. | 5 |
| Generator.Exam.Scores.Intruder | entier | Score pour une question de recherche de l'intrus. | 2 |

#### Exemple

```json
"Exam": {
  "MatrixCategoriesXCount": 2,
  "MatrixCategoriesYCount": 4,
  "FlowMinStages": 3,
  "FlowMaxStages": 4,
  "LineLinkCount": 4,
  "Scores": {
    "Choices": 3,
    "Select": 2,
    "Text": 5,
    "FindError": 3,
    "Flow": 4,
    "LineLink": 4,
    "MatrixCategory": 4,
    "WordBox": 4,
    "YesNo": 1,
    "Scrambled": 5,
    "Intruder": 2
  }
}
```

## Stockage
Tous les contenus, traces et autres données sont stockés dans un conteneur Azure Blob Storage dédié. Cette section contient la configuration requise pour se connecter au stockage.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Storage.AccountName | text | Le nom du compte de stockage. | |
| Storage.AccountKey | text | Clé d'accès extraite de la ressource du compte de stockage Azure. |  |
| Storage.ProfileContainer | text | Nom du conteneur Blob pour les profils utilisateur et système. |  |
| Storage.TracingContainer | text | Nom du conteneur blob pour les données de suivi des transactions. |  |
| Storage.CatalogContainer| text | Nom du conteneur blob pour stocker les livres et les examens, y compris le contenu multimédia. |  |
| Storage.WorkingBlobContainer | text | Le nom du conteneur blob pour les fichiers temporaires pendant le traitement d'une transaction. |  |

#### Exemple

```json
"Storage": {
  "AccountName": "orakllearn",
  "AccountKey": "<STORAGE_ACCOUNT_KEY>",
  "ProfileContainer": "profile",
  "TracingContainer": "transaction-tracing",
  "CatalogContainer": "catalog",
  "WorkingBlobContainer": "transaction-working"
}
```

## ServiceBus
Cette section définit les files d'attente utilisées par le générateur pour traiter les messages. Vous pouvez configurer des files d'attente distinctes en fonction du temps de traitement, telles que des tâches rapides, modérées ou de longue durée. Cela permet de garantir des réponses rapides aux messages pour lesquels l'utilisateur attend un résultat. Par exemple, la génération d'un livre peut prendre beaucoup de temps, elle doit donc être gérée par une file d'attente dédiée au traitement en arrière-plan où l'utilisateur n'attend pas de réponse immédiate.
<br><br>
Voir la configuration du projet `JbtiEvolution.OraklLearn.API` pour la file d'attente utilisée par chaque type de message.


| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| ServiceBus.ActiveQueue | text | Plusieurs files d'attente peuvent être définies. Cependant, chaque instance ne peut écouter qu'une seule file d'attente. Étant donné que le générateur s'exécute dans des instances conteneurisées, vous pouvez utiliser un seul fichier de configuration et définir le nom `ActiveQueue` en remplaçant la valeur via un paquet Helm ou une variable d'environnement de ligne de commande Docker. | lent |

#### Exemple

```json
"ServiceBus": {
  "ActiveQueue": "slow"
}
```

### Files d'attente
Définissez toutes les files d'attente dans cette section, ainsi que leur configuration de connexion.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| ServiceBus.Queues | tableau |  |  |
| ServiceBus.Queues[].QueueName | text | Le nom de la file d'attente | ex. `fast/moderated/slow/...` |
| ServiceBus.Queues[].ConnectionString | text | text de connexion avec les autorisations `Send` et `Listen`. Le générateur utilise l'opération `Send` lorsqu'une transaction est reçue et qu'un déverrouillage du mutex [data-integrity](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/1.4.-Int%C3%A9grit%C3%A9-des-donn%C3%A9es) est actif. Dans ce cas, le message est remis en file d'attente et reporté. | `<ServiceBusConnectionString>` |


#### Exemple

```json
"Queues": [
  {
    "QueueName": "slow",
    "ConnectionString": "<SERVICEBUS_SLOW_CONNECTION_STRING>"
  },
  {
    "QueueName": "moderated",
    "ConnectionString": "<SERVICEBUS_MODERATED_CONNECTION_STRING>"
  },
  {
    "QueueName": "fast",
    "ConnectionString": "<SERVICEBUS_FAST_CONNECTION_STRING>"
  }
]
```




## Inférence

### API
Chaque configuration d'API utilise une clé secrète pour se connecter aux points de terminaison AI. Ces configurations sont référencées par les étendues d'inférence de l'IA dans le générateur, telles que le fine-tuning, la complétion de texte, la génération d'images, le traitement audio, etc.

| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Inference.Apis | tableau |  |  |
| Inference.Apis[].Id | text | ID référencé par les étendues d'inférence | ex. `openai_completion` |
| Inference.Apis[].Class | text | Nom de classe complet de la classe interne utilisée pour communiquer avec le point de terminaison AI.  | JbtiEvolution.OraklLearn.OpenAI.OpenAIClient |
| Inference.Apis[].Url | text | L'adresse URL du point de terminaison | https://api.openai.com/v1/chat/completions |
| Inference.Apis[].HttpTimeoutSeconds | entier | Quelques secondes après l'expiration d'un appel. | 400 |
| Inference.Apis[].Secret | text | Clé API ou secret utilisé pour authentifier le point de terminaison. | `<Secret>` |

#### Exemple

```json
"Apis": [
  {
    "Id": "openai_completion",
    "Class": "JbtiEvolution.OraklLearn.OpenAI.OpenAIClient",
    "Url": "https://api.openai.com/v1/chat/completions",
    "HttpTimeoutSeconds": 400,
    "Secret": "<OPENAI_API_KEY>"
  },
  {
    "Id": "openai_moderation",
    "Class": "JbtiEvolution.OraklLearn.OpenAI.OpenAIClient",
    "Url": "https://api.openai.com/v1/moderations",
    "HttpTimeoutSeconds": 400,
    "Secret": "<OPENAI_API_KEY>"
  }
]
```

### Portées
| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| Inference.Scopes.DefaultChat.Api | text | ID de configuration de l'API d'inférence par défaut pour tous les appels conversationnels hors de portée vers le service AI. | openai_completion |
| Inference.Scopes.DefaultChat.Model | text | L'ID de modèle du fournisseur d'IA. | ex. `gpt-5.3-chat-latest` |
| Inference.Scopes.DefaultChat.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.FinetuneChat.Api | text | ID de configuration de l'API utilisé pour affiner le titre du livre et plusieurs options de titre présentées à l'utilisateur. | openai_completion |
| Inference.Scopes.FinetuneChat.Model | text | L'ID de modèle du fournisseur d'IA. |  |
| Inference.Scopes.FinetuneChat.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.LongContentChat.Api | text | ID de configuration d'API utilisé pour les invites complexes et le contenu textuel long. | openai_completion |
| Inference.Scopes.LongContentChat.Model | text | L'ID de modèle du fournisseur d'IA. |  |
| Inference.Scopes.LongContentChat.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.TextReviewChat.Api | text | ID de configuration API utilisé par l'éditeur d'examen pour le texte des questions, les phrases, les corrections, les affirmations et tout contenu similaire. Il est recommandé d'utiliser un micro modèle (coût minimal) pour ces opérations. | openai_completion |
| Inference.Scopes.TextReviewChat.Model | text | L'ID de modèle du fournisseur d'IA. |  |
| Inference.Scopes.TextReviewChat.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.Moderation.Api | text | ID de configuration de l'API utilisé pour détecter la brutalité, le harcèlement ou le contenu violent dans le texte. | openai_moderation |
| Inference.Scopes.Moderation.Model | text | L'ID de modèle du fournisseur d'IA. | ex. `gpt-4` |
| Inference.Scopes.Moderation.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.Image.Api | text | ID de configuration de l'API utilisé pour générer des images. | openai_image |
| Inference.Scopes.Image.Model | text | L'ID de modèle du fournisseur d'IA. |  |
| Inference.Scopes.Image.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.Audio.Api | text | ID de configuration API utilisé pour générer des fichiers audio MP3. | openai_audio |
| Inference.Scopes.Audio.Model | text | L'ID de modèle du fournisseur d'IA. | ex. `tts-1` |
| Inference.Scopes.Audio.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.TranscribeAudio.Api | text | ID de configuration API utilisé par l’opération d’horodatage du mot audio lors de la génération d’un fichier audio de chapitre. | openai_audio |
| Inference.Scopes.TranscribeAudio.Model | text | L'ID de modèle du fournisseur d'IA. | i.e. `whisper-1` |
| Inference.Scopes.TranscribeAudio.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |
| Inference.Scopes.SpellingCheck.Api | text | ID de configuration API utilisé par la transaction du réviseur orthographique du texte. Il est recommandé d'utiliser un modèle peu coûteux pour cette opération. Cependant, l’utilisation d’un micromodèle n’est pas recommandée, car celui-ci doit reconnaître un large vocabulaire. | openai_completion |
| Inference.Scopes.SpellingCheck.Model | text | L'ID de modèle du fournisseur d'IA. |  |
| Inference.Scopes.SpellingCheck.TimeoutSeconds | text | Nombre de secondes à attendre avant l'expiration du délai. |  |

#### Exemple

```json
"Scopes": {
  "DefaultChat": {
    "Model": "gpt-5.3-chat-latest",
    "Api": "openai_completion",
    "TimeoutSeconds": 100
  },
  "FinetuneChat": {
    "Model": "gpt-5.3-chat-latest",
    "Api": "openai_completion",
    "TimeoutSeconds": 100
  },
  "LongContentChat": {
    "Model": "gpt-5.3-chat-latest",
    "Api": "openai_completion",
    "TimeoutSeconds": 100
  },
  "TextReviewChat": {
    "Model": "gpt-5.3-chat-latest",
    "Api": "openai_completion",
    "TimeoutSeconds": 100
  },
  "Moderation": {
    "Model": "gpt-4o",
    "Api": "openai_moderation",
    "TimeoutSeconds": 100
  },
  "Image": {
    "Model": "gpt-image-1.5",
    "Api": "openai_image",
    "TimeoutSeconds": 100
  },
  "Audio": {
    "Model": "tts-1",
    "Api": "openai_audio",
    "TimeoutSeconds": 100
  },
  "TranscribeAudio": {
    "Model": "whisper-1",
    "Api": "openai_audio",
    "TimeoutSeconds": 100
  },
  "SpellingCheck": {
    "Model": "gpt-5.3-chat-latest",
    "Api": "openai_completion",
    "TimeoutSeconds": 100
  }
}
```


## ModelPolicies

### Longueur du titre
| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| ModelPolicies.Book.TitleLength.Minimum | entier | La longueur minimale du titre du livre. | 30 |
| ModelPolicies.Book.TitleLength.Maximum | entier | La longueur maximale du titre du livre. | 120 |

#### Exemple

```json
"TitleLength": {
  "Minimum": 30,
  "Maximum": 120
}
```

### Longueur du résumé
| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| ModelPolicies.Book.SummaryLength.Minimum | entier | La longueur minimale du contenu du résumé du livre. | 100 |
| ModelPolicies.Book.SummaryLength.Maximum | entier | La longueur maximale du contenu du résumé du livre. | 1300 |

#### Exemple

```json
"SummaryLength": {
  "Minimum": 100,
  "Maximum": 1300
}
```

### Étiquettes
| Clé | Type | Descriptif | Par défaut |
|:---|:---:|:---|:---|
| ModelPolicies.Book.Tags.Length.Minimum | entier | Longueur minimale du texte d'une étiquette. | 2 |
| ModelPolicies.Book.Tags.Length.Maximum | entier | Longueur maximale du texte d'une étiquette. | 35 |
| ModelPolicies.Book.Tags.Count.Minimum | entier | Nombre minimum d'étiquettes. | 1 |
| ModelPolicies.Book.Tags.Count.Maximum | entier | Nombre maximum d'étiquettes. | 10 |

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
|:---|:---:|:---|:---|
| ModelPolicies.Book.Chapters.TitleLength.Minimum | entier | La longueur minimale des titres de chapitre. | 5 |
| ModelPolicies.Book.Chapters.TitleLength.Maximum | entier | La longueur maximale des titres de chapitre. | 120 |
| ModelPolicies.Book.Chapters.Count.Minimum | entier | Le nombre minimum requis de chapitres. | 1 |
| ModelPolicies.Book.Chapters.Count.Maximum | entier | Le nombre maximum de chapitres autorisés. | 8 |
| ModelPolicies.Book.Chapters.ContentLength.Minimum | entier | La longueur minimale du contenu du chapitre. | 100 |
| ModelPolicies.Book.Chapters.ContentLength.Maximum | entier | La longueur maximale du contenu du chapitre. | 40000 |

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
|:---|:---:|:---|:---|
| ModelPolicies.Book.Synopsys.Length.Minimum | entier | La longueur minimale d'un texte de synopsis . | 3 |
| ModelPolicies.Book.Synopsys.Length.Maximum | entier | La longueur maximale d'un texte de synopsis . | 80 |
| ModelPolicies.Book.Synopsys.Count.Minimum | entier | Le nombre minimum de synopsis requis pour un chapitre. | 1 |
| ModelPolicies.Book.Synopsys.Count.Maximum | entier | Le nombre maximum de synopsis autorisés. | 10 |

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
|:---|:---:|:---|:---|
| ModelPolicies.Book.Sections.TitleLength.Minimum | entier | La longueur minimale des titres de section. | 5 |
| ModelPolicies.Book.Sections.TitleLength.Maximum | entier | La longueur maximale des titres de section. | 120 |
| ModelPolicies.Book.Sections.Count.Minimum | entier | Le nombre minimum requis de sections. | 1 |
| ModelPolicies.Book.Sections.Count.Maximum | entier | Le nombre maximum de sections autorisées. | 8 |

#### Exemple

```json
"Sections": {
  "TitleLength": {
    "Minimum": 5,
    "Maximum": 120
  },
  "Count": {
    "Minimum": 1,
    "Maximum": 8
  }
}
```



## Convertisseur PDF

Plusieurs profils d'apparence peuvent être définis. Cependant, seul le profil par défaut est actuellement utilisé. Un développement futur devrait permettre à l'utilisateur de sélectionner le profil souhaité.

### Apparitions

| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| PdfConverter.Apparences | tableau<object> |  |  |
| PdfConverter.Appearances[].Key | text | L’ID du profil d’apparence.  | gray_tones |
| PdfConverter.Appearances[].IsDefault | booléen | Cette valeur indique qu'il s'agit du profil d'apparence par défaut. | true |
| PdfConverter.Appearances[].LogoUrl | text | Le nom du fichier image doit être présent dans le dossier d'exécution du générateur. Il est recommandé d'utiliser une faible résolution (maximum 2 pouces). | Logo_JBTI-Cloud-gradient-2in.png |

#### Exemple

```json
"Appearances": [
  {
    "Key": "gray_tones",
    "IsDefault": true,
    "LogoUrl": "Logo_JBTI-Cloud-gradient-2in.png"
  }
]
```

#### Couleurs et styles
| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| PdfConverter.Appearances[].Styles.ColorCoverTextRegular | text | Couleur de police du texte de résumé du livre sur la page de couverture. | #575d68 |
| PdfConverter.Appearances[].Styles.ColorCoverBackground | text | Couleur d’arrière-plan de la page de garde. | #d2d8e0 |
| PdfConverter.Appearances[].Styles.ColorCoverLine | text | Couleur des lignes horizontales et verticales sur la page de garde. | #575d68 |
| PdfConverter.Appearances[].Styles.ColorCoverMetaData | text | La couleur de police des métadonnées imprimées au bas de la page de couverture comprend le *Book Identifier* (BID) et la *date de sortie*. | #242d3c |
| PdfConverter.Appearances[].Styles.ColorSummaryLine | text | La couleur de la ligne horizontale sous les pages *Introduction*, *Conclusion*, *Termes*, *Quiz* et *Réponses au quiz*. | #242d3c |
| PdfConverter.Appearances[].Styles.ColorSummaryTitle | text | Couleur de police pour les titres des pages *Introduction*, *Conclusion*, *Termes*, *Quiz* et *Réponses au quiz*. | #242d3c |
| PdfConverter.Appearances[].Styles.ColorTocTitle | text | Couleur du titre de la table des matières. | #ffffff |
| PdfConverter.Appearances[].Styles.ColorTocList | text | Couleur des éléments de la table des matières. | #d2d8e0 |
| PdfConverter.Appearances[].Styles.ColorTocBackground | text | Couleur d’arrière-plan de la page de table des matières. | #575d68 |
| PdfConverter.Appearances[].Styles.ColorSectionRibbon | text | Couleur de fond du ruban sur la page de titre de la section. | #575d68 |
| PdfConverter.Appearances[].Styles.ColorSectionTitle | text | Couleur de police de la page de titre de la section. | #d2d8e0 |
| PdfConverter.Appearances[].Styles.ColorSectionBackground | text | Couleur de fond de la page de la section. | #d2d8e0 |
| PdfConverter.Appearances[].Styles.ColorChapterRibbon | text | Couleur de fond du ruban sur la page de titre du chapitre. | #575d68 |
| PdfConverter.Appearances[].Styles.ColorChapterTitle1 | text | Couleur de police de la page de titre du chapitre. | #ffffff |
| PdfConverter.Appearances[].Styles.ColorChapterTitle2 | text | Couleur de police du titre de la section sur la page du chapitre. | #d2d8e0 |
| PdfConverter.Appearances[].Styles.LogoText | text | Couleur de police du texte `Generated by` sous le logo sur la page de garde. | #575d68 |
| PdfConverter.Appearances[].Styles.BaseFontSize | numéro | La grosseur de police par défaut pour le texte imprimé sans configuration spécifique. | 12.0 |

##### Exemple

```json
"Styles": {
  "ColorCoverTextRegular": "#575d68",
  "ColorCoverBackground": "#d2d8e0",
  "ColorCoverLine": "#575d68",
  "ColorCoverMetaData": "#242d3c",
  "ColorSummaryLine": "#242d3c",
  "ColorSummaryTitle": "#242d3c",
  "ColorTocTitle": "#ffffff",
  "ColorTocList": "#d2d8e0",
  "ColorTocBackground": "#575d68",
  "ColorSectionRibbon": "#575d68",
  "ColorSectionTitle": "#d2d8e0",
  "ColorSectionBackground": "#d2d8e0",
  "ColorChapterRibbon": "#575d68",
  "ColorChapterTitle1": "#ffffff",
  "ColorChapterTitle2": "#d2d8e0",
  "LogoText": "#575d68",
  "BaseFontSize": 12.0
}
```

#### FontTocSection
Le style du texte de la section dans la table des matières.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontTocSection.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontTocSection.EmSize | entier | 12 |
| PdfConverter.Appearances[].Styles.FontTocSection.Style | text | Bold |

#### FontTocChapter
Le style du texte du titre du chapitre dans la table des matières.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontTocChapter.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontTocChapter.EmSize | entier | 10 |
| PdfConverter.Appearances[].Styles.FontTocChapter.Style | text | Bold |

#### FontTag
Le design des étiquettes du livre affichées sur la page de garde.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontTag.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontTag.EmSize | entier | 12 |
| PdfConverter.Appearances[].Styles.FontTag.Style | text | Bold |

#### FontRegular
Le style par défaut utilisé lorsqu'aucun style spécifique n'est défini.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontRegular.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontRegular.EmSize | entier | 12 |
| PdfConverter.Appearances[].Styles.FontRegular.Style | text | Regular |

#### FontCode
Le style de texte utilisé lorsqu'un bloc de code est affiché. Un bloc de code peut contenir du code de programmation, du XML ou tout autre bloc de texte structuré.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontCode.FamilyName | text | Consoles |
| PdfConverter.Appearances[].Styles.FontCode.EmSize | entier | 9 |
| PdfConverter.Appearances[].Styles.FontCode.Style | text | Regular |

#### FontCoverBookTitle
Style du titre du livre imprimé sur la page de couverture.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontCoverBookTitle.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontCoverBookTitle.EmSize | entier | 32 |
| PdfConverter.Appearances[].Styles.FontCoverBookTitle.Style | text | BoldItalic |

#### FontCoverMetaData
Les métadonnées imprimées au bas de la page de couverture incluent le *Book Identifier* (BID) et la *date de sortie*.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontCoverMetaData.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontCoverMetaData.EmSize | entier | 9 |
| PdfConverter.Appearances[].Styles.FontCoverMetaData.Style | text | Bold |

#### FontSection
Le style du ruban de titre pour la page de section.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontSection.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontSection.EmSize | entier | 20 |
| PdfConverter.Appearances[].Styles.FontSection.Style | text | Bold |

#### FontChapter

Le style du ruban de titre pour la page de chapitre.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontChapter.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontChapter.EmSize | entier | 18 |
| PdfConverter.Appearances[].Styles.FontChapter.Style | text | Bold |

#### FontChapterNo
Le style de numéro de chapitre utilisé au début d'un chapitre.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontChapterNo.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontChapterNo.EmSize | entier | 26 |
| PdfConverter.Appearances[].Styles.FontChapterNo.Style | text | Bold |

#### FontChapterSection
Le style du ruban de titre de la section dans une page de chapitre.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontChapterSection.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontChapterSection.EmSize | entier | 10 |
| PdfConverter.Appearances[].Styles.FontChapterSection.Style | text | Italic |

#### FontFooterTitre

Le titre du livre est imprimé au bas de chaque page.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontFooterTitle.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontFooterTitle.EmSize | entier | 8 |
| PdfConverter.Appearances[].Styles.FontFooterTitle.Style | text | Italic |

#### FontFooterPageNo
Le style du numéro de page imprimé au bas de chaque page.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontFooterPageNo.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontFooterPageNo.EmSize | entier | 12 |
| PdfConverter.Appearances[].Styles.FontFooterPageNo.Style | text | Italic |

#### FontReference
Le style de formatage pour les références externes répertorié à la fin de chaque chapitre.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontReference.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontReference.EmSize | entier | 9 |
| PdfConverter.Appearances[].Styles.FontReference.Style | text | Italic |

#### Polices des en-têtes

1. FontH1<br>
   Style de police lorsque le balisage indique un marqueur de titre de niveau 1 `#`.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontH1.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontH1.EmSize | entier | 17 |
| PdfConverter.Appearances[].Styles.FontH1.Style | text | Bold |

2. FontH2<br>
   Style de police lorsque le balisage indique un marqueur de titre de niveau 2 `##`.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontH2.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontH2.EmSize | entier | 14 |
| PdfConverter.Appearances[].Styles.FontH2.Style | text | Bold |

3. FontH3<br>
   Le style de police lorsque le balisage indique un marqueur de titre de niveau 3 `###`.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontH3.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontH3.EmSize | entier | 12 |
| PdfConverter.Appearances[].Styles.FontH3.Style | text | Bold |

4. FontH4<br>
   Le style de police lorsque le balisage indique un marqueur de titre de niveau 4 `####`.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontH4.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontH4.EmSize | entier | 11 |
| PdfConverter.Appearances[].Styles.FontH4.Style | text | Bold |

5. FontH5<br>
   Le style de police lorsque le balisage indique un marqueur de titre de niveau 5 `#####`.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontH5.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontH5.EmSize | entier | 10 |
| PdfConverter.Appearances[].Styles.FontH5.Style | text | Bold |

6. FontH6<br>
   Le style de police lorsque le balisage indique un marqueur de titre de niveau 6 `######`.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.FontH6.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.FontH6.EmSize | entier | 9 |
| PdfConverter.Appearances[].Styles.FontH6.Style | text | Bold |

#### IntroConclusion
Les styles des titres d’introduction et de conclusion.

| Clé | Type | Par défaut |
|:---|:---|:---|
| PdfConverter.Appearances[].Styles.IntroConclusion.FamilyName | text | Calibri |
| PdfConverter.Appearances[].Styles.IntroConclusion.EmSize | entier | 32 |
| PdfConverter.Appearances[].Styles.IntroConclusion.Style | text | Bold |

### Disposition
| Clé | Type | Descriptif | Par défaut |
|:---|:---|:---|:---|
| PdfConverter.Appearances[].Layout.MarginLeft | entier | Zone d'impression ; marge de gauche de la page. | 30 |
| PdfConverter.Appearances[].Layout.MarginRight | entier | Zone d'impression ; marge de droite de la page. | 30 |
| PdfConverter.Appearances[].Layout.MarginBottom | entier | Zone d'impression ; marge du bas de la page. | 50 |
| PdfConverter.Appearances[].Layout.MarginTop | entier | Zone d'impression ; marge supérieure de la page. | 40 |
| PdfConverter.Appearances[].Layout.BulletIndent | entier |  | 15 |
| PdfConverter.Appearances[].Layout.NumberIndent | entier | Espacement pour chaque niveau d'indentation de texte. | 23 |
| PdfConverter.Appearances[].Layout.Interline | numéro |  | 1.2 |
| PdfConverter.Appearances[].Layout.LineHeight | entier |  | 12 |
| PdfConverter.Appearances[].Layout.CornerRadius1 | entier |  | 4 |
| PdfConverter.Appearances[].Layout.CornerRadius2 | entier |  | 2 |
| PdfConverter.Appearances[].Layout.BorderWidth | numéro |  | 0,1 |

#### Exemple

```json
"Layout": {
  "MarginLeft": 30,
  "MarginRight": 30,
  "MarginBottom": 50,
  "MarginTop": 40,
  "BulletIndent": 15,
  "NumberIndent": 23,
  "Interline": 1.2,
  "LineHeight": 12,
  "CornerRadius1": 4,
  "CornerRadius2": 2,
  "BorderWidth": 0.1
}
```


## Mutex

Veuillez vous référer à la documentation de l'[Intégrité des données](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/1.4.-Int%C3%A9grit%C3%A9-des-donn%C3%A9es) pour plus de détails sur les paramètres.


## Sécurité

Veuillez vous référer à la documentation [Configuration commune de la sécurité](https://github.com/jimmybourque/OraklLearnProjectFR/wiki/C.A.-Configuration-commune-s%C3%A9curit%C3%A9) pour plus de détails sur les paramètres disponibles. Implémentez uniquement la section des paramètres conformément aux exigences suivantes. Les paramètres de sécurité communs supplémentaires seront ignorés.

```json
  "Security": {
    "ImageDownloader": { }
  }
```
<p align="right"><a href="https://github.com/jimmybourque/OraklLearnProject/wiki/M.1.-Azure-Monitoring">English</a></p>

## Utilisation de `Log Analytics workspace` et `Application Insights`

Cette page décrit comment consulter, dans le workbook OrakLearn Operations Dashboard d’Azure Monitor/Application Insights, les métriques liées aux processeurs OraklLearn : exécutions, utilisation des API, erreurs et performances applicatives.

Ce tableau de bord centralise les indicateurs de santé des services, l’activité des battements de cœur, les exécutions des processeurs et l’activité des API.

### Ouvrir le workbook depuis Azure

1. Connectez-vous au [portail Azure](https://portal.azure.com).
2. Recherchez et ouvrez la ressource **Application Insights** associée à OraklLearn.
3. Dans le menu de gauche, sélectionnez **Workbooks**, puis ouvrez **OrakLearn Operations Dashboard**.

> Le workbook est associé aux données de télémétrie de la ressource Application Insights sélectionnée. Assurez-vous donc d’ouvrir celui de l’environnement à analyser.

### Vue d’ensemble du workbook

Le tableau de bord donne un état immédiat de l’environnement sélectionné. Les quatre indicateurs résument le nombre de services opérationnels, retardés ou indisponibles, ainsi que le nombre total d’instances en cours d’exécution.

<img width="1400" alt="Vue d’ensemble du tableau de bord OrakLearn Operations avec l’état des services et le nombre d’instances actives" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/operations-dashboard.png" />

- **Services Up** : services dont le dernier battement de cœur indique un état opérationnel.
- **Services Delayed** : services pour lesquels le battement de cœur est en retard.
- **Services Down** : services signalés comme indisponibles.
- **Running Instances** : total des instances actives pour les services observés.

#### État des services — dernier battement de cœur

La table **Service Health — Latest Heartbeat** détaille l’état de chaque service. Elle sert à déterminer rapidement quel composant requiert une intervention.

<img width="1395" alt="Tableau de santé des services avec leur état, leurs instances, leur dernier battement de cœur et son ancienneté" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/service-health-latest-heartbeat.png" />

- **Service** identifie le composant OrakLearn, par exemple un portail, un générateur ou l’indexeur.
- **Status** indique l’état remonté par le dernier battement de cœur.
- **Running Instances** indique le nombre d’instances actives pour ce service.
- **Last Heartbeat** et **Heartbeat Age (Minutes)** permettent de vérifier la fraîcheur de l’information. Une ancienneté inhabituelle doit être investiguée, même si le dernier état connu est encore *Up*.

#### Activité des battements de cœur — 24 dernières heures

Le graphique **Heartbeat Activity — Last 24 Hours** montre l’activité de battement de cœur sur les dernières 24 heures. Chaque courbe représente la télémétrie d’un composant observé.

<img width="1400" alt="Graphique de l’activité des battements de cœur des services au cours des dernières 24 heures" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/heartbeat-activity-last-24-hours.png" />

Une activité régulière confirme que les services continuent d’émettre leur télémétrie. Une interruption ou une baisse prolongée d’une courbe fournit un créneau temporel précis à corréler avec l’état du service et les diagnostics Azure. Notez que plus un service comporte d’instances, plus l’amplitude globale de la courbe est élevée. Ce graphique sert avant tout à détecter des anomalies de tendance.

### Tendance d’utilisation des processeurs

Les deux graphiques temporels sur sept jours montrent quand les processeurs ont exécuté du travail et quand des erreurs se sont produites. Les valeurs de la légende indiquent le total de chaque processeur sur la période affichée.

#### Exécutions

<img width="1394" alt="Graphique temporel des exécutions par processeur au cours des sept derniers jours" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/processor-executions-last-7-days.png" />

Le graphique **Processor Executions — Last 7 Days** permet d’identifier les processeurs sollicités à un moment précis. Un pic local correspond à une période de traitement plus intense pour le processeur de la courbe concernée.

#### Erreurs

<img width="1394" alt="Graphique temporel des erreurs d’exécution par processeur au cours des sept derniers jours" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/processor-execution-errors-last-7-days.png" />

Le graphique **Processor Execution Errors — Last 7 Days** isole les exécutions en erreur. Un point ou un pic non nul signale le créneau à examiner; la légende permet ensuite de déterminer le processeur impliqué.

#### Lire les tendances

- L’axe horizontal représente le temps et l’axe vertical le nombre d’exécutions ou d’erreurs observées dans chaque intervalle.
- Un pic dans les exécutions est normal lors d’un traitement groupé. Comparez-le avec le graphique des erreurs au même créneau pour déterminer s’il s’accompagne d’un problème.
- Une activité régulière traduit une charge stable. L’absence de point signifie qu’aucune télémétrie correspondante n’a été remontée pour l’intervalle.

### Répartition des exécutions par processeur

Le groupe **Processor Executions** présente la distribution des exécutions par processeur dans quatre graphiques en anneau. Il distingue les réussites des erreurs et fournit une lecture à court terme et sur la semaine.

<img width="1424" alt="Quatre graphiques en anneau montrant les exécutions réussies et en erreur par processeur sur 24 heures et 7 jours" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/processor-executions-summary.png" />

| Vue | Période | Mesure affichée |
| --- | --- | --- |
| **Success — 24 Hours** | 24 dernières heures | Exécutions réussies, réparties par processeur. |
| **Success — 7 Days** | 7 derniers jours | Exécutions réussies, réparties par processeur. |
| **Errors — 24 Hours** | 24 dernières heures | Exécutions en erreur, réparties par processeur. |
| **Errors — 7 Days** | 7 derniers jours | Exécutions en erreur, réparties par processeur. |

#### Lire les graphiques

- Le nombre au centre d’un anneau est le total des exécutions pour la période et le statut indiqués.
- Chaque secteur représente un processeur; sa taille exprime sa part du total. La légende, en positionnant le curseur de la souris sur un secteur, permet d’identifier le processeur associé à chaque couleur.
- Comparez d’abord les deux vues **Success** pour repérer les processeurs qui concentrent la charge, puis les deux vues **Errors** pour vérifier si un processeur échoue de façon ponctuelle ou persistante.
- Une part importante d’erreurs, même avec un faible volume, mérite une investigation. Un total à zéro dans les vues **Errors** indique qu’aucune erreur n’a été remontée durant la période correspondante.

### Activité API

Les deux graphiques suivants complètent la supervision des processeurs en montrant la consommation des API sur les sept derniers jours.

<img width="1400" alt="Graphiques des appels API quotidiens des utilisateurs les plus actifs et des appels API anonymes horaires sur sept jours" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/api-usage-last-7-days.png" />

- **Top 20 Users — Daily API Calls (Last 7 Days)** répartit les appels quotidiens par utilisateur. Il permet de repérer une activité inhabituellement élevée ou concentrée sur un compte.
- **Anonymous API Calls — Hourly (Last 7 Days)** affiche les appels anonymes par heure. Les pics permettent d’identifier les périodes à investiguer et de les rapprocher des autres signaux du workbook.

### Consulter Application Map

L’Application Map donne une vue des composants instrumentés et de leurs dépendances. Elle est particulièrement utile pour relier une hausse de charge ou un problème de performance à un appel précis.

1. Revenez à la ressource **Application Insights** d’OraklLearn dans le portail Azure.
2. Sous **Investigation**, sélectionnez **Application Map**.
3. Choisissez la période à analyser, puis attendez le chargement de la carte.
4. Sélectionnez un nœud ou une liaison pour ouvrir ses détails et, selon le cas, investiguer les performances, les échecs ou ouvrir les données dans les journaux.

<img width="1280" alt="Application Map sur fond blanc affichant les composants OraklLearn et leurs dépendances" src="https://github.com/jimmybourque/OraklLearnProject/wiki/assets/AzureMonitoring/application-map.png" />

#### Lire la carte

- Un **nœud** représente un composant ou une dépendance observée, par exemple un portail, un processeur, Azure Service Bus ou un service HTTP externe.
- Les **liaisons orientées** indiquent le sens des appels entre deux composants.
- Les libellés des liaisons indiquent généralement la durée et le nombre d’appels dans la période sélectionnée.
- Le nombre d’**instances** dans un nœud aide à vérifier la mise à l’échelle du composant; le nombre d’**appels** indique son activité observée.
- Examinez en priorité les liaisons lentes, les nœuds avec erreurs, ou un volume d’appels anormalement élevé. Un clic sur l’élément concerné permet d’ouvrir ses diagnostics, puis d’aller vers les échecs, les performances ou les journaux.

Dans l’exemple, les portails `admin-portal` et `user-portal` appellent des composants tels que `generator-fast` et `indexer`, avec des dépendances Azure Service Bus et HTTP. La carte permet de visualiser ce chemin d’exécution sans devoir corréler chaque trace manuellement.

### Références Microsoft

- [Interroger les journaux Application Insights et ajouter les résultats à un tableau de bord](https://learn.microsoft.com/fr-ca/azure/azure-monitor/app/overview-dashboard)
- [Utiliser Application Map dans Azure Application Insights](https://learn.microsoft.com/fr-ca/azure/azure-monitor/app/app-map)

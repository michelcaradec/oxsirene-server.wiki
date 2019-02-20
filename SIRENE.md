# Service SIRENE

**[SIRENE](https://www.sirene.fr/)** est un service public d’identification des entreprises. Il est géré par l'**[INSEE](https://www.insee.fr/)**.

## API

La **version 3** de l'API SIRENE est utilisée.

Toute la documentation est consultable [en ligne](https://api.insee.fr/catalogue/site/themes/wso2/subthemes/insee/pages/item-info.jag?name=Sirene&version=V3&provider=insee).

L'invocation de l'API SIRENE nécessite la création d'une application.

> Une application est une collection logique d'API. Les applications vous permettent d'utiliser un jeton d'accès unique pour invoquer une collection d'API et de vous abonner à une API plusieurs fois avec des niveaux SLA différents. L'application DefaultApplication est pré-créée et permet un accès illimité par défaut. [1]

Une "clef du consommateur" est associée à chaque application. Cette clef sera utilisée pour récupérer un [jeton d'accès](#flux).

- [1] Source : [Catalogue API Insee](https://api.insee.fr/catalogue/).

## Flux

L'invocation de l'API SIRENE s'effectue en deux étapes :

1. Récupération d'un **jeton d'accès** [1][2].
2. Recherche SIREN [3].

- [1] La période de validité d'un jeton d'accès est de 604 800 secondes par défaut (soit 7 jours). L'INSEE recommande néanmoins de le renouveler toutes les 24h.
- [2] Un jeton d'accès pouvant-être utilisé pour plusieurs appels, celui-ci est conservé jusqu'à expiration. Une Azure Functions `RefreshSireneAccessToken` de type [Timer Trigger](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer) permet de régulièrement vérifier la date d'expiration, et de demander le cas échéant un nouveau jeton d'accès.
- [3] Le jeton d'accès est utilisé pour l'invocation de l'API.

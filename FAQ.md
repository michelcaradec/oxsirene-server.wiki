# Foire aux questions

- [Foire aux questions](#foire-aux-questions)
  - [Pourquoi une architecture serverless](#pourquoi-une-architecture-serverless)
  - [Pourquoi pas Amazon Web Services](#pourquoi-pas-amazon-web-services)
  - [Quelles sont les pistes d'amélioration](#quelles-sont-les-pistes-dam%C3%A9lioration)

## Pourquoi une architecture serverless

Parmi les nombreuses raisons qui militent pour le développement d'une application serverless [1], celles qui ont motivé mon choix sont le fait de se focaliser sur le développement, sans avoir à se soucier du déploiement [2], du coût [3] ou du passage à l'échelle (pour peu que les bonnes pratiques soient respectées).

- [1] [Why Serverless?](https://serverless.com/learn/overview/).
- [2] [You are thinking about serverless costs all wrong | theburningmonk.com](https://theburningmonk.com/2019/01/you-are-thinking-about-serverless-costs-all-wrong/).
- [3] [Combien coûte une architecture Serverless ?](https://blog.ippon.fr/2019/03/05/combien-coute-une-architecture-serverless/).

## Pourquoi pas Amazon Web Services

L'ensemble des développements aurait tout aussi bien pu s'appuyer sur **[Amazon Web Services](https://aws.amazon.com/)**, qui propose de multiples services Cloud de qualité (dont [AWS Lambda](https://aws.amazon.com/fr/lambda/), qui est l'équivalent d'[Azure Functions](https://azure.microsoft.com/en-us/services/functions/) [1]). Etant plus familier avec l'écosystème Microsoft, c'est tout naturellement que je me suis orienté vers **[Microsoft Azure](https://azure.microsoft.com/)**.

- [1] [Fire & Ice: David Pallmann's Web & Cloud Blog: Serverless Computing: Introduction and Hello World on Azure and AWS](http://davidpallmann.blogspot.com/2019/01/serverless-computing-introduction-and.html).

## Quelles sont les pistes d'amélioration

- [ ] Simplification de l'API en regroupant tous les appels en un seul, avec un séquençage de type **[Azure Durable Functions](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview)**.
- [ ] Système de notification permettant au client (exemple : l'extension [OxSirene-Chrome](https://github.com/michelcaradec/oxsirene-chrome)) d'être informé de la fin du traitement (via un mécanisme de jeton, d'appel long, ou de type **[Azure SignalR](https://azure.microsoft.com/en-us/services/signalr-service/)**).
- [ ] Prise en compte des pages multiples dans la détection des revendeurs (seule la première page est analysée).

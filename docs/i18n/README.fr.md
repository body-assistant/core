# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · [Português (Brasil)](README.pt-BR.md) · **Français** · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Cette traduction a été réalisée par IA à partir de la [version anglaise](../../README.md) et n'a pas encore été relue par une personne de langue maternelle française. [Les corrections sont les bienvenues](../../CONTRIBUTING.md).*

**Votre corps. Vos données. Un seul endroit. La vie privée d'abord.**

Une plateforme open source de suivi de votre santé, qui vous appartient et qui tourne là où vous le décidez.

> [!NOTE]
> Le projet en est à ses débuts. Cette page décrit l'idée et la direction. Il n'y a pas encore de version à installer.

## Pourquoi je crée ce projet

La vie d'aujourd'hui est rapide et exigeante, dans un monde envahi par le marketing, et des millions de gens négligent leur santé et ne prennent pas soin de leur corps ni de leur esprit. Bien souvent, c'est parce qu'en prendre soin demande encore plus d'efforts (du moins dans notre tête), et pas seulement physiques, mais aussi mentaux.

Le marketing de la santé et du bien-être donne l'impression que tout est facile avec ses produits et difficile sans eux, et nous lui faisons confiance. La vérité, c'est qu'avec quelques petits changements dans nos habitudes et le bon outil (un conseiller), notre santé peut être plusieurs fois meilleure, sans prendre un énième « abonnement ».

En 2027, avec les progrès des modèles d'IA, avoir chacun son entraîneur, son nutritionniste et son conseiller personnalisés devient presque un jeu d'enfant.

Pour moi, le problème, c'est que nos données de santé ne nous appartiennent pas. Elles restent du côté des objets connectés et des appareils intelligents qui les enregistrent. Il existe des centaines d'applications pour le poids, le jeûne, l'alimentation et le sport. Tout est éparpillé, et aujourd'hui il est difficile de tout réunir en 1 seul endroit.

C'est ce qui me motive à lancer ce projet, et à le faire en open source. Je vais essayer de créer quelque chose d'utile qui aide au moins 1 personne (moi). Si quelqu'un d'autre s'y reconnaît et lui donne sa chance, j'en serai heureux. Dans tous les cas, je consacrerai beaucoup d'énergie à bien planifier, concevoir et tester Body Assistant.

\- Angel

## La vision

Je veux que Body Assistant soit facile à installer sur n'importe quel ordinateur ou hébergement, avec un démarrage et une prise en main super simples. Je veux aussi des adaptateurs pour le plus grand nombre possible d'objets connectés et de trackers de santé intelligents, qui synchronisent vos données automatiquement. Nous commencerons par quelques-uns et en ajouterons d'autres avec l'aide de la communauté.

Une fois les données structurées et réunies en un seul endroit, cela ouvre de belles possibilités de tableaux de bord personnalisés et d'AI Insights. Ils pourraient vous aider à préparer l'échange avec votre médecin : à quel type de médecin parler et de quels examens discuter. Ils pourraient aussi préparer un document avec tout ce dont ce médecin précis a besoin dans vos données de santé.

Body Assistant ne remplacera pas votre médecin. L'objectif est que vous arriviez bien préparé.

## Ce qu'il fera

- **Suivi manuel :** de la taille et des marqueurs sanguins à l'humeur. Les points de données seront standardisés, mais vous pourrez créer vos propres éléments à suivre.
- **Habitudes et mesures :** poids, mensurations, habitudes et tout ce qui compte pour vous.
- **Tableaux de bord :** des statistiques issues de toutes vos données disponibles, qui vous montrent comment va votre corps. Elles ressemblent à celles des applications de santé que vous connaissez, mais sont disposées comme vous le voulez.
- **Synchronisation automatique :** des adaptateurs qui récupèrent vos données dans différents systèmes et les stockent localement, chez vous. Ensuite, vous en faites ce que vous voulez.
- **AI Health Skills :** vous choisissez quelle partie de vos données est analysée, par quel modèle et dans quel but. Nous définirons les skills avec la communauté, pour qu'elles vous aident à atteindre les objectifs qui comptent pour vous sur le moment.
- **Tous les appareils :** design responsive, PWA dans le navigateur et applications mobiles natives. C'est une priorité absolue : vos données et la plateforme doivent être accessibles sur tous les appareils.
- **Addons et thèmes :** pour que tout fonctionne et s'affiche comme vous le voulez.

Je commence par le suivi manuel et la synchronisation automatique, avec la même priorité. Sans de bonnes fondations, le reste n'a pas de sens. Viendront ensuite les tableaux de bord et l'IA.

### Adaptateurs et Addons

Il y aura 2 façons d'étendre la plateforme : les Ingest Adapters font entrer vos données, et les Addons ajoutent des fonctionnalités supplémentaires.

#### Ingest Adapters

Ce type d'adaptateur nous permettra de nous appuyer sur des projets OSS existants. Autour de chacun d'eux, nous construirons un module autonome et facile à déployer qui communique avec CORE. Ainsi, vous n'aurez pas à maintenir cette intégration vous-même. Mon objectif est que nous maintenions des adaptateurs officiels pour des projets OSS populaires, activement développés et qui peuvent être « packagés ». Ainsi, les données et le flux d'ingestion pourront correspondre aux besoins définis par le système.

Là aussi, l'objectif est que tout soit AI Config First, et que les adaptateurs s'ajoutent facilement au déploiement principal.

Chacun des projets donnés en exemple ci-dessous a ses propres exigences et particularités. Je pense que nous pouvons les unifier et les packager, pour qu'ils soient disponibles sous forme de modules faciles à configurer.

Exemples de projets à intégrer :

- [Open Health Sync](https://github.com/soma-intelligence/open-health-sync)
- [Nightscout](https://github.com/nightscout/cgm-remote-monitor)
- [Open Wearables](https://github.com/the-momentum/open-wearables)
- [python-garminconnect](https://github.com/cyberjunky/python-garminconnect)

Ces projets sont indépendants et ne sont pas affiliés à Body Assistant.

#### Addons

Le projet aura une API documentée qui suivra SemVer et toutes les pratiques modernes d'accès à une API. Malgré cela, je n'essaierai pas de tout faire tenir dans CORE. CORE doit servir les gens et leur donner tout ce dont ils ont besoin pour leur santé et leur corps. Certaines des fonctionnalités qui ne sont pas indispensables pour cela seront peut-être construites sous forme de modules externes.

Ici aussi, l'idée est AI First config & deploy. Il y aura aussi des runbooks et des guides si vous voulez le faire à la main. Il nous reste encore à tracer les limites entre les différents modules.

### Applications

Les applications et l'intégration avec les objets connectés sont aussi un objectif principal du projet. Toutes les données recueillies sur de nombreuses plateformes devraient à nouveau être à votre disposition, dans le format le plus pratique et sur chaque appareil.

Les applications devraient vous faciliter le suivi manuel grâce à des écrans de saisie pratiques et à des rappels. Elles devraient aussi présenter toutes les informations disponibles de façon visuelle et accessible.

Là aussi, le niveau de personnalisation sera élevé. Mais les applications mobiles devront très probablement être natives plutôt que basées sur une PWA, pour pouvoir utiliser toutes les fonctionnalités de chaque système.

Les applications et l'accès à vos informations seront officiellement pris en charge par le projet. Cela n'empêche personne de créer et de proposer sa propre version, qui fonctionne avec l'API et ses protections. Ainsi, il y a toujours de la place pour une meilleure application.

Dans les premières versions, les applications chercheront à vous offrir une interface pratique pour saisir à la main ce qui compte pour vous à ce moment-là. Une fois que nous aurons des fondations et une architecture stables, je passerai à la présentation visuelle des données et au peaufinage des applications elles-mêmes.

### La plateforme est à vous

Si vous vous intéressez à l'automatisation IoT, vous connaissez probablement Home Assistant. Une grande partie de la vision et le nom s'en inspirent (les deux projets ne sont pas affiliés). Dès le premier jour, le système et son infrastructure seront donc conçus avec l'idée que la plateforme est à vous. Elle doit fonctionner et s'afficher comme vous le voulez. La personnalisation de l'affichage est une priorité absolue pour moi.

### Et mes données et l'IA ?

Vos données restent chez vous. Si vous choisissez un modèle d'IA dans le cloud, il ne recevra que ce que vous décidez d'envoyer. Son fournisseur pourra vous facturer séparément. Si vous voulez que rien ne quitte votre machine, l'objectif est que vous puissiez aussi utiliser un modèle local.

## Communauté

Si cette vision vous plaît, je serais heureux de voir une communauté se former naturellement autour d'elle, avec des gens qui aident de toutes sortes de façons : de la programmation et du design jusqu'aux médecins qui prépareraient des AI Skills personnalisées dans leur domaine.

Si cela vous intéresse, écrivez-moi de la façon qui vous convient. Parlons-en !

## AI First

J'utiliserai l'IA et une approche SDD (Spec-Driven Development) pour construire la plateforme. Tout ce que nous y ferons sera décrit dans des fichiers de contexte. Ainsi, à tout moment, n'importe quel agent d'IA saura ce qui se passe, quels sont les objectifs et les règles, et quels outils et quelle architecture sont approuvés.

L'idée m'est venue dès mai 2026, mais 2027 me semble être la bonne année pour un tel projet.

## Comment le projet tiendra dans la durée

Pour que le projet réussisse, je dois être sûr d'avoir le temps de le développer, de le maintenir et de l'organiser. Au début, tout dépend directement du temps et des ressources dont je dispose.

J'ai déjà un MVP fonctionnel intégré à mon site personnel, [openfatso.com](https://openfatso.com). À partir du 1er janvier 2027, j'y ouvre mes données de santé. C'est ainsi que je vous rendrai des comptes pendant que j'essaie de « réparer » ma santé et mon corps.

Je m'attends à ce que le projet demande pas mal de ressources, des abonnements IA aux serveurs pour tester les builds. Pour l'instant, je les prendrai en charge moi-même, avec mon propre argent. Si le projet s'approche de ce que j'ai en tête, je réfléchirai à un moyen de le financer.

Et si vous souhaitez déjà me soutenir, écrivez-moi à [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Licence

Le cœur de Body Assistant est distribué sous licence [AGPL-3.0](../../LICENSE). Vous pouvez l'utiliser, le modifier et le partager. Si vous proposez une version modifiée à d'autres personnes, y compris sous forme de service hébergé, vous devez partager vos modifications sous la même licence.

Les modules officiels qui ont leur propre dépôt peuvent utiliser Apache-2.0. Chaque dépôt contient son propre fichier de licence.

<!-- Translated from the English README of 2026-12-28 -->

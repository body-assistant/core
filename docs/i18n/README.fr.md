# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · [Português (Brasil)](README.pt-BR.md) · **Français** · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Cette traduction a été réalisée par IA à partir de la [version anglaise](../../README.md) et n'a pas encore été relue par une personne de langue maternelle française. [Les corrections sont les bienvenues](../../CONTRIBUTING.md).*

**Votre corps. Vos données. Un seul endroit.**

Un tableau de bord de santé open source qui vous appartient et qui tourne là où vous le décidez.

> [!NOTE]
> Le projet en est à un stade très précoce. Cette page décrit l'idée et la direction. Il n'y a pas encore de version à installer.

## Pourquoi je crée ce projet

La vie d'aujourd'hui est rapide et exigeante, et des millions de gens négligent leur santé et ne prennent pas soin de leur corps ni de leur esprit. Bien souvent, c'est parce qu'en prendre soin demande encore plus d'efforts (du moins dans notre tête), et pas seulement physiques, mais aussi mentaux.

Le marketing de la santé et du bien-être donne l'impression que tout est facile, et nous lui faisons confiance. La vérité, c'est qu'avec quelques petits changements dans nos habitudes et le bon outil, notre santé peut être plusieurs fois meilleure, sans prendre un énième « abonnement ».

En 2027, avec les progrès des modèles d'IA, avoir chacun son entraîneur, son nutritionniste et son conseiller personnalisés devient presque un jeu d'enfant.

Le problème que je vois, c'est que vos données de santé ne vous appartiennent pas vraiment. Elles restent du côté des objets connectés et des appareils intelligents qui les enregistrent. Il existe des centaines d'applications pour le poids, le jeûne, l'alimentation et le sport, tout est éparpillé, et aujourd'hui il est difficile de tout réunir en 1 seul endroit.

C'est ce qui me motive à lancer ce projet, et à le faire en open source. Je vais essayer de créer quelque chose d'utile qui aide au moins 1 personne (moi). Si quelqu'un d'autre s'y reconnaît et lui donne sa chance, j'en serai heureux. Dans tous les cas, je mettrai beaucoup d'efforts à concevoir, développer et tester Body Assistant correctement.

\- Angel

## La vision

Je veux que Body Assistant soit facile à installer sur n'importe quel ordinateur ou hébergement, avec une prise en main super simple. Je veux aussi des adaptateurs pour le plus grand nombre possible d'objets connectés et de trackers de santé intelligents, qui synchronisent vos données automatiquement. Nous commencerons par quelques-uns et en ajouterons d'autres avec l'aide de la communauté.

Une fois les données structurées et réunies en un seul endroit, cela ouvre de belles possibilités de tableaux de bord personnalisés et d'AI Insights. Ils pourraient vous aider à préparer l'échange avec votre médecin : quoi demander, de quels examens discuter, et un document avec tout ce dont il a besoin dans vos données de santé.

Body Assistant ne remplacera pas votre médecin. L'objectif est que vous arriviez bien préparé.

## Ce qu'il fera

- **Suivi manuel :** de la taille et des marqueurs sanguins à l'humeur. Les points de données seront standardisés, mais vous pourrez créer vos propres éléments à suivre.
- **Habitudes et mesures :** poids, mensurations, habitudes et tout ce qui compte pour vous.
- **Tableaux de bord :** des statistiques comme celles des applications de santé que vous connaissez, qui vous montrent comment va votre corps, mais disposées comme vous le voulez.
- **Synchronisation automatique :** des adaptateurs qui récupèrent vos données dans différents systèmes et les stockent localement, chez vous. Ensuite, vous en faites ce que vous voulez.
- **AI Health Skills :** vous choisissez quelle partie de vos données est analysée, par quel modèle et dans quel but. Nous définirons les skills avec la communauté.
- **Tous les appareils :** design responsive et PWA, puis des applications mobiles plus tard.
- **Plugins et thèmes :** pour que tout fonctionne et s'affiche comme vous le voulez.

Je commence par le suivi manuel et les tableaux de bord, car sans de bonnes fondations, le reste n'a pas de sens. Viendront ensuite la synchronisation automatique et l'IA.

### La plateforme est à vous

Si vous vous intéressez à l'automatisation IoT, vous connaissez probablement Home Assistant. Une grande partie de la vision et le nom s'en inspirent (les deux projets ne sont pas affiliés). Dès le premier jour, Body Assistant sera donc conçu pour être à vous. La personnalisation est une priorité absolue pour moi.

### Et mes données et l'IA ?

Vos données restent chez vous. Si vous choisissez un modèle d'IA dans le cloud, il ne recevra que ce que vous décidez d'envoyer, et son fournisseur pourra vous facturer séparément. Si vous voulez que rien ne quitte votre machine, l'objectif est que vous puissiez aussi utiliser un modèle local.

## AI First

J'utiliserai l'IA et une approche SDD (Spec-Driven Development) pour construire la plateforme. Tout ce que nous y ferons sera décrit dans des fichiers de contexte. Ainsi, à tout moment, n'importe quel agent d'IA saura ce qui se passe, quels sont les objectifs et les règles, et quels outils et quelle architecture sont approuvés.

L'idée m'est venue dès mai 2026, mais 2027 me semble être la bonne année pour un tel projet.

## Communauté

Si cette vision vous plaît, je serais heureux de voir une communauté se former naturellement autour d'elle, avec des gens qui aident de toutes sortes de façons : de la programmation et du design jusqu'aux médecins qui prépareraient des AI Skills dans leur domaine.

Si cela vous intéresse, écrivez-moi de la façon qui vous convient. Parlons-en !

## Comment le projet tiendra dans la durée

Pour que le projet réussisse, je dois être sûr d'avoir le temps de le développer, de le maintenir et de l'organiser. Au début, tout dépend directement du temps et des ressources dont je dispose.

J'ai déjà un MVP fonctionnel intégré à mon site personnel, [openfatso.com](https://openfatso.com). À partir du 1er janvier 2027, j'y ouvre mes données de santé, et je m'en servirai pour vous rendre des comptes pendant que j'essaie de « réparer » ma santé et mon corps.

Je m'attends à ce que le projet demande pas mal de ressources, des abonnements IA aux serveurs pour tester les builds. Pour l'instant, je les prendrai en charge moi-même, avec mon propre argent. Si le projet s'approche de ce que j'ai en tête, je réfléchirai à un moyen de le financer.

Et si vous souhaitez déjà me soutenir, écrivez-moi à [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Licence

Le cœur de Body Assistant est distribué sous licence [AGPL-3.0](../../LICENSE). Vous pouvez l'utiliser, le modifier et le partager. Si vous proposez une version modifiée à d'autres personnes, y compris sous forme de service hébergé, vous devez partager vos modifications sous la même licence.

Les modules officiels qui ont leur propre dépôt peuvent utiliser Apache-2.0. Chaque dépôt contient son propre fichier de licence.

<!-- Translated from the English README of 2026-12-28 -->

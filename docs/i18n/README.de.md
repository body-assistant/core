# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · **Deutsch** · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Diese Übersetzung wurde mit KI aus der [englischen Version](../../README.md) erstellt und noch nicht von Muttersprachlern geprüft. [Korrekturen sind willkommen](../../CONTRIBUTING.md).*

**Dein Körper. Deine Daten. Alles an einem Ort. Privatsphäre zuerst.**

Eine Open-Source-Plattform zum Tracken deiner Gesundheit, die dir gehört und dort läuft, wo du es willst.

> [!NOTE]
> Das Projekt steht noch am Anfang. Diese Seite beschreibt die Idee und die Richtung. Es gibt noch keine Version zum Installieren.

## Warum ich das baue

Das Leben ist heute schnell und fordernd, in einer Welt voller Marketing, und Millionen Menschen vernachlässigen ihre Gesundheit und kümmern sich nicht um Körper und Geist. Oft liegt das daran, dass es noch mehr Anstrengung kostet, sich darum zu kümmern (zumindest in unseren Köpfen), und zwar nicht nur körperliche, sondern auch mentale.

Das Marketing rund um Gesundheit und Wellness lässt alles mit den eigenen Produkten einfach und ohne sie schwer aussehen, und wir vertrauen ihm. Die Wahrheit ist: Mit ein paar kleinen Änderungen an unseren Gewohnheiten und dem richtigen Werkzeug (einem Berater) können wir um ein Vielfaches gesünder sein, ohne noch ein weiteres „Abo“ am Hals zu haben.

2027 wird es dank der Fortschritte bei KI-Modellen fast zum Kinderspiel, dass jeder seinen eigenen, persönlich zugeschnittenen Trainer, Ernährungsberater und Ratgeber hat.

Meiner Meinung nach ist das Problem, dass uns unsere Gesundheitsdaten nicht gehören. Sie liegen bei den Wearables und smarten Geräten, die sie erfassen. Es gibt Hunderte Apps für Gewicht, Fasten, Ernährung und Training. Alles ist überall verstreut, und im Moment ist es schwer, das alles an 1 Ort zusammenzubringen.

Das ist meine Motivation, dieses Projekt zu starten, und zwar als Open Source. Ich werde versuchen, etwas Nützliches zu bauen, das mindestens 1 Person hilft (mir). Wenn sich noch jemand darin wiederfindet und dem Ganzen eine Chance gibt, freue ich mich. So oder so werde ich viel Arbeit hineinstecken, Body Assistant ordentlich zu planen, zu entwerfen und zu testen.

\- Angel

## Die Vision

Ich möchte, dass sich Body Assistant auf jedem Computer oder bei jedem Hosting-Anbieter leicht installieren lässt und der Einstieg samt Onboarding supereinfach ist. Außerdem möchte ich Adapter für möglichst viele Wearables und smarte Gesundheitstracker, die deine Daten automatisch synchronisieren. Wir fangen mit ein paar an und fügen mit Hilfe der Community weitere hinzu.

Sobald die Daten strukturiert an einem Ort liegen, eröffnet das eine großartige Chance für personalisierte Dashboards und AI Insights. Sie könnten dir helfen, dich auf das Gespräch mit deinem Arzt vorzubereiten: mit welcher Art von Arzt du sprechen solltest und welche Untersuchungen ihr besprechen könntet. Sie könnten auch ein Dokument mit allem vorbereiten, was genau dieser Arzt aus deinen Gesundheitsdaten braucht.

Body Assistant wird deinen Arzt nicht ersetzen. Das Ziel ist, dass du vorbereitet hingehst.

## Was es können wird

- **Manuelles Tracking:** von Körpergröße und Blutwerten bis zur Stimmung. Die Datenpunkte werden standardisiert sein, aber du wirst auch eigene Dinge zum Tracken anlegen können.
- **Gewohnheiten und Messwerte:** Gewicht, Körpermaße, Gewohnheiten und alles andere, was dir wichtig ist.
- **Dashboards:** Statistiken aus all deinen verfügbaren Daten, die dir zeigen, wie es deinem Körper geht. Sie sind wie in den Gesundheits-Apps, die du kennst, aber so angeordnet, wie du es willst.
- **Automatische Synchronisierung:** Adapter, die deine Daten aus verschiedenen Systemen holen und lokal bei dir speichern. Ab da machst du damit, was du willst.
- **AI Health Skills:** Du entscheidest, welcher Teil deiner Daten analysiert wird, von welchem Modell und mit welchem Ziel. Die Skills definieren wir gemeinsam mit der Community, damit sie bei den Zielen helfen, die dir gerade wichtig sind.
- **Auf jedem Gerät:** responsives Design, PWA im Browser und native mobile Apps. Das hat höchste Priorität: Deine Daten und die Plattform sollen auf jedem Gerät verfügbar sein.
- **Addons und Themes:** damit es so funktioniert und aussieht, wie du es willst.

Ich fange mit manuellem Tracking und automatischer Synchronisierung an, beides mit gleicher Priorität. Ohne ein gutes Fundament ergibt der Rest keinen Sinn. Danach kommen Dashboards und KI.

### Adapter und Addons

Es wird 2 Möglichkeiten geben, die Plattform zu erweitern: Ingest Adapters holen deine Daten rein, Addons bringen zusätzliche Funktionen mit.

#### Ingest Adapters

Mit dieser Art von Adaptern können wir bestehende OSS-Projekte nutzen. Um jedes davon werden wir ein eigenständiges Modul bauen, das sich leicht deployen lässt und mit CORE kommuniziert. So musst du diese Integration nicht selbst pflegen. Mein Ziel ist, dass wir offizielle Adapter für beliebte OSS-Projekte pflegen, die aktiv entwickelt werden und sich „verpacken“ lassen. So können die Daten und der Ingestion-Flow zu den Anforderungen passen, die das System vorgibt.

Auch hier ist das Ziel, dass alles AI Config First ist und sich die Adapter leicht zum Haupt-Deployment hinzufügen lassen.

Jedes der Beispielprojekte unten hat seine eigenen Anforderungen und Besonderheiten. Ich denke, wir können sie vereinheitlichen und verpacken, sodass sie als Module mit einfacher Konfiguration verfügbar sind.

Beispielprojekte für die Integration:

- [Open Health Sync](https://github.com/soma-intelligence/open-health-sync)
- [Nightscout](https://github.com/nightscout/cgm-remote-monitor)
- [Open Wearables](https://github.com/the-momentum/open-wearables)
- [python-garminconnect](https://github.com/cyberjunky/python-garminconnect)

Diese Projekte sind unabhängig und stehen in keiner Verbindung zu Body Assistant.

#### Addons

Das Projekt bekommt eine dokumentierte API, die SemVer und allen modernen Praktiken für den API-Zugriff folgt. Trotzdem werde ich nicht versuchen, alles in CORE unterzubringen. CORE soll den Menschen dienen und ihnen alles geben, was sie für ihre Gesundheit und ihren Körper brauchen. Manche Funktionen, die dafür nicht entscheidend sind, werden vielleicht als externe Module gebaut.

Auch hier ist die Idee AI First config & deploy. Es wird auch Runbooks und Anleitungen geben, falls du es von Hand machen willst. Die Grenzen zwischen den einzelnen Modulen müssen wir erst noch ziehen.

### Apps

Apps und die Integration mit Wearables sind ebenfalls ein Hauptziel des Projekts. Alle Daten, die auf vielen Plattformen gesammelt wurden, sollen dir wieder zur Verfügung stehen, im praktischsten Format und auf jedem Gerät.

Die Apps sollen dir mit übersichtlichen Eingabemasken und Erinnerungen das manuelle Tracking erleichtern. Außerdem sollen sie alle verfügbaren Informationen anschaulich und leicht verständlich darstellen.

Auch hier wird es ein hohes Maß an Personalisierung geben. Die mobilen Apps werden aber höchstwahrscheinlich nativ sein müssen statt PWA-basiert, damit sie alle Funktionen des jeweiligen Systems nutzen können.

Die Apps und der Zugriff auf deine Informationen werden vom Projekt offiziell unterstützt. Das hindert niemanden daran, eine eigene Version zu bauen und anzubieten, die mit der API und ihren Schutzmechanismen arbeitet. So bleibt immer Platz für eine bessere App.

In den ersten Versionen sollen die Apps dir eine Oberfläche bieten, über die du bequem von Hand eintragen kannst, was dir gerade wichtig ist. Sobald das Fundament und die Architektur stabil sind, kümmere ich mich um die Visualisierung der Daten und den Feinschliff an den Apps selbst.

### Die Plattform gehört dir

Wenn du dich für IoT-Automatisierung interessierst, kennst du wahrscheinlich Home Assistant. Ein großer Teil der Vision und der Name sind davon inspiriert (die beiden Projekte sind nicht miteinander verbunden). Deshalb werden das System und seine Infrastruktur vom ersten Tag an mit der Idee entworfen, dass die Plattform dir gehört. Sie soll so funktionieren und aussehen, wie du es willst. Die Personalisierung der Ansicht hat für mich höchste Priorität.

### Was ist mit meinen Daten und KI?

Deine Daten bleiben bei dir. Wenn du dich für ein KI-Modell in der Cloud entscheidest, bekommt es nur das, was du ihm schicken willst. Der Anbieter stellt dir dafür möglicherweise separat Kosten in Rechnung. Wenn nichts deinen Rechner verlassen soll, ist das Ziel, dass du auch ein lokales Modell nutzen kannst.

## Community

Wenn dir diese Vision gefällt, würde ich mich freuen, wenn darum herum ganz natürlich eine Community entsteht, mit Menschen, die auf alle möglichen Arten helfen: von Programmierung und Design bis hin zu Ärzten, die personalisierte AI Skills in ihrem Fachgebiet vorbereiten würden.

Wenn du Interesse hast, schreib mir, wie es dir am besten passt. Lass uns reden!

## AI First

Ich werde KI und einen SDD-Ansatz (Spec-Driven Development) nutzen, um die Plattform zu bauen. Alles, was wir daran machen, wird in Kontextdateien beschrieben. So weiß jeder KI-Agent jederzeit, was gerade passiert, welche Ziele und Regeln gelten und welche Werkzeuge und welche Architektur freigegeben sind.

Die Idee kam mir schon im Mai 2026, aber 2027 fühlt sich wie das richtige Jahr für so ein Projekt an.

## Wie sich das Projekt tragen wird

Damit das Projekt gelingt, muss ich sicher sein, dass ich die Zeit habe, es zu entwickeln, zu pflegen und zu organisieren. Am Anfang hängt alles direkt davon ab, wie viel Zeit und Ressourcen ich habe.

Ich habe bereits ein funktionierendes MVP als Teil meiner persönlichen Website [openfatso.com](https://openfatso.com). Ab dem 1. Januar 2027 lege ich dort meine Gesundheitsdaten offen. So lege ich euch gegenüber Rechenschaft ab, während ich versuche, meine Gesundheit und meinen Körper zu „fixen“.

Ich rechne damit, dass das Projekt ziemlich viele Ressourcen braucht, von KI-Abos bis zu Servern zum Testen von Builds. Vorerst trage ich das selbst, mit meinem eigenen Geld. Wenn das Projekt dem nahekommt, was ich im Kopf habe, überlege ich mir einen Weg, es zu finanzieren.

Und wenn du mich jetzt schon unterstützen möchtest, schreib mir an [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Lizenz

Der Kern von Body Assistant steht unter der Lizenz [AGPL-3.0](../../LICENSE). Du darfst ihn nutzen, verändern und weitergeben. Wenn du anderen eine veränderte Version anbietest, auch als gehosteten Dienst, musst du deine Änderungen unter derselben Lizenz teilen.

Offizielle Module, die in eigenen Repositorys liegen, können Apache-2.0 verwenden. Jedes Repository hat seine eigene Lizenzdatei.

<!-- Translated from the English README of 2026-12-29 -->

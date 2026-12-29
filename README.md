# Body Assistant

**English** · [Български](docs/i18n/README.bg.md) · [简体中文](docs/i18n/README.zh-CN.md) · [Español](docs/i18n/README.es.md) · [हिन्दी](docs/i18n/README.hi.md) · [العربية](docs/i18n/README.ar.md) · [Português (Brasil)](docs/i18n/README.pt-BR.md) · [Français](docs/i18n/README.fr.md) · [Deutsch](docs/i18n/README.de.md) · [Русский](docs/i18n/README.ru.md) · [日本語](docs/i18n/README.ja.md) · [한국어](docs/i18n/README.ko.md)

**Your body. Your data. One place. Privacy first.**

An open source health tracking platform that is yours and runs wherever you decide.

> [!NOTE]
> The project is at an early stage. This page describes the idea and the direction. There is no version to install yet.

## Why I'm building this

In today's fast and demanding life, and in this world full of marketing, millions of people neglect their health and don't take care of their body and mind. Quite often the reason is that this care takes even more effort (at least in our heads), not only physical but mental too.

Health & wellness marketing makes everything look easy with their products and hard without them, and we trust it. The truth is that with a few small changes in our habits and the right tool (an advisor), we can be many times healthier without being on yet another "subscription".

In 2027, with the progress of AI models, it's becoming almost child's play for everyone to have their own personalised trainer, nutritionist and advisor.

The way I see it, the problem is that we don't own our health data. It sits with the wearables and smart devices that track it. There are hundreds of apps for weight, fasting, food and workouts. Everything is everywhere, and right now it's hard to bring it all together in 1 place.

That's my motivation to start this project, and to make it open source. I'll try to build something useful that helps at least 1 person (me). If someone else sees themselves in it and gives it a chance, I'll be happy. Either way, I'll put a lot of effort into planning, designing and testing Body Assistant properly.

\- Angel

## The vision

I want Body Assistant to be easy to install on any computer or hosting. The start and the onboarding should be super easy. I also want adapters for as many wearables and smart health trackers as possible, syncing your data automatically. We'll start with a few and add more with the help of the community.

Once the data is structured and in one place, it opens up a great opportunity for personalised dashboards and AI Insights. They could help you prepare for the conversation with your doctor: which kind of doctor to talk to and which tests to discuss. They could also prepare a document with everything that particular doctor needs from your health data.

Body Assistant won't replace your doctor. The goal is for you to show up prepared.

## What it will do

- **Manual tracking:** from height and blood markers to mood. Data points will be standardised, but you'll be able to create your own things to track.
- **Habits and measurements:** weight, body measurements, habits and anything else that matters to you.
- **Dashboards:** statistics from all your available data that show you how your body is doing. They're like the ones in the health apps you know, but arranged the way you want.
- **Automatic sync:** adapters that pull your data out of different systems and store it locally with you. From there, you do whatever you want with it.
- **AI Health Skills:** you choose which part of your data is analysed, by which model and for what goal. We'll define the skills together with the community, so they help with the goals that matter to you at the time.
- **Every device:** responsive design, PWA in the browser and native mobile apps. This is a top priority: your data and the platform should be available on every device.
- **Addons and themes:** so it works and looks the way you want.

I'm starting with manual tracking and automatic sync, with equal priority. Without a good foundation the rest makes no sense. After that come dashboards and AI.

### Adapters and Addons

There will be 2 ways to extend the platform: Ingest Adapters bring your data in, and Addons add extra features.

#### Ingest Adapters

This type of adapter will let us use existing OSS projects. Around each of them we'll build a self-contained, easy-to-deploy module that talks to CORE. That way you won't have to maintain the integration yourself. My goal is for us to maintain official adapters for popular OSS projects that are actively developed and can be "packaged". Then the data and the ingestion flow can fit the needs the system defines.

Here too, the goal is for everything to be AI Config First, and for the adapters to be easy to add to the main deploy.

Each of the example projects below has its own requirements and specifics. I think we can unify them and package them up, so they're available as modules with easy configuration.

Example projects to integrate with:

- [Open Health Sync](https://github.com/soma-intelligence/open-health-sync)
- [Nightscout](https://github.com/nightscout/cgm-remote-monitor)
- [Open Wearables](https://github.com/the-momentum/open-wearables)
- [python-garminconnect](https://github.com/cyberjunky/python-garminconnect)

These projects are independent and not affiliated with Body Assistant.

#### Addons

The project will have a documented API that follows SemVer and all the modern practices for API access. Even so, I won't try to fit everything into CORE. CORE should serve people and give them everything they need for their health and body. Some of the features that aren't critical for that may be built as external modules.

Here too, the idea is AI First config & deploy. There will also be runbooks and manuals if you want to do it by hand. We still have to draw the boundaries of the different modules.

### Apps

Apps and the integration with wearables are also a main goal of the project. All the data collected from many platforms should be available to you again, in the most convenient format and on every device.

The apps should help with manual tracking through convenient screens and reminders. They should also show all the available information in a visual and accessible way.

Here too, there will be a high level of personalisation. But the mobile apps will most likely have to be native rather than PWA-based, so they can use all the features of the specific system.

The apps and the access to your information will be officially supported by the project. That doesn't stop anyone from building and offering their own version that works with the API and its protections. That way, there's always room for a better app.

In the first versions, the goal of the apps will be a convenient interface for manually entering the things you care about right now. Once we have a stable foundation and architecture, I'll move on to presenting the data visually and polishing the apps themselves.

### The platform is yours

If you're into IoT automation, you probably know Home Assistant. A big part of the vision and the name are inspired by it (the two projects are not affiliated). So from day one, the system and its infrastructure will be designed with the idea that the platform is yours. It should work and look the way you want. Personalising how it looks is a top priority for me.

### What about my data and AI?

Your data stays with you. If you choose a cloud AI model, it will receive only what you decide to send. Its provider may charge you separately. If you don't want anything to leave your machine, the goal is for you to be able to use a local model too.

## Community

If you like this vision, I'd be glad to see a community form naturally around it, with people helping in all kinds of ways: from programming and design to doctors who would prepare personalised AI Skills in their field.

If you're interested, write to me in whatever way suits you. Let's talk!

## AI First

I'll use AI and an SDD (Spec-Driven Development) approach to build the platform. Everything we do on it will be described in context files. That way, any AI agent will know at any time what is going on, what the goals and rules are, and which tools and architecture are approved.

The idea came to me back in May 2026, but 2027 feels like the right year for a project like this.

## How the project will sustain itself

For the project to succeed, I need to be sure I'll have the time to develop, maintain and organise it. In the beginning, everything depends directly on how much time and resources I have.

I already have a working MVP as part of my personal site, [openfatso.com](https://openfatso.com). From 1 January 2027 I'm opening my health data there. That's how I'll hold myself accountable to you while I try to "fix" my health and body.

I expect the project to need quite a lot of resources, from AI subscriptions to servers for testing builds. For now I'll cover them myself, with my own money. If the project gets close to what's in my head, I'll think about a way to fund it.

And if you'd like to support me right now, write to me at [angel@body-assistant.io](mailto:angel@body-assistant.io).

## License

Body Assistant core is licensed under [AGPL-3.0](LICENSE). You can use, change and share it. If you offer a modified version to others, including as a hosted service, you need to share your changes under the same license.

Official modules that live in their own repositories may use Apache-2.0. Each repository has its own license file.

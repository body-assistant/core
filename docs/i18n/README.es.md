# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · **Español** · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Esta traducción se hizo con IA a partir de la [versión en inglés](../../README.md) y todavía no la ha revisado un hablante nativo. [Las correcciones son bienvenidas](../../CONTRIBUTING.md).*

**Tu cuerpo. Tus datos. En un solo lugar. La privacidad, primero.**

Una plataforma de código abierto para el seguimiento de tu salud, que es tuya y funciona donde tú decidas.

> [!NOTE]
> El proyecto está en una fase temprana. Esta página describe la idea y la dirección. Todavía no hay ninguna versión para instalar.

## Por qué estoy creando esto

La vida de hoy es rápida y exigente, en un mundo lleno de marketing, y millones de personas descuidan su salud y no cuidan su cuerpo ni su mente. Muchas veces es porque cuidarlos cuesta aún más esfuerzo (al menos en nuestra cabeza), y no solo físico, sino también mental.

El marketing de salud y bienestar hace que todo parezca fácil con sus productos y difícil sin ellos, y nos lo creemos. La verdad es que, con unos pocos cambios pequeños en nuestros hábitos y la herramienta adecuada (un asesor), podemos estar muchas veces más sanos sin pagar otra «suscripción» más.

En 2027, con el avance de los modelos de IA, que cada persona tenga su propio entrenador, nutricionista y asesor personalizados se está volviendo casi un juego de niños.

Para mí, el problema es que no somos dueños de nuestros datos de salud. Se quedan en los wearables y dispositivos inteligentes que los registran. Hay cientos de aplicaciones de peso, ayuno, comida y entrenamiento. Todo está por todas partes y ahora mismo es difícil reunirlo en 1 solo lugar.

Esa es mi motivación para empezar este proyecto, y para hacerlo de código abierto. Intentaré crear algo útil que ayude al menos a 1 persona (a mí). Si alguien más se ve reflejado y le da una oportunidad, me alegraré. En cualquier caso, pondré mucho esfuerzo en planificar, diseñar y probar bien Body Assistant.

\- Angel

## La visión

Quiero que Body Assistant sea fácil de instalar en cualquier computadora o hosting, y que empezar y dar los primeros pasos sea facilísimo. También quiero que haya adaptadores para tantos wearables y dispositivos inteligentes de seguimiento de la salud como sea posible, que sincronicen tus datos automáticamente. Empezaremos con unos pocos e iremos añadiendo más con la ayuda de la comunidad.

Una vez que los datos están estructurados y en un solo lugar, se abre una gran oportunidad para tener paneles personalizados y AI Insights. Podrían ayudarte a preparar la conversación con tu médico: con qué tipo de médico hablar y qué pruebas comentar. También podrían preparar un documento con todo lo que ese médico en concreto necesita de tus datos de salud.

Body Assistant no reemplazará a tu médico. El objetivo es que llegues con todo preparado.

## Qué hará

- **Registro manual:** desde la altura y los marcadores sanguíneos hasta el estado de ánimo. Los datos estarán estandarizados, pero podrás crear tus propios elementos para registrar.
- **Hábitos y mediciones:** peso, medidas corporales, hábitos y cualquier otra cosa que te importe.
- **Paneles:** estadísticas de todos tus datos disponibles que te muestran cómo está tu cuerpo. Son como las de las aplicaciones de salud que ya conoces, pero organizadas como tú quieras.
- **Sincronización automática:** adaptadores que extraen tus datos de distintos sistemas y los guardan localmente, contigo. A partir de ahí, haces con ellos lo que quieras.
- **AI Health Skills:** tú eliges qué parte de tus datos se analiza, con qué modelo y con qué objetivo. Definiremos las skills junto con la comunidad, para que ayuden con los objetivos que son importantes para ti en cada momento.
- **En cualquier dispositivo:** diseño adaptable, PWA en el navegador y aplicaciones móviles nativas. Es una de las máximas prioridades: tus datos y la plataforma deben estar disponibles en cualquier dispositivo.
- **Addons y temas:** para que funcione y se vea como tú quieras.

Empiezo por el registro manual y la sincronización automática, con la misma prioridad. Sin una buena base lo demás no tiene sentido. Después vendrán los paneles y la IA.

### Adaptadores y Addons

Habrá 2 formas de ampliar la plataforma: los Ingest Adapters traen tus datos y los Addons añaden funciones extra.

#### Ingest Adapters

Este tipo de adaptador nos permitirá aprovechar proyectos OSS que ya existen. Alrededor de cada uno construiremos un módulo autónomo y fácil de desplegar que se comunica con CORE. Así no tendrás que mantener esa integración por tu cuenta. Mi objetivo es que mantengamos adaptadores oficiales para proyectos OSS populares que se desarrollen activamente y se puedan «empaquetar». Así los datos y el flujo de ingesta podrán ajustarse a las necesidades que define el sistema.

Aquí también, el objetivo es que todo sea AI Config First y que los adaptadores se puedan añadir fácilmente al despliegue principal.

Cada uno de los proyectos de ejemplo de abajo tiene sus propios requisitos y particularidades. Creo que podemos unificarlos y empaquetarlos para que estén disponibles como módulos fáciles de configurar.

Ejemplos de proyectos para integrar:

- [Open Health Sync](https://github.com/soma-intelligence/open-health-sync)
- [Nightscout](https://github.com/nightscout/cgm-remote-monitor)
- [Open Wearables](https://github.com/the-momentum/open-wearables)
- [python-garminconnect](https://github.com/cyberjunky/python-garminconnect)

Estos proyectos son independientes y no están afiliados a Body Assistant.

#### Addons

El proyecto tendrá una API documentada que seguirá SemVer y todas las prácticas modernas de acceso a una API. Aun así, no intentaré meterlo todo en CORE. CORE debe servir a las personas y darles todo lo que necesitan para su salud y su cuerpo. Algunas de las funciones que no son críticas para eso quizá se construyan como módulos externos.

Aquí también la idea es AI First config & deploy. Habrá también runbooks y manuales si quieres hacerlo a mano. Todavía tenemos que trazar los límites de los distintos módulos.

### Aplicaciones

Las aplicaciones y la integración con wearables también son un objetivo principal del proyecto. Todos los datos recogidos de muchas plataformas deberían volver a estar a tu alcance, en el formato más cómodo y en cualquier dispositivo.

Las aplicaciones deberían facilitarte el registro manual con pantallas fáciles de usar y recordatorios. También deberían mostrar toda la información disponible de forma visual y accesible.

Aquí también habrá un alto nivel de personalización. Pero lo más probable es que las aplicaciones móviles tengan que ser nativas en lugar de basarse en PWA, para poder usar todas las funciones de cada sistema.

Las aplicaciones y el acceso a tu información contarán con el soporte oficial del proyecto. Eso no impide que cualquiera cree y ofrezca su propia versión que funcione con la API y sus protecciones. Así siempre habrá sitio para una aplicación mejor.

En las primeras versiones, el objetivo de las aplicaciones será ofrecerte una interfaz cómoda para introducir a mano lo que te importe en ese momento. Cuando tengamos una base y una arquitectura estables, pasaré a trabajar en la visualización de los datos y a pulir las propias aplicaciones.

### La plataforma es tuya

Si te interesa la automatización IoT, probablemente conozcas Home Assistant. Gran parte de la visión y el nombre se inspiran en él (los dos proyectos no están afiliados). Por eso, desde el primer día, el sistema y su infraestructura se diseñarán con la idea de que la plataforma es tuya. Debe funcionar y verse como tú quieras. Personalizar su aspecto es una de mis máximas prioridades.

### ¿Y qué pasa con mis datos y la IA?

Tus datos se quedan contigo. Si eliges un modelo de IA en la nube, recibirá solo lo que tú decidas enviar. Es posible que su proveedor te cobre aparte. Si no quieres que nada salga de tu equipo, el objetivo es que también puedas usar un modelo local.

## Comunidad

Si te gusta esta visión, me encantaría que se formara de manera natural una comunidad a su alrededor, con gente que ayude de todas las formas posibles: desde programación y diseño hasta médicos que quieran preparar AI Skills personalizadas en su especialidad.

Si te interesa, escríbeme como te resulte más cómodo. ¡Hablemos!

## AI First

Usaré IA y un enfoque SDD (Spec-Driven Development) para construir la plataforma. Todo lo que hagamos en ella quedará descrito en archivos de contexto. Así, en cualquier momento, cualquier agente de IA sabrá qué está pasando, cuáles son los objetivos y las reglas, y qué herramientas y arquitectura están aprobadas.

La idea se me ocurrió ya en mayo de 2026, pero 2027 parece el año adecuado para un proyecto así.

## Cómo se sostendrá el proyecto

Para que el proyecto salga adelante, necesito estar seguro de que tendré tiempo para desarrollarlo, mantenerlo y organizarlo. Al principio, todo depende directamente de cuánto tiempo y recursos tenga.

Ya tengo un MVP que funciona como parte de mi sitio personal, [openfatso.com](https://openfatso.com). A partir del 1 de enero de 2027 abriré allí mis datos de salud. Así rendiré cuentas ante ustedes mientras intento «arreglar» mi salud y mi cuerpo.

Supongo que el proyecto necesitará bastantes recursos, desde suscripciones de IA hasta servidores para probar las builds. Por ahora los cubriré yo mismo, con mi propio dinero. Si el proyecto se acerca a lo que tengo en la cabeza, pensaré en una forma de financiarlo.

Y si quieres apoyarme desde ya, escríbeme a [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Licencia

El núcleo de Body Assistant se distribuye bajo la licencia [AGPL-3.0](../../LICENSE). Puedes usarlo, modificarlo y compartirlo. Si ofreces una versión modificada a otras personas, incluso como servicio alojado, debes compartir tus cambios bajo la misma licencia.

Los módulos oficiales que tienen su propio repositorio pueden usar Apache-2.0. Cada repositorio tiene su propio archivo de licencia.

<!-- Translated from the English README of 2026-12-28 -->

# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · **Español** · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · [Português (Brasil)](README.pt-BR.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Esta traducción se hizo con IA a partir de la [versión en inglés](../../README.md) y todavía no la ha revisado un hablante nativo. [Las correcciones son bienvenidas](../../CONTRIBUTING.md).*

**Tu cuerpo. Tus datos. En un solo lugar.**

Un panel de salud de código abierto que es tuyo y funciona donde tú decidas.

> [!NOTE]
> El proyecto está en una fase muy temprana. Esta página describe la idea y la dirección. Todavía no hay ninguna versión para instalar.

## Por qué estoy creando esto

La vida de hoy es rápida y exigente, y millones de personas descuidan su salud y no cuidan su cuerpo ni su mente. Muchas veces es porque cuidarlos cuesta aún más esfuerzo (al menos en nuestra cabeza), y no solo físico, sino también mental.

El marketing de salud y bienestar hace que todo parezca fácil, y nos lo creemos. La verdad es que, con unos pocos cambios pequeños en nuestros hábitos y la herramienta adecuada, podemos estar muchas veces más sanos sin pagar otra «suscripción» más.

En 2027, con el avance de los modelos de IA, que cada persona tenga su propio entrenador, nutricionista y asesor personalizado se está volviendo casi un juego de niños.

El problema que veo es que en realidad no eres dueño de tus datos de salud. Se quedan en los wearables y dispositivos inteligentes que los registran. Hay cientos de aplicaciones de peso, ayuno, comida y entrenamiento, todo está por todas partes y ahora mismo es difícil reunirlo en 1 solo lugar.

Esa es mi motivación para empezar este proyecto, y para hacerlo de código abierto. Intentaré crear algo útil que ayude al menos a 1 persona (a mí). Si alguien más se ve reflejado y le da una oportunidad, me alegraré. En cualquier caso, pondré mucho esfuerzo en diseñar, desarrollar y probar bien Body Assistant.

\- Angel

## La visión

Quiero que Body Assistant sea fácil de instalar en cualquier computadora o hosting, y que empezar sea facilísimo. También quiero que haya adaptadores para tantos wearables y dispositivos inteligentes de seguimiento de la salud como sea posible, que sincronicen tus datos automáticamente. Empezaremos con unos pocos e iremos añadiendo más con la ayuda de la comunidad.

Una vez que los datos están estructurados y en un solo lugar, se abre una gran oportunidad para tener paneles personalizados y AI Insights. Podrían ayudarte a preparar la conversación con tu médico: qué preguntar, qué pruebas comentar y un documento con todo lo que necesita de tus datos de salud.

Body Assistant no reemplazará a tu médico. El objetivo es que llegues con todo preparado.

## Qué hará

- **Registro manual:** desde la altura y los marcadores sanguíneos hasta el estado de ánimo. Los datos estarán estandarizados, pero podrás crear tus propios elementos para registrar.
- **Hábitos y mediciones:** peso, medidas corporales, hábitos y cualquier otra cosa que te importe.
- **Paneles:** estadísticas como las de las aplicaciones de salud que ya conoces, que te muestran cómo está tu cuerpo, pero organizadas como tú quieras.
- **Sincronización automática:** adaptadores que extraen tus datos de distintos sistemas y los guardan localmente, contigo. A partir de ahí, haces con ellos lo que quieras.
- **AI Health Skills:** tú eliges qué parte de tus datos se analiza, con qué modelo y con qué objetivo. Definiremos las skills junto con la comunidad.
- **En cualquier dispositivo:** diseño adaptable y PWA, y más adelante aplicaciones móviles.
- **Plugins y temas:** para que funcione y se vea como tú quieras.

Empiezo por el registro manual y los paneles, porque sin una buena base lo demás no tiene sentido. Después vendrán la sincronización automática y la IA.

### La plataforma es tuya

Si te interesa la automatización IoT, probablemente conozcas Home Assistant. Gran parte de la visión y el nombre se inspiran en él (los dos proyectos no están afiliados). Por eso, desde el primer día, Body Assistant se diseñará para ser tuyo. La personalización es una de mis máximas prioridades.

### ¿Y qué pasa con mis datos y la IA?

Tus datos se quedan contigo. Si eliges un modelo de IA en la nube, recibirá solo lo que tú decidas enviar, y es posible que su proveedor te cobre aparte. Si no quieres que nada salga de tu equipo, el objetivo es que también puedas usar un modelo local.

## AI First

Usaré IA y un enfoque SDD (Spec-Driven Development) para construir la plataforma. Todo lo que hagamos en ella quedará descrito en archivos de contexto. Así, en cualquier momento, cualquier agente de IA sabrá qué está pasando, cuáles son los objetivos y las reglas, y qué herramientas y arquitectura están aprobadas.

La idea se me ocurrió ya en mayo de 2026, pero 2027 parece el año adecuado para un proyecto así.

## Comunidad

Si te gusta esta visión, me encantaría que se formara de manera natural una comunidad a su alrededor, con gente que ayude de todas las formas posibles: desde programación y diseño hasta médicos que quieran preparar AI Skills en su especialidad.

Si te interesa, escríbeme como te resulte más cómodo. ¡Hablemos!

## Cómo se sostendrá el proyecto

Para que el proyecto salga adelante, necesito estar seguro de que tendré tiempo para desarrollarlo, mantenerlo y organizarlo. Al principio, todo depende directamente de cuánto tiempo y recursos tenga.

Ya tengo un MVP que funciona como parte de mi sitio personal, [openfatso.com](https://openfatso.com). A partir del 1 de enero de 2027 abriré allí mis datos de salud, y lo usaré para rendir cuentas ante ustedes mientras intento «arreglar» mi salud y mi cuerpo.

Supongo que el proyecto necesitará bastantes recursos, desde suscripciones de IA hasta servidores para probar las builds. Por ahora los cubriré yo mismo, con mi propio dinero. Si se acerca a lo que tengo en la cabeza, pensaré en una forma de financiarlo.

Y si quieres apoyarme desde ya, escríbeme a [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Licencia

El núcleo de Body Assistant se distribuye bajo la licencia [AGPL-3.0](../../LICENSE). Puedes usarlo, modificarlo y compartirlo. Si ofreces una versión modificada a otras personas, incluso como servicio alojado, debes compartir tus cambios bajo la misma licencia.

Los módulos oficiales que tienen su propio repositorio pueden usar Apache-2.0. Cada repositorio tiene su propio archivo de licencia.

<!-- Translated from the English README of 2026-12-28 -->

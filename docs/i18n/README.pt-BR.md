# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · **Português (Brasil)** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Esta tradução foi feita com IA a partir da [versão em inglês](../../README.md) e ainda não foi revisada por um falante nativo. [Correções são bem-vindas](../../CONTRIBUTING.md).*

**Seu corpo. Seus dados. Um só lugar. Privacidade em primeiro lugar.**

Uma plataforma de código aberto para acompanhar a sua saúde, que é sua e roda onde você decidir.

> [!NOTE]
> O projeto está em um estágio inicial. Esta página descreve a ideia e a direção. Ainda não há uma versão para instalar.

## Por que estou criando isto

A vida hoje é corrida e exigente, em um mundo cheio de marketing, e milhões de pessoas descuidam da saúde e não cuidam do corpo e da mente. Muitas vezes é porque cuidar deles exige ainda mais esforço (pelo menos na nossa cabeça), e não só físico, mas mental também.

O marketing de saúde e bem-estar faz tudo parecer fácil com os produtos deles e difícil sem eles, e a gente acredita. A verdade é que, com algumas pequenas mudanças nos hábitos e a ferramenta certa (um conselheiro), podemos ser muitas vezes mais saudáveis sem entrar em mais uma “assinatura”.

Em 2027, com o avanço dos modelos de IA, está virando quase brincadeira de criança cada um ter seu próprio treinador, nutricionista e conselheiro personalizados.

Para mim, o problema é que não somos donos dos nossos dados de saúde. Eles ficam com os wearables e dispositivos inteligentes que os registram. Existem centenas de aplicativos de peso, jejum, alimentação e treino. Está tudo espalhado e, hoje, é difícil juntar tudo em 1 só lugar.

Essa é a minha motivação para começar este projeto, e para fazê-lo com código aberto. Vou tentar construir algo útil que ajude pelo menos 1 pessoa (eu). Se mais alguém se identificar e der uma chance a ele, vou ficar feliz. De qualquer forma, vou me dedicar muito a planejar, projetar e testar o Body Assistant direito.

\- Angel

## A visão

Quero que o Body Assistant seja fácil de instalar em qualquer computador ou hospedagem, e que começar a usar e dar os primeiros passos seja superfácil. Também quero adaptadores para o maior número possível de wearables e dispositivos inteligentes de monitoramento da saúde, sincronizando seus dados automaticamente. Vamos começar com alguns e adicionar outros com a ajuda da comunidade.

Quando os dados estão estruturados e em um só lugar, abre-se uma ótima oportunidade para painéis personalizados e AI Insights. Eles poderiam ajudar você a se preparar para a conversa com seu médico: com que tipo de médico falar e quais exames discutir. Eles também poderiam preparar um documento com todos os dados de saúde de que aquele médico específico precisa.

O Body Assistant não vai substituir seu médico. O objetivo é que você chegue preparado.

## O que ele vai fazer

- **Registro manual:** de altura e marcadores sanguíneos a humor. Os dados serão padronizados, mas você vai poder criar seus próprios itens para acompanhar.
- **Hábitos e medições:** peso, medidas corporais, hábitos e qualquer outra coisa que importe para você.
- **Painéis:** estatísticas de todos os seus dados disponíveis, que mostram como está o seu corpo. São como as dos aplicativos de saúde que você conhece, mas organizadas do jeito que você quiser.
- **Sincronização automática:** adaptadores que puxam seus dados de diferentes sistemas e os armazenam localmente, com você. A partir daí, você faz o que quiser com eles.
- **AI Health Skills:** você escolhe qual parte dos seus dados é analisada, por qual modelo e com qual objetivo. Vamos definir as skills junto com a comunidade, para que ajudem com os objetivos que são importantes para você no momento.
- **Em todos os dispositivos:** design responsivo, PWA no navegador e aplicativos móveis nativos. Isso é prioridade máxima: seus dados e a plataforma devem estar disponíveis em qualquer dispositivo.
- **Addons e temas:** para funcionar e ter a aparência que você quiser.

Estou começando pelo registro manual e pela sincronização automática, com a mesma prioridade. Sem uma boa base o resto não faz sentido. Depois vêm os painéis e a IA.

### Adaptadores e Addons

Vai haver 2 formas de estender a plataforma: os Ingest Adapters trazem seus dados para dentro, e os Addons adicionam recursos extras.

#### Ingest Adapters

Esse tipo de adaptador vai nos permitir aproveitar projetos OSS que já existem. Em volta de cada um deles, vamos construir um módulo autocontido e fácil de fazer deploy, que conversa com o CORE. Assim, você não vai precisar manter essa integração por conta própria. Meu objetivo é que a gente mantenha adaptadores oficiais para projetos OSS populares que são desenvolvidos ativamente e podem ser “empacotados”. Assim, os dados e o fluxo de ingestão podem atender às necessidades que o sistema define.

Aqui também, o objetivo é que tudo seja AI Config First e que os adaptadores sejam fáceis de adicionar ao deploy principal.

Cada um dos projetos de exemplo abaixo tem seus próprios requisitos e particularidades. Acho que podemos unificá-los e empacotá-los, para que fiquem disponíveis como módulos fáceis de configurar.

Exemplos de projetos para integrar:

- [Open Health Sync](https://github.com/soma-intelligence/open-health-sync)
- [Nightscout](https://github.com/nightscout/cgm-remote-monitor)
- [Open Wearables](https://github.com/the-momentum/open-wearables)
- [python-garminconnect](https://github.com/cyberjunky/python-garminconnect)

Esses projetos são independentes e não são afiliados ao Body Assistant.

#### Addons

O projeto terá uma API documentada, que segue o SemVer e todas as práticas modernas de acesso a APIs. Mesmo assim, não vou tentar encaixar tudo no CORE. O CORE deve servir às pessoas e dar a elas tudo o que precisam para a saúde e o corpo. Alguns dos recursos que não são críticos para isso talvez sejam construídos como módulos externos.

Aqui também a ideia é AI First config & deploy. Também vai haver runbooks e manuais se você quiser fazer na mão. Ainda temos que traçar os limites entre os diferentes módulos.

### Aplicativos

Os aplicativos e a integração com wearables também são um objetivo principal do projeto. Todos os dados coletados de muitas plataformas devem voltar a estar disponíveis para você, no formato mais conveniente e em todos os dispositivos.

Os aplicativos devem ajudar no registro manual, com telas práticas e lembretes. Também devem mostrar todas as informações disponíveis de forma visual e acessível.

Aqui também vai haver um alto nível de personalização. Mas os aplicativos móveis muito provavelmente terão que ser nativos, e não baseados em PWA, para poder usar todos os recursos de cada sistema.

Os aplicativos e o acesso às suas informações terão suporte oficial do projeto. Isso não impede ninguém de criar e oferecer a própria versão, que funcione com a API e suas proteções. Assim, sempre há espaço para um aplicativo melhor.

Nas primeiras versões, o objetivo dos aplicativos vai ser oferecer uma interface prática para você registrar à mão o que for importante naquele momento. Quando tivermos uma base e uma arquitetura estáveis, vou passar a trabalhar na visualização dos dados e a dar os retoques nos próprios aplicativos.

### A plataforma é sua

Se você curte automação com IoT, provavelmente conhece o Home Assistant. Grande parte da visão e o nome são inspirados nele (os dois projetos não são afiliados). Por isso, desde o primeiro dia, o sistema e sua infraestrutura serão projetados com a ideia de que a plataforma é sua. Ela deve funcionar e ter a aparência que você quiser. Personalizar a aparência é uma das maiores prioridades para mim.

### E os meus dados e a IA?

Seus dados ficam com você. Se você escolher um modelo de IA na nuvem, ele vai receber só o que você decidir enviar. O provedor pode cobrar de você separadamente. Se você não quiser que nada saia da sua máquina, o objetivo é que você também possa usar um modelo local.

## Comunidade

Se você gosta desta visão, eu ficaria feliz em ver uma comunidade se formar naturalmente em torno dela, com pessoas ajudando de todas as formas: de programação e design a médicos que preparariam AI Skills personalizadas em suas áreas.

Se você tiver interesse, escreva para mim da forma que preferir. Vamos conversar!

## AI First

Vou usar IA e uma abordagem SDD (Spec-Driven Development) para construir a plataforma. Tudo o que fizermos nela será descrito em arquivos de contexto. Assim, a qualquer momento, qualquer agente de IA vai saber o que está acontecendo, quais são os objetivos e as regras, e quais ferramentas e arquitetura estão aprovadas.

A ideia me veio ainda em maio de 2026, mas 2027 parece o ano certo para um projeto como este.

## Como o projeto vai se sustentar

Para o projeto dar certo, preciso ter certeza de que terei tempo para desenvolvê-lo, mantê-lo e organizá-lo. No começo, tudo depende diretamente de quanto tempo e quantos recursos eu tenho.

Já tenho um MVP funcionando como parte do meu site pessoal, [openfatso.com](https://openfatso.com). A partir de 1º de janeiro de 2027, vou abrir meus dados de saúde lá. É assim que vou prestar contas a vocês enquanto tento “consertar” minha saúde e meu corpo.

Imagino que o projeto vá precisar de bastantes recursos, de assinaturas de IA a servidores para testar builds. Por enquanto, vou cobrir tudo sozinho, com meu próprio dinheiro. Se o projeto chegar perto do que está na minha cabeça, vou pensar em uma forma de financiá-lo.

E se você quiser me apoiar desde já, escreva para mim em [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Licença

O núcleo do Body Assistant é licenciado sob a [AGPL-3.0](../../LICENSE). Você pode usá-lo, modificá-lo e compartilhá-lo. Se você oferecer uma versão modificada a outras pessoas, inclusive como serviço hospedado, precisa compartilhar suas alterações sob a mesma licença.

Os módulos oficiais que ficam em repositórios próprios podem usar a Apache-2.0. Cada repositório tem seu próprio arquivo de licença.

<!-- Translated from the English README of 2026-12-29 -->

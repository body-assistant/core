# Body Assistant

[English](../../README.md) · [Български](README.bg.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · [हिन्दी](README.hi.md) · [العربية](README.ar.md) · **Português (Brasil)** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Русский](README.ru.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

*Esta tradução foi feita com IA a partir da [versão em inglês](../../README.md) e ainda não foi revisada por um falante nativo. [Correções são bem-vindas](../../CONTRIBUTING.md).*

**Seu corpo. Seus dados. Um só lugar.**

Um painel de saúde de código aberto que é seu e roda onde você decidir.

> [!NOTE]
> O projeto está em um estágio bem inicial. Esta página descreve a ideia e a direção. Ainda não há uma versão para instalar.

## Por que estou criando isto

A vida hoje é corrida e exigente, e milhões de pessoas descuidam da saúde e não cuidam do corpo e da mente. Muitas vezes é porque cuidar deles exige ainda mais esforço (pelo menos na nossa cabeça), e não só físico, mas mental também.

O marketing de saúde e bem-estar faz tudo parecer fácil, e a gente acredita. A verdade é que, com algumas pequenas mudanças nos hábitos e a ferramenta certa, podemos ser muitas vezes mais saudáveis sem entrar em mais uma “assinatura”.

Em 2027, com o avanço dos modelos de IA, está virando quase brincadeira de criança cada um ter seu próprio treinador, nutricionista e conselheiro personalizado.

O problema que eu vejo é que você não é realmente dono dos seus dados de saúde. Eles ficam com os wearables e dispositivos inteligentes que os registram. Existem centenas de aplicativos de peso, jejum, alimentação e treino, está tudo espalhado e, hoje, é difícil juntar tudo em 1 só lugar.

Essa é a minha motivação para começar este projeto, e para fazê-lo com código aberto. Vou tentar construir algo útil que ajude pelo menos 1 pessoa (eu). Se mais alguém se identificar e der uma chance a ele, vou ficar feliz. De qualquer forma, vou me dedicar muito a projetar, desenvolver e testar o Body Assistant direito.

\- Angel

## A visão

Quero que o Body Assistant seja fácil de instalar em qualquer computador ou hospedagem, e que começar a usar seja superfácil. Também quero adaptadores para o maior número possível de wearables e dispositivos inteligentes de monitoramento da saúde, sincronizando seus dados automaticamente. Vamos começar com alguns e adicionar outros com a ajuda da comunidade.

Quando os dados estão estruturados e em um só lugar, abre-se uma ótima oportunidade para painéis personalizados e AI Insights. Eles poderiam ajudar você a se preparar para a conversa com seu médico: o que perguntar, quais exames discutir e um documento com tudo o que ele precisa dos seus dados de saúde.

O Body Assistant não vai substituir seu médico. O objetivo é que você chegue preparado.

## O que ele vai fazer

- **Registro manual:** de altura e marcadores sanguíneos a humor. Os dados serão padronizados, mas você vai poder criar seus próprios itens para acompanhar.
- **Hábitos e medições:** peso, medidas corporais, hábitos e qualquer outra coisa que importe para você.
- **Painéis:** estatísticas como as dos aplicativos de saúde que você conhece, que mostram como está o seu corpo, mas organizadas do jeito que você quiser.
- **Sincronização automática:** adaptadores que puxam seus dados de diferentes sistemas e os armazenam localmente, com você. A partir daí, você faz o que quiser com eles.
- **AI Health Skills:** você escolhe qual parte dos seus dados é analisada, por qual modelo e com qual objetivo. Vamos definir as skills junto com a comunidade.
- **Em todos os dispositivos:** design responsivo e PWA, com aplicativos móveis mais adiante.
- **Plugins e temas:** para funcionar e ter a aparência que você quiser.

Estou começando pelo registro manual e pelos painéis, porque sem uma boa base o resto não faz sentido. Depois vêm a sincronização automática e a IA.

### A plataforma é sua

Se você curte automação com IoT, provavelmente conhece o Home Assistant. Grande parte da visão e o nome são inspirados nele (os dois projetos não são afiliados). Por isso, desde o primeiro dia, o Body Assistant será projetado para ser seu. Personalização é uma das maiores prioridades para mim.

### E os meus dados e a IA?

Seus dados ficam com você. Se você escolher um modelo de IA na nuvem, ele vai receber só o que você decidir enviar, e o provedor pode cobrar de você separadamente. Se você não quiser que nada saia da sua máquina, o objetivo é que você também possa usar um modelo local.

## AI First

Vou usar IA e uma abordagem SDD (Spec-Driven Development) para construir a plataforma. Tudo o que fizermos nela será descrito em arquivos de contexto. Assim, a qualquer momento, qualquer agente de IA vai saber o que está acontecendo, quais são os objetivos e as regras, e quais ferramentas e arquitetura estão aprovadas.

A ideia me veio ainda em maio de 2026, mas 2027 parece o ano certo para um projeto como este.

## Comunidade

Se você gosta desta visão, eu ficaria feliz em ver uma comunidade se formar naturalmente em torno dela, com pessoas ajudando de todas as formas: de programação e design a médicos que preparariam AI Skills em suas áreas.

Se você tiver interesse, escreva para mim da forma que preferir. Vamos conversar!

## Como o projeto vai se sustentar

Para o projeto dar certo, preciso ter certeza de que terei tempo para desenvolvê-lo, mantê-lo e organizá-lo. No começo, tudo depende diretamente de quanto tempo e quantos recursos eu tenho.

Já tenho um MVP funcionando como parte do meu site pessoal, [openfatso.com](https://openfatso.com). A partir de 1º de janeiro de 2027, vou abrir meus dados de saúde lá e usar isso para prestar contas a vocês enquanto tento “consertar” minha saúde e meu corpo.

Imagino que o projeto vá precisar de bastantes recursos, de assinaturas de IA a servidores para testar builds. Por enquanto, vou cobrir tudo sozinho, com meu próprio dinheiro. Se ele chegar perto do que está na minha cabeça, vou pensar em uma forma de financiá-lo.

E se você quiser me apoiar desde já, escreva para mim em [angel@body-assistant.io](mailto:angel@body-assistant.io).

## Licença

O núcleo do Body Assistant é licenciado sob a [AGPL-3.0](../../LICENSE). Você pode usá-lo, modificá-lo e compartilhá-lo. Se você oferecer uma versão modificada a outras pessoas, inclusive como serviço hospedado, precisa compartilhar suas alterações sob a mesma licença.

Os módulos oficiais que ficam em repositórios próprios podem usar a Apache-2.0. Cada repositório tem seu próprio arquivo de licença.

<!-- Translated from the English README of 2026-12-28 -->

# FanMatch — Modelagem de entidades e regras de acesso

Aplicativo de relacionamento para pessoas que torcem pelo mesmo time de futebol.
Construído em plataforma no-code e documentado aqui como estudo de produto e
modelagem de dados.

[English](README-en.md)

> **As capturas usam dados fictícios.** Perfis, nomes e fotos foram substituídos
> por placeholders. Nenhum dado real de usuário é publicado neste repositório.

[![Status](https://img.shields.io/badge/status-portfolio%20case%20study-6B7280)](#escopo-e-limitações)
[![Focus](https://img.shields.io/badge/focus-entity%20modelling%20%7C%20access%20rules-15803D)](#o-que-este-projeto-demonstra)
[![Platform](https://img.shields.io/badge/platform-no--code%20Adalo-B42318)](#como-foi-construído)
[![Data model](https://img.shields.io/badge/data%20model-8%20entities%20%7C%209%20rules-0F766E)](#modelo-de-dados)

## A hipótese

Aplicativos de relacionamento filtram por distância, idade e interesses. Nenhum
filtra pelo sinal que estrutura a vida social no Brasil: qual time você apoia.

O FanMatch testa se a identidade clubística é um sinal de afinidade forte o
bastante para sustentar sozinha uma experiência de match — e se o usuário quer
esse filtro, ou só quer saber que a outra pessoa entende de futebol.

<p align="center">
  <img src="screenshots/01.png" alt="Tela de boas-vindas do FanMatch" width="23%">
  <img src="screenshots/02.png" alt="Tela de login com e-mail e acesso pelo Google" width="23%">
  <img src="screenshots/03.png" alt="Perfil de descoberta com os botões Fora do gol e Golaço" width="23%">
  <img src="screenshots/07.png" alt="Seleção de time no onboarding" width="23%">
</p>
<p align="center"><sub>Entrada no aplicativo, autenticação, descoberta e escolha de clube</sub></p>

## O que o aplicativo faz

- **Onboarding em sete etapas** — conta, idade, time, gênero, interesse, objetivo de relacionamento, fotos e perfil de hábitos, todos obrigatórios antes de liberar o feed
- **Escolha de escopo de descoberta** — o usuário decide se quer aparecer só para quem torce pelo mesmo time ou também para pessoas de outros times
- **Descoberta por clube** — dentro do escopo de mesmo time, o conjunto de candidatos é limitado àquele clube
- **"Golaço"** — curtida unidirecional em um perfil
- **Match recíproco** — duas curtidas cruzadas criam um match e abrem o modal de match
- **Chat bloqueado sem match** — uma conversa não existe sem match; o modal de nova mensagem lista apenas matchs e informa "Selecione um de seus matchs para iniciar a conversa"
- **Tela de Matchs** — agrupa Golaços recebidos, Matchs e Conversas com contagem, deixando o próprio funil visível para o usuário
- **Feed social** — timeline, seguindo, curtidas e salvos, cada post ligado a um clube
- **Estado vazio** — quando o conjunto de candidatos se esgota, o app diz isso explicitamente em vez de mostrar tela em branco

## Modelo de dados

O aplicativo é, estruturalmente, um grafo de pessoas, afinidades e permissões.

```mermaid
erDiagram
    CLUB ||--o{ USER : "torcido por"
    USER ||--o{ PHOTO : "possui"
    USER ||--o{ POST : "publica"
    CLUB ||--o{ POST : "contextualiza"
    USER ||--o{ LIKE : "envia"
    LIKE }o--|| MATCH : "cria quando recíproco"
    MATCH ||--|| CONVERSATION : "desbloqueia"
    CONVERSATION ||--o{ MESSAGE : "contém"
```

Entidades e campos completos: [`docs/data-model.md`](docs/data-model.md)
Lógica equivalente em código, como ilustração: [`docs/equivalent-logic.md`](docs/equivalent-logic.md)

<p align="center">
  <img src="fluxo_geral/all_screens.png" alt="Mapa de navegação com todas as telas do aplicativo" width="32%">
  <img src="fluxo_geral/screens_1.png" alt="Detalhe do fluxo de onboarding" width="32%">
  <img src="fluxo_geral/screens_2.png" alt="Detalhe do fluxo de descoberta e match" width="32%">
</p>
<p align="center"><sub>Grafo completo de telas e detalhes dos dois fluxos principais</sub></p>

## Regras de negócio

| Regra | Onde aparece | Efeito no dado |
| --- | --- | --- |
| Escopo de descoberta é escolha do usuário | Onboarding e configurações | `discovery_scope` = `same_club` ou `all_clubs`; muda quem entra em cada conjunto |
| Candidatos filtrados por clube | Feed de descoberta | No escopo `same_club`, só entram perfis com o mesmo `club_id` |
| Curtida é unidirecional | Botão "Golaço!" | Cria um registro em `LIKE` |
| Match exige reciprocidade | Modal "Deu Match!" | Dois likes cruzados criam um `MATCH` |
| Chat bloqueado sem match | Modal de nova mensagem | `CONVERSATION` só existe a partir de um `MATCH`; o modal lista apenas matchs |
| Conjunto esgotado | Tela vazia | Fim do conjunto de candidatos, comunicado |
| Onboarding obrigatório | 7 telas sequenciais | Perfil completo antes do feed |

O escopo e o bloqueio de chat são decisões separadas de propósito. O escopo
decide **quem você vê**; o match decide **com quem você fala**. Juntar as duas
permitiria que mudar o escopo abrisse uma conversa sem ninguém perceber.

## Telas

Mais de vinte telas, em quatro grupos:

- **Onboarding** — boas-vindas, login, inscrição, idade, time, gênero, interesse, objetivo de relacionamento, fotos e perfil final
- **Descoberta e match** — visualização de perfil, ação de curtir, modal de match, conjunto esgotado
- **Social** — feed inicial, clubes, explorar, navegar por membros
- **Conta** — matchs, chat, perfil, editar perfil, configurações, localização, pagamentos e exclusão de conta

<p align="center">
  <img src="cadastro/01.png" alt="Etapa de inscrição: e-mail, senha e data de nascimento" width="19%">
  <img src="cadastro/02.png" alt="Etapa de idade no onboarding" width="19%">
  <img src="cadastro/03.png" alt="Etapa de seleção de time no onboarding" width="19%">
  <img src="cadastro/04.png" alt="Etapa de gênero no onboarding" width="19%">
  <img src="cadastro/05.png" alt="Etapa de objetivo de relacionamento no onboarding" width="19%">
</p>
<p align="center"><sub>Sequência de onboarding obrigatória antes de liberar o feed</sub></p>

## Como foi construído

Construído no **Adalo**, uma plataforma no-code. Não há código-fonte autoral
neste projeto. O trabalho documentado aqui é design de produto e modelagem de
entidades:

- arquitetura de navegação no grafo de telas
- design das coleções e relacionamentos entre usuários, clubes, curtidas, matches, conversas e posts
- regras de acesso decidindo o que cada estado permite: escopo de descoberta por usuário, chat apenas depois do match
- design de formulários e sequenciamento de campos obrigatórios no onboarding

O aplicativo compila através da plataforma. Nenhum código foi escrito, exportado
ou é distribuído aqui.

<p align="center">
  <img src="screenshots/04.png" alt="Tela de perfil público com hábitos e preferências" width="19%">
  <img src="screenshots/10.png" alt="Tela de Matchs com Golaços, Matchs e Conversas" width="19%">
  <img src="screenshots/17.png" alt="Modal de nova mensagem listando apenas matchs" width="19%">
  <img src="screenshots/20.png" alt="Feed social com abas Timeline, Seguindo, Likes e Salvos" width="19%">
  <img src="screenshots/21.png" alt="Tela de configurações da conta" width="19%">
</p>
<p align="center"><sub>Aplicação das regras na interface: perfil, funil de matchs, chat restrito e feed</sub></p>

## Escopo e limitações

- **Implementação no-code.** Sem código versionado, sem testes automatizados, sem pipeline.
- **Não mantido.** Arquivado como registro de aprendizado.
- **Nenhuma alegação de escala.** Rodou como protótipo, não como serviço em produção.
- **Lógica de match é uma igualdade simples por clube.** Sem ranking, pontuação ou modelo de recomendação.
- **Sem bloqueio ou denúncia.** O modelo não consegue expressar "nunca mais me mostre esta pessoa".
- **Sem camada de moderação.** Um produto social sem moderação é incompleto por definição.
- **Sem trabalho de privacidade ou conformidade.** Sem fluxo de consentimento, sem política de retenção, sem auditoria de exclusão.
- **Dependência de plataforma.** O app depende inteiramente do runtime, dos limites de plano e do preço do Adalo.

## O que este projeto demonstra

Modelagem de entidades com cardinalidades e regras de acesso, design de funil
incluindo estados terminais, e pensamento de produto em um domínio com estrutura
de grafo real — as mesmas habilidades usadas em modelagem de dados e design de
contratos.

Não demonstra engenharia, escala, operação ou governança.

## Autor

Bruno P. Brito

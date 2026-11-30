# FanMatch

Aplicativo de relacionamento para pessoas que torcem pelo mesmo time de futebol.
Construído em plataforma no-code e documentado aqui como estudo de produto e
modelagem de dados.

[English](README.md)

> **As capturas usam dados fictícios.** Todos os perfis, fotos e nomes deste
> repositório são placeholders e dados reais foram censurados.

## A hipótese

Aplicativos de relacionamento filtram por distância, idade e interesses. Nenhum
filtra pelo sinal que estrutura a vida social no Brasil: qual time você apoia.

O FanMatch testa se a identidade clubística é um sinal de afinidade forte o
bastante para sustentar sozinha uma experiência de match — e se o usuário quer
esse filtro, ou só quer saber que a outra pessoa entende de futebol.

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
contratos. Não demonstra engenharia, escala ou governança.

## Autor

Bruno P. Brito

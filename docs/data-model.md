# Modelo de dados

Design das coleções do FanMatch, construído em plataforma no-code. Documenta a
estrutura das entidades, os tipos de campo e as regras que governam cada
relacionamento.

> Nenhum dado real de usuário está incluído. Os valores de exemplo são placeholders.

## Visão geral das entidades

| Entidade | Finalidade | Relacionamento principal |
| --- | --- | --- |
| `CLUB` | Clube de futebol usado como filtro de afinidade | Um clube tem muitos usuários |
| `USER` | Perfil, preferências e escopo de descoberta | Pertence a um clube |
| `PHOTO` | Imagens de perfil, ordenadas por posição | Pertence a um usuário |
| `LIKE` | Interesse unidirecional enviado a outro usuário | Enviado de um usuário para outro |
| `MATCH` | Conexão recíproca entre dois usuários | Criada a partir de dois likes cruzados |
| `CONVERSATION` | Conversa desbloqueada por um match | Uma por match |
| `MESSAGE` | Mensagem individual dentro de uma conversa | Pertence a uma conversa |
| `POST` | Conteúdo do feed ligado a um clube | Publicado por um usuário, contextualizado por um clube |

## USER

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `email` | String | Único, usado no login |
| `full_name` | String | Exibido no perfil |
| `birth_date` | Date | Idade calculada, nunca armazenada como texto |
| `gender` | Enum | Coletado no onboarding |
| `club_id` | UUID | Chave estrangeira para `CLUB` |
| `discovery_scope` | Enum | `same_club` ou `all_clubs` — define visibilidade e conjunto de candidatos |
| `relationship_goal` | Enum | Coletado no onboarding |
| `drinks` | Enum | Perfil de hábitos |
| `smokes` | Enum | Perfil de hábitos |
| `works_out` | Enum | Perfil de hábitos |
| `has_pets` | Enum | Perfil de hábitos |
| `state` | String | Localização, selecionada em lista suspensa |
| `city` | String | Localização, dependente do estado |
| `bio` | Texto | Descrição livre |

`discovery_scope` é o campo que torna o produto configurável em vez de rígido.
É uma preferência por usuário, não uma configuração global: um usuário pode se
restringir ao próprio clube enquanto outro abre o conjunto, e o filtro continua
sendo avaliado de cada lado.

## CLUB

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `name` | String | Nome de exibição do clube |
| `badge_url` | String | Referência da imagem do escudo |

## PHOTO

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `user_id` | UUID | Chave estrangeira para `USER` |
| `url` | String | Referência da imagem |
| `position` | Inteiro | De 1 a 4, controla a ordem da galeria |

## LIKE

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `sender_id` | UUID | Chave estrangeira para `USER` |
| `receiver_id` | UUID | Chave estrangeira para `USER` |
| `created_at` | DateTime | Usado para ordenação e regras de expiração |

O like é unidirecional por definição. Ele não carrega estado próprio: se virou
match é derivado, não armazenado aqui.

## MATCH

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `user_a_id` | UUID | Chave estrangeira para `USER` |
| `user_b_id` | UUID | Chave estrangeira para `USER` |
| `club_id` | UUID | Clube que aproximou o par, quando aplicável |
| `matched_at` | DateTime | Data de criação |

Criado apenas quando existem dois likes cruzados entre o mesmo par. O `club_id` é
mantido para analisar quais clubes geram mais matches, e aceita nulo porque um
match também pode acontecer entre clubes diferentes quando os dois usuários
escolheram `all_clubs`.

## CONVERSATION

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `match_id` | UUID | Chave estrangeira para `MATCH`, único |
| `last_message_at` | DateTime | Usado para ordenar a lista de conversas |

A restrição de unicidade em `match_id` é a expressão técnica da regra "chat só
depois do match". Ela torna uma conversa sem match impossível na camada de
dados, não apenas na interface.

## MESSAGE

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `conversation_id` | UUID | Chave estrangeira para `CONVERSATION` |
| `sender_id` | UUID | Chave estrangeira para `USER` |
| `body` | Texto | Conteúdo da mensagem |
| `sent_at` | DateTime | Data de envio |

## POST

| Campo | Tipo | Observação |
| --- | --- | --- |
| `id` | UUID | Chave primária |
| `author_id` | UUID | Chave estrangeira para `USER` |
| `club_id` | UUID | Chave estrangeira para `CLUB` |
| `body` | Texto | Conteúdo do post |
| `created_at` | DateTime | Data de criação |

## Estados derivados

Estes são calculados, não armazenados:

| Estado | Derivado de |
| --- | --- |
| Conjunto de candidatos | Usuários no escopo: mesmo `club_id` quando o visualizador escolheu `same_club`, qualquer clube quando `all_clubs`; sempre excluindo a si mesmo e os já curtidos |
| Existência de match | Dois registros em `LIKE` em direções opostas entre o mesmo par |
| Permissão de mensagem | É necessário existir um `MATCH` entre remetente e destinatário |
| Contagens da tela de Matchs | Golaços recebidos, matchs e conversas, contados por usuário |
| Abas do feed | Posts filtrados por autor seguido, curtidas ou salvos |

## Resumo das regras

1. Um usuário pertence a exatamente um clube.
2. Um usuário escolhe um escopo de descoberta: só o mesmo clube ou aberto a outros clubes.
3. Um like é sempre unidirecional.
4. Um match exige dois likes cruzados.
5. Uma conversa exige um match, garantido por restrição de unicidade.
6. Uma mensagem sempre pertence a uma conversa, nunca diretamente a um par de usuários.
7. Mudar o escopo de descoberta nunca cria nem destrói uma conversa.
8. Um post está sempre ligado a um clube.
9. O conjunto de candidatos termina quando o escopo aplicável se esgota.

## Limitações conhecidas

- Não existe entidade de bloqueio ou denúncia, então o modelo não consegue
  expressar "não me mostre esta pessoa novamente" — a peça mais importante que
  falta num produto de relacionamento real.
- Não há exclusão lógica, então remover um usuário em cascata apaga likes,
  matches e mensagens.
- Não existe entidade de moderação, então conteúdo denunciado não tem onde ficar.
- Não há trilha de auditoria para consentimento, mudanças de escopo ou exclusão
  de dados.
- `discovery_scope` é binário, sem distinção entre "aberto a todos os clubes" e
  "aberto, mas com preferência pelo meu clube", que é a próxima iteração óbvia
  do produto.
- Os campos de hábitos são enums de valor único, o que exclui compostos como
  "casual, mas aberto a algo sério".

São lacunas honestas de um protótipo, documentadas para que a próxima versão não
as herde em silêncio.

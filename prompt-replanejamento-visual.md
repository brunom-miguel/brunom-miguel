# PROMPT DE REPLANEJAMENTO — Refatoração visual (design system) + home + sessão de treino

> Cole tudo abaixo desta linha na sessão/skill de planejamento. O texto é autossuficiente: não depende de nenhum link.

---

## 0. Missão

Você é a skill de planejamento deste projeto. Já existe um planejamento da nova versão do app (autenticação, papéis, backend). **Esse planejamento não considerava uma refatoração visual.** Este documento traz essa refatoração: um novo design system (cores, tipografia, componentes), a estrutura das páginas principais (home do aluno e sessão de treino) e as regras de comportamento associadas.

Sua tarefa é **revisar o planejamento existente à luz deste documento e produzir um planejamento atualizado**. Não implemente código. Não invente integração. Siga a seção 2 (como proceder) e a seção 3 (alerta de backend).

### Legenda de status usada neste documento

- **[DECIDIDO]** — o dono do produto já confirmou.
- **[PROPOSTA]** — veio de um protótipo e de sugestões. Não foi confirmado. Trate como candidato a decisão, não como requisito.
- **[CONFIRMAR]** — depende de uma decisão de produto ou de verificação no backend. Devolva como pergunta ou risco.

Apenas estas coisas são **[DECIDIDO]**:

1. Haverá uma refatoração visual do app, e ela entra no planejamento.
2. As duas paletas a especificar são **Brasa** (nova direção) e **Lima** (a atual, com funções de cor adicionadas).
3. A estrutura da home do protótipo faz sentido e é bem-vinda.
4. O app passa a ser de **uma academia específica**, com quatro papéis (super admin, admin, personal, aluno).
5. Na nova versão, **a parte de carga e recorde saiu do escopo** (por causa do backend). Veja as implicações na seção 8.

Todo o resto é [PROPOSTA] ou [CONFIRMAR].

---

## 1. Contexto técnico que você deve respeitar

### 1.1 Repositórios

- App: `lifestyle-treino-mobile` (Flutter, Android e iOS).
- Backend: `lifestyle-treino-backend` (existe, mas pode **não** ter os endpoints de que o app precisa. Veja a seção 3).
- Marca usada no protótipo: "Gainly Fit". O nome do pacote e do repositório é `lifestyle_treino`. Os nomes visíveis ao usuário são [CONFIRMAR].

### 1.2 Estado atual do app (lido no código)

- Offline-first com Drift/SQLite. UI somente em pt-BR e **somente tema escuro**.
- Arquitetura: Clean Architecture. Camadas `domain` → `application` (um caso de uso por classe, com um método `execute`) → `presentation` (MVVM: `*Page`, `*View`, `*ViewModel`). A camada `infra` implementa as interfaces do domínio. DI manual com `get_it`. Navegação com `go_router` (rotas aninhadas `/workouts/:workoutId/divisions/...`).
- Entidades atuais: `Workout` → `Division` → `Exercise` → `LoadRecord`. O `Exercise` **não** tem tipo de medida. O `LoadRecord` tem carga, séries e repetições agregadas, não por série.
- UI importa `package:material_ui/material_ui.dart` (o `package:flutter/material.dart` é rejeitado pelo analyzer). Uma pasta `presentation/<sub>/` **não pode** importar outra `presentation/<sub>/` (só `navigation/` e `shared/`), e isso é verificado por teste de arquitetura.
- Tema atual em `lib/core/theme/` (`app_colors.dart`, `accent_colors.dart`, `avatar_tone.dart`, `app_theme.dart`).
- Telas atuais: lista de treinos, detalhe do treino, formulário de treino, divisão (detalhe e formulário), exercício (detalhe e formulário) e formulário de registro de carga.
- Widgets compartilhados atuais: `primary_button`, `header`, `count_chip`, `form_label`, `seeded_text_field`, `swipe_actions`, `reorder_lift`, e as views de loading, erro, vazio e pai-não-encontrado.
- Convenções do `CLAUDE.md` que o plano deve manter: diagramas Excalidraw em `docs/diagrams/` (**não implementar código antes de o diagrama ser aprovado**), `make check` antes de concluir, testes com fakes, DI registrada por agregado, `schemaVersion` + migração a cada mudança de schema.

### 1.3 Glossário (evita ambiguidade, porque "treino" é usado para duas coisas)

| Termo neste documento | Significa | Equivale no código |
|---|---|---|
| **Ficha** | O plano de treino ativo do aluno (conjunto de divisões) | `Workout` |
| **Treino A/B/C** (card do carrossel) | Uma divisão da ficha | `Division` |
| **Exercício** | Item de uma divisão | `Exercise` |
| **Sessão** | Uma execução de uma divisão, do início ao fim | **Não existe hoje** (conceito novo) |
| **Série** | Uma repetição de bloco dentro de um exercício na sessão | **Não existe hoje** como entidade |

[CONFIRMAR] se "Sessão" e "Série" entram como entidades nesta versão (veja a seção 8) e como a "ficha ativa" do aluno é escolhida.

---

## 2. Como proceder (passo a passo)

1. **Localize e leia o planejamento atual** (documentos de plano, diagramas em `docs/diagrams/`, issues e `CLAUDE.md`). Se não encontrar, diga isso e peça o caminho em vez de supor.
2. **Inventarie** os itens do plano atual e classifique cada um em: *mantém*, *muda por causa do visual*, *novo*, *removido/adiado*, *bloqueado por backend*.
3. **Crie uma frente de trabalho própria de "Refatoração visual / design system"**, com fases, ordem, dependências e critérios de aceite (seção 12). Ela deve tocar o que já existe (tema, widgets compartilhados, telas atuais) **e** as funcionalidades novas, que já nascem no novo visual.
4. **Reconcilie** a navegação atual (listas aninhadas começando em `/workouts`) com a navegação nova (shell com barra inferior por papel e home em carrossel). Diga o que substitui o quê.
5. **Para cada tela nova ou refeita, liste o contrato de dados necessário** (seção 3) e marque o status de cada campo. Não pressuponha endpoint.
6. **Atualize ou proponha os diagramas** (Excalidraw, convenções do `CLAUDE.md`). Aguarde aprovação antes de qualquer implementação.
7. **Devolva o resultado** no formato da seção 14, com riscos, decisões em aberto e perguntas.

Não: escrever código, escolher bibliotecas sem justificar, assumir que um dado existe no backend, ou transformar [PROPOSTA] em requisito sem sinalizar.

---

## 3. ⚠️ ALERTA: backend e integração

O backend já existe, mas **talvez não tenha as APIs e endpoints** que estas telas precisariam. Regras para o planejamento:

1. **Não assuma nenhum endpoint, campo ou regra de servidor.** Se tiver acesso ao `lifestyle-treino-backend`, verifique o que existe e cite o arquivo ou rota. Se não tiver, marque **"não verificado"**.
2. Para cada dado que uma tela usa, classifique em uma destas origens:
   - **Local**: já existe no app ou no Drift.
   - **Derivado**: calculável a partir de dados locais (ex.: "próximo treino pelo ciclo").
   - **Backend (confirmado)**: o endpoint existe e foi verificado.
   - **Backend (não confirmado)**: seria necessário, mas não se sabe se existe.
3. Dados em *Backend (não confirmado)* entram no plano como **dependência/risco**, com uma **degradação proposta** (ex.: esconder o bloco, usar valor local, adiar o recurso). A tela deve ficar utilizável sem eles, sempre que possível.
4. O trabalho visual (tokens, tema, componentes, layout) **não depende do backend** e pode ser planejado e entregue antes. Separe isso explicitamente das entregas que dependem de dados.
5. Offline-first continua valendo: a sessão de treino em andamento precisa funcionar sem rede. Não presuma sincronização ou resolução de conflitos; sinalize como risco.
6. Itens que provavelmente exigem backend (todos **[CONFIRMAR]**): nome da academia, cor da marca da academia, papel/permissões do usuário, ficha ativa do aluno e suas divisões, dias planejados da semana, histórico de sessões concluídas (para o calendário e o ciclo), nota do personal por exercício, tipo de medida do exercício (carga, tempo, repetições), duração estimada, e qualquer dado de recordes.

---

## 4. Design system

### 4.1 Princípios [PROPOSTA]

1. **Cor tem função.** Hoje o verde-limão faz tudo. No novo sistema, cada cor tem um papel (ação, descanso, recorde/parcial, concluído, erro) e **não pode ser usada fora dele**.
2. **Uma ação primária por tela**, sempre na cor de ação, no rodapé ou no card principal.
3. **Dark only** (mantido). Tema claro está fora do escopo.
4. **Superfícies em camadas** (fundo → superfície → superfície elevada), separadas por uma borda fina, sem sombras pesadas.
5. **Números em destaque**: cronômetros, cargas e contagens usam a fonte condensada em tamanho grande.
6. **Alvo de toque mínimo de 44×44** em tudo que é interativo.
7. **Nunca só cor** para transmitir estado: sempre rótulo de texto e/ou ícone junto.

### 4.2 Dois conjuntos de cores a especificar: **Brasa** e **Lima**

**Brasa** é a nova direção (laranja quente para agir, azul-gelo para descanso). **Lima** é a continuidade do app atual, com as funções novas acrescentadas. O planejamento deve prever tokens **semânticos** de modo que trocar de paleta não exija mudar nenhum widget. Qual é a paleta padrão é [CONFIRMAR].

> **Atenção:** a paleta "Lima" mostrada no protótipo **não é idêntica** ao `AppColors` real. O protótipo usou fundo `#0B0B0C` e superfície elevada `#1E1E22`. O app real usa fundo `#000000` e `surfaceLight` `#232327`. **A coluna "Lima (atual)" abaixo usa os valores reais do app.** Os tokens marcados com ★ **não existem hoje** e são acréscimos.

#### Tabela de tokens

| Token (nome proposto) | Papel | **Brasa** | **Lima (atual)** | Hoje no código |
|---|---|---|---|---|
| `background` | fundo da tela | `#0E0B0A` | `#000000` | `AppColors.background` |
| `surface` | cards, barras, sheets base | `#181311` | `#141416` | `AppColors.surface` |
| `surfaceElevated` | cards internos, botões secundários, sheets | `#231B18` | `#232327` | `AppColors.surfaceLight` |
| `line` ★ | bordas finas de card, divisórias, trilhas | `#2E2420` | `#2A2A30` | (não existe) |
| `primary` | ação principal, item atual/ativo | `#FF6B35` | `#D4FF3A` | `AppColors.primary` |
| `onPrimary` | texto/ícone sobre `primary` | `#1A0C05` | `#0B0D06` | `AppColors.onPrimary` |
| `primaryTint` ★ | fundo de chip ativo (`primary` a **15%** sobre `surface`) | derivado | derivado | ≈ `primaryGlow` `#3B4A1A` |
| `primaryEdge` ★ | borda do card em destaque (`primary` a **40%**) | derivado | derivado | (não existe) |
| `textPrimary` | texto principal | `#FAF6F3` | `#FAFAFA` | `AppColors.textPrimary` |
| `textSecondary` | texto de apoio | `#A89B94` | `#9A9AA3` | `AppColors.textSecondary` |
| `rest` ★ | **somente descanso/recuperação** (cronômetro, anel) | `#4CC9F0` | `#5CC8FF` | (não existe) |
| `onRest` ★ | texto sobre `rest` | `#06202B` | `#041C29` | (não existe) |
| `success` ★ | **somente concluído** (série feita, dia feito, treino concluído) | `#5BD99A` | `#5BD99A` | (não existe) |
| `gold` ★ | **somente parcial e recorde** | `#FFC145` | `#FFC145` | (não existe) |
| `error` | erro e validação | proposta `#FF4D6D` (ver 4.4) | `#FF5A5F` | `AppColors.error` |

Derivações usadas no protótipo (valem para as duas paletas):

- Tint de chip = cor a **15%** de opacidade (alfa `0x26`) sobre a superfície. Vale para `primary`, `success`, `gold` e `rest`.
- Borda de destaque = `primary` a **40%** (alfa `0x66`).
- Segmento "em andamento" da barra de progresso = `primary` a **53%** (alfa `0x88`).
- Scrim de sheets = preto a **62%**.
- `iconBadge` atual (`#26262B`) e `primaryGlow` (`#3B4A1A`) devem ser reavaliados: o primeiro vira `surfaceElevated`; o segundo vira `primaryTint`. [CONFIRMAR] onde cada um é usado hoje.

#### Contrastes calculados (WCAG)

Todos os valores abaixo foram calculados, não estimados.

| Par | Brasa | Lima (atual) |
|---|---|---|
| `textPrimary` / `background` | 18,3 : 1 | 20,1 : 1 |
| `textSecondary` / `surface` | 6,8 : 1 | 6,6 : 1 |
| `textSecondary` / `surfaceElevated` | 6,3 : 1 | 5,6 : 1 |
| `primary` / `surface` (texto ou ícone) | 6,5 : 1 | 15,9 : 1 |
| `onPrimary` / `primary` (botão) | 6,7 : 1 | 16,9 : 1 |
| `primary` sobre `primaryTint` (chip) | **5,3 : 1** | 10,7 : 1 |
| `rest` / `surfaceElevated` | 8,8 : 1 | 8,3 : 1 |
| `onRest` / `rest` (botão) | 8,7 : 1 | 9,3 : 1 |
| `success` / `surface` | 10,4 : 1 | 10,4 : 1 |
| `gold` / `surface` | 11,4 : 1 | 11,4 : 1 |
| `error` / `surface` | 6,0 : 1 (com `#FF5A5F`) | 6,0 : 1 |
| `line` / `surface` | 1,2 : 1 | 1,3 : 1 |

O mais apertado é o chip `primary` da Brasa (5,3 : 1). Todo texto passa de 4,5 : 1.

### 4.3 Regras de uso de cor (obrigatórias) [PROPOSTA]

- `primary`: botão principal, item atual (série "Agora", exercício atual), dia de hoje no calendário, aba ativa, links de ação ("Ver todos", "Roteiro"), indicador ativo do carrossel, barra de progresso preenchida.
- `rest`: **exclusivamente** descanso. Anel e cronômetro de descanso, botão "Pular descanso", ações da notificação de descanso. Nunca em outro contexto.
- `success`: série feita, treino ou dia concluído, chip "Feito". Nunca como cor de ação.
- `gold`: exercício parcial, recorde (delta do recorde), segmento "parcial". Não usar como "aviso" genérico.
- `error`: erro, validação, ação destrutiva. **Nunca** como estado de "pulado" ou "não feito" (esses são neutros: pulado é tracejado/contorno em `textSecondary`).
- Estados neutros ("a fazer", "pulado", "dia planejado") usam `textSecondary` + `line`, nunca uma cor semântica.
- Um dia planejado que passou sem treino **não** vira vermelho nem recebe tom de culpa.
- Cores de função não aparecem como decoração (ex.: não pintar um título de `rest` "por estética").

### 4.4 Riscos de cor a tratar [PROPOSTA]

1. **Brasa: `primary` laranja e `error` vermelho-coral têm luminância praticamente igual** (contraste entre eles 1,08 : 1) e matizes próximos (16° e 358°). Só a cor não os distingue. Regras: erro sempre com ícone **e** mensagem de texto; o botão primário nunca fica adjacente a um estado de erro sem separação; considerar `error` mais magenta na Brasa (`#FF4D6D`, hue 349°, 5,7 : 1 sobre `surface`). **Essa mudança não foi avaliada visualmente: valide.**
2. **Tons de avatar atuais colidem com cores semânticas.** `AccentColors` (lima `#B5FF45`, laranja `#FF9F3F`, azul `#6073EF`, rosa `#FF3F86`, turquesa `#00E4C6`) aproximam-se de `primary`, `gold`, `rest` e `success`. No protótipo, o avatar do usuário é **neutro** (iniciais sobre `surfaceElevated`). Decisão a tomar [CONFIRMAR]: avatar neutro em todo lugar, ou tons de acento só em listas de pessoas (alunos), nunca perto de chips de estado.
3. **Bordas `line` têm ~1,2 : 1.** Servem só para separar cards (decorativas). **Campos de formulário e controles precisam de borda com pelo menos 3 : 1** (hoje o input usa branco a 40%; manter ou ajustar, não trocar por `line`).
4. **Cor da marca da academia (ideia, não requisito):** se a cor de destaque vier do tenant, o `onPrimary` precisa ser calculado automaticamente por contraste (mín. 4,5 : 1), e a cor escolhida não pode ficar perto dos matizes de `rest`, `success`, `gold` e `error`. Depende de backend ([CONFIRMAR]). Fallback: paleta padrão.

### 4.5 Tipografia [PROPOSTA]

- **Display e números:** Barlow Condensed, pesos 600 e 700.
- **Texto, rótulos e botões:** Inter, pesos 400, 500 e 600.
- Pré-requisito: no app offline-first, **empacotar as fontes como assets** (não buscar em rede em tempo de execução). Licenças abertas (SIL OFL); conferir.
- Escala usada no protótipo (px lógicos):

| Uso | Fonte | Tamanho / altura de linha |
|---|---|---|
| Saudação da home | Barlow Cond. 700 | 36 / 1,05 |
| Título do exercício | Barlow Cond. 700 | 42 / 1,02 |
| Título de sheet | Barlow Cond. 700 | 32 / 1,05 |
| Título "Treino concluído" | Barlow Cond. 700 | 44 / 1,0 |
| Cronômetro do treino | Barlow Cond. 700 | 32 / 1,05 |
| Valor do stepper | Barlow Cond. 700 | 38 / 1,0 |
| Contagem do descanso/isometria (no anel) | Barlow Cond. 700 | 48 |
| Letra do card (A/B/C) | Barlow Cond. 700 | 96 / 0,82 |
| Título de seção | Inter 600 | 16 |
| Título de card | Inter 600 | 20 |
| Corpo / botões secundários | Inter 400–600 | 14 |
| CTA primário | Inter 600 | 15–16 |
| Meta/apoio | Inter 400 | 13–14 (`textSecondary`) |
| Rótulo em caixa alta | Inter 600 | 12, espaçamento 0,08–0,14 em |
| Chips | Inter 600 | 12 |

Risco: números grandes em Barlow Condensed com **escala de texto do sistema** aumentada. Definir tetos e testar.

### 4.6 Forma, espaçamento e movimento [PROPOSTA]

- Largura de referência **390×844**. Margem horizontal da tela: **20**.
- Raios: card de destaque **28**; card grande **24**; cards de superfície e chips de recorde **20**; linhas de lista, botões secundários e CTA grande **16–18**; botões pequenos **14**; pílulas/chips **999**; sheets: **32** nos cantos superiores; steppers: círculo 44.
- Alturas: CTA primário **52–56**; botão secundário **48**; botão de texto com alvo **44**; barra inferior **80**; botões de passo (−/+) **44×44**.
- Espaçamento entre blocos: 12–16; entre cards de carrossel: 12 (recordes: 10).
- Bordas: 1 px `line`. Card em destaque: 1 px `primaryEdge`. Estado "atual": 2 px `primary`.
- Movimento: sheets entram com translação vertical de 24 px + fade em ~220 ms (ease-out); o anel de contagem anima `stroke-dashoffset` em 1 s linear.
- Ícones: traço de 2 px, 24 px, estilo linear (início, treinos, histórico, perfil, lista/roteiro, check, play, lanterna, câmera).

---

## 5. Estrutura de navegação e papéis

### 5.1 Shell [PROPOSTA]

Barra inferior com **4 abas**, ícone 24 + rótulo 12, aba ativa em `primary`, inativas em `textSecondary`, fundo `surface` com borda superior `line`. A aba ativa recebe `aria-current` / semântica de seleção. A barra substitui a navegação por listas aninhadas como entrada principal; as rotas aninhadas existentes continuam para detalhe/edição. O planejamento deve dizer como isso encaixa no `go_router` (ex.: shell por papel).

### 5.2 Abas e início por papel [PROPOSTA]

| Papel | Abas | O início mostra |
|---|---|---|
| Super admin | Academias · Usuários · Auditoria · Sistema | Saúde da plataforma e academias ativas |
| Admin (dono) | Painel · Equipe · Alunos · Academia | Alunos ativos, treinos da semana, quem sumiu |
| Personal | Alunos · Treinos · Biblioteca · Perfil | Alunos com treino a revisar e quem treinou hoje |
| Aluno | Início · Treinos · Histórico · Perfil | Treino do dia em carrossel (seção 6) |

**Só o início do aluno e a sessão de treino foram prototipados.** As demais telas por papel estão apenas listadas; o planejamento deve prever o trabalho de desenhá-las no mesmo sistema.

### 5.3 Matriz de permissões (referência de UI) [PROPOSTA / CONFIRMAR]

A autenticação e os papéis estão em outro plano. Esta matriz serve só para decidir o que cada visão mostra. **A interface esconde; o servidor decide.** Toda checagem de autorização real precisa existir no backend ([CONFIRMAR] se existe).

| Capacidade | Super admin | Admin | Personal | Aluno |
|---|---|---|---|---|
| Gerenciar academias da plataforma | Sim | Não | Não | Não |
| Configurar marca e cores da academia | Sim (suporte) | Sim | Não | Não |
| Criar e desativar personals | Sim | Sim | Não | Não |
| Cadastrar e convidar alunos | Sim | Sim | Sim (convida; admin aprova) | Não |
| Vincular aluno a um personal | Sim | Sim | Não | Não |
| Criar e editar treinos | Sim | Sim (qualquer aluno) | Parcial (só seus alunos) | Parcial (só se a academia liberar) |
| Biblioteca de exercícios | Sim | Sim | Sim (cria e edita) | Parcial (só consulta) |
| Executar treino | Não | Não | Não | Sim |
| Ver histórico | Não | Sim (toda a academia) | Parcial (só seus alunos) | Parcial (só o próprio) |
| Relatórios da academia | Sim | Sim | Não | Não |
| Auditoria e logs | Sim | Não | Não | Não |

Sugestão arquitetural ([PROPOSTA]): o papel pertence ao **vínculo usuário × academia** (só o super admin é global). Política de acesso (`UserRole`, `Permission`, `can(role, permission)`) no domínio, em Dart puro; casos de uso consultam a política. Decisões em aberto: o aluno pode criar o próprio treino? O super admin pode ver dados de alunos?

---

## 6. Home do aluno (estrutura e comportamento)

Tela 390×844, fundo `background`, ordem vertical fixa:

### 6.1 Cabeçalho (altura 88, padding superior 24)
- Esquerda: rótulo `[NOME DA ACADEMIA]` (12, caixa alta, espaçamento 0,12 em, `textSecondary`) e abaixo a saudação "Bom dia, {nome}" (Barlow 36).
- Direita: avatar circular **48** (iniciais, `surfaceElevated`, borda `line`) que abre o perfil.
- A saudação deve variar com o horário (bom dia/boa tarde/boa noite) [PROPOSTA]. O nome da academia vem do tenant ([CONFIRMAR] backend; sem ele, omitir a linha).

### 6.2 Faixa da semana
- Grade de **7 colunas** (S T Q Q S S D), cada uma com rótulo de dia (12) e círculo de **36**. A semana começa na **segunda** [CONFIRMAR].
- Estados do círculo:
  - **Feito**: fundo `primary` + check em `onPrimary`.
  - **Hoje**: transparente com anel de 2 px `primary` (rótulo do dia em `textPrimary`).
  - **Planejado**: transparente, anel **tracejado** de 1,5 px `textSecondary`, ponto central de 6 px.
  - **Livre**: `surface` com borda `line`.
- Legenda e contador abaixo: "X de Y treinos do plano" à esquerda; legenda ("feito", "plano") à direita, numa linha.
- Regras [PROPOSTA]:
  - O calendário mostra **fatos**: um dia é "feito" se houve uma sessão com ao menos uma série concluída. O plano é só sugestão.
  - O aluno **pode treinar em qualquer dia**; treino em dia não planejado também aparece como feito.
  - Dois treinos no mesmo dia aparecem como um círculo.
  - Dia planejado passado sem treino fica apagado, sem cor de alerta.
  - X = dias com sessão na semana; Y = dias planejados. Se X ≥ Y, mostrar "Meta da semana feita" em `success` (decisão de texto [CONFIRMAR]).
  - Dia local do aparelho define o limite do dia [CONFIRMAR].

### 6.3 Seção "Seus treinos" + carrossel de divisões
- Cabeçalho da seção: título (Inter 600, 16) e ação "Ver todos" (`primary`, alvo 44).
- **Carrossel horizontal com snap**: cards **296×296**, gap 12, margem lateral 20, mostrando um pedaço do próximo card. Indicador de páginas abaixo (ativo: pílula 18×6 em `primary`; inativos: 6×6 em `line`).
- **Card** (`surface`, raio 28, padding 20, borda 1 px `line`):
  - Topo: **letra grande** da divisão (Barlow 96) à esquerda e chip à direita.
  - Meio: título da divisão (Inter 600, 20), meta "N exercícios · cerca de X min" (14), e uma linha de apoio (13) quando fizer sentido.
  - Rodapé: botão de **52** de altura.
- **Primeiro card = próximo treino do ciclo** (não o do dia da semana):
  - Borda `primaryEdge`; letra em `primary`; chip "Próximo" em `primaryTint` (ou "Hoje" se hoje é dia planejado desta divisão).
  - Linha de apoio: "No plano para {dia}. Pode adiantar hoje." quando hoje não é o dia planejado.
  - CTA primário "Iniciar treino" (ícone play), `primary`/`onPrimary`.
- **Demais cards**: letra em `textSecondary`; chip neutro com o dia planejado ("Quinta"); CTA secundário "Ver treino" (`surfaceElevated`, borda `line`).
- **Card já feito na semana**: chip em `success` ("Feito segunda") e CTA secundário "Repetir treino".
- Ordem dos cards [PROPOSTA]: próximo do ciclo, seguintes na ordem do ciclo, por último os já feitos na semana.
- **Ciclo**: o "próximo" é a divisão seguinte à última **concluída** (A→B→C→A). Sem sessões anteriores, é a primeira divisão.
- Estados: **carregando** (esqueletos), **vazio** (aluno sem ficha ativa: mensagem + orientação, ex.: "Peça ao seu personal"), **erro** com tentar de novo. Reaproveitar as views compartilhadas existentes, no novo visual.
- A quantidade de cards pode variar; acima de ~5 trocar os pontos por texto "n de m" [PROPOSTA].
- Acessibilidade: cada card é um grupo lido como "Treino B, costas e bíceps, próximo, 6 exercícios"; o carrossel precisa de navegação por leitor de tela e por teclado/foco.

> **Dados ilustrativos:** os nomes ("Costas e bíceps"), contagens ("6 exercícios"), durações ("50 min") e o nome "Carlos" do protótipo são **exemplos**, não requisitos. A duração estimada só deve aparecer se for calculável ou definida pelo personal; não inventar.

### 6.4 Seção "Recordes recentes" (**bloco opcional**, veja a seção 8)
Título + "Ver todos"; carrossel de cards **164×108** (`surface`, raio 20, padding 14/16): nome do exercício (13, `textSecondary`, truncado), valor em Barlow 30 e delta em `gold` (12), e a idade ("ontem", "há 5 dias"). Se carga e recorde ficarem fora do escopo, **a home é entregue sem este bloco** e o espaço pertence ao carrossel e à semana.

---

## 7. Tela da sessão de treino (estrutura e comportamento)

> A sessão **executa uma divisão**. É o coração do app e a tela de maior risco. Muitos detalhes abaixo são [PROPOSTA]; as dependências de dados são [CONFIRMAR].

### 7.1 Estrutura vertical (390×844, padding 20)

1. **Barra superior (altura 56):** à esquerda "Tempo de treino" (12, `textSecondary`) e o cronômetro (Barlow 32); à direita o botão **"Finalizar"** (altura 44, raio 14, `surface`, borda `line`).
2. **Progresso:** grade de **N segmentos** (um por exercício; altura 4, raio 2, gap 4) e, abaixo, "Exercício 2 de 6 · Treino B" (13, `textSecondary`) com a ação **"Roteiro"** (ícone de lista, `primary`, alvo 44) à direita.
   - Segmento: **feito** = `primary`; **parcial** = `gold`; **pulado** = transparente com borda 1 px `textSecondary`; **atual** = `primary` a 53%; **a fazer** = `line`.
3. **Bloco do exercício:** chip do grupo (ex.: "Costas", `primaryTint`/`primary`), **título** (Barlow 42, até 2 linhas) e meta (14, `textSecondary`: "4 séries · meta de 10 repetições" ou "3 séries · segurar 60 segundos").
4. **Steppers (2 colunas):** dois cards (`surface`, raio 20, borda `line`), cada um com rótulo (12), botão − (44, círculo), valor (Barlow 38) e botão + (44, círculo). Esquerda: **Carga (kg)** (em exercício de tempo vira "Carga extra (kg)"). Direita: **Repetições** (em exercício de tempo vira "Duração (s)", com passo de 5).
5. **Chips de séries:** uma linha de N chips (`flex:1`, altura 64, raio 16), rótulo "Série n" + estado.
   - **Feita**: fundo `successTint`, texto `success`, "Feita".
   - **Pulada**: transparente, borda tracejada 1 px `textSecondary`, "Pulada".
   - **Agora**: transparente, borda 2 px `primary`, "Agora".
   - **A fazer**: `surface`, borda `line`, "—".
6. **Nota do personal** (cartão `surface`, raio 20): rótulo "NOTA DO PERSONAL" (12, caixa alta) + texto (14, altura de linha 1,45). Oculta quando não há nota e **enquanto um painel de descanso/isometria estiver aberto**.
7. **Rodapé fixo:**
   - **CTA principal** (altura 56, raio 18, `primary`/`onPrimary`): rótulo depende do estado (7.3).
   - **Linha de 2 botões secundários** (altura 48, raio 16, `surface`, borda `line`): **"Pular série"** e, à direita, **"Pular exercício"** (se nenhuma série foi feita) ou **"Encerrar com N de M"** (se ao menos uma foi feita). Só aparecem enquanto há séries em aberto.

### 7.2 Painéis (bottom sheets) e telas

- **Descanso** (sheet fixo no rodapé, altura 332, raio superior 32, `surfaceElevated`): rótulo "DESCANSO" em `rest` (13, caixa alta); **anel** de 148 px (raio 64, traço 10, trilha `line`, progresso `rest`, ponta arredondada, começa às 12 h) com a contagem mm:ss em Barlow 48 no centro; três botões (altura 52, grade 1 : 1 : 1,4): **"−15 s"**, **"+15 s"** (`surface`) e **"Pular descanso"** (`rest`/`onRest`).
- **Isometria** (mesmo formato): rótulo "SEGURE A POSIÇÃO" em `primary`, anel em `primary`, botões **"Cancelar"** e **"Parar e registrar"** (`primary`).
- **Roteiro** (sheet com scrim 62%): título "Roteiro do treino", dica ("Toque em qualquer exercício para ir direto a ele. Os pulados podem ser retomados."), ação "Fechar", e uma linha por exercício (altura mínima 60, raio 18, `surface`): número em círculo de 30, nome (14, 600, truncado), meta (12, `textSecondary`) e chip de estado. Exercício atual com borda 2 px `primary`.
  - Chips de estado: **Feito** (`success`), **Parcial n/m** (`gold`), **Pulado** (neutro; a meta vira "Toque para retomar"), **Atual** (`primary`), **A fazer** (neutro).
- **Revisão/finalização** (sheet com scrim): título "Finalizar o treino?", linha-resumo (15, 600: "2 feitos · 1 parcial · 1 pulado"), mensagem (14, `textSecondary`), botão primário e botão secundário (altura 54). Textos na seção 7.5.
- **Treino concluído** (tela cheia): círculo de 88 com check em `success`, título (Barlow 44), três tiles (**Duração**, **Séries feitas**, **Pulados**) e nota: "Só as séries feitas viram registro de carga. As puladas ficam no histórico como puladas." (o trecho sobre carga depende da seção 8), botão "Voltar ao início".

### 7.3 Rótulo do CTA principal [PROPOSTA]

| Situação | Rótulo | Ícone |
|---|---|---|
| Exercício de carga/repetições, há série em aberto | "Concluir série {n}" | check |
| Exercício de tempo, há série em aberto | "Iniciar série · {s} s" | play |
| Todas as séries resolvidas e há outro exercício em aberto | "Próximo exercício" | check |
| Todas resolvidas e não há mais nada em aberto | "Revisar e finalizar" | check |

### 7.4 Regras de comportamento [PROPOSTA]

**Estados.**
- Cada série é: *a fazer*, *feita* ou *pulada*.
- O estado do exercício é **derivado** das séries (não armazenado à parte): todas feitas → **feito**; ao menos uma feita e alguma pulada → **parcial**; todas puladas → **pulado**; alguma resolvida e alguma em aberto → **em andamento**; nenhuma resolvida → **a fazer**.

**Descanso.**
- Inicia automaticamente ao concluir uma série **se o exercício ainda tem série em aberto**. Não inicia após a última série, nem após pular série.
- Padrão **90 s** (ideal: prescrito pelo personal por exercício, [CONFIRMAR]). Ajuste de ±15 s (máx. 300 s). Zerar fecha o painel. Pular série, mudar de exercício ou iniciar isometria cancela o descanso.
- Ao fim do descanso: vibração leve e/ou som (configurável) [PROPOSTA].
- Para funcionar com app em segundo plano e tela bloqueada, o tempo deve ser calculado por **instante final (`endsAt`)**, não por contador decrescente. O mesmo vale para o cronômetro do treino (a partir de `startedAt`). Manter a tela ligada durante a sessão.

**Isometria (exercício de tempo).**
- "Iniciar série" abre a contagem regressiva da duração alvo. Ao chegar a zero, a série é concluída e inicia o descanso. **"Parar e registrar" conclui a série registrando o tempo realmente segurado** (o protótipo só marca como feita; o real deve guardar os segundos). "Cancelar" descarta a tentativa.

**Pular.**
- **Pular série**: marca a série como pulada, sem descanso. Se isso resolve a última série, o CTA passa a "Próximo exercício".
- **Pular exercício** (só quando nenhuma série foi feita): marca todas como puladas e **avança**.
- **Encerrar com N de M** (quando já há séries feitas): marca as restantes como puladas, o exercício fica **parcial** e **avança**.
- Pular/encerrar avança automaticamente; concluir a última série pelo CTA **não** avança sozinho (o CTA muda para "Próximo exercício").

**Ordem e retomada.**
- Próximo exercício = o **primeiro com série em aberto depois do atual**; se não houver, o primeiro **antes** do atual (volta ao início); se não houver nenhum, abre a **revisão**.
- Pular não é descartar: o exercício pulado pode ser **retomado** a qualquer momento pelo Roteiro (as séries puladas voltam a "a fazer"). Tocar num exercício do Roteiro vai direto a ele (cobre o "aparelho ocupado").
- Parcial também pode ser retomado pelo Roteiro.

**Finalização.**
- "Finalizar" (barra superior) e o fim da fila abrem a mesma revisão. Considere "pendentes" os exercícios *pulado*, *a fazer* e *em andamento* (parcial **não** conta como pendente).
  - **Se há pendentes**: primário **"Voltar e fazer os que faltam"** (vai ao primeiro pendente, retomando-o) e secundário **"Finalizar mesmo assim"**. Mensagem: "Exercícios pulados ficam no histórico como pulados e não registram carga."
  - **Se não há**: primário **"Finalizar treino"** e secundário **"Continuar treinando"**. Mensagem: "Tudo certo. Salvar e encerrar?"
- Finalizar com pendentes: o que estava pendente passa a *pulado*. A sessão guarda o estado de cada série.
- **Sessão sem nenhuma série concluída não conta** no calendário nem no ciclo [CONFIRMAR].

**Persistência.**
- A sessão em andamento deve sobreviver ao app ser fechado/encerrado pelo sistema (offline-first, gravada localmente) e ser retomada [CONFIRMAR e planejar como entidade nova + migração].

**Valores de stepper.**
- Passos do protótipo (carga ±2, repetições ±1, duração ±5 s) são arbitrários. O passo de carga deve ser configurável (equipamentos variam) [CONFIRMAR].

### 7.5 Textos (pt-BR) usados [PROPOSTA]
Revisão: "Finalizar o treino?", "Voltar e fazer os que faltam", "Finalizar mesmo assim", "Finalizar treino", "Continuar treinando", "Tudo certo. Salvar e encerrar?". Descanso: "DESCANSO", "−15 s", "+15 s", "Pular descanso". Isometria: "SEGURE A POSIÇÃO", "Cancelar", "Parar e registrar". Roteiro: "Roteiro do treino", "Toque para retomar". Estados: "Feita", "Pulada", "Agora", "Feito", "Parcial n/m", "Pulado", "Atual", "A fazer".

---

## 8. Carga e recorde (**fora do escopo desta versão** [DECIDIDO]; implicações)

O escopo de carga e recorde saiu do plano porque o backend não está pronto para isso. O que fazer no replanejamento:

1. **Não reintroduza** a gestão de carga/recorde como funcionalidade. Mas identifique **o que, no visual da sessão e da home, pressupõe carga** e decida caso a caso:
   - Os dois **steppers** (carga e repetições) e o rótulo "Carga extra" dependem de a sessão registrar carga. Se não registrar, a sessão fica com **séries/repetições/duração** e o stepper de carga é removido ou escondido. **[CONFIRMAR]** (ponto crítico).
   - O bloco **"Recordes recentes"** da home é removido nesta versão ou fica atrás de uma flag (sem endpoint, não aparece).
   - A frase final da tela "Treino concluído" sobre "registro de carga" muda para o que for verdade na versão.
2. **Mantenha, como referência futura, as regras abaixo** (só se carga/recorde voltarem), sem comprometer o escopo atual:
   - O exercício precisa de **tipo de medida** (carga × repetições; isometria por tempo; peso corporal por repetições). Hoje o `Exercise` não tem isso e o recorde atual (maior carga; empate por `sets × reps`) **não comporta** isometria.
   - Recorde **por série concluída**, nunca por série pulada. A primeira ocorrência de um exercício é base, não recorde.
   - Por tipo: carga = maior carga (desempate: mais repetições); isometria = maior tempo numa série (desempate: maior carga extra); peso corporal = mais repetições numa série.
   - **"Recente"**: um card por exercício (só o mais novo), por até **30 dias** (valor [CONFIRMAR]), ou até ser superado; depois disso permanece no histórico.
3. Aponte no plano que **o modelo de sessão/série** (seção 7) e o **modelo de carga** são decisões acopladas: definir uma sem a outra cria retrabalho.

---

## 9. Tela bloqueada / widget (**fase futura**, só registrar requisitos e riscos)

Objetivo: mostrar o descanso (e o exercício atual) na tela bloqueada. **Não é para esta versão**, a menos que o plano atual já inclua. Se não incluir, **reserve decisões de arquitetura que não o inviabilizem** (tempo por `endsAt`, estado da sessão acessível fora da UI).

- **iPhone — Live Activity** (cartão sob o relógio, também na Dynamic Island): ícone do app (30, raio 9, `primary`), nome do exercício e "Treino B · Série 3 de 4", chip "Descanso" em `rest`, contagem grande (Barlow 72, `rest`), "de 01:30", barra de 8 px em `rest`, e três botões (46 de altura): "−15 s", "+15 s", "Pular" (`rest`). Botões interativos em Live Activity exigem versão recente do iOS (verificar a mínima).
- **Android — notificação em andamento** (serviço em primeiro plano): título "Descanso · 01:12", texto "Próxima: série 3 de 4, {exercício}", barra de 6 px em `rest`, ações em texto "−15 s", "+15 s", "Pular" na cor `rest`. Usar cronômetro regressivo do sistema.
- **Riscos [CONFIRMAR]:** exige código nativo (extensão Swift/WidgetKit no iOS; serviço e canal de notificação no Android), permissões e políticas de serviço em primeiro plano do Android, revisão das lojas, manutenção de plugin Flutter (verificar maturidade), consumo de bateria, e sincronização entre a UI e o estado nativo. Os botões da tela bloqueada precisam agir sobre o **mesmo** estado da sessão.

---

## 10. Impacto no código existente (para o plano mapear)

1. **Tema:** `AppColors` e `AccentColors` viram tokens semânticos (seção 4.2). As cores novas (`rest`, `success`, `gold`, `line`, tints) **não cabem no `ColorScheme` padrão**; planeje uma extensão de tema para tokens semânticos (decisão técnica do planejamento). `AppTheme` precisa cobrir os dois conjuntos (Brasa e Lima) e a tipografia nova. Raio dos botões muda de 12 para 16–18.
2. **Widgets compartilhados:** revisar `primary_button`, `header`, `count_chip`, `form_label`, `seeded_text_field`, `swipe_actions`, `reorder_lift` e as views de loading/erro/vazio no novo sistema. Criar os componentes novos (card de carrossel, chip de estado, stepper, anel de contagem, sheet, barra de segmentos, faixa da semana, barra inferior).
3. **Telas atuais:** lista de treinos, detalhe, formulários, divisão, exercício e formulário de carga precisam ser migradas ao novo visual (ordem e escopo [CONFIRMAR]). A lista de treinos (`/workouts`), hoje rota inicial, **convive ou é substituída** pela home em carrossel: decidir.
4. **Navegação:** introduzir shell com barra inferior por papel sem quebrar as rotas aninhadas e o teste de isolamento de apresentação.
5. **Domínio:** a sessão e a série (seção 7) são conceitos **novos**; decidir se entram agora e como se relacionam com `Division`/`Exercise` (e com `LoadRecord`, se voltar).
6. **Testes:** o `make check` continua obrigatório; as telas novas precisam de testes de ViewModel (fakes) e de widget; incluir verificação de contraste dos tokens e, se viável, testes de golden por paleta.

---

## 11. Riscos e pontos de atenção (consolidado)

1. **Backend**: vários dados das telas novas podem não existir (seção 3). Risco de a home ficar bonita e vazia.
2. **Acoplamento sessão ↔ carga**: o plano atual tirou carga, mas a sessão do protótipo usa carga. Resolver antes de especificar a tela.
3. **Brasa: `primary` e `error`** quase iguais em luminância (seção 4.4).
4. **Avatares coloridos** colidem com cores semânticas (seção 4.4).
5. **Lima do protótipo ≠ app real** (fundo e superfície elevada). A coluna "Lima (atual)" acima usa os valores reais.
6. **Fontes**: empacotar como asset; teto de escala de texto; peso do app.
7. **Cronômetros**: precisam ser por instante absoluto; comportamento em segundo plano e com o app encerrado pelo sistema.
8. **Sessão em andamento** precisa ser persistida e retomável; migração do Drift; offline-first sem sincronização assumida.
9. **Terminologia**: "treino" significa ficha e divisão; usar o glossário (seção 1.3) nos textos e no código.
10. **Dados ilustrativos do protótipo** (nomes, contagens, durações, "1:30", "82,5 kg") não são requisitos.
11. **Escopo**: papéis, widgets nativos, recordes e refatoração das telas atuais podem inflar a versão. Faseie.
12. **Acessibilidade**: carrossel e sheets precisam de semântica, foco e leitura por leitor de tela; alvos de 44; nunca só cor.
13. **Cor de marca por academia** (se existir): contraste automático e conflito de matizes.
14. **Validação do protótipo**: as transições de estado da sessão foram testadas em uma simulação de lógica; as telas de Roteiro e de revisão **não foram revisadas visualmente**. Os valores de tamanho vêm do protótipo e devem ser confirmados em dispositivos reais.

---

## 12. Critérios de aceite (para a frente visual) [PROPOSTA]

- Os dois conjuntos de tokens (Brasa e Lima) selecionáveis sem alterar nenhum widget.
- Nenhuma cor hexadecimal literal em widgets de UI fora do módulo de tema.
- Todo texto com contraste ≥ 4,5 : 1 sobre seu fundo (3 : 1 para texto grande), nas duas paletas.
- Estados nunca comunicados só por cor.
- Alvos de toque ≥ 44×44.
- Home e sessão cobrem os estados: carregando, vazio, erro e sucesso.
- A sessão funciona sem rede; descanso e cronômetro corretos após voltar do segundo plano.
- `make check` verde; testes de arquitetura intactos.

---

## 13. Decisões em aberto (devolva como perguntas)

1. A sessão registra **carga**? (Define steppers, recordes e a frase do "Treino concluído".)
2. Paleta **padrão**: Brasa ou Lima? As duas coexistem (por academia ou por configuração)?
3. A cor de destaque vem da **marca da academia**?
4. "Sessão" e "Série" entram como entidades agora? A sessão em andamento é persistida localmente?
5. Como a **ficha ativa** do aluno e as **divisões** chegam ao app (existe no backend)?
6. Os **dias planejados da semana** e o **ciclo** (próximo treino) existem como dados?
7. O descanso padrão (90 s) é do personal por exercício, da academia ou fixo?
8. Semana começa na segunda? Qual é o limite do dia (fuso)?
9. Sessão sem nenhuma série feita conta no calendário?
10. Avatar: neutro em todo lugar ou com tons de acento nas listas de pessoas?
11. Ordem de migração das telas atuais ao novo visual; a lista `/workouts` permanece?
12. Widget de tela bloqueada: fase futura confirmada? Qual versão mínima de iOS/Android?
13. O aluno pode criar/editar o próprio treino? O super admin vê dados de alunos?

---

## 14. Formato esperado da sua resposta

1. **Diagnóstico**: o que o plano atual cobre, o que muda e o que conflita com este documento.
2. **Tabela de reconciliação**: cada item do plano atual → *mantém / muda / novo / removido-adiado / bloqueado por backend*, com a razão.
3. **Plano atualizado em fases**, com a **frente visual** separada da frente de dados. Para cada fase: objetivo, entregáveis, dependências, riscos e critérios de aceite. Faça a fase de tokens/tema (sem backend) **vir primeiro**.
4. **Contrato de dados necessário** por tela (campo, origem: local / derivado / backend confirmado / backend não confirmado, e a degradação proposta).
5. **Diagramas** a criar ou atualizar (Excalidraw, convenções do `CLAUDE.md`), com a observação de que o código só começa após a aprovação.
6. **Registro de riscos** (consolidando a seção 11 e o que você encontrar).
7. **Perguntas** (seção 13 mais as suas), em ordem de impacto no plano.
8. **O que ficou sem verificar** e por quê.

Seja explícito sobre o que é fato lido no repositório, o que veio deste documento e o que é suposição sua.

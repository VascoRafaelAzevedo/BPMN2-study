# Processo 3 — Lançamento de Campanha Promocional
## Guia Completo de Modelação BPMN 2.0

---

## Índice

1. [Visão Geral e Âmbito do Processo](#1-visão-geral-e-âmbito-do-processo)
2. [Análise do Enunciado — Decomposição por Elemento BPMN](#2-análise-do-enunciado--decomposição-por-elemento-bpmn)
3. [Estrutura de Pools e Lanes](#3-estrutura-de-pools-e-lanes)
4. [Diagrama Principal — Fluxo Detalhado](#4-diagrama-principal--fluxo-detalhado)
   - 4.1 [Fase 0 — Início do Processo](#41-fase-0--início-do-processo)
   - 4.2 [Fase 1 — Divisão em Três Fluxos Paralelos](#42-fase-1--divisão-em-três-fluxos-paralelos)
   - 4.3 [Branch A — Equipa de Design](#43-branch-a--equipa-de-design)
   - 4.4 [Branch B — Equipa de E-commerce](#44-branch-b--equipa-de-e-commerce)
   - 4.5 [Branch C — Lojas Físicas e Responsáveis de Loja](#45-branch-c--lojas-físicas-e-responsáveis-de-loja)
   - 4.6 [Fase 2 — Sincronização, Autorização e Ativação](#46-fase-2--sincronização-autorização-e-ativação)
   - 4.7 [Fase 3 — Análise Pós-lançamento](#47-fase-3--análise-pós-lançamento)
5. [Sub-processos Detalhados](#5-sub-processos-detalhados)
   - 5.1 [Sub-processo: Montagem de Campanha em Loja](#51-sub-processo-montagem-de-campanha-em-loja)
   - 5.2 [Sub-processo: Análise de Performance](#52-sub-processo-análise-de-performance)
6. [Inventário Completo de Elementos BPMN](#6-inventário-completo-de-elementos-bpmn)
7. [Convenções de Nomenclatura e Layout](#7-convenções-de-nomenclatura-e-layout)
8. [Melhoria Sugerida e Impacto](#8-melhoria-sugerida-e-impacto)
9. [Checklist de Validação BPMN](#9-checklist-de-validação-bpmn)

---

## 1. Visão Geral e Âmbito do Processo

| Atributo | Valor |
|---|---|
| **Nome do Processo** | Lançamento de Campanha Promocional |
| **Número** | Processo 3 |
| **Responsável de Processo** | Direção de Marketing |
| **Trigger** | Aprovação do plano de campanhas trimestral pelo Diretor de Marketing |
| **Fim do Processo** | Relatório de análise de performance submetido à administração |
| **Sistemas Envolvidos** | ERP (Microsoft Dynamics 365), Plataforma E-commerce (Shopify) |
| **Participantes Internos** | Direção de Marketing, Equipa de Design, Equipa de E-commerce, Equipa de Lojas Físicas, Responsáveis de Loja, Equipa de Marketing |
| **Sub-processos Colapsados** | "Montagem de Campanha em Loja", "Análise de Performance" |

### Resumo do Fluxo de Alto Nível

```
[Início] → [Divisão Paralela (+)] → Branch A: Design (loop de aprovação)
                                  → Branch B: E-commerce (loop de testes)
                                  → Branch C: Lojas Físicas (espera confirmações → sub-processo Montagem)
         → [Sincronização Paralela (+)] → [Autorizar Ativação] → [Emitir Comunicação]
         → [Timer 15 dias] → [Recolher Dados] → [Sub-processo Análise de Performance] → [Fim]
```

---

## 2. Análise do Enunciado — Decomposição por Elemento BPMN

Esta secção mapeia cada parágrafo do enunciado ao(s) elemento(s) BPMN correto(s) a utilizar.

### Frase 1
> *"O processo inicia-se quando o diretor de marketing aprova o plano de campanhas trimestral..."*

**Elemento:** `Start Event (None)` — Evento de início simples, pois o trigger é uma decisão/ação humana interna (aprovação de um documento). Não é necessário um Message Start Event porque a aprovação ocorre internamente na organização, dentro do mesmo processo.

**Nomenclatura:** "Plano trimestral aprovado" (verbo no particípio passado — ver convenções).

---

### Frase 2
> *"A partir da aprovação, decorrem em paralelo três fluxos de trabalho independentes"*

**Elemento:** `Parallel Gateway (AND) — divergência (+)` — O gateway paralelo é obrigatório aqui porque os três fluxos são **todos executados simultaneamente e de forma independente**. Não existe condição: são todos inevitavelmente lançados. Um gateway exclusivo (XOR) seria incorreto porque seleciona apenas um caminho; um gateway inclusivo (OR) seria incorreto porque implica que alguns podem não ser executados.

---

### Frase 3 (Branch A)
> *"Os materiais são submetidos ao diretor de marketing para aprovação. Se reprovados, a equipa revê com base no feedback recebido e resubmete. Este ciclo pode repetir-se até aprovação final."*

**Elementos:**
- `User Task` "Submeter materiais para aprovação"
- `User Task` "Aprovar materiais gráficos" (na lane do Diretor de Marketing)
- `Exclusive Gateway (XOR)` "Materiais aprovados?" — com duas saídas: `[Sim]` e `[Não]`
- Quando `[Não]` → `User Task` "Rever materiais com base em feedback" → retorna à tarefa de submissão (loop de retorno)
- O gateway XOR é correto porque existe **uma única condição** com dois resultados mutuamente exclusivos.

---

### Frase 4 (Branch B)
> *"Realiza testes de validação em ambiente de staging. Caso os testes falhem, a configuração é corrigida e os testes repetidos até estarem conformes."*

**Elementos:**
- `User Task` "Realizar testes de validação em staging"
- `Exclusive Gateway (XOR)` "Testes conformes?" — com saídas `[Sim]` e `[Não]`
- Quando `[Não]` → `User Task` "Corrigir configuração" → retorna aos testes (loop de retorno)

---

### Frase 5 (Branch C)
> *"...envia-os às lojas por transportadora. Paralelamente, notifica os responsáveis de loja por email..."*

**Elemento:** `Parallel Gateway (AND) — divergência (+)` — "Paralelamente" indica execução simultânea dentro do Branch C. As duas ações (enviar kits e notificar por email) ocorrem em paralelo e devem depois ser sincronizadas antes de prosseguir.

Após a sincronização do envio paralelo:

---

### Frase 6 (Branch C — continuação)
> *"O processo fica suspenso até que todos os responsáveis de loja confirmem a receção dos materiais por email."*

**Elemento:** `Intermediate Catch Event (Message)` — O processo **fica suspenso** à espera de um evento externo (resposta por parte dos responsáveis de loja). Trata-se de um evento de **receção de mensagem** (catch), não de uma tarefa, porque a RetailMax está simplesmente a aguardar uma resposta — não está a executar trabalho.

**Nomenclatura:** "Confirmações de receção recebidas"

---

### Frase 7
> *"os colaboradores de cada loja executam um sub-processo de Montagem de Campanha em Loja"*

**Elemento:** `Collapsed Sub-process [+]` — Como o enunciado nomeia explicitamente um sub-processo com atividades internas, deve ser representado como sub-processo colapsado no diagrama principal (com o símbolo `[+]` na base), com detalhe em diagrama separado.

---

### Frase 8
> *"Apenas quando os três fluxos paralelos estão concluídos é que o diretor de marketing autoriza a ativação..."*

**Elemento:** `Parallel Gateway (AND) — convergência (+)` — Sincroniza os três branches paralelos. **Todos os três** têm de estar concluídos antes de prosseguir. Esta é a contrapartida obrigatória do gateway de divergência paralela inicial.

---

### Frase 9
> *"emitindo uma comunicação oficial a todos os canais"*

**Elemento:** `Send Task` — Envia mensagem para participantes externos (todos os canais, incluindo entidades fora do processo principal). Representa uma ação de envio ativo de informação para fora.

---

### Frase 10
> *"Ao fim de 15 dias do lançamento..."*

**Elemento:** `Intermediate Catch Event (Timer)` — Representa um período de espera definido (15 dias calendário). Posicionado após o Send Task de comunicação oficial. **Não deve ser colocado como marcador de borda de uma tarefa** (isso indicaria o tempo máximo de execução dessa tarefa, não um delay entre tarefas — ver Erros Comuns das guidelines).

**Nomenclatura:** "15 dias decorridos"

---

### Frase 11
> *"executa um sub-processo de Análise de Performance que inclui o cálculo do ROI da campanha, a comparação com benchmarks históricos e a elaboração de um relatório final submetido à administração."*

**Elemento:** `Collapsed Sub-process [+]` — Idem ao sub-processo anterior. Nomeado explicitamente no enunciado como sub-processo com atividades internas.

---

## 3. Estrutura de Pools e Lanes

### 3.1 Pool Principal

| Campo | Valor |
|---|---|
| **Nome da Pool** | LANÇAMENTO DE CAMPANHA PROMOCIONAL |
| **Entidade** | RetailMax |
| **Notação do nome** | Todo em maiúsculas (nome do processo, conforme boas práticas) |

> **Regra aplicada:** "O processo deverá estar contido numa piscina com o nome do processo em maiúsculas" (Boas Práticas — Pools e Lanes, regra 3).

---

### 3.2 Lanes e Justificação

| # | Nome da Lane | Justificação |
|---|---|---|
| 1 | **Direção de Marketing** | Responsável pelo trigger (aprovação do plano), pela aprovação dos materiais de design e pela autorização final da campanha. Ocupa a lane de topo por ser o initiator e decision-maker. |
| 2 | **Design** | Equipa que executa a criação e revisão de materiais gráficos no Branch A. Separada porque representa uma unidade funcional distinta. |
| 3 | **E-commerce** | Equipa responsável pela configuração no Shopify e testes de validação no Branch B. Sistema distinto (Shopify) e competências distintas. |
| 4 | **Lojas Físicas** | Equipa central que coordena a preparação e envio de kits para as lojas físicas no Branch C. |
| 5 | **Responsáveis de Loja** | Gestores de loja que confirmam receção dos materiais e supervisionam a montagem. Separados da equipa central porque são entidades fisicamente distribuídas que constituem um ponto de interação explícito no processo. |
| 6 | **Equipa de Marketing** | Responsável pela recolha de dados e execução do sub-processo de análise pós-lançamento. Separada da Direção de Marketing por exercer funções operacionais distintas. |

> **Regras aplicadas:**
> - As lanes representam unidades organizacionais (departamentos/equipas) — nunca cargos individuais nem sistemas informáticos (Boas Práticas — Pools e Lanes, regras 1, 6, 7).
> - Toda a padronização é por equipas/departamentos — coerência total (regra 9).
> - "As lanes devem ter nomes com a primeira letra maiúscula e as demais minúsculas" (regra 8).
> - Apenas uma das lanes tem o evento de início — a lane Direção de Marketing (regra 4).
> - As outras lanes não têm eventos de início próprios (regra 5).

---

### 3.3 Pools Externas (Participantes Externos)

| Pool Externa | Tipo | Justificação |
|---|---|---|
| **Transportadora** | Black Box Pool | Entidade sub-contratada externa à RetailMax. Recebe os kits para envio às lojas. Como não se conhece o processo interno da transportadora, a pool é uma caixa negra (sem fluxo interno). |
| **Administração** | Black Box Pool | Recebe o relatório final de performance. Entidade destinatária externa ao processo. A comunicação é representada por fluxo de mensagem. |

> **Regra aplicada:** "Fluxo de mensagens não são utilizados dentro ou entre as Lanes de uma Pool (apenas entre Pools)" (Swimlanes e Pools). As comunicações com entidades externas à pool principal são representadas com **Message Flow** (linha tracejada com seta), não com Sequence Flow.

---

## 4. Diagrama Principal — Fluxo Detalhado

### 4.1 Fase 0 — Início do Processo

```
[Start Event (None)] ─────────────────────────────────────────────────────→
 "Plano trimestral              (Lane: Direção de Marketing)
  aprovado"
```

| Elemento | Tipo | Nome | Lane | Justificação |
|---|---|---|---|---|
| Evento de Início | `None Start Event` | "Plano trimestral aprovado" | Direção de Marketing | O trigger é a aprovação de um documento interno, sem mensagem de entrada externa ou timer. O Start Event None é o mais adequado quando o processo é iniciado por uma decisão humana interna. Verbo no particípio passado conforme convenção. |

---

### 4.2 Fase 1 — Divisão em Três Fluxos Paralelos

```
[Start Event] → [AND Gateway +] ──→ Branch A (Design)
                     ├──────────→ Branch B (E-commerce)
                     └──────────→ Branch C (Lojas Físicas)
```

| Elemento | Tipo | Posição | Justificação |
|---|---|---|---|
| Gateway de Divergência | `Parallel Gateway (+)` | Lane: Direção de Marketing (posicionado após o Start Event, na mesma lane) | Os três fluxos são **todos** executados sem condição — obrigatoriamente em simultâneo. Paralelo é o único gateway correto neste contexto. Um OR ou XOR seria semanticamente errado. |

> **Anotação sugerida no gateway:** "Lançar 3 fluxos paralelos independentes"

---

### 4.3 Branch A — Equipa de Design

**Lane principal:** Design | **Lane de aprovação:** Direção de Marketing

```
[Criar materiais gráficos] → [Submeter materiais para aprovação]
                                         ↓ (fluxo atravessa para lane Direção de Marketing)
                              [Aprovar materiais gráficos]
                                         ↓
                              [XOR Gateway] "Materiais aprovados?"
                              ├── [Sim] ──→ (branch A concluído, aguarda gateway final)
                              └── [Não] ──→ [Rever materiais com base em feedback]
                                                      ↓
                                           (retorno ao [Submeter materiais para aprovação])
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| A1 | Tarefa | `Manual Task` | "Criar materiais gráficos" | Design | Trabalho criativo executado manualmente pela equipa, sem sistema de software específico de suporte à tarefa em si. Manual Task é o tipo correto para trabalho humano sem sistema. |
| A2 | Tarefa | `User Task` | "Submeter materiais para aprovação" | Design | Ação humana mediada por sistema (email ou ferramenta de gestão de aprovações). A equipa interage com um sistema para submeter os materiais. |
| A3 | Tarefa | `User Task` | "Aprovar materiais gráficos" | Direção de Marketing | O Diretor de Marketing executa uma revisão e toma uma decisão usando um sistema (email, DAM, ERP). |
| A4 | Gateway | `Exclusive Gateway (XOR)` | "Materiais aprovados?" | Direção de Marketing | Decisão binária mutuamente exclusiva: aprovado OU não aprovado. Nunca ambos. XOR é o único gateway correto aqui. |
| A5 | Tarefa | `User Task` | "Rever materiais com base em feedback" | Design | Atividade de revisão executada pela equipa com base no feedback recebido do Diretor. |

> **Saídas do gateway A4 devem ser nomeadas:**
> - Saída 1: `[Aprovados]` → sequência para o gateway de convergência final
> - Saída 2: `[Reprovados]` → retorno à tarefa A2

> **Boas práticas aplicadas:**
> - O fluxo de sequência **atravessa a fronteira da lane** (de Design para Direção de Marketing) — isto é permitido e correto (Swimlanes e Pools: "Fluxos de sequência podem atravessar os limites da Lane").
> - O loop de revisão é representado com um fluxo de retorno (seta de volta), não com um marcador de loop na tarefa, porque o ciclo envolve múltiplas atividades e um gateway.

---

### 4.4 Branch B — Equipa de E-commerce

**Lane:** E-commerce

```
[Configurar promoções no Shopify] → [Aplicar códigos de desconto]
  → [Definir regras de elegibilidade] → [Realizar testes de validação em staging]
                                                  ↓
                                       [XOR Gateway] "Testes conformes?"
                                       ├── [Sim] ──→ (branch B concluído)
                                       └── [Não] ──→ [Corrigir configuração]
                                                              ↓
                                                    (retorno a [Realizar testes])
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| B1 | Tarefa | `User Task` | "Configurar promoções no Shopify" | E-commerce | Ação humana em sistema informático (Shopify). User Task porque requer interação humana com software. |
| B2 | Tarefa | `User Task` | "Aplicar códigos de desconto" | E-commerce | Configuração manual no Shopify por parte da equipa. |
| B3 | Tarefa | `User Task` | "Definir regras de elegibilidade" | E-commerce | Definição manual de regras no sistema Shopify. |
| B4 | Tarefa | `User Task` | "Realizar testes de validação em staging" | E-commerce | Execução de testes por parte da equipa (pode ter alguma automatização, mas a decisão de avançar é humana). |
| B5 | Gateway | `Exclusive Gateway (XOR)` | "Testes conformes?" | E-commerce | Decisão binária: testes passam OU falham. Mutuamente exclusivos — XOR correto. |
| B6 | Tarefa | `User Task` | "Corrigir configuração" | E-commerce | Correção manual da configuração com base nos erros detetados nos testes. |

> **Saídas do gateway B5:**
> - `[Conformes]` → sequência para o gateway de convergência final
> - `[Com erros]` → retorno à tarefa B4

> **Nota de Data Store:** O Shopify é um sistema externo que armazena dados para além da duração do processo. Pode ser representado como um `Data Store` associado às tarefas B1, B2 e B3 com uma `Association`.

---

### 4.5 Branch C — Lojas Físicas e Responsáveis de Loja

Este branch é o mais complexo, envolvendo duas lanes, um mini-paralelo interno, um evento de espera e um sub-processo colapsado.

```
(Lane: Lojas Físicas)
[Preparar kits de comunicação física]
              ↓
   [AND Gateway +] ─────────────────────────────────────────────┐
         ↓                                                       ↓
[Enviar kits às lojas por transportadora]     [Notificar responsáveis de loja por email]
         ↓                                                       ↓
   [AND Gateway +] ──────────────────────────────────────────────┘ (sincroniza envio + notificação)
              ↓
 [Intermediate Catch Event (Message)] "Confirmações de receção recebidas"
              ↓
              (fluxo de sequência atravessa para lane Responsáveis de Loja)
              ↓
(Lane: Responsáveis de Loja)
 [Sub-processo Colapsado +] "Montagem de Campanha em Loja"
              ↓
   (branch C concluído — retorna para gateway de convergência principal)
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| C1 | Tarefa | `Manual Task` | "Preparar kits de comunicação física" | Lojas Físicas | Trabalho manual: impressão de cartazes, fichas de produto, etiquetas. Sem sistema de software específico para esta tarefa de produção física. |
| C2 | Gateway | `Parallel Gateway (+)` | *(sem nome — gateway operacional)* | Lojas Físicas | Divergência paralela: envio e notificação acontecem simultaneamente. O enunciado diz explicitamente "Paralelamente, notifica os responsáveis de loja por email" — execução simultânea obrigatória. |
| C3 | Tarefa | `User Task` | "Enviar kits às lojas por transportadora" | Lojas Físicas | Ação humana de coordenação com a transportadora (sub-contratada). Envolve interação com sistema de expedição/ERP para registo do envio. |
| C4 | Tarefa | `User Task` | "Notificar responsáveis de loja por email" | Lojas Físicas | **User Task** — ação humana da equipa de Lojas Físicas que usa o email (sistema) para enviar as instruções de montagem. Como os Responsáveis de Loja são uma lane da mesma pool, a comunicação é feita por **Sequence Flow**, não por Message Flow. As guidelines proíbem Send Task e Message Flow dentro da mesma pool ("Fluxos de mensagens não são utilizados dentro ou entre as Lanes de uma Pool — apenas entre Pools"). |
| C5 | Gateway | `Parallel Gateway (+)` | *(sem nome — gateway de sincronização)* | Lojas Físicas | Convergência: ambas as ações C3 e C4 têm de estar completas antes de avançar. |
| C6 | Evento Interm. | `Intermediate Catch Event (Message)` | "Confirmações de receção recebidas" | **Lojas Físicas** | O enunciado diz "o processo fica suspenso" — é a Equipa de Lojas Físicas que aguarda, pelo que o evento fica na sua lane. É do tipo Catch (recebe a mensagem, não a envia) e de subtipo Message porque o trigger é explicitamente uma confirmação por email. Não é uma tarefa porque a equipa não executa trabalho — apenas aguarda. Após receber as confirmações, o fluxo de sequência atravessa para a lane Responsáveis de Loja. |
| C7 | Sub-processo | `Collapsed Sub-process [+]` | "Montagem de Campanha em Loja" | Responsáveis de Loja | São os colaboradores de cada loja que executam a montagem. Sub-processo nomeado explicitamente no enunciado com atividades internas definidas. Colapsado no diagrama principal, expandido em diagrama separado. O símbolo `[+]` na base identifica visualmente este elemento. |

> **Regras aplicadas:**
> - C4 é `User Task` e não `Send Task`: dentro da mesma pool, entre lanes, utiliza-se sempre **Sequence Flow** com tarefas normais. Send Task é reservado para envio de mensagens para **pools externas** via Message Flow (Erros Comuns: "Entre lanes da mesma pool não fazer message flow").
> - C6 fica na lane **Lojas Físicas** porque é essa equipa que fica suspensa à espera. Após receber as confirmações, o fluxo de sequência atravessa a fronteira de lane para os Responsáveis de Loja (Swimlanes e Pools: "Fluxos de sequência podem atravessar os limites da Lane").
> - A multiplicidade ("todos os 34 responsáveis de loja") pode ser anotada com uma anotação de texto associada ao evento C6, sem alterar o tipo do elemento.
> - O fluxo C4 → C5 → C6 → C7 está correto: C4 (notificar) alimenta o gateway de convergência C5 juntamente com C3 (envio físico); só após ambos concluídos é que o processo aguarda as confirmações em C6.

---

### 4.6 Fase 2 — Sincronização, Autorização e Ativação

```
  Branch A ────────────────────────────────────┐
  Branch B ──────── [AND Gateway + (join)] ────┤
  Branch C ────────────────────────────────────┘
                          ↓
          (Lane: Direção de Marketing)
          [Autorizar ativação da campanha]
                          ↓
          [Emitir comunicação oficial a todos os canais] (Send Task)
                          ↓
          ══> Message Flow → [Transportadora] (Black Box — confirmação logística, se aplicável)
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| F1 | Gateway | `Parallel Gateway (+)` | *(sem nome — gateway de sincronização)* | Direção de Marketing | Sincroniza os três branches. Todos têm de estar concluídos. É a contrapartida obrigatória do gateway de divergência paralela da Fase 1. |
| F2 | Tarefa | `User Task` | "Autorizar ativação da campanha" | Direção de Marketing | Decisão humana do Diretor de Marketing. User Task porque envolve o uso de sistema para registar/comunicar a autorização. |
| F3 | Tarefa | `Send Task` | "Emitir comunicação oficial a todos os canais" | Direção de Marketing | Envio ativo de mensagem para múltiplos canais, incluindo entidades externas ao processo. Send Task é o tipo correto para ações de envio explícito de comunicação. |

> **Message Flow (para pool externa Administração/Canais):**
> A partir do Send Task F3, pode ser representado um Message Flow para uma pool Black Box "Canais de Comunicação" ou deixado como Send Task sem pool destinatária explícita (se o destinatário final não for relevante modelar).

---

### 4.7 Fase 3 — Análise Pós-lançamento

```
[Send Task: Emitir comunicação] → [Timer Catch Event: "15 dias decorridos"]
                                              ↓
                                  (Lane: Equipa de Marketing)
                                  [Recolher dados de vendas do ERP e e-commerce]
                                              ↓
                                  [Sub-processo Colapsado +] "Análise de Performance"
                                              ↓
                                  [End Event (None)] "Campanha analisada e relatório submetido"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| G1 | Evento Interm. | `Intermediate Catch Event (Timer)` | "15 dias decorridos" | Direção de Marketing (ou na fronteira de lanes) | **Evento intermediário de timer, posicionado no fluxo entre tarefas** — não como marcador de borda de tarefa. Representa o período de espera de 15 dias após o lançamento. Catch porque o processo aguarda a passagem do tempo. |
| G2 | Tarefa | `Service Task` | "Recolher dados de vendas do ERP e e-commerce" | Equipa de Marketing | Recolha automatizada de dados de sistemas (ERP Dynamics 365 e Shopify). Service Task é o tipo correto para ações executadas automaticamente por sistemas informáticos sem intervenção humana manual. |
| G3 | Sub-processo | `Collapsed Sub-process [+]` | "Análise de Performance" | Equipa de Marketing | Sub-processo nomeado explicitamente no enunciado com atividades internas. Colapsado no principal, expandido em separado. |
| G4 | Evento de Fim | `End Event (None)` | "Campanha analisada e relatório submetido" | Equipa de Marketing | Fim do processo após conclusão de toda a análise. Nome descreve o estado final alcançado (boas práticas: nomes diferentes e descritivos para eventos finais). |

> **Importante — posição do Timer Event G1:**
> O timer fica **entre** o fluxo do Send Task F3 e a tarefa G2. Colocá-lo como marcador de borda do Send Task seria um erro: isso indicaria o tempo máximo para executar o Send Task, não um delay de 15 dias após a execução. (Erros Comuns das guidelines.)

> **Data Store — ERP e Shopify:**
> A tarefa G2 lê dados de dois sistemas. Estes podem ser representados como dois `Data Store` artefactos (ERP Dynamics 365 e Shopify) com `Associations` de entrada para a tarefa G2.

---

## 5. Sub-processos Detalhados

### 5.1 Sub-processo: Montagem de Campanha em Loja

#### Identificação

| Campo | Valor |
|---|---|
| **Nome** | MONTAGEM DE CAMPANHA EM LOJA |
| **Pool** | Pool própria (diagrama separado), com o nome do sub-processo |
| **Lane(s)** | Colaboradores de Loja |
| **Trigger de entrada** | Receção do sub-processo colapsado no diagrama principal |
| **Output de saída** | Montagem validada (registo fotográfico enviado à equipa central) |

#### Fluxo Interno

```
[Start Event (None)]
 "Montagem iniciada"
         ↓
[Manual Task] "Afixar cartazes"
         ↓
[Manual Task] "Etiquetar artigos em promoção"
         ↓
[Manual Task] "Reorganizar layout do ponto de venda"
         ↓
[Send Task] "Enviar registo fotográfico à equipa central"
         ↓
[End Event (None)]
 "Montagem concluída e registo fotográfico enviado"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| M1 | Start Event | `None Start Event` | "Montagem iniciada" | Colaboradores de Loja | Início do sub-processo acionado pelo sub-processo colapsado no diagrama principal. |
| M2 | Tarefa | `Manual Task` | "Afixar cartazes" | Colaboradores de Loja | Trabalho físico manual: afixar materiais impressos nas paredes/pontos de venda. Sem sistema. |
| M3 | Tarefa | `Manual Task` | "Etiquetar artigos em promoção" | Colaboradores de Loja | Colocação manual de etiquetas de preço promocional nos artigos. Trabalho físico. |
| M4 | Tarefa | `Manual Task` | "Reorganizar layout do ponto de venda" | Colaboradores de Loja | Rearrumação física do espaço da loja. Trabalho totalmente manual. |
| M5 | Tarefa | `Send Task` | "Enviar registo fotográfico à equipa central" | Colaboradores de Loja | Envio explícito de mensagem (registo fotográfico) para a equipa central (outra lane/entidade). Send Task porque a ação é o envio de informação. |
| M6 | End Event | `None End Event` | "Montagem concluída e registo fotográfico enviado" | Colaboradores de Loja | Estado final descritivo do sub-processo. |

> **Nota sobre validação:** O enunciado menciona que o registo fotográfico é enviado "para validação". A validação em si não está descrita no sub-processo (não há loop de rejeição mencionado), por isso o sub-processo termina após o envio. A validação poderia ser modelada com um Intermediate Catch Event após o Send Task, mas como o enunciado não especifica consequências de reprovação, fica fora do âmbito do sub-processo.

> **Nota sobre a "quantidade de saídas do sub-processo no diagrama principal":** A regra diz que "A quantidade de fluxos de saída de um sub-processo indica a quantidade de eventos de fim existentes no sub-processo expandido" (Boas Práticas — Fluxos, regra 5). Este sub-processo tem **1 End Event**, logo **1 fluxo de saída** do sub-processo colapsado no diagrama principal.

---

### 5.2 Sub-processo: Análise de Performance

#### Identificação

| Campo | Valor |
|---|---|
| **Nome** | ANÁLISE DE PERFORMANCE |
| **Pool** | Pool própria (diagrama separado) |
| **Lane(s)** | Equipa de Marketing |
| **Trigger de entrada** | Acionado após recolha de dados (task G2 no diagrama principal) |
| **Output de saída** | Relatório final submetido à administração |

#### Fluxo Interno

```
[Start Event (None)]
 "Dados de vendas disponíveis"
         ↓
[User Task] "Calcular ROI da campanha"
         ↓
[User Task] "Comparar resultados com benchmarks históricos"
         ↓
[User Task] "Elaborar relatório final de performance"
         ↓
[Send Task] "Submeter relatório à administração"
         ↓   ══> Message Flow → [Administração] (Black Box Pool)
[End Event (None)]
 "Relatório submetido à administração"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| AP1 | Start Event | `None Start Event` | "Dados de vendas disponíveis" | Equipa de Marketing | Início do sub-processo após a tarefa de recolha de dados do diagrama principal. |
| AP2 | Tarefa | `User Task` | "Calcular ROI da campanha" | Equipa de Marketing | Cálculo realizado pela equipa, provavelmente com suporte do ERP ou ferramentas de análise. |
| AP3 | Tarefa | `User Task` | "Comparar resultados com benchmarks históricos" | Equipa de Marketing | Análise comparativa com dados históricos, processo analítico humano. |
| AP4 | Tarefa | `User Task` | "Elaborar relatório final de performance" | Equipa de Marketing | Criação do documento de relatório. Ação humana com suporte de sistema. |
| AP5 | Tarefa | `Send Task` | "Submeter relatório à administração" | Equipa de Marketing | Envio formal do relatório para a administração (entidade destinatária externa ao sub-processo). |
| AP6 | End Event | `None End Event` | "Relatório submetido à administração" | Equipa de Marketing | Estado final descritivo. |

> **Message Flow no sub-processo expandido:** O Send Task AP5 pode ter um Message Flow para uma pool Black Box "Administração" dentro do diagrama expandido do sub-processo, conforme a regra: "Toda interface com processos participantes externos deve ser realizada por meio de fluxos de mensagem" (Boas Práticas — Pools e Lanes, regra 12).

---

## 6. Inventário Completo de Elementos BPMN

### 6.1 Eventos

| ID | Tipo | Subtipo | Nome | Localização | Símbolo |
|---|---|---|---|---|---|
| E1 | Start Event | None | "Plano trimestral aprovado" | Diagrama principal — Direção de Marketing | Círculo fino, vazio |
| E2 | Intermediate Catch | Message | "Confirmações de receção recebidas" | Diagrama principal — Responsáveis de Loja | Círculo duplo com envelope vazio |
| E3 | Intermediate Catch | Timer | "15 dias decorridos" | Diagrama principal — Direção de Marketing | Círculo duplo com relógio |
| E4 | End Event | None | "Campanha analisada e relatório submetido" | Diagrama principal — Equipa de Marketing | Círculo grosso, vazio |
| E5 | Start Event | None | "Montagem iniciada" | Sub-processo Montagem — Colaboradores de Loja | Círculo fino, vazio |
| E6 | End Event | None | "Montagem concluída e registo fotográfico enviado" | Sub-processo Montagem — Colaboradores de Loja | Círculo grosso, vazio |
| E7 | Start Event | None | "Dados de vendas disponíveis" | Sub-processo Análise — Equipa de Marketing | Círculo fino, vazio |
| E8 | End Event | None | "Relatório submetido à administração" | Sub-processo Análise — Equipa de Marketing | Círculo grosso, vazio |

---

### 6.2 Atividades

#### Tarefas no Diagrama Principal

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| T1 | Manual Task | "Criar materiais gráficos" | Design |
| T2 | User Task | "Submeter materiais para aprovação" | Design |
| T3 | User Task | "Rever materiais com base em feedback" | Design |
| T4 | User Task | "Aprovar materiais gráficos" | Direção de Marketing |
| T5 | User Task | "Configurar promoções no Shopify" | E-commerce |
| T6 | User Task | "Aplicar códigos de desconto" | E-commerce |
| T7 | User Task | "Definir regras de elegibilidade" | E-commerce |
| T8 | User Task | "Realizar testes de validação em staging" | E-commerce |
| T9 | User Task | "Corrigir configuração" | E-commerce |
| T10 | Manual Task | "Preparar kits de comunicação física" | Lojas Físicas |
| T11 | User Task | "Enviar kits às lojas por transportadora" | Lojas Físicas |
| T12 | Send Task | "Notificar responsáveis de loja por email" | Lojas Físicas |
| T13 | User Task | "Autorizar ativação da campanha" | Direção de Marketing |
| T14 | Send Task | "Emitir comunicação oficial a todos os canais" | Direção de Marketing |
| T15 | Service Task | "Recolher dados de vendas do ERP e e-commerce" | Equipa de Marketing |

#### Sub-processos Colapsados no Diagrama Principal

| ID | Nome | Lane | Símbolo |
|---|---|---|---|
| SP1 | "Montagem de Campanha em Loja" | Responsáveis de Loja | Retângulo com `[+]` na base inferior |
| SP2 | "Análise de Performance" | Equipa de Marketing | Retângulo com `[+]` na base inferior |

#### Tarefas no Sub-processo Montagem de Campanha em Loja

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| M2 | Manual Task | "Afixar cartazes" | Colaboradores de Loja |
| M3 | Manual Task | "Etiquetar artigos em promoção" | Colaboradores de Loja |
| M4 | Manual Task | "Reorganizar layout do ponto de venda" | Colaboradores de Loja |
| M5 | Send Task | "Enviar registo fotográfico à equipa central" | Colaboradores de Loja |

#### Tarefas no Sub-processo Análise de Performance

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| AP2 | User Task | "Calcular ROI da campanha" | Equipa de Marketing |
| AP3 | User Task | "Comparar resultados com benchmarks históricos" | Equipa de Marketing |
| AP4 | User Task | "Elaborar relatório final de performance" | Equipa de Marketing |
| AP5 | Send Task | "Submeter relatório à administração" | Equipa de Marketing |

---

### 6.3 Gateways

| ID | Tipo | Nome/Anotação | Localização | Entradas | Saídas |
|---|---|---|---|---|---|
| GW1 | `Parallel Gateway (+)` — divergência | "Lançar 3 fluxos paralelos" | Diagrama principal — Direção de Marketing | 1 | 3 |
| GW2 | `Exclusive Gateway (XOR)` — decisão | "Materiais aprovados?" | Diagrama principal — Direção de Marketing | 1 | 2: `[Aprovados]` / `[Reprovados]` |
| GW3 | `Exclusive Gateway (XOR)` — decisão | "Testes conformes?" | Diagrama principal — E-commerce | 1 | 2: `[Conformes]` / `[Com erros]` |
| GW4 | `Parallel Gateway (+)` — divergência | *(operacional, sem nome)* | Diagrama principal — Lojas Físicas | 1 | 2 |
| GW5 | `Parallel Gateway (+)` — convergência | *(operacional, sem nome)* | Diagrama principal — Lojas Físicas | 2 | 1 |
| GW6 | `Parallel Gateway (+)` — convergência | "Todos os fluxos paralelos concluídos" | Diagrama principal — Direção de Marketing | 3 | 1 |

> **Regra dos gateways paralelos:** Cada gateway de divergência paralela (GW1, GW4) tem a sua contrapartida de convergência (GW6, GW5). Isto é obrigatório: não fechar um parallel gateway aberto é um erro de modelação.

> **Nomeação obrigatória das saídas do XOR:** As saídas dos gateways GW2 e GW3 têm de ser explicitamente nomeadas conforme as boas práticas ("Toda a saída de um gateway deve ser especificada e nomeada").

---

### 6.4 Fluxos

| Tipo | Quando usar | Ocorrências neste processo |
|---|---|---|
| **Sequence Flow** (linha sólida com seta) | Dentro da mesma pool, entre quaisquer elementos (tarefas, eventos, gateways). Pode cruzar lanes. | Todas as ligações internas na pool RetailMax. |
| **Message Flow** (linha tracejada com seta) | Entre pools diferentes apenas. | 1) Send Task T14 → Pool Black Box "Canais/Administração" (opcional no principal). 2) Send Task AP5 → Pool Black Box "Administração" (no sub-processo Análise). |
| **Association** (linha pontilhada) | Ligar artefactos (Data Objects, Data Stores, Anotações de Texto) a elementos de fluxo. | Data Stores ERP e Shopify associados a T15, T5, T6; Anotações de texto em gateways. |

> **Erro a evitar:** Nunca usar Message Flow entre lanes da mesma pool. Nunca usar Sequence Flow entre pools diferentes. (Erros Comuns das guidelines.)

---

### 6.5 Artefactos

| Tipo | Nome | Associado a | Justificação |
|---|---|---|---|
| `Data Store` | "ERP (Dynamics 365)" | T15, T5 (configuração de promoções refletida no ERP) | Dados persistidos para além do processo. A equipa de E-commerce e Marketing acede a dados do ERP. |
| `Data Store` | "Shopify" | T5, T6, T7, T15 | Plataforma de e-commerce onde as promoções são configuradas e de onde são recolhidos dados de vendas. |
| `Text Annotation` | "Todos os 34 responsáveis de loja devem confirmar" | E2 (Intermediate Catch Event) | Clarifica a condição de receção múltipla que não é visualmente óbvia no evento. |
| `Text Annotation` | "Ciclo repete até aprovação" | GW2 (saída [Reprovados]) | Clarifica o comportamento do loop. |
| `Text Annotation` | "Ciclo repete até conformidade" | GW3 (saída [Com erros]) | Clarifica o comportamento do loop. |
| `Text Annotation` | "Plano inclui: calendarização, artigos, mecânicas de desconto, canais" | E1 (Start Event) | Contextualiza o input do processo. |

---

## 7. Convenções de Nomenclatura e Layout

### Nomenclatura

| Elemento | Regra | Exemplos Corretos | Exemplos Incorretos |
|---|---|---|---|
| **Tarefas** | Verbo no infinitivo | "Criar materiais gráficos", "Enviar kits às lojas" | "Criação de materiais", "Materiais gráficos criados" |
| **Sub-processos** | Substantivo seguido de complemento | "Montagem de Campanha em Loja", "Análise de Performance" | "Montar campanha", "Fazer análise" |
| **Eventos** | Verbo no particípio passado | "Plano trimestral aprovado", "15 dias decorridos", "Confirmações recebidas" | "Aprovação do plano", "Esperar 15 dias" |
| **Saídas de Gateways** | Condição descritiva curta | "[Aprovados]", "[Reprovados]", "[Conformes]", "[Com erros]" | "Sim/Não" (demasiado genérico) |
| **Pool** | Nome do processo em MAIÚSCULAS | "LANÇAMENTO DE CAMPANHA PROMOCIONAL" | "RetailMax" ou "lancamento campanha" |
| **Lanes** | Primeira letra maiúscula, restantes minúsculas | "Direção de Marketing", "Equipa de Design" | "DIREÇÃO DE MARKETING", "equipa de design" |

### Layout

| Regra | Aplicação neste processo |
|---|---|
| **Orientação horizontal** | O processo flui da esquerda (Start Event) para a direita (End Event). |
| **Alinhamento** | Tarefas dentro de cada branch paralelo alinhadas horizontalmente na sua lane. Os três branches alinhados verticalmente entre si. |
| **Gateways paralelos** | Alinhados verticalmente com as suas contrapartidas (GW1 alinhado com GW6; GW4 alinhado com GW5). |
| **Loops de retorno** | Setas de retorno desenhadas por baixo ou por cima do fluxo principal, com curvatura clara para não confundir com o fluxo normal. |
| **Sub-processos expandidos** | Em diagramas separados, não sobrepostos no diagrama principal. |

---

## 8. Melhoria Sugerida e Impacto

### Melhoria: Automatização do Sistema de Confirmação de Receção de Materiais pelas Lojas

#### Problema Identificado
O processo fica **suspenso** no Branch C à espera de que todos os 34 responsáveis de loja confirmem a receção dos materiais por email. Esta espera é totalmente manual:
- Não existe visibilidade sobre quais lojas confirmaram e quais não confirmaram.
- Se um responsável se esquecer ou estiver ausente, **todo o processo bloqueia**.
- Não existe mecanismo de reenvio automático de lembretes.
- O tempo médio de bloqueio pode ser de dias, atrasando a sincronização final e consequentemente o lançamento da campanha.

#### Melhoria Proposta
Implementar um **portal de confirmação integrado com o ERP (Dynamics 365)** ou com a plataforma de gestão de lojas, onde:
1. A Equipa de Lojas Físicas regista a expedição dos kits, acionando automaticamente uma notificação push/email para cada responsável de loja.
2. Cada responsável confirma a receção com um clique num link seguro (sem necessidade de redigir email).
3. O sistema agrega automaticamente as confirmações e notifica a equipa central em tempo real sobre o estado (ex.: "28/34 lojas confirmaram").
4. Após um prazo configurável (ex.: 24h), o sistema envia automaticamente um reminder às lojas que ainda não confirmaram.
5. Quando todas as confirmações são recebidas, o sistema dispara automaticamente o próximo passo do processo.

#### Impacto na Modelação BPMN
Na modelação atualizada:
- O `Send Task` T12 passa a ser um `Service Task` integrado com o ERP.
- O `Intermediate Catch Event (Message)` de espera manual é substituído por um `Intermediate Catch Event (Timer)` com timeout + `Service Task` de verificação automática de confirmações, ou modelado como um evento de receção automática do sistema.
- Adiciona-se uma `Boundary Timer Event` na tarefa de confirmação com um fluxo de exceção para reenvio de reminder.

#### Impacto no Processo de Negócio

| Dimensão | Antes da Melhoria | Depois da Melhoria |
|---|---|---|
| **Tempo de espera** | Variável, até vários dias (dependente de ação humana) | Máximo 24-48h com reminders automáticos |
| **Visibilidade** | Nula — a equipa central não sabe quem confirmou | Total — dashboard de confirmações em tempo real |
| **Erros** | Risco de override/esquecimento de confirmação | Eliminado — sistema regista automaticamente |
| **Bloqueio do processo** | Um responsável ausente bloqueia os outros 33 | Reminders automáticos eliminam o bloqueio |
| **Carga manual** | Alta — equipa central faz follow-up individual | Drasticamente reduzida |

---

## 9. Checklist de Validação BPMN

Use esta lista para validar o diagrama final antes da entrega.

### Estrutura Geral
- [ ] O processo está contido numa pool com o nome em MAIÚSCULAS
- [ ] Existe **exatamente um** Start Event em toda a pool
- [ ] Existe pelo menos um End Event na pool
- [ ] Todas as lanes têm pelo menos uma atividade
- [ ] Nenhuma lane tem Start Event próprio (exceto a primeira)

### Conectividade
- [ ] Todos os elementos estão conectados ao fluxo (não há elementos "soltos")
- [ ] Não existe Message Flow entre lanes da mesma pool
- [ ] Não existe Sequence Flow entre pools diferentes
- [ ] Todas as saídas de gateways XOR estão nomeadas
- [ ] Todos os loops têm gateway XOR de controlo (não setas directas de retorno sem gateway)

### Gateways Paralelos
- [ ] O gateway de divergência paralela GW1 tem contrapartida de convergência GW6
- [ ] O gateway de divergência paralela GW4 tem contrapartida de convergência GW5
- [ ] O número de entradas no GW6 (convergência) = número de saídas do GW1 (divergência) = 3

### Eventos
- [ ] Start Events são todos do tipo Catch (nunca Throw)
- [ ] End Events são todos do tipo Throw (nunca Catch)
- [ ] O Timer Intermediate Event (15 dias) está **entre** fluxos, não como marcador de borda de tarefa
- [ ] O Message Intermediate Catch Event está na posição correta (após sincronização do mini-paralelo)

### Sub-processos
- [ ] Ambos os sub-processos têm o símbolo `[+]` no diagrama principal
- [ ] Cada sub-processo tem diagrama expandido separado
- [ ] Cada sub-processo expandido tem Start Event e End Event próprios
- [ ] O número de fluxos de saída do sub-processo colapsado = número de End Events no expandido

### Nomenclatura e Layout
- [ ] Todas as tarefas usam verbo no infinitivo
- [ ] Todos os sub-processos usam substantivo como início de nome
- [ ] Todos os eventos usam verbo no particípio passado
- [ ] O fluxo geral segue da esquerda para a direita
- [ ] Nenhum elemento sobreposto visualmente com outro
- [ ] Anotações de texto adicionadas nos gateways XOR e no Message Catch Event

---

*Documento elaborado com base nas guidelines de BPMN 2.0 do curso INFOR 2025/26 e no enunciado do Trabalho Prático #1 — RetailMax.*

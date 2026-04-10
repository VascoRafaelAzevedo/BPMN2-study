# Processo 5 — Gestão de Reclamações de Clientes
## Guia Completo de Modelação BPMN 2.0

---

## Índice

1. [Visão Geral e Âmbito do Processo](#1-visão-geral-e-âmbito-do-processo)
2. [Análise do Enunciado — Decomposição por Elemento BPMN](#2-análise-do-enunciado--decomposição-por-elemento-bpmn)
3. [Estrutura de Pools e Lanes](#3-estrutura-de-pools-e-lanes)
4. [Diagrama Principal — Fluxo Detalhado](#4-diagrama-principal--fluxo-detalhado)
   - 4.1 [Fase 0 — Início do Processo e Registo](#41-fase-0--início-do-processo-e-registo)
   - 4.2 [Fase 1 — Classificação e Triagem](#42-fase-1--classificação-e-triagem)
   - 4.3 [Branch A — Reclamação de Produto](#43-branch-a--reclamação-de-produto)
   - 4.4 [Branch B — Reclamação de Serviço](#44-branch-b--reclamação-de-serviço)
   - 4.5 [Fase 2 — Convergência e Envio de Proposta](#45-fase-2--convergência-e-envio-de-proposta)
   - 4.6 [Fase 3 — Resposta do Cliente e Desfecho](#46-fase-3--resposta-do-cliente-e-desfecho)
   - 4.7 [Fase 4 — Escalada para a Direção](#47-fase-4--escalada-para-a-direção)
5. [Sub-processos Detalhados](#5-sub-processos-detalhados)
   - 5.1 [Sub-processo: Análise de Produto](#51-sub-processo-análise-de-produto)
   - 5.2 [Processo Complementar: Reporte Mensal de Reclamações](#52-processo-complementar-reporte-mensal-de-reclamações)
6. [Inventário Completo de Elementos BPMN](#6-inventário-completo-de-elementos-bpmn)
7. [Convenções de Nomenclatura e Layout](#7-convenções-de-nomenclatura-e-layout)
8. [Melhoria Sugerida e Impacto](#8-melhoria-sugerida-e-impacto)
9. [Checklist de Validação BPMN](#9-checklist-de-validação-bpmn)

---

## 1. Visão Geral e Âmbito do Processo

| Atributo | Valor |
|---|---|
| **Nome do Processo** | Gestão de Reclamações de Clientes |
| **Número** | Processo 5 |
| **Responsável de Processo** | Departamento de Apoio ao Cliente |
| **Trigger** | Submissão de reclamação por parte de um cliente através de qualquer um dos quatro canais disponíveis |
| **Fim do Processo (instância individual)** | Reclamação encerrada (com sucesso, por ausência de resposta, ou com decisão da direção) |
| **Sistemas Envolvidos** | Plataforma de gestão de reclamações, ERP (Microsoft Dynamics 365) |
| **Participantes Internos** | Apoio ao Cliente, Departamento de Qualidade, Gestão de Canais (Responsáveis de Loja e Coordenadores de Logística), Direção de Apoio ao Cliente, Departamento Jurídico |
| **Participantes Externos** | Cliente (submete reclamação, recebe propostas, responde) |
| **Sub-processos Colapsados** | "Análise de Produto" |
| **Processo Complementar** | "Reporte Mensal de Reclamações" (processo periódico independente, detalhado em 5.2) |
| **SLA de Resposta** | Alta prioridade: 24h; Média prioridade: 3 dias; Baixa prioridade: 7 dias |

### Resumo do Fluxo de Alto Nível

```
[Início (Message)] → [Registar reclamação] → [Classificar por prioridade]
    → [XOR: Natureza?]
         ├── [Produto] → [Abrir ticket] → [Sub-processo: Análise de Produto]
         │                              → [Elaborar proposta c/ base no parecer]
         └── [Serviço] → [Recolher info] → [Solicitar esclarecimento ao canal]
                                         → [Gestão de Canais: Prestar esclarecimento]
                                         → [Elaborar proposta c/ base no esclarecimento]
    → [XOR merge] → [Enviar proposta ao cliente]
    → [Event-Based Gateway]
         ├── [Aceite]         → [Executar resolução] → [Encerrar reclamação] → [Fim: Encerrada com sucesso]
         ├── [Sem resposta]   → [Encerrar automaticamente]  → [Fim: Encerrada por ausência de resposta]
         └── [Rejeitada]      → [Escalar para direção] → [Analisar e decidir]
                                   → [XOR: Jurídico?]
                                        ├── [Sim] → [Analisar juridicamente] → [Comunicar decisão]
                                        └── [Não] → [Comunicar decisão]
                                   → [Fim: Encerrada com decisão da direção]
```

> **Nota sobre o Reporte Mensal:** O sub-processo de Reporte Mensal de Reclamações é acionado no final de cada mês por um timer, independentemente de qualquer instância individual de reclamação. Por esta razão, é modelado como um **processo autónomo e separado** (ver Secção 5.2), com a sua própria pool e Start Event de timer. Incluí-lo como parte do processo individual seria um erro de modelação BPMN, pois cada instância do processo corresponde a uma reclamação, e o reporte agrega dados de todas as instâncias de um mês.

---

## 2. Análise do Enunciado — Decomposição por Elemento BPMN

Esta secção mapeia cada parágrafo do enunciado ao(s) elemento(s) BPMN correto(s) a utilizar.

### Frase 1
> *"Uma reclamação pode ser submetida por um cliente através de quatro canais: email, formulário no website, presencialmente em loja ou através do Livro de Reclamações eletrónico (Portal da Queixa). Independentemente do canal, todas as reclamações são centralizadas na plataforma de gestão de reclamações do departamento de Apoio ao Cliente."*

**Elemento:** `Message Start Event` — O trigger do processo é uma ação **externa** (o cliente submete uma reclamação). Três dos quatro canais são digitais (email, formulário, Portal da Queixa), o que justifica um evento de início do tipo **Message** (envelope). O canal presencial é o único sem mensagem digital, mas como o enunciado explicita que "independentemente do canal, todas as reclamações são centralizadas", o momento de arranque formal do processo é quando a reclamação entra na plataforma — o que pode ser captado por um único evento de início com anotação.

> **Porquê Message Start Event e não None Start Event?** O trigger provém de uma entidade **externa** (o cliente), o que torna o Message Start Event semanticamente mais correto do que o None Start Event (que é reservado para triggers internos sem evento externo associado). O None Start Event seria adequado se o processo fosse lançado por uma decisão interna, como no Processo 3. Aqui, o processo é sempre iniciado por um cliente.

> **Porquê não quatro Start Events separados?** A guideline "Evitar utilizar mais de um evento de início no processo" e "dentro de uma pool só há um evento inicial" proíbem o uso de quatro Start Events. A solução é um único `Message Start Event` com uma Text Annotation descrevendo os quatro canais. O canal presencial, sem mensagem digital, é anotado como caso especial em que o colaborador de loja regista manualmente (produzindo o mesmo input para o processo).

**Nomenclatura:** "Reclamação submetida pelo cliente" (verbo no particípio passado — ver convenções).

**Artefacto associado:** `Text Annotation` — "Canais: email | formulário website | presencial em loja (registo manual pelo colaborador) | Portal da Queixa (Livro de Reclamações eletrónico)"

**Pool Externa:** `Cliente` (Black Box Pool) com `Message Flow` de entrada para o Start Event — representa o cliente como entidade externa que envia a reclamação.

---

### Frase 2
> *"Após registo da reclamação, o agente de apoio ao cliente classifica-a numa de três categorias de prioridade (baixa, média ou alta) com base na natureza do problema e no historial do cliente. A classificação determina o SLA de resposta: 7 dias para prioridade baixa, 3 dias para média e 24 horas para alta."*

**Elementos:**
- `User Task` "Registar reclamação na plataforma de gestão" — primeira tarefa após o Start Event. O agente regista os dados da reclamação no sistema, independentemente do canal de entrada. User Task porque requer interação humana com a plataforma de gestão.
- `User Task` "Classificar reclamação por prioridade" — decisão humana do agente com base no historial do cliente (ERP) e na natureza do problema. É uma **tarefa**, não um gateway: a classificação é uma ação que produz um resultado (a prioridade), o qual é depois usado pelo gateway que se segue.
- `Exclusive Gateway (XOR) — divergência` "Prioridade determinada?" — após a tarefa de classificação, o fluxo bifurca em três caminhos mutuamente exclusivos consoante a prioridade atribuída. **Porquê um XOR e não uma simples anotação?** O SLA determina um prazo de cumprimento que DEVE ser modelado activamente em BPMN para ter valor semântico. Uma `Text Annotation` é apenas documentação informal — não tem qualquer efeito no fluxo do processo e não permite representar o deadline nem o seu incumprimento. O XOR com três caminhos é a única forma de criar os ramos necessários para configurar timers distintos.
  - `[Alta prioridade]` → `Service Task` "Configurar SLA de 24 horas no ticket" → convergência
  - `[Média prioridade]` → `Service Task` "Configurar SLA de 3 dias no ticket" → convergência
  - `[Baixa prioridade]` → `Service Task` "Configurar SLA de 7 dias no ticket" → convergência
- `Exclusive Gateway (XOR) — convergência` "SLA configurado" — os três caminhos de prioridade convergem aqui. XOR convergência porque apenas um dos três caminhos foi executado.
- `Collapsed Sub-process [+]` "Tratamento e Resposta à Reclamação" — envolve todo o tratamento da reclamação desde a triagem por natureza até ao envio da proposta ao cliente (ver detalhe nas secções 4.3–4.5). O sub-processo tem uma **duração máxima** determinada pelo SLA configurado.
- `Boundary Timer Event (Non-Interrupting)` "SLA de resposta excedido" — posicionado na borda do sub-processo "Tratamento e Resposta à Reclamação". Tipo **Non-Interrupting** (linha de borda tracejada) porque o processo NÃO deve ser cancelado se o SLA for ultrapassado — deve continuar até à resolução, MAS em paralelo deve ser lançada uma notificação de incumprimento. O valor do timer é o que foi configurado pelo Service Task do branch de prioridade. Fluxo de exceção → `Service Task` "Notificar supervisor por incumprimento de SLA".

> **Porquê Non-Interrupting e não Interrupting no Boundary Timer do SLA?** O SLA é um compromisso de qualidade, não uma condição de paragem. Se o SLA for ultrapassado, o processo de resolução da reclamação deve **continuar** (o cliente ainda merece resposta), mas o supervisor deve ser avisado para escalada interna. Se fosse Interrupting, o sub-processo seria cancelado ao ultrapassar o prazo, deixando a reclamação sem resposta — o que seria contra os interesses do cliente e da empresa. Compara com os Boundary Timers Interrupting do sub-processo SP1 "Análise de Produto" (prazo máximo absoluto de análise, cujo incumprimento implica prosseguir sem análise completa) e da tarefa B3 (prazo máximo de resposta do canal).

> **Porquê um sub-processo wrapper "Tratamento e Resposta à Reclamação"?** O Boundary Timer Event é um elemento BPMN que apenas pode ser colocado na **borda de uma tarefa ou sub-processo**. Como o SLA cobre a totalidade do tratamento (da triagem por natureza até ao envio da proposta), é necessário encapsular esse conjunto de atividades num único elemento limitado — o sub-processo colapsado. As secções 4.3, 4.4 e 4.5 descrevem o diagrama expandido deste sub-processo.

---

### Frase 3
> *"Em função da natureza da reclamação, o processo bifurca-se"*

**Elemento:** `Exclusive Gateway (XOR) — divergência` "Natureza da reclamação?" — O enunciado diz "em função da natureza". Esta é uma decisão **mutuamente exclusiva**: uma reclamação é de produto OU de serviço, nunca ambas. O XOR é obrigatório aqui porque apenas um dos dois caminhos é executado. Um gateway paralelo (AND) seria errado porque implicaria execução simultânea de ambos os branches; um gateway inclusivo (OR) seria errado porque implicaria que ambos podem ser executados.

**Saídas do gateway:**
- `[Produto]` → Branch A
- `[Serviço]` → Branch B

> **Regra aplicada:** "Toda a saída de um gateway deve ser especificada e nomeada" (Boas Práticas — Gateways, regra 7). As condições das saídas refletem o resultado da tarefa imediatamente anterior ("Classificar reclamação"), conforme a regra "As ações definidas num gateway são os resultados de uma atividade imediatamente anterior" (regra 4).

---

### Frase 4 (Branch A — Produto)
> *"o agente abre um ticket interno e encaminha para o departamento de qualidade, que executa um sub-processo de Análise de Produto que inclui a requisição de amostra do artigo, análise laboratorial interna e elaboração de parecer técnico. Este sub-processo tem uma duração máxima de 5 dias úteis. O parecer é devolvido ao agente de apoio ao cliente, que com base nele propõe uma resolução ao cliente: substituição do artigo, reembolso total ou voucher de compensação."*

**Elementos:**
- `User Task` "Abrir ticket e encaminhar para o departamento de qualidade" — ação humana do agente no sistema de gestão de reclamações.
- `Collapsed Sub-process [+]` "Análise de Produto" — o enunciado nomeia explicitamente um sub-processo com atividades internas definidas. Deve ser modelado como sub-processo colapsado no diagrama principal (com símbolo `[+]`), com detalhe em diagrama separado (ver Secção 5.1). O sub-processo fica na lane do Departamento de Qualidade porque é essa equipa que o executa.
- `Boundary Timer Event (Interrupting)` "5 dias úteis excedidos" — o enunciado especifica uma "duração máxima de 5 dias úteis". A guideline diz: "Quando utilizamos o evento do tipo timer na borda de uma tarefa, estamos a indicar o tempo para finalização da execução dessa tarefa. Caso não ocorra a finalização da tarefa no tempo indicado deve ser criado um fluxo de exceção." O Boundary Timer Event posicionado na borda do sub-processo colapsado SP1 cumpre esta função. É **Interrupting** (interrompe o sub-processo) porque "duração máxima" implica um limite rígido. O fluxo de exceção leva a "Registar atraso e prosseguir com parecer parcial disponível" (a tarefa T_E5, ver secção 4.3).
- `User Task` "Elaborar proposta de resolução com base no parecer técnico" — o agente analisa o parecer e elabora uma das três propostas (substituição, reembolso ou voucher). A escolha da proposta é feita pelo agente, não modelada como gateway — a proposta é o output da tarefa, não uma bifurcação de fluxo (uma reclamação tem sempre uma e só uma proposta de resolução).

---

### Frase 5 (Branch B — Serviço)
> *"o agente recolhe toda a informação relevante e contacta diretamente o responsável pelo canal em causa (responsável de loja ou coordenador de logística) solicitando esclarecimento por email. O processo fica suspenso até receber resposta, com um prazo máximo de 2 dias úteis. Com base na resposta recebida, o agente formula uma proposta de resolução."*

**Elementos:**
- `User Task` "Recolher informação sobre a reclamação de serviço" — ação do agente para reunir todos os dados antes de contactar o responsável.
- `User Task` "Solicitar esclarecimento ao responsável de canal" — o agente envia o pedido (por email interno) ao responsável. Como o responsável de loja/coordenador de logística é um colaborador **interno** da RetailMax (modelado na lane Gestão de Canais **dentro da mesma pool**), esta tarefa é seguida por um `Sequence Flow` para a lane de Gestão de Canais. **Não se usa Send Task nem Message Flow** dentro da mesma pool — esse seria um erro de modelação (Erros Comuns: "Entre lanes da mesma pool não fazer message flow").
- `User Task` "Prestar esclarecimento sobre o caso" (na lane Gestão de Canais) — o responsável de loja ou coordenador de logística presta o esclarecimento solicitado. O enunciado diz "o processo fica suspenso até receber resposta" — na modelação BPMN, com o responsável na mesma pool, a "suspensão" é representada pelo facto de o fluxo de sequência estar na lane Gestão de Canais a aguardar a conclusão desta tarefa.
- `Boundary Timer Event (Interrupting)` "2 dias úteis excedidos" — posicionado na borda da tarefa "Prestar esclarecimento sobre o caso". Representa o prazo máximo de 2 dias úteis para a resposta. Se o prazo for excedido: fluxo de exceção → `User Task` "Registar falta de resposta do canal e prosseguir" (Apoio ao Cliente) → converge para a tarefa de elaboração de proposta.
- `User Task` "Elaborar proposta de resolução com base no esclarecimento recebido" — o agente elabora a proposta após receber o esclarecimento (ou sem ele, no caso de excesso do prazo).

---

### Frase 6
> *"Em ambos os casos, a proposta de resolução é enviada ao cliente por email ou por carta, conforme a preferência indicada pelo cliente no momento da reclamação."*

**Elementos:**
- `Exclusive Gateway (XOR) — convergência` — merge dos dois branches (A e B). Como os dois branches foram originados por um XOR de divergência, o gateway de convergência deve ser igualmente um **XOR** (cada instância do processo passou por apenas um dos dois caminhos). Não se usa um gateway paralelo (AND) para convergir branches mutuamente exclusivos — esse seria um erro de modelação que causaria deadlock.
- `Send Task` "Enviar proposta de resolução ao cliente" — envia a proposta ao cliente (entidade **externa**). Send Task é o tipo correto para envio ativo de mensagem para fora da pool. O meio de envio (email ou carta) é determinado pela preferência do cliente, registada no sistema. Esta nuance pode ser captada por uma `Text Annotation` associada à tarefa: "Meio de envio conforme preferência do cliente registada na plataforma (email ou carta)". Uma bifurcação XOR para email/carta seria excessiva porque não muda o fluxo lógico — é apenas um detalhe operacional da tarefa.
- `Message Flow` do Send Task para a pool Black Box **Cliente** — a proposta sai da pool RetailMax e chega ao cliente externo.

---

### Frase 7
> *"O processo aguarda a resposta do cliente durante 5 dias corridos. Se o cliente aceitar, a resolução é executada e a reclamação é encerrada. Se o cliente não responder no prazo, a reclamação é automaticamente encerrada como 'sem resposta'. Se o cliente rejeitar a proposta, a reclamação é escalada para o diretor de apoio ao cliente..."*

**Elemento:** `Event-Based Gateway (EBG)` — O próximo passo do processo depende de **qual evento ocorre primeiro** entre três possibilidades mutuamente exclusivas: aceitação, não resposta (timer) ou rejeição. Esta é exatamente a semântica do Event-Based Gateway, descrito nas guidelines como: "O que determina a sequência do fluxo é a ocorrência de um evento. Deve ser utilizado quando os próximos passos dependem de eventos distintos."

Após o Event-Based Gateway, os três caminhos são:

**Caminho Aceitação:**
- `Intermediate Catch Event (Message)` "Proposta aceite pelo cliente" — recebe a mensagem de aceitação do cliente (pool Cliente via Message Flow).
- `User Task` "Executar resolução" — o agente executa a resolução acordada (envio de novo artigo, processamento de reembolso, emissão de voucher). User Task porque envolve ação humana com suporte do ERP/plataforma.
- `Service Task` "Encerrar reclamação na plataforma" — encerramento automático do ticket no sistema. Service Task porque o sistema efetua a atualização de estado sem intervenção humana adicional.
- `End Event (None)` "Reclamação encerrada com sucesso"

**Caminho Sem Resposta:**
- `Intermediate Catch Event (Timer)` "5 dias corridos decorridos sem resposta do cliente" — após 5 dias sem mensagem do cliente, este evento dispara.
- `Service Task` "Encerrar reclamação automaticamente como 'sem resposta'" — o sistema encerra o ticket com o estado "sem resposta". Service Task porque o encerramento é automático, sem intervenção humana.
- `End Event (None)` "Reclamação encerrada por ausência de resposta"

**Caminho Rejeição:**
- `Intermediate Catch Event (Message)` "Proposta rejeitada pelo cliente" — recebe a mensagem de rejeição do cliente.
- `User Task` "Escalar reclamação para a Direção de Apoio ao Cliente" — o agente faz a escalada formal no sistema.
- (continua no Branch de Escalada — Fase 4)

> **Porquê Event-Based Gateway e não XOR?** O XOR roteia com base em **dados/condições já conhecidas** (resultados de uma tarefa anterior). O Event-Based Gateway roteia com base em **qual evento ocorre primeiro** no futuro. Aqui, no momento em que a proposta é enviada, **não se sabe** se o cliente irá aceitar, rejeitar ou ignorar — o processo aguarda passivamente por eventos externos. Um XOR gateway após uma tarefa "esperar resposta" seria tecnicamente possível mas menos rigoroso: implicaria que a decisão é tomada pelo processo internamente, quando na realidade é acionada por eventos externos (mensagem do cliente ou passagem do tempo). O Event-Based Gateway é o elemento BPMN 2.0 correto para este padrão de "receive and route".

> **Importante — posição dos Intermediate Events após o EBG:** As guidelines dizem "Quando é para indicar um delay não meter o relógio no canto da task meter entre o fluxo entre tasks". Os três Intermediate Catch Events (2 Message + 1 Timer) são posicionados **imediatamente a seguir** ao Event-Based Gateway, no fluxo, não como marcadores de borda de qualquer tarefa.

---

### Frase 8
> *"a reclamação é escalada para o diretor de apoio ao cliente, que analisa o caso e decide em última instância, podendo envolver o departamento jurídico se necessário."*

**Elementos:**
- `User Task` "Analisar caso e tomar decisão final" (lane Direção de Apoio ao Cliente) — o Diretor analisa todos os dados e toma a decisão final.
- `Exclusive Gateway (XOR)` "Envolvimento jurídico necessário?" — decisão binária mutuamente exclusiva: envolver ou não envolver o Departamento Jurídico. XOR correto porque apenas um dos caminhos é seguido.
  - `[Sim]` → `User Task` "Analisar caso juridicamente" (lane Departamento Jurídico) → converge
  - `[Não]` → direto para convergência
- `Exclusive Gateway (XOR) — convergência` — merge dos dois sub-caminhos da escalada.
- `Send Task` "Comunicar decisão final ao cliente" (lane Direção de Apoio ao Cliente) — a decisão final é comunicada ao cliente pelo diretor. Send Task porque é um envio ativo para uma entidade externa (pool Cliente).
- `Message Flow` do Send Task para a pool Black Box **Cliente**.
- `End Event (None)` "Reclamação encerrada com decisão da direção"

---

### Frase 9
> *"No final do mês, o departamento de apoio ao cliente executa um sub-processo de Reporte Mensal de Reclamações que agrega todos os casos encerrados, calcula indicadores de qualidade (...) e envia o relatório por email à administração e aos diretores de departamento."*

**Elemento:** `Timer Start Event` + `Collapsed Sub-process [+]` "Reporte Mensal de Reclamações" — num **processo separado e autónomo**.

> **Porquê um processo separado e não um sub-processo do processo principal?** O Reporte Mensal é acionado por um **timer mensal**, independentemente de qualquer instância de reclamação individual. Em BPMN 2.0, uma instância do processo de gestão de reclamações corresponde a **uma** reclamação — o processo inicia quando uma reclamação é submetida e termina quando é encerrada. O Reporte Mensal não pertence a nenhuma instância individual: agrega dados de **todas** as instâncias do mês. Ter dois Start Events na mesma pool violaria a regra "dentro de uma pool só há um evento inicial" (Erros Comuns). A solução correta é modelar o Reporte Mensal como um processo totalmente separado, com a sua própria pool, o seu próprio Timer Start Event e o seu próprio End Event. Este processo complementar é descrito em detalhe na Secção 5.2.

---

## 3. Estrutura de Pools e Lanes

### 3.1 Pool Principal

| Campo | Valor |
|---|---|
| **Nome da Pool** | GESTÃO DE RECLAMAÇÕES DE CLIENTES |
| **Entidade** | RetailMax |
| **Notação do nome** | Todo em maiúsculas (nome do processo, conforme boas práticas) |

> **Regra aplicada:** "O processo deverá estar contido numa piscina com o nome do processo em maiúsculas" (Boas Práticas — Pools e Lanes, regra 3).

---

### 3.2 Lanes e Justificação

| # | Nome da Lane | Justificação |
|---|---|---|
| 1 | **Apoio ao Cliente** | Lane principal: os agentes registam, classificam, gerem, comunicam e encerram todas as reclamações. Detém o único Start Event e a maioria dos End Events. Posicionada no topo por ser a lane de controlo e coordenação do processo. |
| 2 | **Departamento de Qualidade** | Executa o sub-processo de Análise de Produto para reclamações de natureza técnica. Unidade funcional distinta com competências laboratoriais específicas. Separada porque o fluxo entra nesta lane (via ticket encaminhado) e sai (retornando ao Apoio ao Cliente com o parecer). |
| 3 | **Gestão de Canais** | Agrupa os Responsáveis de Loja e os Coordenadores de Logística — os interlocutores internos responsáveis pelos canais em questão nas reclamações de serviço. São colaboradores internos da RetailMax, pelo que pertencem à mesma pool (comunicação via Sequence Flow). A designação "Gestão de Canais" é uma abstração unificadora conforme a regra de padronização de lanes (Boas Práticas — Pools e Lanes, regra 9). |
| 4 | **Direção de Apoio ao Cliente** | O Diretor de Apoio ao Cliente intervém exclusivamente no caminho de escalada, após rejeição da proposta pelo cliente. Separado da lane operacional (Apoio ao Cliente) porque representa um nível hierárquico distinto com autoridade de decisão final. |
| 5 | **Departamento Jurídico** | Envolvido apenas no sub-caminho de escalada quando o Diretor considera necessário. Separado porque representa uma unidade organizacional especializada com intervenção condicional e explicitamente nomeada no enunciado. |

> **Regras aplicadas:**
> - As lanes representam unidades organizacionais (departamentos/equipas) — nunca cargos individuais nem sistemas (Boas Práticas — Pools e Lanes, regras 1, 6, 7).
> - "Gestão de Canais" unifica dois tipos de responsáveis (de loja e de logística) sob uma designação de departamento, mantendo coerência com as restantes lanes (regra 9).
> - Apenas a lane Apoio ao Cliente tem o Start Event — as restantes lanes não têm eventos de início próprios (regra 4 e Erros Comuns: "dentro de uma pool só há um evento inicial").
> - "As lanes devem ter nomes com a primeira letra maiúscula e as demais minúsculas" (regra 8).

---

### 3.3 Pools Externas (Participantes Externos)

| Pool Externa | Tipo | Justificação |
|---|---|---|
| **Cliente** | Black Box Pool | O cliente é a entidade externa que submete a reclamação, recebe propostas de resolução e comunica a sua decisão (aceitar/rejeitar). A pool é Black Box porque o processo interno do cliente (a forma como recebe e processa as comunicações) é desconhecido e irrelevante para a modelação. As comunicações são representadas por `Message Flow` (linha tracejada com seta) nos dois sentidos. |
| **Administração e Diretores de Departamento** | Black Box Pool | Destinatários do relatório mensal no processo complementar (Secção 5.2). Entidades internas à empresa mas externas ao processo de gestão de reclamações. Recebem o relatório via `Message Flow`. |

> **Regra aplicada:** "Toda interface com processos participantes externos deve ser realizada por meio de fluxos de mensagem" (Boas Práticas — Pools e Lanes, regra 12). "Fluxo de mensagens não são utilizados dentro ou entre as Lanes de uma Pool (apenas entre Pools)" (Erros Comuns). As comunicações com o Cliente usam Message Flow; as comunicações internas entre lanes usam Sequence Flow.

---

## 4. Diagrama Principal — Fluxo Detalhado

### 4.1 Fase 0 — Início do Processo e Registo

```
[Cliente] ══════════════════> (Message Flow de entrada)
                                         ↓
(Lane: Apoio ao Cliente)    [Message Start Event]
                             "Reclamação submetida pelo cliente"
                                         ↓
                             [User Task]
                             "Registar reclamação na plataforma de gestão"
```

| Elemento | Tipo | Nome | Lane | Justificação |
|---|---|---|---|---|
| Evento de Início | `Message Start Event` | "Reclamação submetida pelo cliente" | Apoio ao Cliente | O trigger é externo (ação do cliente). O Message Start Event é o tipo correto quando o processo é iniciado por uma mensagem de uma entidade externa. Contrariamente ao Processo 3 (trigger interno), aqui a reclamação vem de fora da organização. Verbo no particípio passado conforme convenção. |
| Tarefa | `User Task` | "Registar reclamação na plataforma de gestão" | Apoio ao Cliente | O agente regista os dados da reclamação no sistema de gestão, independentemente do canal de entrada. User Task porque envolve interação humana com a plataforma de gestão. |

> **Anotações sugeridas:**
> - No Start Event: `Text Annotation` — "Canais: email | formulário website | presencial em loja (registo manual pelo colaborador) | Portal da Queixa"
> - No Start Event: `Message Flow` de entrada da pool Black Box **Cliente** (representa a chegada da reclamação por canais digitais; o canal presencial é captado pelo mesmo evento por simplificação e extensão da nota).

---

### 4.2 Fase 1 — Classificação, Configuração de SLA e Início do Tratamento

```
[Classificar reclamação por prioridade]
               ↓
[XOR Gateway] "Prioridade determinada?"
├── [Alta prioridade]  → [Service Task] "Configurar SLA de 24 horas no ticket"  ─┐
├── [Média prioridade] → [Service Task] "Configurar SLA de 3 dias no ticket"    ─┤
└── [Baixa prioridade] → [Service Task] "Configurar SLA de 7 dias no ticket"    ─┘
                                                                                  ↓
                                                              [XOR convergência] "SLA configurado"
                                                                                  ↓
                                                  ┌──────────────────────────────────────────────┐
                                                  │ [Sub-processo Colapsado +]                   │
                                                  │ "Tratamento e Resposta à Reclamação"         │
                                                  │  (interior descrito nas secções 4.3–4.5)     │
                                                  └──────────────────────────────────────────────┘
                                                        │
                                                        ├─ [Boundary Timer Event (Non-Interrupting)]
                                                        │   "SLA de resposta excedido"
                                                        │             ↓ (fluxo paralelo de exceção)
                                                        │   [Service Task] "Notificar supervisor
                                                        │    por incumprimento de SLA"
                                                        │             ↓
                                                        │   [End Event] (fluxo de exceção encerrado)
                                                        │
                                                        └─ (fluxo normal de saída do sub-processo)
                                                                      ↓
                                                  (continua para Fase 3 — Resposta do Cliente)
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| F1 | Tarefa | `User Task` | "Classificar reclamação por prioridade" | Apoio ao Cliente | O agente toma uma decisão com base na análise do problema e no historial do cliente (ERP). User Task porque é uma ação humana mediada pelo sistema. A tarefa produz um resultado (a prioridade) que alimenta o gateway XOR seguinte. |
| F2 | Gateway | `Exclusive Gateway (XOR)` — divergência | "Prioridade determinada?" | Apoio ao Cliente | O SLA deve ser **modelado activamente** em BPMN para ter valor semântico. Uma simples `Text Annotation` é documentação informal sem efeito no fluxo. O XOR de 3 saídas permite criar os três ramos necessários para configurar timers distintos. Os três ramos são mutuamente exclusivos — uma reclamação só pode ter uma prioridade. |
| F3 | Tarefa | `Service Task` | "Configurar SLA de 24 horas no ticket" | Apoio ao Cliente | Service Task porque é uma operação automática de sistema (atualizar o campo de SLA no ticket do sistema de gestão de reclamações). Não requer intervenção humana. Executada quando prioridade = Alta. |
| F4 | Tarefa | `Service Task` | "Configurar SLA de 3 dias no ticket" | Apoio ao Cliente | Idem, para prioridade = Média. |
| F5 | Tarefa | `Service Task` | "Configurar SLA de 7 dias no ticket" | Apoio ao Cliente | Idem, para prioridade = Baixa. |
| F6 | Gateway | `Exclusive Gateway (XOR)` — convergência | "SLA configurado" | Apoio ao Cliente | Os três ramos de prioridade confluem aqui. XOR convergência obrigatória para fechar o XOR de divergência F2. Apenas um dos três caminhos foi percorrido. |
| SP_TR | Sub-processo | `Collapsed Sub-process [+]` | "Tratamento e Resposta à Reclamação" | Apoio ao Cliente | Encapsula toda a lógica de tratamento (triagem por natureza, análise, elaboração e envio da proposta — secções 4.3–4.5). A razão de existência deste wrapper é permitir colocar o Boundary Timer de SLA na borda de **um único elemento** que abranja todo o tratamento. Sem este sub-processo não seria possível em BPMN 2.0 associar um único timer a um conjunto de atividades. |
| BT_SLA | Evento | `Boundary Timer Event (Non-Interrupting)` | "SLA de resposta excedido" | *(borda do SP_TR)* | O valor do timer é o que foi configurado pelo Service Task F3/F4/F5. Tipo **Non-Interrupting** (linha de borda tracejada, sem cancelamento do token principal): o processo de tratamento NÃO deve ser interrompido se o SLA for ultrapassado — o cliente continua a merecer resposta. Em paralelo, o fluxo de exceção notifica o supervisor. Contrasta com os Boundary Timers **Interrupting** do sub-processo SP1 (análise de produto, prazo rígido) e da tarefa B3 (resposta do canal, prazo rígido). |
| F7 | Tarefa | `Service Task` | "Notificar supervisor por incumprimento de SLA" | Apoio ao Cliente | Fluxo de exceção do Boundary Timer BT_SLA. Service Task porque é o envio automático de uma notificação por sistema (email ou alerta no dashboard de gestão). Não requer interação humana. |

> **Saídas do gateway F2 devem ser nomeadas:**
> - Saída 1: `[Alta prioridade]` → F3 (SLA 24 horas — ex.: produto defeituoso com perigo de saúde, erro de cobrança)
> - Saída 2: `[Média prioridade]` → F4 (SLA 3 dias — ex.: atraso na entrega, produto não conforme com descrição)
> - Saída 3: `[Baixa prioridade]` → F5 (SLA 7 dias — ex.: questão de atendimento em loja, dúvida sobre encomenda)

> **Nota sobre o End Event do fluxo de exceção BT_SLA:** O fluxo de exceção Non-Interrupting termina num End Event próprio (evento de fim do ramo de exceção). Este End Event encerra apenas o **token de exceção** — o token principal do sub-processo SP_TR continua a sua execução. Este padrão é consistente com as guidelines (Erros Comuns: os End Events encerram o token do ramo em que se encontram, não o processo inteiro).

> **Data Object:** A tarefa F1 pode ter um `Data Object` de entrada "Historial do cliente" lido do ERP, e um `Data Object` de saída "Reclamação classificada com prioridade" que alimenta o gateway F2.

---

### 4.3 Branch A — Reclamação de Produto *(interior do SP "Tratamento e Resposta à Reclamação")*

> **Nota de contexto:** Esta secção descreve o Branch A da **divergência por natureza** dentro do sub-processo colapsado SP_TR "Tratamento e Resposta à Reclamação" (introduzido na secção 4.2). O gateway "Natureza da reclamação?" que abre este branch é o elemento F8 descrito na secção 4.5.

**Lane principal de execução:** Departamento de Qualidade | **Lane de acompanhamento:** Apoio ao Cliente

```
(Lane: Apoio ao Cliente)
[User Task] "Abrir ticket de reclamação de produto"
               ↓
[User Task] "Encaminhar ticket para o Departamento de Qualidade"
               ↓ (fluxo atravessa para lane Departamento de Qualidade)
(Lane: Departamento de Qualidade)
[Sub-processo Colapsado +] "Análise de Produto"
               │
               ├─ [Boundary Timer Event (Interrupting)] "5 dias úteis excedidos"
               │            ↓ (fluxo de exceção — atravessa para Apoio ao Cliente)
               │  [User Task] "Registar atraso e prosseguir com parecer parcial disponível"
               │            ↓
               └─ (fluxo normal de saída do sub-processo)
                            ↓
               [XOR convergência] (merge do fluxo normal e do fluxo de exceção)
                            ↓
(Lane: Apoio ao Cliente)
[User Task] "Elaborar proposta de resolução com base no parecer técnico"
               ↓
     (Branch A concluído — converge para gateway de merge da natureza)
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| A1 | Tarefa | `User Task` | "Abrir ticket de reclamação de produto" | Apoio ao Cliente | O agente abre o ticket no sistema de gestão de reclamações, preenchendo os campos de natureza (produto), tipo de defeito, referência do artigo e historial do cliente. User Task porque requer interação humana com a plataforma. Esta tarefa precede logicamente o encaminhamento — o ticket deve existir antes de ser encaminhado. |
| A2 | Tarefa | `User Task` | "Encaminhar ticket para o Departamento de Qualidade" | Apoio ao Cliente | **Tarefa separada de A1.** O encaminhamento é uma ação distinta (ex.: atribuição de responsável no sistema, envio de notificação ao Departamento de Qualidade, marcação do ticket como "aguarda análise técnica"). Modelar como tarefa separada torna explícito **quem faz o quê**: A1 é criação de registo, A2 é comunicação interna de atribuição. Não se usa `Send Task` porque o Departamento de Qualidade é uma lane da mesma pool RetailMax — a comunicação é interna via Sequence Flow, não Message Flow. |
| A3 | Sub-processo | `Collapsed Sub-process [+]` | "Análise de Produto" | Departamento de Qualidade | Sub-processo nomeado explicitamente no enunciado com atividades internas detalhadas. Colapsado no diagrama principal, expandido em diagrama separado (Secção 5.1). O símbolo `[+]` na base inferior identifica este elemento. |
| A4 | Evento | `Boundary Timer Event (Interrupting)` | "5 dias úteis excedidos" | *(borda do SP A3)* | O enunciado especifica "duração máxima de 5 dias úteis". Tipo **Interrupting** porque "duração máxima" implica um limite rígido que cancela o sub-processo se excedido. Símbolo: relógio na borda do sub-processo A3, com linha de borda contínua (não tracejada — Interrupting). |
| A5 | Tarefa | `User Task` | "Registar atraso e prosseguir com parecer parcial disponível" | Apoio ao Cliente | Fluxo de exceção quando o prazo de 5 dias é excedido. O agente regista o incidente e procede com o parecer parcialmente concluído para não bloquear o processo indefinidamente. |
| A6 | Gateway | `Exclusive Gateway (XOR)` — convergência | *(sem nome — convergência operacional)* | Apoio ao Cliente | Merge do fluxo normal de saída do sub-processo A3 com o fluxo de exceção A5. XOR porque apenas um dos dois caminhos terá ocorrido. |
| A7 | Tarefa | `User Task` | "Elaborar proposta de resolução com base no parecer técnico" | Apoio ao Cliente | O agente formula a proposta com base no parecer técnico (substituição do artigo, reembolso total ou voucher de compensação). A escolha da proposta é interna à tarefa — não justifica bifurcação de fluxo adicional. |

> **Regras aplicadas:**
> - O Boundary Timer Event (A4) está na **borda do sub-processo colapsado** A3, não entre fluxos — representa o tempo de execução do sub-processo (Erros Comuns: "Quando é para indicar um delay não meter o relógio no canto da task").
> - A separação A1/A2 segue a regra de granularidade: cada tarefa deve corresponder a uma **ação atómica e responsabilidade clara**. "Abrir ticket" (A1) é criação de dados; "Encaminhar" (A2) é comunicação e atribuição — ações de natureza distinta.
> - O fluxo de exceção (A4 → A5 → A6) usa **Sequence Flow**, não Message Flow — mesmo cruzando lanes, estamos dentro da mesma pool.

> **Anotação sugerida em A7:** "Possíveis resoluções: substituição do artigo | reembolso total | voucher de compensação"

---

### 4.4 Branch B — Reclamação de Serviço *(interior do SP "Tratamento e Resposta à Reclamação")*

> **Nota de contexto:** Esta secção descreve o Branch B da **divergência por natureza** dentro do sub-processo colapsado SP_TR. O gateway "Natureza da reclamação?" que abre este branch é o mesmo elemento F8 da secção 4.5.

**Lane principal:** Apoio ao Cliente | **Lane de interação:** Gestão de Canais

```
(Lane: Apoio ao Cliente)
[User Task] "Recolher informação sobre a reclamação de serviço"
               ↓
[XOR Gateway] "Canal em causa?"
├── [Loja física]       → [User Task] "Contactar responsável de loja"          ─┐
└── [Entrega/Logística] → [User Task] "Contactar coordenador de logística"     ─┘
                                                                                 ↓
                                                         [XOR convergência] "Responsável contactado"
                                                                                 ↓ (fluxo atravessa para lane Gestão de Canais)
(Lane: Gestão de Canais)
[User Task] "Prestar esclarecimento sobre o caso"
               │
               ├─ [Boundary Timer Event (Interrupting)] "2 dias úteis excedidos"
               │            ↓ (fluxo de exceção — atravessa para Apoio ao Cliente)
               │  [User Task] "Registar falta de resposta do canal e prosseguir"
               │            ↓
               └─ (fluxo normal de saída da tarefa)
                            ↓
               [XOR convergência] (merge fluxo normal e fluxo de exceção)
                            ↓
(Lane: Apoio ao Cliente)
[User Task] "Elaborar proposta de resolução com base no esclarecimento recebido"
               ↓
     (Branch B concluído — converge para gateway de merge da natureza)
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| B1 | Tarefa | `User Task` | "Recolher informação sobre a reclamação de serviço" | Apoio ao Cliente | O agente reúne todos os dados relevantes (encomenda, registo de atendimento, histórico de entrega) antes de contactar o responsável. User Task com acesso ao ERP e WMS. |
| B2 | Gateway | `Exclusive Gateway (XOR)` — divergência | "Canal em causa?" | Apoio ao Cliente | **Porquê um XOR aqui?** O responsável a contactar é distinto consoante o tipo de canal: reclamações de loja física são da responsabilidade do **Responsável de Loja** (gestão presencial, registo de atendimento), enquanto reclamações de entrega/encomenda são da responsabilidade do **Coordenador de Logística** (WMS, rotas, parceiros de entrega). Modelar os dois como "responsável de canal" genérico num único fluxo oculta uma decisão real de roteamento com consequências operacionais distintas. XOR porque o canal da reclamação é mutuamente exclusivo — uma reclamação de serviço é de loja OU de logística. |
| B3 | Tarefa | `User Task` | "Contactar responsável de loja" | Apoio ao Cliente | O agente de apoio contacta o responsável de loja por email ou sistema interno, solicitando o esclarecimento sobre o incidente de atendimento. User Task porque a comunicação é iniciada pelo agente (não pelo sistema automaticamente). Executada na lane **Apoio ao Cliente** porque quem faz o contacto é o agente, não o responsável de loja. |
| B4 | Tarefa | `User Task` | "Contactar coordenador de logística" | Apoio ao Cliente | Idem, para reclamações de entrega/logística. O agente contacta o coordenador de logística com a referência da encomenda e os dados da reclamação. |
| B5 | Gateway | `Exclusive Gateway (XOR)` — convergência | "Responsável contactado" | Apoio ao Cliente | Merge dos dois ramos de contacto. XOR convergência porque apenas um dos dois responsáveis foi contactado. |
| B6 | Tarefa | `User Task` | "Prestar esclarecimento sobre o caso" | Gestão de Canais | O responsável de loja ou coordenador de logística analisa o caso e fornece o esclarecimento pedido. User Task porque é uma ação humana que pode envolver consulta de sistemas (ERP, WMS, registos de loja). Esta tarefa representa a ação do **responsável** que foi contactado — por isso pertence à lane **Gestão de Canais** (que engloba ambos os tipos de responsável). |
| B7 | Evento | `Boundary Timer Event (Interrupting)` | "2 dias úteis excedidos" | *(borda da tarefa B6)* | O enunciado diz "prazo máximo de 2 dias úteis". Boundary Timer Interrupting na tarefa B6: se o responsável não prestar o esclarecimento em 2 dias, a tarefa é interrompida e o fluxo de exceção é ativado. Tipo **Interrupting** porque o prazo máximo é um limite rígido (a tarefa é cancelada). |
| B8 | Tarefa | `User Task` | "Registar falta de resposta do canal e prosseguir" | Apoio ao Cliente | Fluxo de exceção: o agente regista o incidente de não resposta e prossegue com a informação disponível. Permite desbloquear o processo sem depender da resposta que não chegou no prazo. |
| B9 | Gateway | `Exclusive Gateway (XOR)` — convergência | *(sem nome — convergência operacional)* | Apoio ao Cliente | Merge do fluxo normal (B6 concluída) com o fluxo de exceção (B8). XOR porque apenas um dos dois caminhos terá ocorrido. |
| B10 | Tarefa | `User Task` | "Elaborar proposta de resolução com base no esclarecimento recebido" | Apoio ao Cliente | O agente formula a proposta (compensação por atraso, correção de encomenda, esclarecimento de atendimento) com base no esclarecimento do responsável de canal ou, na ausência deste, com a informação disponível. |

> **Saídas do gateway B2 devem ser nomeadas:**
> - Saída 1: `[Loja física]` → B3 (reclamação de atendimento presencial, processo de devolução em loja, etc.)
> - Saída 2: `[Entrega/Logística]` → B4 (atraso na entrega, encomenda errada, dano na entrega, etc.)

> **Nota sobre a lane "Gestão de Canais":** Esta lane agrupa os **Responsáveis de Loja** e os **Coordenadores de Logística** sob um nome unificado de lane, porque são ambos responsáveis pela gestão de canais de contacto com o cliente. A distinção entre os dois perfis é feita **dentro do fluxo** pelo XOR B2 — não pela estrutura de lanes (multiplicar lanes por perfil criaria um excesso de swimlanes para papéis com o mesmo tipo de interação no processo).

> **Nota de Data Store:** O ERP (Dynamics 365) pode ser representado como `Data Store` associado a B1 (consulta de histórico de encomendas); o WMS pode ser associado a B4 (dados de entrega para logística).

---

### 4.5 Fase 2 — Natureza, Convergência e Envio de Proposta *(interior do SP "Tratamento e Resposta à Reclamação")*

> **Nota de contexto:** Esta secção descreve a estrutura interna do sub-processo colapsado SP_TR "Tratamento e Resposta à Reclamação". O gateway "Natureza da reclamação?" (F8) é o gateway que abre os Branches A e B descritos nas secções 4.3 e 4.4. O Send Task de envio de proposta ao cliente é a **última tarefa do sub-processo** SP_TR — quando este termina, o token sai do sub-processo colapsado e avança para o Event-Based Gateway da Fase 3.

```
(Interior do sub-processo SP_TR "Tratamento e Resposta à Reclamação")

[XOR Gateway] "Natureza da reclamação?" (F8)
├── [Produto] → Branch A (ver Secção 4.3)
└── [Serviço] → Branch B (ver Secção 4.4)

Branch A ──────────────────────────────┐
Branch B ──── [XOR Gateway (merge)] ───┘  (F9: convergência dos dois branches)
                       ↓
       (Lane: Apoio ao Cliente)
       [Send Task] "Enviar proposta de resolução ao cliente"
                       ↓
                       ══> Message Flow → [Cliente] (Black Box Pool)
                       ↓
          [End Event — fim do sub-processo SP_TR]
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| F8 | Gateway | `Exclusive Gateway (XOR)` — divergência | "Natureza da reclamação?" | Apoio ao Cliente | A reclamação é de produto OU de serviço — mutuamente exclusivo. XOR obrigatório. É o primeiro gateway dentro do sub-processo SP_TR. Os resultados desta decisão refletem o output da tarefa de classificação F1 (o valor foi determinado e registado no ticket). |
| F9 | Gateway | `Exclusive Gateway (XOR)` — convergência | *(sem nome — convergência dos branches A e B)* | Apoio ao Cliente | Unifica os dois branches mutuamente exclusivos. XOR convergência obrigatória quando se fecha um XOR de divergência. Usar AND convergência seria um erro grave: provocaria deadlock pois o processo esperaria pela conclusão dos dois branches quando apenas um foi executado. |
| G2 | Tarefa | `Send Task` | "Enviar proposta de resolução ao cliente" | Apoio ao Cliente | Envia ativamente a proposta para o cliente (entidade **externa** à pool). Send Task é o tipo correto para envio de mensagem para fora da pool. É a **última tarefa do sub-processo SP_TR** — a sua conclusão fecha o sub-processo. A variante de canal (email/carta) é determinada pela preferência do cliente — não justifica bifurcação de fluxo. |

> **Saídas do gateway F8 devem ser nomeadas:**
> - Saída 1: `[Produto]` → Branch A (defeito, não conformidade, descrição errada)
> - Saída 2: `[Serviço]` → Branch B (atraso na entrega, atendimento em loja, erro em encomenda)

> **Anotação sugerida no F8:** "Produto: defeito, não conformidade, descrição errada | Serviço: atraso entrega, atendimento loja, erro encomenda"

> **Message Flow:** O Send Task G2 tem um Message Flow de saída para a pool Black Box **Cliente**. Conforme as guidelines: "Toda interface com processos participantes externos deve ser realizada por meio de fluxos de mensagem" (Boas Práticas — Pools e Lanes, regra 12). Este Message Flow sai do sub-processo SP_TR para a pool Cliente — é permitido que um elemento dentro de um sub-processo tenha Message Flow para um pool externa.

> **Anotação sugerida em G2:** "Meio de envio conforme preferência do cliente: email ou carta"

---

### 4.6 Fase 3 — Resposta do Cliente e Desfecho

Este é o nó central de controlo do processo. O processo aguarda passivamente por um de três eventos externos mutuamente exclusivos.

```
[Send Task: Enviar proposta] → [Event-Based Gateway] "Aguardar resposta do cliente"
                                         │
                      ┌──────────────────┼──────────────────────────┐
                      ↓                  ↓                          ↓
       [Message Catch]           [Timer Catch]              [Message Catch]
       "Proposta aceite           "5 dias corridos           "Proposta rejeitada
        pelo cliente"              sem resposta"              pelo cliente"
              ↓                        ↓                          ↓
     [Executar resolução]  [Encerrar como 'sem resposta']  [Escalar para a Direção]
              ↓                        ↓                    (ver Fase 4)
 [Encerrar reclamação     [End Event]
  na plataforma]          "Reclamação encerrada
              ↓            por ausência de resposta"
        [End Event]
        "Reclamação encerrada
         com sucesso"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| H1 | Gateway | `Event-Based Gateway` | *(sem nome — aguarda evento do cliente)* | Apoio ao Cliente | O próximo passo depende de qual evento externo ocorre primeiro. EBG é o único elemento BPMN 2.0 correto para este padrão: o fluxo é roteado para o ramo correspondente ao primeiro evento a ocorrer, e os outros ramos são descartados. Nunca para sincronização (guidelines: "Nunca é usado para sincronização"). |
| H2 | Evento | `Intermediate Catch Event (Message)` | "Proposta aceite pelo cliente" | Apoio ao Cliente | Primeiro ramo do EBG. Recebe a mensagem de aceitação do cliente (via Message Flow da pool Cliente). O processo avança imediatamente. |
| H3 | Evento | `Intermediate Catch Event (Timer)` | "5 dias corridos decorridos sem resposta do cliente" | Apoio ao Cliente | Segundo ramo do EBG. Disparado após 5 dias corridos sem mensagem do cliente. O timer representa uma condição temporal, não um delay entre tarefas — está posicionado no fluxo após o EBG, não como marcador de borda. |
| H4 | Evento | `Intermediate Catch Event (Message)` | "Proposta rejeitada pelo cliente" | Apoio ao Cliente | Terceiro ramo do EBG. Recebe a mensagem de rejeição do cliente. |
| H5 | Tarefa | `User Task` | "Executar resolução" | Apoio ao Cliente | Após aceitação: o agente executa a resolução acordada na proposta (envio de novo artigo, processamento de reembolso, emissão de voucher). User Task porque requer ação humana com suporte do ERP. |
| H6 | Tarefa | `Service Task` | "Encerrar reclamação na plataforma" | Apoio ao Cliente | Encerramento automático do ticket após resolução executada. Service Task porque é uma operação do sistema sem intervenção humana adicional. |
| H7 | Evento de Fim | `End Event (None)` | "Reclamação encerrada com sucesso" | Apoio ao Cliente | Estado final descritivo para o caminho de aceitação. |
| H8 | Tarefa | `Service Task` | "Encerrar reclamação automaticamente como 'sem resposta'" | Apoio ao Cliente | O sistema encerra o ticket com o estado "sem resposta" após o timer de 5 dias. Completamente automático — sem interação humana. |
| H9 | Evento de Fim | `End Event (None)` | "Reclamação encerrada por ausência de resposta" | Apoio ao Cliente | Estado final descritivo para o caminho de não resposta. Nome distinto dos demais End Events, conforme guideline: "Recomenda-se uso de nomes diferentes correspondentes ao estado final" (Boas Práticas — Eventos, regra 7). |

> **Regra dos três End Events:** Este processo tem três End Events legítimos (H7, H9, e o da Fase 4). As guidelines permitem múltiplos End Events: "Processo pode ter um ou mais eventos FINAIS. Recomenda-se uso de nomes diferentes correspondentes ao estado final" (Boas Práticas — Eventos, regra 7). O uso de End Events distintos em vez de um único "End Event genérico" com gateways a convergir é **preferível** porque modela com precisão os três estados finais distintos do processo.

> **Nota sobre Message Flows dos Intermediate Catch Events:** H2 e H4 recebem mensagens do cliente (pool externa). Cada um tem um `Message Flow` de entrada proveniente da pool Black Box **Cliente**. H3 (timer) não tem Message Flow — é acionado internamente pela passagem do tempo.

---

### 4.7 Fase 4 — Escalada para a Direção

Este bloco é ativado exclusivamente pelo caminho de rejeição (H4 → escalar).

```
(Lane: Apoio ao Cliente)
[Escalar reclamação para a Direção de Apoio ao Cliente]
              ↓ (fluxo atravessa para lane Direção de Apoio ao Cliente)
(Lane: Direção de Apoio ao Cliente)
[User Task] "Analisar caso e tomar decisão final"
              ↓
[XOR Gateway] "Envolvimento jurídico necessário?"
├── [Sim] ──→ (fluxo atravessa para lane Departamento Jurídico)
│              [User Task] "Analisar caso juridicamente"
│              ↓ (fluxo retorna para lane Direção)
└── [Não] ──→ (direto para convergência)
              [XOR convergência]
                    ↓
        [Send Task] "Comunicar decisão final ao cliente"
                    ↓
                    ══> Message Flow → [Cliente] (Black Box Pool)
                    ↓
              [End Event] "Reclamação encerrada com decisão da direção"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| I1 | Tarefa | `User Task` | "Escalar reclamação para a Direção de Apoio ao Cliente" | Apoio ao Cliente | O agente efetua a escalada formal no sistema, atribuindo o caso ao Diretor. User Task com interação no sistema de gestão. |
| I2 | Tarefa | `User Task` | "Analisar caso e tomar decisão final" | Direção de Apoio ao Cliente | O Diretor revê todo o histórico da reclamação e toma a decisão definitiva. User Task porque é uma análise humana de alto nível com acesso ao sistema. |
| I3 | Gateway | `Exclusive Gateway (XOR)` — divergência | "Envolvimento jurídico necessário?" | Direção de Apoio ao Cliente | Decisão binária do Diretor: envolver ou não o Departamento Jurídico. Mutuamente exclusivo — XOR correto. Reflete o output da tarefa I2 (regra 4 das Boas Práticas — Gateways). |
| I4 | Tarefa | `User Task` | "Analisar caso juridicamente" | Departamento Jurídico | O departamento jurídico analisa o caso e emite parecer. User Task porque é uma análise humana especializada. O fluxo de sequência atravessa a fronteira de lane (Direção → Jurídico → Direção) — permitido dentro da mesma pool. |
| I5 | Gateway | `Exclusive Gateway (XOR)` — convergência | *(sem nome — convergência da decisão jurídica)* | Direção de Apoio ao Cliente | Merge dos dois sub-caminhos de I3: com ou sem envolvimento jurídico. XOR convergência, contrapartida obrigatória do XOR de divergência I3. |
| I6 | Tarefa | `Send Task` | "Comunicar decisão final ao cliente" | Direção de Apoio ao Cliente | A decisão final é comunicada ao cliente pela Direção. Send Task porque é um envio ativo para entidade externa (pool Cliente). |
| I7 | Evento de Fim | `End Event (None)` | "Reclamação encerrada com decisão da direção" | Direção de Apoio ao Cliente | Estado final descritivo do caminho de escalada. O End Event está na lane Direção de Apoio ao Cliente porque é ela que conclui o processo neste caminho. |

> **Saídas do gateway I3:**
> - `[Envolvimento jurídico necessário]` → I4 → I5
> - `[Sem envolvimento jurídico]` → I5

> **Regra aplicada:** "se existe um gateway exclusivo para acabar o processo que dá processo bem sucedido ou mal sucedido isto dá origem a dois fins de processo, não a duas tasks (...) que convergem para o mesmo fim de processo, isso está errado" (Erros Comuns). O End Event I7 está correto: representa o estado final do caminho de escalada, distinto dos outros End Events.

---

## 5. Sub-processos Detalhados

### 5.0 Sub-processo Wrapper: Tratamento e Resposta à Reclamação

#### Identificação

| Campo | Valor |
|---|---|
| **Nome** | TRATAMENTO E RESPOSTA À RECLAMAÇÃO |
| **Referência no diagrama principal** | SP_TR (sub-processo colapsado após convergência de SLA, secção 4.2) |
| **Lane(s) envolvidas** | Apoio ao Cliente, Departamento de Qualidade, Gestão de Canais |
| **Trigger de entrada** | Fluxo de saída do gateway de convergência F6 "SLA configurado" |
| **Output de saída** | Proposta de resolução enviada ao cliente (Send Task G2) |
| **Constraint temporal** | Boundary Timer Event Non-Interrupting "SLA de resposta excedido" — valor configurado dinamicamente pelo Service Task do branch de prioridade |

#### Porquê este sub-processo existe

O `Boundary Timer Event` é um elemento BPMN que **só pode ser posicionado na borda de uma Task ou Sub-processo**. Como o SLA de resposta cobre a totalidade do tratamento (desde a triagem por natureza até ao envio da proposta), é necessário encapsular esse conjunto de atividades num único elemento limitado. Sem este sub-processo wrapper, não seria possível em BPMN 2.0 expressar "se o conjunto de atividades A1…G2 demorar mais do que o SLA configurado, notificar o supervisor" de forma rigorosa.

#### Fluxo Interno Expandido

```
[Start Event (None)]
 "Início do tratamento da reclamação"
           ↓
[XOR Gateway] "Natureza da reclamação?" (F8)
├── [Produto] ──→ [User Task] "Abrir ticket de reclamação de produto" (A1)
│                           ↓
│              [User Task] "Encaminhar ticket para o Departamento de Qualidade" (A2)
│                           ↓
│              [Collapsed Sub-process +] "Análise de Produto" (A3)
│                           │
│                           ├─ [Boundary Timer (Interrupting)] "5 dias úteis excedidos" (A4)
│                           │            ↓
│                           │  [User Task] "Registar atraso e prosseguir com parecer parcial" (A5)
│                           │            ↓
│                           └─ (saída normal)
│                           ↓
│              [XOR convergência] (A6)
│                           ↓
│              [User Task] "Elaborar proposta com base no parecer técnico" (A7)
│                           ↓
└── [Serviço] ──→ [User Task] "Recolher informação sobre a reclamação de serviço" (B1)
                            ↓
               [XOR Gateway] "Canal em causa?" (B2)
               ├── [Loja física]       → [User Task] "Contactar responsável de loja" (B3)        ─┐
               └── [Entrega/Logística] → [User Task] "Contactar coordenador de logística" (B4)  ─┘
                                                                                                   ↓
                                                              [XOR convergência] "Resp. contactado" (B5)
                                                                                                   ↓
                                                [User Task] "Prestar esclarecimento sobre o caso" (B6)
                                                [Boundary Timer (Interrupting)] "2 dias úteis excedidos" (B7)
                                                                 ↓ (exceção)
                                                [User Task] "Registar falta de resposta e prosseguir" (B8)
                                                [XOR convergência] (B9)
                                                                 ↓
                                                [User Task] "Elaborar proposta com base no esclarecimento" (B10)
                                                                 ↓

Branch A (A7) ─────────────────────────────────┐
Branch B (B10) ──── [XOR convergência] (F9) ───┘
                            ↓
           [Send Task] "Enviar proposta de resolução ao cliente" (G2)
                            ↓
                    [End Event (None)]
                    "Proposta enviada ao cliente"
```

> **Nota sobre o Boundary Timer Non-Interrupting BT_SLA:** Está posicionado na **borda do sub-processo colapsado SP_TR no diagrama principal** (não dentro do diagrama expandido acima). O timer observa a execução de todo este diagrama expandido. Se disparar antes de G2 concluir, lança o fluxo de exceção em paralelo — o sub-processo continua a sua execução ao mesmo tempo que a notificação é enviada ao supervisor.

### 5.1 Sub-processo: Análise de Produto

#### Identificação

| Campo | Valor |
|---|---|
| **Nome** | ANÁLISE DE PRODUTO |
| **Pool** | Pool própria (diagrama separado), com o nome do sub-processo |
| **Lane(s)** | Departamento de Qualidade |
| **Trigger de entrada** | Acionado pelo sub-processo colapsado A3 no diagrama expandido de SP_TR (após "Encaminhar ticket para o Departamento de Qualidade") |
| **Output de saída** | Parecer técnico devolvido ao agente de Apoio ao Cliente |
| **Duração máxima** | 5 dias úteis (modelada como Boundary Timer Event Interrupting na borda de A3 no diagrama de SP_TR) |

#### Fluxo Interno

```
[Start Event (None)]
 "Ticket de análise de produto recebido"
          ↓
[User Task] "Requisitar amostra do artigo"
          ↓
[Intermediate Catch Event (Timer)] "Amostra recebida"
          ↓
[User Task] "Realizar análise laboratorial interna"
          ↓
[User Task] "Elaborar parecer técnico"
          ↓
[Send Task] "Devolver parecer técnico ao agente de Apoio ao Cliente"
          ↓
[End Event (None)]
 "Parecer técnico emitido e devolvido"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| QA1 | Start Event | `None Start Event` | "Ticket de análise de produto recebido" | Departamento de Qualidade | Início do sub-processo acionado pelo sub-processo colapsado no diagrama principal. O trigger é interno ao processo da RetailMax — None Start Event adequado. |
| QA2 | Tarefa | `User Task` | "Requisitar amostra do artigo" | Departamento de Qualidade | O técnico solicita formalmente uma amostra do artigo em questão ao armazém ou à loja. User Task porque é uma ação humana que envolve comunicação interna. |
| QA3 | Evento | `Intermediate Catch Event (Timer)` | "Amostra recebida no laboratório" | Departamento de Qualidade | O sub-processo aguarda a chegada física da amostra. É um evento de espera (Catch) que representa o tempo de envio da amostra. Posicionado no fluxo (não como marcador de borda), pois é um delay entre tarefas e não um timeout de execução de tarefa (Erros Comuns: "Quando é para indicar um delay não meter o relógio no canto da task meter entre o fluxo entre tasks"). |
| QA4 | Tarefa | `User Task` | "Realizar análise laboratorial interna" | Departamento de Qualidade | Análise técnica da amostra no laboratório de qualidade. User Task porque é trabalho especializado executado por técnicos. |
| QA5 | Tarefa | `User Task` | "Elaborar parecer técnico" | Departamento de Qualidade | Redação do documento de parecer técnico com conclusões da análise. |
| QA6 | Tarefa | `Send Task` | "Devolver parecer técnico ao agente de Apoio ao Cliente" | Departamento de Qualidade | Envio formal do parecer ao agente. **Nota de modelação:** dentro do diagrama expandido do sub-processo, o Departamento de Qualidade e o Apoio ao Cliente pertencem à mesma pool (RetailMax), logo a comunicação seria por Sequence Flow. Contudo, como este é um sub-processo expandido em diagrama separado, QA6 pode ser modelado como `Send Task` com `Message Flow` para a pool principal, ou simplesmente como a tarefa final que produz o output (o End Event QA7 representa a entrega do parecer). A abordagem mais simples e correta é modelar como End Event sem Send Task adicional, deixando a interface com o processo principal implícita pela saída do sub-processo colapsado. |
| QA7 | End Event | `None End Event` | "Parecer técnico emitido e devolvido" | Departamento de Qualidade | Estado final descritivo do sub-processo. |

> **Nota sobre o Boundary Timer no diagrama principal:** O Boundary Timer Event "5 dias úteis excedidos" está posicionado na **borda do sub-processo colapsado SP1 no diagrama principal**, não dentro do diagrama expandido. Isto é correto: o timer de máximo 5 dias é uma constraint imposta de fora ao sub-processo, não um elemento interno ao mesmo. O sub-processo expandido pode ter o seu próprio timer interno (QA3 — espera pela amostra) sem conflito com o timer externo do diagrama principal.

> **Nota sobre a "quantidade de saídas":** A regra diz que "A quantidade de fluxos de saída de um sub-processo indica a quantidade de eventos de fim existentes no sub-processo expandido" (Boas Práticas — Fluxos, regra 5). Este sub-processo tem **1 End Event** (QA7), portanto tem **1 fluxo de saída** do sub-processo colapsado no diagrama principal (para o gateway de convergência A5).

---

### 5.2 Processo Complementar: Reporte Mensal de Reclamações

> **Nota de Modelação — Porquê processo separado:** O Reporte Mensal é acionado por um **timer mensal**, independentemente de qualquer instância de reclamação individual. Em BPMN 2.0, cada instância do processo "Gestão de Reclamações de Clientes" corresponde a uma única reclamação. O Reporte Mensal agrega dados de **todas** as instâncias encerradas no mês — é um processo de nível agregado, não de instância. Modelá-lo dentro do processo principal violaria a regra "dentro de uma pool só há um evento inicial" e criaria inconsistências semânticas (uma instância de reclamação "esperaria" até ao final do mês para gerar o relatório). A solução BPMN 2.0 correta é um processo autónomo com Timer Start Event.

#### Identificação

| Campo | Valor |
|---|---|
| **Nome da Pool** | REPORTE MENSAL DE RECLAMAÇÕES |
| **Entidade** | RetailMax |
| **Lane(s)** | Apoio ao Cliente |
| **Trigger** | Timer — final de cada mês (periodicidade mensal) |
| **Output de saída** | Relatório mensal enviado à Administração e Diretores de Departamento |

#### Fluxo Interno

```
[Timer Start Event]
 "Fim do mês atingido"
          ↓
[Service Task] "Agregar casos de reclamações encerrados no mês"
          ↓
[Service Task] "Calcular indicadores de qualidade"
          ↓
[User Task] "Elaborar relatório mensal de reclamações"
          ↓
[Send Task] "Enviar relatório à Administração e Diretores de Departamento"
          ↓   ══> Message Flow → [Administração e Diretores de Departamento] (Black Box Pool)
[End Event (None)]
 "Relatório mensal enviado"
```

| # | Elemento | Tipo BPMN | Nome | Lane | Justificação |
|---|---|---|---|---|---|
| RM1 | Start Event | `Timer Start Event` | "Fim do mês atingido" | Apoio ao Cliente | O processo é acionado automaticamente por um evento temporal (timer) no final de cada mês. Timer Start Event é o tipo correto para processos acionados por condições temporais periódicas. É sempre do tipo Catch, conforme as guidelines ("Eventos de início — SEMPRE tipo catch"). |
| RM2 | Tarefa | `Service Task` | "Agregar casos de reclamações encerrados no mês" | Apoio ao Cliente | Extração automática de todos os tickets encerrados no mês da plataforma de gestão de reclamações. Service Task porque é uma operação automática do sistema sem intervenção humana manual necessária. |
| RM3 | Tarefa | `Service Task` | "Calcular indicadores de qualidade" | Apoio ao Cliente | Cálculo automático de métricas: taxa de resolução, tempo médio de resposta, NPS pós-reclamação. Service Task porque os cálculos são executados automaticamente pelo sistema com base nos dados agregados. |
| RM4 | Tarefa | `User Task` | "Elaborar relatório mensal de reclamações" | Apoio ao Cliente | Criação do documento de relatório com base nos indicadores calculados. User Task porque envolve análise humana, contextualização dos dados e formatação do documento. |
| RM5 | Tarefa | `Send Task` | "Enviar relatório à Administração e Diretores de Departamento" | Apoio ao Cliente | Envio formal do relatório por email para a Administração e Diretores (entidades destinatárias). Send Task porque é um envio ativo de mensagem para fora da pool. |
| RM6 | End Event | `None End Event` | "Relatório mensal enviado" | Apoio ao Cliente | Estado final descritivo do processo complementar. |

> **Message Flow:** O Send Task RM5 tem um `Message Flow` para a pool Black Box "Administração e Diretores de Departamento". "Toda interface com processos participantes externos deve ser realizada por meio de fluxos de mensagem" (Boas Práticas — Pools e Lanes, regra 12).

> **Data Store associado:** As tarefas RM2 e RM3 lêem dados da plataforma de gestão de reclamações e do ERP. Podem ser representados como `Data Store` artefactos com `Associations` de entrada para RM2 e RM3. Isto torna explícita a dependência de sistemas informáticos para a geração do relatório.

---

## 6. Inventário Completo de Elementos BPMN

### 6.1 Eventos

| ID | Tipo | Subtipo | Nome | Localização | Símbolo |
|---|---|---|---|---|---|
| E1 | Start Event | Message | "Reclamação submetida pelo cliente" | Diagrama principal — Apoio ao Cliente | Círculo fino com envelope vazio |
| E2 | Boundary Timer | Timer (Interrupting) | "5 dias úteis excedidos" | SP_TR expandido — borda do sub-processo A3 (Análise de Produto) | Círculo simples com relógio, linha sólida (interrupting) |
| E3 | Boundary Timer | Timer (Interrupting) | "2 dias úteis excedidos" | SP_TR expandido — borda da tarefa B6 (Prestar esclarecimento) | Círculo simples com relógio, linha sólida (interrupting) |
| E_SLA | Boundary Timer | Timer (Non-Interrupting) | "SLA de resposta excedido" | Diagrama principal — borda do sub-processo SP_TR | Círculo simples com relógio, **linha tracejada (non-interrupting)** |
| E4 | Intermediate Catch | Message | "Proposta aceite pelo cliente" | Diagrama principal — Apoio ao Cliente (após EBG) | Círculo duplo com envelope vazio |
| E5 | Intermediate Catch | Timer | "5 dias corridos decorridos sem resposta do cliente" | Diagrama principal — Apoio ao Cliente (após EBG) | Círculo duplo com relógio |
| E6 | Intermediate Catch | Message | "Proposta rejeitada pelo cliente" | Diagrama principal — Apoio ao Cliente (após EBG) | Círculo duplo com envelope vazio |
| E7 | End Event | None | "Reclamação encerrada com sucesso" | Diagrama principal — Apoio ao Cliente | Círculo grosso, vazio |
| E8 | End Event | None | "Reclamação encerrada por ausência de resposta" | Diagrama principal — Apoio ao Cliente | Círculo grosso, vazio |
| E9 | End Event | None | "Reclamação encerrada com decisão da direção" | Diagrama principal — Direção de Apoio ao Cliente | Círculo grosso, vazio |
| E10 | Start Event | None | "Início do tratamento da reclamação" | SP_TR expandido — Apoio ao Cliente | Círculo fino, vazio |
| E10b | End Event | None | "Proposta enviada ao cliente" | SP_TR expandido — Apoio ao Cliente | Círculo grosso, vazio |
| E10c | End Event | None | "Notificação de incumprimento de SLA enviada" | Diagrama principal — fluxo de exceção do E_SLA | Círculo grosso, vazio |
| E11 | Start Event | None | "Ticket de análise de produto recebido" | Sub-processo Análise de Produto — Depart. de Qualidade | Círculo fino, vazio |
| E12 | Intermediate Catch | Timer | "Amostra recebida no laboratório" | Sub-processo Análise de Produto — Depart. de Qualidade | Círculo duplo com relógio |
| E13 | End Event | None | "Parecer técnico emitido e devolvido" | Sub-processo Análise de Produto — Depart. de Qualidade | Círculo grosso, vazio |
| E14 | Start Event | Timer | "Fim do mês atingido" | Processo Reporte Mensal — Apoio ao Cliente | Círculo fino com relógio |
| E15 | End Event | None | "Relatório mensal enviado" | Processo Reporte Mensal — Apoio ao Cliente | Círculo grosso, vazio |

---

### 6.2 Atividades

#### Tarefas no Diagrama Principal

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| T1 | User Task | "Registar reclamação na plataforma de gestão" | Apoio ao Cliente |
| T2 | User Task | "Classificar reclamação por prioridade" | Apoio ao Cliente |
| T_F3 | Service Task | "Configurar SLA de 24 horas no ticket" | Apoio ao Cliente |
| T_F4 | Service Task | "Configurar SLA de 3 dias no ticket" | Apoio ao Cliente |
| T_F5 | Service Task | "Configurar SLA de 7 dias no ticket" | Apoio ao Cliente |
| T_F7 | Service Task | "Notificar supervisor por incumprimento de SLA" | Apoio ao Cliente |
| T12 | User Task | "Executar resolução" | Apoio ao Cliente |
| T13 | Service Task | "Encerrar reclamação na plataforma" | Apoio ao Cliente |
| T14 | Service Task | "Encerrar reclamação automaticamente como 'sem resposta'" | Apoio ao Cliente |
| T15 | User Task | "Escalar reclamação para a Direção de Apoio ao Cliente" | Apoio ao Cliente |
| T16 | User Task | "Analisar caso e tomar decisão final" | Direção de Apoio ao Cliente |
| T17 | User Task | "Analisar caso juridicamente" | Departamento Jurídico |
| T18 | Send Task | "Comunicar decisão final ao cliente" | Direção de Apoio ao Cliente |

#### Sub-processo Colapsado no Diagrama Principal

| ID | Nome | Lane | Símbolo |
|---|---|---|---|
| SP_TR | "Tratamento e Resposta à Reclamação" | Apoio ao Cliente | Retângulo com `[+]` na base inferior + Boundary Timer Event **Non-Interrupting** na borda (linha tracejada) |

#### Tarefas no Sub-processo SP_TR: Tratamento e Resposta à Reclamação (diagrama expandido)

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| A1 | User Task | "Abrir ticket de reclamação de produto" | Apoio ao Cliente |
| A2 | User Task | "Encaminhar ticket para o Departamento de Qualidade" | Apoio ao Cliente |
| A3 | Collapsed Sub-process [+] | "Análise de Produto" | Departamento de Qualidade |
| A5 | User Task | "Registar atraso e prosseguir com parecer parcial disponível" | Apoio ao Cliente |
| A7 | User Task | "Elaborar proposta de resolução com base no parecer técnico" | Apoio ao Cliente |
| B1 | User Task | "Recolher informação sobre a reclamação de serviço" | Apoio ao Cliente |
| B3 | User Task | "Contactar responsável de loja" | Apoio ao Cliente |
| B4 | User Task | "Contactar coordenador de logística" | Apoio ao Cliente |
| B6 | User Task | "Prestar esclarecimento sobre o caso" | Gestão de Canais |
| B8 | User Task | "Registar falta de resposta do canal e prosseguir" | Apoio ao Cliente |
| B10 | User Task | "Elaborar proposta de resolução com base no esclarecimento recebido" | Apoio ao Cliente |
| G2 | Send Task | "Enviar proposta de resolução ao cliente" | Apoio ao Cliente |

#### Tarefas no Sub-processo: Análise de Produto

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| QA2 | User Task | "Requisitar amostra do artigo" | Departamento de Qualidade |
| QA4 | User Task | "Realizar análise laboratorial interna" | Departamento de Qualidade |
| QA5 | User Task | "Elaborar parecer técnico" | Departamento de Qualidade |

#### Tarefas no Processo Complementar: Reporte Mensal de Reclamações

| ID | Tipo | Nome | Lane |
|---|---|---|---|
| RM2 | Service Task | "Agregar casos de reclamações encerrados no mês" | Apoio ao Cliente |
| RM3 | Service Task | "Calcular indicadores de qualidade" | Apoio ao Cliente |
| RM4 | User Task | "Elaborar relatório mensal de reclamações" | Apoio ao Cliente |
| RM5 | Send Task | "Enviar relatório à Administração e Diretores de Departamento" | Apoio ao Cliente |

---

### 6.3 Gateways

| ID | Tipo | Nome/Anotação | Localização | Entradas | Saídas |
|---|---|---|---|---|---|
| F2 | `Exclusive Gateway (XOR)` — divergência | "Prioridade determinada?" | Diagrama principal — Apoio ao Cliente | 1 | 3: `[Alta]` / `[Média]` / `[Baixa]` |
| F6 | `Exclusive Gateway (XOR)` — convergência | "SLA configurado" | Diagrama principal — Apoio ao Cliente | 3 | 1 |
| F8 | `Exclusive Gateway (XOR)` — divergência | "Natureza da reclamação?" | SP_TR expandido — Apoio ao Cliente | 1 | 2: `[Produto]` / `[Serviço]` |
| B2 | `Exclusive Gateway (XOR)` — divergência | "Canal em causa?" | SP_TR expandido — Apoio ao Cliente | 1 | 2: `[Loja física]` / `[Entrega/Logística]` |
| B5 | `Exclusive Gateway (XOR)` — convergência | "Responsável contactado" | SP_TR expandido — Apoio ao Cliente | 2 | 1 |
| A6 | `Exclusive Gateway (XOR)` — convergência | *(operacional — merge fluxo normal/exceção Branch A)* | SP_TR expandido — Apoio ao Cliente | 2 | 1 |
| B9 | `Exclusive Gateway (XOR)` — convergência | *(operacional — merge fluxo normal/exceção Branch B)* | SP_TR expandido — Apoio ao Cliente | 2 | 1 |
| F9 | `Exclusive Gateway (XOR)` — convergência | *(convergência dos branches A e B)* | SP_TR expandido — Apoio ao Cliente | 2 | 1 |
| GW5 | `Event-Based Gateway` | *(aguarda resposta do cliente)* | Diagrama principal — Apoio ao Cliente | 1 | 3 |
| GW6 | `Exclusive Gateway (XOR)` — divergência | "Envolvimento jurídico necessário?" | Diagrama principal — Direção de Apoio ao Cliente | 1 | 2: `[Necessário]` / `[Não necessário]` |
| GW7 | `Exclusive Gateway (XOR)` — convergência | *(convergência da decisão jurídica)* | Diagrama principal — Direção de Apoio ao Cliente | 2 | 1 |

> **Regra dos pares XOR:** F2 → F6 (prioridade); F8 → F9 (natureza); B2 → B5 (canal em causa); GW6 → GW7 (decisão jurídica). Cada XOR de divergência tem a sua contrapartida de convergência obrigatória. Os gateways A6 e B9 fecham os mini-XORs de exceção dos Boundary Timers (fluxo normal vs. fluxo de exceção).

> **Nota sobre o Event-Based Gateway GW5:** O EBG **não tem contrapartida de convergência**. O EBG diverge em três caminhos que terminam em três End Events distintos — não há re-convergência. Isto é correto e intencional: cada caminho representa um desfecho diferente e definitivo do processo (Erros Comuns: "se existe um gateway exclusivo para acabar o processo que dá processo bem sucedido ou mal sucedido isto dá origem a dois fins de processo"). No caminho de rejeição, o fluxo continua (não termina logo) e passa pela Fase 4, terminando no seu próprio End Event.

> **Nomeação obrigatória das saídas dos XOR de divergência:** F2 (`[Alta]`/`[Média]`/`[Baixa]`), F8 (`[Produto]`/`[Serviço]`), B2 (`[Loja física]`/`[Entrega/Logística]`), GW6 (`[Necessário]`/`[Não necessário]`) têm saídas nomeadas. Os gateways de convergência não precisam de nomear saídas (têm apenas uma saída).

---

### 6.4 Fluxos

| Tipo | Quando usar | Ocorrências neste processo |
|---|---|---|
| **Sequence Flow** (linha sólida com seta) | Dentro da mesma pool, entre quaisquer elementos. Pode cruzar lanes. | Todas as ligações internas na pool RetailMax: entre tarefas, gateways e eventos de todas as 5 lanes. Inclui os cruzamentos de lane (Apoio ao Cliente ↔ Departamento de Qualidade, Apoio ao Cliente ↔ Gestão de Canais, Apoio ao Cliente ↔ Direção, Direção ↔ Jurídico). |
| **Message Flow** (linha tracejada com seta) | Entre pools diferentes apenas. | 1) Pool Cliente → Start Event E1 (reclamação digital). 2) Send Task T11 → Pool Cliente (proposta de resolução). 3) Pool Cliente → Intermediate Catch E4 (aceitação). 4) Pool Cliente → Intermediate Catch E6 (rejeição). 5) Send Task T18 → Pool Cliente (decisão final). 6) Send Task RM5 → Pool Administração e Diretores (relatório mensal). |
| **Association** (linha pontilhada) | Ligar artefactos (Data Objects, Data Stores, Text Annotations) a elementos de fluxo. | Data Stores associados a T2, T12 (ERP); Text Annotations nos gateways e Start Event. |

> **Erro a evitar:** Nunca usar Message Flow entre lanes da mesma pool (entre Apoio ao Cliente e Gestão de Canais, por exemplo). Nunca usar Sequence Flow entre pools diferentes (ex.: não conectar a pool Cliente com Sequence Flow ao processo principal). (Erros Comuns.)

---

### 6.5 Artefactos

| Tipo | Nome | Associado a | Justificação |
|---|---|---|---|
| `Data Store` | "Plataforma de Gestão de Reclamações" | T1, T2, A1, T13, T14, T15, RM2 | Sistema central onde as reclamações são registadas e geridas. Dados persistentes para além da duração do processo individual. |
| `Data Store` | "ERP (Dynamics 365)" | T2 (historial do cliente), T12 (execução de reembolso/voucher), RM3 (indicadores) | Sistema de informação de gestão acedido pelo agente para consultar historial e para executar resoluções financeiras. |
| `Text Annotation` | "Canais: email \| formulário website \| presencial em loja \| Portal da Queixa" | E1 (Start Event) | Clarifica os quatro canais de submissão representados pelo único Start Event. |
| `Text Annotation` | "Produto: defeito, não conformidade, descrição errada \| Serviço: atraso entrega, atendimento loja, erro encomenda" | F8 (Natureza da reclamação?) | Clarifica as categorias que determinam cada saída do gateway XOR. |
| `Text Annotation` | "Possíveis resoluções: substituição do artigo \| reembolso total \| voucher de compensação" | A7 (Elaborar proposta — branch produto) | Clarifica as três opções de resolução possíveis para reclamações de produto. |
| `Text Annotation` | "Meio de envio: email ou carta (conforme preferência do cliente registada)" | G2 (Enviar proposta ao cliente) | Clarifica que o canal de envio é determinado pela preferência do cliente, sem criar bifurcação de fluxo desnecessária. |
| `Text Annotation` | "Duração máxima: 5 dias úteis" | E2 (Boundary Timer A3) | Clarifica o valor configurado no timer do sub-processo de Análise de Produto. |
| `Text Annotation` | "Prazo máximo: 2 dias úteis" | E3 (Boundary Timer B6) | Clarifica o valor configurado no timer de resposta do canal. |
| `Text Annotation` | "Timer value = SLA configurado por F3/F4/F5" | E_SLA (Boundary Timer SP_TR) | Clarifica que o valor do Non-Interrupting Boundary Timer é determinado dinamicamente pelo Service Task de configuração de SLA. |
| `Text Annotation` | "Prazo de espera: 5 dias corridos" | E5 (Timer Catch após EBG) | Clarifica o valor configurado no timer de resposta do cliente. |

---

## 7. Convenções de Nomenclatura e Layout

### Nomenclatura

| Elemento | Regra | Exemplos Corretos | Exemplos Incorretos |
|---|---|---|---|
| **Tarefas** | Verbo no infinitivo | "Registar reclamação na plataforma", "Analisar caso juridicamente", "Executar resolução" | "Registo da reclamação", "Análise jurídica", "Resolução executada" |
| **Sub-processos** | Substantivo seguido de complemento | "Análise de Produto", "Reporte Mensal de Reclamações" | "Analisar produto", "Fazer relatório mensal" |
| **Eventos de Início/Fim** | Verbo no particípio passado | "Reclamação submetida pelo cliente", "Reclamação encerrada com sucesso", "Fim do mês atingido" | "Submissão de reclamação", "Encerrar reclamação", "Final do mês" |
| **Eventos Intermediários** | Verbo no particípio passado | "Proposta aceite pelo cliente", "5 dias corridos decorridos sem resposta", "Amostra recebida no laboratório" | "Aceitar proposta", "Esperar 5 dias", "Receber amostra" |
| **Saídas de Gateways** | Condição descritiva curta | `[Produto]`, `[Serviço]`, `[Necessário]`, `[Não necessário]` | "Sim/Não" (demasiado genérico), ou ausentes (violação de regra) |
| **Pool principal** | Nome do processo em MAIÚSCULAS | "GESTÃO DE RECLAMAÇÕES DE CLIENTES" | "RetailMax", "reclamações" |
| **Lanes** | Primeira letra maiúscula, restantes minúsculas | "Apoio ao Cliente", "Departamento de Qualidade", "Gestão de Canais" | "APOIO AO CLIENTE", "apoio ao cliente", "Agente de Reclamações" |

### Layout

| Regra | Aplicação neste processo |
|---|---|
| **Orientação horizontal** | O processo flui da esquerda (Start Event — Apoio ao Cliente) para a direita (End Events). |
| **Lanes ordenadas verticalmente** | Apoio ao Cliente (topo, lane principal), Departamento de Qualidade, Gestão de Canais, Direção de Apoio ao Cliente, Departamento Jurídico (base). A ordem reflete a frequência de uso e o nível hierárquico. |
| **Alinhamento dos branches** | Branch A (produto) e Branch B (serviço) alinhados verticalmente entre si, expandindo-se horizontalmente. O gateway XOR de divergência F8 alinhado verticalmente com o gateway de convergência F9. |
| **Cruzamentos de lane** | Os fluxos de sequência que cruzam lanes (A2 → A3, B5 → B6, B6 → B10, T15 → T16, I4 → I5) são desenhados com a seta a apontar para a lane de destino, sem curvas desnecessárias. |
| **Event-Based Gateway** | Posicionado com as três ramificações (E4, E5, E6) em paralelo a seguir ao EBG, de forma clara e simétrica. |
| **Boundary Timer Events** | Posicionados na borda inferior ou lateral dos elementos a que pertencem (SP_TR, A3 e B6), com o fluxo de exceção desenhado para baixo ou para cima do fluxo principal. O BT_SLA (Non-Interrupting, linha tracejada) em SP_TR contrasta visualmente com os outros dois (Interrupting, linha sólida). |
| **Pools externas** | A pool Black Box "Cliente" posicionada abaixo ou acima da pool principal, com Message Flows claramente visíveis (bidirecionais: entrada no Start Event, saídas nos Send Tasks, entradas nos Message Catch Events). |
| **Sub-processos expandidos** | Em diagramas separados, não sobrepostos no diagrama principal. |

---

## 8. Melhoria Sugerida e Impacto

### Melhoria: Triagem Inteligente com Classificação Automática de Prioridade e Encaminhamento por IA

#### Problema Identificado

A tarefa de classificação de prioridade (T2 — "Classificar reclamação por prioridade") e as tarefas de encaminhamento (A2 — "Encaminhar ticket para o Departamento de Qualidade" e B2/B3/B4 — seleção e contacto do responsável de canal) são **total ou parcialmente manuais** e dependentes do julgamento individual do agente:
- Um agente experiente e um agente júnior podem classificar a mesma reclamação com prioridades diferentes, gerando inconsistências no cumprimento dos SLAs.
- O encaminhamento para o Departamento de Qualidade ou para a Gestão de Canais é feito manualmente, podendo ocorrer erros de triagem (reclamações de produto mal classificadas como serviço, ou vice-versa).
- Nos períodos de elevado volume de reclamações, a fila de classificação pode crescer rapidamente, comprometendo o SLA de 24 horas para prioridade alta.
- Não existe feedback sistemático para calibrar os critérios de classificação ao longo do tempo.

#### Melhoria Proposta

Implementar um **módulo de triagem automática com processamento de linguagem natural (NLP)** integrado na plataforma de gestão de reclamações, capaz de:
1. Analisar automaticamente o texto da reclamação e classificá-la quanto à prioridade (baixa/média/alta) com base em palavras-chave, histórico do cliente e padrões de reclamações similares anteriores.
2. Determinar automaticamente a natureza da reclamação (produto vs. serviço) e encaminhar para o departamento correto sem intervenção humana.
3. Apresentar ao agente uma **sugestão de classificação com nível de confiança**: se a confiança for ≥ 90%, a classificação automática é aplicada diretamente (com possibilidade de override pelo agente); se for < 90%, o agente valida manualmente a sugestão.
4. Integrar o módulo com o ERP para aceder automaticamente ao historial do cliente durante a análise.

#### Impacto na Modelação BPMN

Na modelação atualizada:
- T1 "Registar reclamação na plataforma" permanece como `User Task`.
- T2 "Classificar reclamação por prioridade" passa a ser um `Service Task` "Classificar reclamação automaticamente por IA" seguido de um `Exclusive Gateway (XOR)` "Confiança da classificação ≥ 90%?":
  - `[Sim]` → a classificação automática é aceite (os Service Tasks F3/F4/F5 são accionados automaticamente com base na classificação).
  - `[Não]` → `User Task` "Validar e confirmar classificação sugerida" → F2 de prioridade.
- A2 (encaminhamento Branch A) e B2/B3/B4 (canal Branch B) passam a ser Service Tasks automáticos: o encaminhamento é feito com base na natureza e canal determinados pelo modelo de IA.
- Adiciona-se um `Data Store` "Modelo de IA / Histórico de Reclamações" associado ao Service Task de classificação, representando a base de conhecimento utilizada pelo modelo.

#### Impacto no Processo de Negócio

| Dimensão | Antes da Melhoria | Depois da Melhoria |
|---|---|---|
| **Tempo de classificação** | Variável — minutos a horas por reclamação (depende do agente) | < 5 segundos para casos com alta confiança; poucos minutos para os restantes |
| **Consistência** | Subjetiva — varia com o agente e o seu estado de fadiga | Objetiva e uniforme — baseada em critérios padronizados e dados históricos |
| **Cumprimento de SLA** | Risco de incumprimento em períodos de alto volume | Eliminado para a fase de triagem — o encaminhamento é imediato |
| **Erros de encaminhamento** | Ocorrem: reclamações de produto tratadas como serviço e vice-versa | Reduzidos significativamente com taxa de acerto do modelo ajustado |
| **Carga manual dos agentes** | Alta — todos os casos exigem classificação manual | Reduzida para os ~10-20% de casos com baixa confiança |
| **Melhoria contínua** | Sem feedback sistemático para atualizar critérios | O modelo aprende com os overrides dos agentes, melhorando ao longo do tempo |

---

## 9. Checklist de Validação BPMN

Use esta lista para validar o diagrama final antes da entrega.

### Estrutura Geral
- [ ] O processo principal está contido numa pool com o nome em MAIÚSCULAS ("GESTÃO DE RECLAMAÇÕES DE CLIENTES")
- [ ] O processo complementar (Reporte Mensal) está numa pool separada com o seu próprio nome em MAIÚSCULAS
- [ ] Existe **exatamente um** Start Event em cada pool
- [ ] Existem três End Events no processo principal (nomes distintos: sucesso, ausência de resposta, decisão da direção)
- [ ] Todas as lanes têm pelo menos uma atividade
- [ ] Nenhuma lane tem Start Event próprio (exceto a lane Apoio ao Cliente)

### Conectividade
- [ ] Todos os elementos estão conectados ao fluxo (não há elementos "soltos")
- [ ] Não existe Message Flow entre lanes da mesma pool
- [ ] Não existe Sequence Flow entre pools diferentes
- [ ] Todas as saídas dos gateways XOR de divergência (F2, F8, B2, GW6) estão nomeadas
- [ ] Todos os loops de exceção (timers) têm fluxo de exceção definido

### Gateways
- [ ] **F2** (XOR divergência "Prioridade?") com 3 saídas tem contrapartida de convergência **F6**
- [ ] **F8** (XOR divergência "Natureza?") dentro de SP_TR tem contrapartida de convergência **F9**
- [ ] **B2** (XOR divergência "Canal em causa?") dentro de SP_TR tem contrapartida de convergência **B5**
- [ ] **A6** (XOR convergência fluxo normal/exceção Branch A) fecha o Boundary Timer de A3
- [ ] **B9** (XOR convergência fluxo normal/exceção Branch B) fecha o Boundary Timer de B6
- [ ] **GW6** (XOR divergência "Jurídico?") tem contrapartida de convergência **GW7**
- [ ] O Event-Based Gateway GW5 **não** tem gateway de convergência (os três ramos terminam em End Events distintos — correto)
- [ ] O GW5 é seguido imediatamente por eventos (Message Catch, Timer Catch), nunca por tarefas diretamente

### Eventos
- [ ] Start Events são todos do tipo Catch (Message Start Event E1; Timer Start Event RM1)
- [ ] End Events são todos do tipo Throw (None End Events E7, E8, E9, RM6; End Events de SP_TR expandido)
- [ ] Os três Intermediate Catch Events após o EBG (E4, E5, E6) estão **no fluxo**, não como marcadores de borda de tarefas
- [ ] Os Boundary Timer Events E2 (5 dias, Interrupting) e E3 (2 dias, Interrupting) estão na **borda** dos respectivos elementos (A3 e B6) e têm **linha sólida**
- [ ] O Boundary Timer Event E_SLA (SLA, Non-Interrupting) está na **borda de SP_TR** e tem **linha tracejada**
- [ ] O fluxo de exceção do E_SLA termina num **End Event próprio** (não re-entra no SP_TR)
- [ ] O Intermediate Timer QA3 dentro do sub-processo Análise de Produto (espera pela amostra) está entre tarefas, não na borda

### Sub-processos
- [ ] **SP_TR** "Tratamento e Resposta à Reclamação" tem o símbolo `[+]` no diagrama principal
- [ ] SP_TR tem diagrama expandido (sub-processo Secção 5.0)
- [ ] O Boundary Timer **Non-Interrupting** E_SLA está na borda de SP_TR com linha tracejada
- [ ] A3 "Análise de Produto" (dentro de SP_TR) tem o símbolo `[+]`
- [ ] A3 tem diagrama expandido separado (sub-processo Secção 5.1)
- [ ] O sub-processo A3 expandido tem Start Event próprio e End Event próprio
- [ ] A3 tem **1 End Event** → **1 fluxo de saída** no diagrama de SP_TR (para A6)
- [ ] O Boundary Timer E2 (Interrupting) está na borda de A3 com linha sólida

### Message Flows
- [ ] Start Event E1 tem Message Flow de entrada da pool Black Box Cliente
- [ ] Send Task G2 (proposta) dentro de SP_TR tem Message Flow de saída para pool Cliente
- [ ] Intermediate Catch Events E4 e E6 têm Message Flow de entrada da pool Cliente
- [ ] Send Task T18 (decisão final) tem Message Flow de saída para pool Cliente
- [ ] Send Task RM5 (relatório) tem Message Flow de saída para pool Administração e Diretores

### Nomenclatura e Layout
- [ ] Todas as tarefas usam verbo no infinitivo
- [ ] Todos os sub-processos usam substantivo como início de nome
- [ ] Todos os eventos usam verbo no particípio passado
- [ ] O fluxo geral segue da esquerda para a direita
- [ ] Nenhum elemento sobreposto visualmente com outro
- [ ] Text Annotations adicionadas nos gateways XOR, no Start Event e nos Boundary Timer Events
- [ ] Os três End Events têm nomes distintos e descritivos do estado final

---

*Documento elaborado com base nas guidelines de BPMN 2.0 do curso INFOR 2025/26 e no enunciado do Trabalho Prático #1 — RetailMax.*

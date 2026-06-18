# Estrutura de Projetos de Estudo AI-103 — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Criar 8 pastas de estudo (`00-fundamentos` + 7 projetos) sob `AI-103/projetos/`, cada uma com 4 arquivos pedagógicos (README/CLAUDE/RECURSOS/CHECKLIST) em nível de orientação, mais um índice mestre.

**Architecture:** Conteúdo estático em Markdown (pt-BR). Cada pasta é um "pacote de estudo" autoguiado: o `CLAUDE.md` coloca o Claude em modo professor; o `README.md` ensina os fundamentos e dá o roteiro de alto nível (com stub para o passo-a-passo profundo, gerado on-demand). Sem código de lab ainda.

**Tech Stack:** Markdown, git. (Os labs em si usarão Python, Azure AI Foundry, Azure AI Search, Bicep/Terraform etc. — fora do escopo desta entrega.)

---

## Convenções de conteúdo (aplicam-se a todos os arquivos)

- **Idioma:** pt-BR.
- **Tom:** pedagógico. Explica o *porquê*, não só o *como*.
- **Ambiente:** free/simulado por padrão; Azure real só quando inevitável, sempre com custo + teardown.
- **Links incertos:** marcados com `⚠ verificar` (exame AI-103 é beta).
- **Cada arquivo termina com newline final.**

### Template — `CLAUDE.md` (estrutura fixa, valores entre «» preenchidos por tarefa)

```markdown
# CLAUDE.md — «NOME DO PROJETO»

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** «TEMA».

## Objetivo de aprendizado
«1–3 frases sobre o que o Melqui deve entender ao final.»

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: «Dx, Dy»
```

### Template — `RECURSOS.md`

```markdown
# Recursos — «NOME DO PROJETO»

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- «lista de links com confiança»

## SDK / Quickstarts
- «links»

## Para aprofundar
- «links»
```

### Template — `CHECKLIST.md`

```markdown
# Checklist de conclusão — «NOME DO PROJETO»

## Funciona
- [ ] «itens verificáveis do build»

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] «pergunta conceitual 1»
- [ ] «pergunta conceitual 2»

## Encerramento
- [ ] Teardown concluído (recursos Azure destruídos) — se aplicável
```

---

## Task 1: Índice mestre (`projetos/README.md`)

**Files:**
- Create: `projetos/README.md`

- [ ] **Step 1: Criar o índice mestre**

Conteúdo completo de `projetos/README.md`:

```markdown
# Projetos de estudo — AI-103

Pacotes de estudo guiados para a certificação **AI-103 — Azure AI Apps and
Agents Developer Associate**. Cada pasta é autoguiada: abra o Claude **dentro
da pasta** e ele lê o `CLAUDE.md` para te guiar no **modo professor** (explica
antes de fazer; você escreve o código; ele revisa).

Plano completo (mercado, domínios, cronograma): `../ai-103-plano.html`.

## Como usar
1. `cd` na pasta do projeto (ex.: `01-rag-corporativo/`).
2. Abra o Claude ali.
3. Leia o `README.md` (fundamentos + roteiro), siga o `CHECKLIST.md`.
4. Quando iniciar o build, peça o passo-a-passo detalhado — ele é gerado on-demand.

## Convenções
- Idioma: pt-BR.
- Ambiente: free/simulado por padrão; Azure real só quando inevitável, com custo + teardown.
- Links de exame beta marcados com ⚠ devem ser confirmados na fonte oficial.

## Mapa dos projetos

| Pasta | Projeto | Domínios | Semana(s) | Stack |
|---|---|---|---|---|
| `00-fundamentos` | Python p/ IA + ambiente Foundry + auth keyless | Pré-req · D1 | 1–2 | Python, SDK Foundry, managed identity |
| `01-rag-corporativo` | RAG com grounding e citações | D2·D1 | 5 | AI Search, Azure OpenAI, Foundry, Python |
| `02-agente-multiferramenta` | Agente multi-ferramenta + aprovação humana | D2·D1 | 6 | Foundry Agent Service, function calling, Python |
| `03-iac-segura-ia` | Infra-as-Code segura p/ workload de IA | D1 | 3 | Bicep/Terraform, private endpoints, MI, RBAC |
| `04-extracao-documentos` | Pipeline de extração de documentos | D5·D2 | 9 | Document Intelligence, Content Understanding, Python |
| `05-assistente-multimodal` | Assistente multimodal (visão + fala) | D3·D4 | 7–8 | Vision, OCR, Speech (STT/TTS), Python |
| `06-avaliacao-observabilidade` | Avaliação e observabilidade (bônus) | D1·D2 | 4 | Evaluators, trace logging, Azure Monitor, Python |
| `07-capstone-suporte-ti` | Agente de suporte de TI Azure (capstone) | Todos (bônus) | 6 e 10 | RAG, Agentes, IaC, Eval, Azure SDK |

## Ordem de execução recomendada
Segue o cronograma do plano (não a numeração): fecha o gap de dev, depois ataca
o domínio forte (D1/infra) para tração rápida, e só então o mais pesado (D2).

```
00-fundamentos → 03-iac → 06-avaliacao → 01-rag → 02-agente
→ 07-capstone (início) → 05-multimodal → 04-extracao → 07-capstone (conclusão)
```
```

- [ ] **Step 2: Verificar**

Run: `grep -c "##" projetos/README.md`
Expected: ≥ 4 (seções "Como usar", "Convenções", "Mapa", "Ordem").

- [ ] **Step 3: Commit**

```bash
git add projetos/README.md
git commit -m "docs: indice mestre dos projetos de estudo AI-103"
```

---

## Task 2: `00-fundamentos` (4 arquivos)

**Files:**
- Create: `projetos/00-fundamentos/README.md`
- Create: `projetos/00-fundamentos/CLAUDE.md`
- Create: `projetos/00-fundamentos/RECURSOS.md`
- Create: `projetos/00-fundamentos/CHECKLIST.md`

- [ ] **Step 1: `README.md`**

```markdown
# 00 · Fundamentos — Python p/ IA + ambiente Foundry + auth keyless

**Domínios:** Pré-requisito · D1 | **Semanas:** 1–2 | **Ambiente:** local + free-tier

## O que você vai construir
Seu ambiente de desenvolvimento: um projeto Python que se conecta ao Microsoft
Foundry, autentica **sem chaves** (managed identity / `DefaultAzureCredential`) e
faz um "hello world" consumindo um modelo. É a base que todos os outros labs reusam.

## Por que este projeto existe
Sua base é infra; o gap é o lado dev. Aqui você fecha esse gap **antes** de qualquer
projeto. No exame, auth keyless e o ambiente Foundry caem em D1 — território seu.

## Fundamentos (entenda antes de codar)
- **Microsoft Foundry (ex-Azure AI Studio):** o hub onde você cria projetos, faz deploy
  de modelos e conecta serviços de IA. *Por que importa:* é o centro de gravidade do exame.
- **`DefaultAzureCredential`:** classe do SDK que tenta várias formas de auth em ordem
  (env, managed identity, az login). *Por que importa:* é como você fica **keyless**.
- **Managed identity vs chave de API:** identidade gerenciada pelo Azure AD elimina
  segredos no código. *Por que importa:* segurança keyless é cobrada e é boa prática.
- **venv + variáveis de ambiente:** isolamento de dependências e segredos fora do código.
- **Async e tratamento de erros em chamadas de modelo:** chamadas de IA são de rede,
  lentas e falham — você precisa de timeout, retry e tratamento.

## Pré-requisitos
- Conta Azure (free tier serve). Python 3.10+. `az` CLI instalada.

## Roteiro (alto nível)
1. Criar `venv` e instalar SDKs.
2. Criar um projeto no Foundry (portal).
3. Configurar `az login` e `DefaultAzureCredential`.
4. Fazer deploy de um modelo pequeno e chamar via SDK ("hello world").
5. Adicionar tratamento de erro e async.

> Passo-a-passo detalhado: gerado quando você iniciar este lab (peça ao Claude).

## Ambiente free/simulado
- Azure free account dá créditos iniciais. Use o **menor** modelo disponível.
- Dá para praticar Python/async/erros **localmente** com mocks antes de gastar crédito.
- Teardown: pare/exclua deployments de modelo ao terminar a sessão.

## Ao final você deve saber explicar
- Por que `DefaultAzureCredential` é melhor que uma chave no `.env`?
- O que é um "projeto" no Foundry e o que ele agrupa?
- Como uma chamada de modelo difere de uma chamada de função local (latência, falha, custo)?
```

- [ ] **Step 2: `CLAUDE.md`** (usar o template, preenchido)

```markdown
# CLAUDE.md — 00 Fundamentos

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** Python aplicado a IA, o ambiente Microsoft
Foundry e autenticação keyless.

## Objetivo de aprendizado
Montar um ambiente dev que conecta ao Foundry e consome um modelo **sem chaves**,
entendendo `DefaultAzureCredential`, managed identity e o básico de chamadas de IA.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: Pré-requisito, D1
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 00 Fundamentos

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Microsoft Foundry — visão geral: https://learn.microsoft.com/en-us/azure/ai-foundry/
- Managed identities: https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/
- Autenticação keyless com `DefaultAzureCredential`: https://learn.microsoft.com/en-us/azure/developer/intro/passwordless-overview

## SDK / Quickstarts
- Azure SDK for Python (azure-identity): https://learn.microsoft.com/en-us/python/api/overview/azure/identity-readme
- Foundry SDK / quickstart ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/quickstarts/

## Para aprofundar
- Página da certificação AI-103 ⚠ verificar: https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 00 Fundamentos

## Funciona
- [ ] `venv` criado e SDKs instalados
- [ ] Projeto criado no Foundry
- [ ] `DefaultAzureCredential` autentica sem chave de API no código
- [ ] "Hello world" consome um modelo e retorna resposta
- [ ] Chamada tem tratamento de erro (timeout/retry)

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] Por que keyless é melhor que chave no `.env`?
- [ ] O que `DefaultAzureCredential` tenta, e em que ordem?

## Encerramento
- [ ] Teardown concluído (deployment de modelo parado/excluído)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/00-fundamentos/ | wc -l`
Expected: `4`

```bash
git add projetos/00-fundamentos/
git commit -m "docs: pacote de estudo 00-fundamentos"
```

---

## Task 3: `01-rag-corporativo` (4 arquivos)

**Files:**
- Create: `projetos/01-rag-corporativo/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 01 · RAG corporativo com grounding e citações

**Domínios:** D2·D1 | **Semana:** 5 | **Ambiente:** free/simulado → AI Search free tier

## O que você vai construir
Um assistente que responde sobre uma **base privada de documentos**, com respostas
fundamentadas (grounded) e **fontes citadas**.

## Por que este projeto existe
RAG é o padrão de IA mais cobrado no exame e no mercado. Domina busca vetorial e
híbrida de uma vez — e citação/grounding é o que separa "chute do LLM" de resposta confiável.

## Fundamentos (entenda antes de codar)
- **RAG (Retrieval-Augmented Generation):** recupera trechos relevantes e injeta no prompt.
  *Por que importa:* dá ao LLM conhecimento que ele não tem, sem retreino.
- **Chunking:** quebrar documentos em pedaços. *Por que importa:* pedaço grande demais
  dilui relevância; pequeno demais perde contexto.
- **Embeddings:** vetores que representam significado. *Por que importa:* permitem busca
  por semelhança semântica, não só por palavra-chave.
- **Busca vetorial vs híbrida:** vetorial = semântica; híbrida = vetorial + keyword (BM25).
  *Por que importa:* híbrida costuma ganhar em recall.
- **Grounding e citações:** amarrar a resposta às fontes recuperadas. *Por que importa:*
  confiabilidade e auditoria; cai no exame.

## Pré-requisitos
- `00-fundamentos` concluído.

## Roteiro (alto nível)
1. Preparar um corpus pequeno de documentos.
2. Chunking + gerar embeddings.
3. Indexar (busca vetorial e híbrida).
4. Pipeline de recuperação → prompt → resposta com citações.
5. Avaliar grounding (a resposta cita a fonte certa?).

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Simule primeiro localmente:** embeddings com modelo local e índice em memória
  (FAISS/Chroma) para entender chunking/recuperação **sem custo**.
- Depois suba ao **Azure AI Search (free tier)** para aprender o serviço real.
- Teardown: exclua o índice e o serviço AI Search ao terminar.

## Ao final você deve saber explicar
- Quando híbrida ganha de vetorial pura?
- Como o tamanho do chunk afeta a qualidade da resposta?
- Como você *prova* que uma resposta está grounded?
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 01 RAG corporativo

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** RAG, busca vetorial/híbrida e grounding com citações.

## Objetivo de aprendizado
Construir um pipeline de RAG ponta a ponta e entender chunking, embeddings, busca
vetorial vs híbrida e como garantir respostas grounded com fontes citadas.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: D2, D1
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 01 RAG corporativo

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Azure AI Search: https://learn.microsoft.com/en-us/azure/search/
- Busca vetorial: https://learn.microsoft.com/en-us/azure/search/vector-search-overview
- Busca híbrida (ranking): https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview
- RAG no Azure AI Search: https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview
- Azure OpenAI (embeddings/chat): https://learn.microsoft.com/en-us/azure/ai-services/openai/

## SDK / Quickstarts
- azure-search-documents (Python): https://learn.microsoft.com/en-us/python/api/overview/azure/search-documents-readme

## Para aprofundar
- Estratégias de chunking ⚠ verificar: https://learn.microsoft.com/en-us/azure/search/vector-search-how-to-chunk-documents
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 01 RAG corporativo

## Funciona
- [ ] Documentos chunked e indexados
- [ ] Busca vetorial retornando trechos relevantes
- [ ] Busca híbrida comparada com a vetorial pura
- [ ] Respostas com citação da fonte (grounding)

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] Diferença entre busca vetorial e híbrida, e quando usar cada uma
- [ ] Como o chunking afeta relevância
- [ ] Como comprovar que a resposta está grounded

## Encerramento
- [ ] Teardown concluído (índice e serviço AI Search excluídos)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/01-rag-corporativo/ | wc -l`
Expected: `4`

```bash
git add projetos/01-rag-corporativo/
git commit -m "docs: pacote de estudo 01-rag-corporativo"
```

---

## Task 4: `02-agente-multiferramenta` (4 arquivos)

**Files:**
- Create: `projetos/02-agente-multiferramenta/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 02 · Agente multi-ferramenta com aprovação humana

**Domínios:** D2·D1 | **Semana:** 6 | **Ambiente:** free/simulado (tools locais) → modelo no Foundry

## O que você vai construir
Um agente que chama funções/APIs, mantém **memória** de contexto e exige **aprovação
humana** antes de ações sensíveis (human-in-the-loop).

## Por que este projeto existe
É o coração da parte agêntica do exame: function calling, memória e human-in-the-loop.
Mostra que você sabe colocar um agente para *agir* com segurança.

## Fundamentos (entenda antes de codar)
- **Function calling / tool use:** o modelo decide chamar uma função sua e você executa.
  *Por que importa:* é como o agente sai do texto e age no mundo.
- **Memória de contexto:** manter estado entre turnos. *Por que importa:* sem memória
  não há conversa nem tarefa multi-step.
- **Raciocínio multi-step:** o agente planeja e encadeia ferramentas. *Por que importa:*
  resolve tarefas reais, não respostas únicas.
- **Human-in-the-loop:** pausar para aprovação antes de ações sensíveis. *Por que importa:*
  governança e segurança — cai em D1.

## Pré-requisitos
- `00-fundamentos` concluído. Útil ter feito `01-rag` (reuso de conceitos).

## Roteiro (alto nível)
1. Definir 2–3 ferramentas (funções) simples.
2. Conectar o modelo ao loop de function calling.
3. Adicionar memória de contexto.
4. Inserir gate de aprovação humana antes de ação sensível.
5. Testar um fluxo multi-step.

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Tools locais simuladas** (ex.: função que finge consultar uma API) — custo zero
  para aprender o loop de function calling.
- Modelo real no Foundry só quando o loop estiver entendido. Use o menor modelo.
- Teardown: pare o deployment de modelo ao terminar.

## Ao final você deve saber explicar
- Quem decide chamar a ferramenta — o modelo ou o seu código?
- Onde colocar o gate de aprovação e por quê?
- Como a memória muda o comportamento do agente?
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 02 Agente multi-ferramenta

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** function calling, memória e human-in-the-loop.

## Objetivo de aprendizado
Construir um agente com function calling, memória de contexto e gate de aprovação
humana, entendendo quando o modelo decide agir e como impor governança.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: D2, D1
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 02 Agente multi-ferramenta

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Foundry Agent Service ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/agents/
- Function calling (Azure OpenAI): https://learn.microsoft.com/en-us/azure/ai-services/openai/how-to/function-calling
- IA responsável / governança: https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/

## SDK / Quickstarts
- Quickstart de agentes ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/agents/quickstart

## Para aprofundar
- Padrões human-in-the-loop ⚠ verificar (doc geral de agentes acima)
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 02 Agente multi-ferramenta

## Funciona
- [ ] Agente chama ao menos 2 ferramentas via function calling
- [ ] Memória de contexto mantida entre turnos
- [ ] Fluxo multi-step funciona
- [ ] Gate de aprovação humana bloqueia ação sensível até confirmação

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] Quem decide chamar a ferramenta e como o seu código a executa
- [ ] Onde e por que colocar o gate de aprovação
- [ ] Como a memória altera o comportamento

## Encerramento
- [ ] Teardown concluído (deployment de modelo parado)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/02-agente-multiferramenta/ | wc -l`
Expected: `4`

```bash
git add projetos/02-agente-multiferramenta/
git commit -m "docs: pacote de estudo 02-agente-multiferramenta"
```

---

## Task 5: `03-iac-segura-ia` (4 arquivos)

**Files:**
- Create: `projetos/03-iac-segura-ia/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 03 · Infra-as-Code segura para workload de IA

**Domínios:** D1 (sua vantagem) | **Semana:** 3 | **Ambiente:** 100% free com `what-if`/`plan` (sem deploy)

## O que você vai construir
Bicep ou Terraform provisionando Foundry + Azure OpenAI com **private endpoints**,
**managed identity**, **keyless**, **RBAC**, **content safety** e **trace logging**.

## Por que este projeto existe
Seu diferencial brutal. É engenharia de IA pura que joga em cima do seu Architect
Expert. Ninguém que vem de "curso de IA" entrega infra de IA segura como você.

## Fundamentos (entenda antes de codar)
- **IaC (Bicep/Terraform):** infraestrutura declarativa, versionada. *Por que importa:*
  reprodutível, revisável, auditável.
- **Private endpoints / isolamento de VNet:** tráfego não passa pela internet pública.
  *Por que importa:* superfície de ataque menor; exigência corporativa.
- **Managed identity + keyless:** sem segredos no código. *Por que importa:* segurança e D1.
- **RBAC com menor privilégio:** dar só o papel necessário. *Por que importa:* contém raio de dano.
- **Content safety + trace logging:** guardrails e auditoria na infra. *Por que importa:*
  IA responsável é cobrada em D1.

## Pré-requisitos
- `00-fundamentos` concluído. Conhecimento prévio de Azure (você já tem).

## Roteiro (alto nível)
1. Modelar os recursos em Bicep ou Terraform.
2. Adicionar private endpoints + VNet.
3. Managed identity + atribuições RBAC mínimas.
4. Content safety + diagnóstico/trace logging.
5. Validar com `what-if` / `plan` (sem aplicar).

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Custo zero:** aprenda inteiramente com `az deployment ... what-if` (Bicep) ou
  `terraform plan` — valida o template **sem criar recurso nenhum**.
- Só faça `apply` se quiser ver real; destrua logo após (`terraform destroy` / delete RG).
- Teardown: `terraform destroy` ou excluir o resource group.

## Ao final você deve saber explicar
- O que um private endpoint muda no fluxo de rede?
- Como você garante menor privilégio com RBAC?
- O que o `what-if`/`plan` te mostra antes de gastar?
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 03 IaC segura para IA

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** a provisionar infra de IA segura como código
(private endpoints, managed identity, RBAC, content safety, trace logging).

## Objetivo de aprendizado
Escrever IaC (Bicep/Terraform) para um workload de IA seguro e validá-lo com
`what-if`/`plan`, entendendo isolamento de rede, keyless, RBAC mínimo e guardrails.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **validação com `what-if`/`plan` (sem deploy)** — veja `README.md`.
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: D1
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 03 IaC segura para IA

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Bicep: https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/
- Terraform no Azure: https://learn.microsoft.com/en-us/azure/developer/terraform/
- Private endpoints: https://learn.microsoft.com/en-us/azure/private-link/private-endpoint-overview
- RBAC do Azure: https://learn.microsoft.com/en-us/azure/role-based-access-control/overview
- Azure AI Content Safety: https://learn.microsoft.com/en-us/azure/ai-services/content-safety/

## SDK / Quickstarts
- `az deployment group what-if`: https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/deploy-what-if
- Foundry com rede privada ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/configure-private-link

## Para aprofundar
- Well-Architected (segurança): https://learn.microsoft.com/en-us/azure/well-architected/security/
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 03 IaC segura para IA

## Funciona
- [ ] Template Bicep/Terraform modela Foundry + Azure OpenAI
- [ ] Private endpoints + VNet no template
- [ ] Managed identity + RBAC mínimo
- [ ] Content safety + trace logging configurados
- [ ] `what-if`/`plan` roda limpo (sem erros)

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] O que um private endpoint muda no fluxo de rede
- [ ] Como garantir menor privilégio com RBAC
- [ ] O que o `what-if`/`plan` revela antes do deploy

## Encerramento
- [ ] Teardown concluído (se fez apply: `terraform destroy` / RG excluído)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/03-iac-segura-ia/ | wc -l`
Expected: `4`

```bash
git add projetos/03-iac-segura-ia/
git commit -m "docs: pacote de estudo 03-iac-segura-ia"
```

---

## Task 6: `04-extracao-documentos` (4 arquivos)

**Files:**
- Create: `projetos/04-extracao-documentos/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 04 · Pipeline de extração de documentos

**Domínios:** D5·D2 | **Semana:** 9 | **Ambiente:** Document Intelligence free tier (F0)

## O que você vai construir
Um pipeline que usa **Document Intelligence** + **Content Understanding** para
transformar PDFs/contratos em **markdown estruturado** que alimenta um RAG.

## Por que este projeto existe
Conecta extração a RAG — caso de uso campeão em empresas e direto no seu mundo de
RFPs/contratos. Cobre D5 (extração) e amarra com D2 (RAG).

## Fundamentos (entenda antes de codar)
- **Document Intelligence:** extrai campos, tabelas e layout de documentos. *Por que importa:*
  PDFs não são texto limpo; você precisa de layout e campos.
- **Content Understanding:** gera representações limpas/grounded (markdown) para RAG/agentes.
  *Por que importa:* entrada melhor = RAG melhor.
- **Pipeline multimodal (OCR + layout + campos):** combinar etapas. *Por que importa:*
  documento real tem texto, tabela e estrutura juntos.
- **Scores de confiança + validação:** cada campo extraído tem confiança. *Por que importa:*
  você decide o que mandar para revisão humana.

## Pré-requisitos
- `00-fundamentos` concluído. Ideal ter feito `01-rag` (a saída alimenta um RAG).

## Roteiro (alto nível)
1. Escolher um documento de exemplo (contrato/fatura).
2. Extrair layout + campos com Document Intelligence.
3. Gerar markdown estruturado (Content Understanding).
4. Tratar scores de confiança / validação.
5. Ligar a saída a um índice RAG.

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Document Intelligence free tier (F0):** páginas/mês grátis para aprender.
- Use 1–2 documentos pequenos. Content Understanding ⚠ confirmar disponibilidade/preço.
- Teardown: excluir o recurso de Document Intelligence ao terminar.

## Ao final você deve saber explicar
- Diferença entre OCR puro e extração de layout/campos
- Como usar score de confiança para decidir validação humana
- Por que markdown estruturado melhora o RAG
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 04 Extração de documentos

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** Document Intelligence, Content Understanding e
pipelines de extração que alimentam RAG.

## Objetivo de aprendizado
Construir um pipeline que extrai campos/layout de documentos, gera markdown
estruturado e trata scores de confiança, entendendo como isso melhora o RAG.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: D5, D2
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 04 Extração de documentos

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Document Intelligence: https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/
- Content Understanding ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/
- Modelo de layout: https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/concept-layout

## SDK / Quickstarts
- azure-ai-documentintelligence (Python): https://learn.microsoft.com/en-us/python/api/overview/azure/ai-documentintelligence-readme

## Para aprofundar
- Preços / free tier do Document Intelligence ⚠ verificar: https://azure.microsoft.com/en-us/pricing/details/ai-document-intelligence/
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 04 Extração de documentos

## Funciona
- [ ] Layout e campos extraídos de um documento real
- [ ] Saída em markdown estruturado
- [ ] Scores de confiança tratados (fluxo de validação)
- [ ] Saída ligada a um índice RAG

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] OCR puro vs extração de layout/campos
- [ ] Como score de confiança guia validação humana
- [ ] Por que markdown estruturado melhora o RAG

## Encerramento
- [ ] Teardown concluído (recurso de Document Intelligence excluído)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/04-extracao-documentos/ | wc -l`
Expected: `4`

```bash
git add projetos/04-extracao-documentos/
git commit -m "docs: pacote de estudo 04-extracao-documentos"
```

---

## Task 7: `05-assistente-multimodal` (4 arquivos)

**Files:**
- Create: `projetos/05-assistente-multimodal/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 05 · Assistente multimodal (visão + fala)

**Domínios:** D3·D4 | **Semanas:** 7–8 | **Ambiente:** Vision F0 + Speech F0 (free tiers)

## O que você vai construir
Um assistente que analisa **imagens/OCR** e conversa por **voz** — speech-to-text
e text-to-speech como modalidade do agente.

## Por que este projeto existe
Fecha os domínios menores (D3 visão e D4 texto/fala) num único projeto coeso, em vez
de dois labs soltos. Eficiente para a reta de revisão.

## Fundamentos (entenda antes de codar)
- **Análise de imagem / marcação:** descrever e taggear conteúdo visual. *Por que importa:*
  base de D3.
- **OCR:** ler texto em imagens. *Por que importa:* ponte entre visão e texto.
- **Speech-to-text (STT) e text-to-speech (TTS):** voz como entrada e saída. *Por que importa:*
  modalidade agêntica de D4.
- **Pipeline multimodal:** combinar visão + texto + fala num fluxo. *Por que importa:*
  o exame cobra modalidades combinadas, não isoladas.

## Pré-requisitos
- `00-fundamentos` concluído. Útil ter feito `02-agente` (a fala vira modalidade do agente).

## Roteiro (alto nível)
1. Análise de imagem + tags.
2. OCR de uma imagem com texto.
3. STT: transcrever áudio.
4. TTS: sintetizar resposta em voz.
5. Juntar num fluxo multimodal simples.

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Vision (F0)** e **Speech (F0)** têm free tiers — suficientes para aprender.
- Use poucos arquivos de mídia pequenos.
- Teardown: excluir os recursos Vision e Speech ao terminar.

## Ao final você deve saber explicar
- Quando OCR resolve e quando você precisa de análise de layout (cruza com o lab 04)?
- Como a fala entra como modalidade de um agente?
- Quais trade-offs de latência aparecem com voz?
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 05 Assistente multimodal

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** análise de imagem, OCR e fala (STT/TTS) como
modalidades combinadas.

## Objetivo de aprendizado
Construir um assistente multimodal (visão + fala) e entender OCR, análise de imagem
e STT/TTS como modalidade agêntica, num pipeline coeso.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: D3, D4
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 05 Assistente multimodal

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Azure AI Vision: https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/
- OCR (read): https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-ocr
- Azure AI Speech: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/
- Speech-to-text: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-to-text
- Text-to-speech: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/text-to-speech

## SDK / Quickstarts
- azure-cognitiveservices-speech (Python): https://learn.microsoft.com/en-us/python/api/overview/azure/cognitiveservices-speech-readme

## Para aprofundar
- Modelos de fala customizados ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-services/speech-service/custom-neural-voice
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 05 Assistente multimodal

## Funciona
- [ ] Análise de imagem retorna tags/descrição
- [ ] OCR lê texto de uma imagem
- [ ] STT transcreve áudio
- [ ] TTS sintetiza voz
- [ ] Fluxo multimodal junta as modalidades

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] OCR vs análise de layout (quando usar cada um)
- [ ] Como a fala entra como modalidade de agente
- [ ] Trade-offs de latência com voz

## Encerramento
- [ ] Teardown concluído (recursos Vision e Speech excluídos)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/05-assistente-multimodal/ | wc -l`
Expected: `4`

```bash
git add projetos/05-assistente-multimodal/
git commit -m "docs: pacote de estudo 05-assistente-multimodal"
```

---

## Task 8: `06-avaliacao-observabilidade` (4 arquivos)

**Files:**
- Create: `projetos/06-avaliacao-observabilidade/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 06 · Camada de avaliação e observabilidade (bônus)

**Domínios:** D1·D2 (bônus) | **Semana:** 4 | **Ambiente:** evaluators locais + Azure Monitor sandbox

## O que você vai construir
Uma camada de **evaluators** (groundedness, relevância, segurança) + detecção de
fabricações, **trace logging** e um **dashboard de custo/governança**.

## Por que este projeto existe
Quase ninguém faz, e é o que separa "demo" de "produção". Casa com sua cabeça de
operações e reforça D1 (governança) e D2 (avaliação de apps).

## Fundamentos (entenda antes de codar)
- **Evaluators (groundedness, relevância, segurança):** métricas automáticas de qualidade.
  *Por que importa:* sem medir, você não sabe se o app melhorou ou piorou.
- **Detecção de fabricações (hallucination):** medir quando o modelo inventa. *Por que importa:*
  é o risco número 1 de IA generativa.
- **Trace logging + proveniência:** registrar entradas, saídas e fontes. *Por que importa:*
  auditoria e debugging — cai em D1.
- **Dashboard de custo/governança:** visibilidade de uso e gasto. *Por que importa:*
  operar IA com responsabilidade financeira.

## Pré-requisitos
- `00-fundamentos` concluído. Ideal ter um app para avaliar (ex.: `01-rag`).

## Roteiro (alto nível)
1. Definir um conjunto de teste (perguntas + respostas esperadas/fontes).
2. Rodar evaluators de groundedness/relevância/segurança.
3. Adicionar trace logging com proveniência.
4. Montar um dashboard simples de custo/uso.
5. Interpretar os resultados e iterar.

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Evaluators podem rodar localmente** sobre saídas já geradas — custo baixo.
- Use Azure Monitor/Log Analytics em sandbox ou free tier para o dashboard.
- Teardown: excluir workspace/recursos de monitoramento ao terminar.

## Ao final você deve saber explicar
- O que "groundedness" mede e como?
- Como você detecta uma fabricação de forma automática?
- Que sinais um dashboard de governança precisa mostrar?
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 06 Avaliação e observabilidade

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é um lab para o Melqui **aprender** evaluators, detecção de fabricações, trace
logging e dashboards de custo/governança.

## Objetivo de aprendizado
Construir uma camada de avaliação e observabilidade para um app de IA e entender
groundedness, detecção de fabricações, proveniência e métricas de governança.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Prefira **free-tier/simulado** (veja `README.md` → "Ambiente free/simulado").
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: D1, D2
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 06 Avaliação e observabilidade

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Avaliação de apps de IA (Foundry) ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/develop/evaluate-sdk
- Avaliadores integrados ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/evaluation-metrics-built-in
- Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/
- Observabilidade / tracing de IA ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/develop/trace-application

## SDK / Quickstarts
- azure-ai-evaluation (Python) ⚠ verificar: https://learn.microsoft.com/en-us/python/api/overview/azure/ai-evaluation-readme

## Para aprofundar
- Log Analytics / KQL: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 06 Avaliação e observabilidade

## Funciona
- [ ] Conjunto de teste definido
- [ ] Evaluators de groundedness/relevância/segurança rodando
- [ ] Detecção de fabricações em funcionamento
- [ ] Trace logging com proveniência
- [ ] Dashboard de custo/uso

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] O que groundedness mede e como
- [ ] Como detectar fabricação automaticamente
- [ ] Que sinais um dashboard de governança precisa mostrar

## Encerramento
- [ ] Teardown concluído (workspace/recursos de monitoramento excluídos)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/06-avaliacao-observabilidade/ | wc -l`
Expected: `4`

```bash
git add projetos/06-avaliacao-observabilidade/
git commit -m "docs: pacote de estudo 06-avaliacao-observabilidade"
```

---

## Task 9: `07-capstone-suporte-ti` (4 arquivos)

**Files:**
- Create: `projetos/07-capstone-suporte-ti/{README,CLAUDE,RECURSOS,CHECKLIST}.md`

- [ ] **Step 1: `README.md`**

```markdown
# 07 · Capstone — Agente de suporte de TI Azure (bônus)

**Domínios:** Todos (bônus) | **Semanas:** 6 (início) e 10 (conclusão) | **Ambiente:** reusa os labs anteriores

## O que você vai construir
O projeto que **une tudo**: RAG sobre documentação Azure + ferramentas que checam
status de recursos + segurança (IaC do lab 03) + avaliação contínua (lab 06).

## Por que este projeto existe
Capstone que cobre todos os domínios e resolve um problema real (suporte de TI Azure
da I-Systems). É o melhor item do portfólio: mostra o sistema inteiro, não peças soltas.

## Fundamentos (entenda antes de codar)
- **Integração de sistemas:** combinar RAG + agente + IaC + eval num produto coeso.
  *Por que importa:* o exame e o mercado valorizam a solução completa.
- **Ferramentas reais (status de recursos):** function calling chamando Azure SDK.
  *Por que importa:* o agente age sobre infra de verdade (com leitura segura).
- **Avaliação contínua:** rodar evaluators do lab 06 sobre este agente. *Por que importa:*
  prova que o sistema se mantém confiável.
- **Segurança end-to-end:** auth keyless + RBAC mínimo em tudo. *Por que importa:*
  é o seu diferencial e fecha D1.

## Pré-requisitos
- Idealmente: `01-rag`, `02-agente`, `03-iac` e `06-avaliacao` concluídos. Reusa-os.

## Roteiro (alto nível)
1. (Sem. 6) Esqueleto: RAG sobre docs Azure + 1 ferramenta de status.
2. Adicionar mais ferramentas (consulta segura ao Azure SDK).
3. Aplicar a infra segura do lab 03.
4. Plugar a avaliação contínua do lab 06.
5. (Sem. 10) Polir, documentar e fechar o portfólio.

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- Reusa os ambientes free dos labs anteriores.
- Ferramentas de status podem **simular** respostas do Azure SDK antes de ler recursos reais (read-only).
- Teardown: destruir qualquer recurso real criado; manter só o código no GitHub.

## Ao final você deve saber explicar
- Como as peças (RAG, agente, IaC, eval) se encaixam num sistema?
- Onde estão os pontos de segurança no fluxo ponta a ponta?
- Como você prova, com avaliação, que o agente é confiável?
```

- [ ] **Step 2: `CLAUDE.md`**

```markdown
# CLAUDE.md — 07 Capstone (suporte de TI Azure)

Você está dentro de um **projeto de estudo** da certificação **AI-103**
(Azure AI Apps and Agents Developer Associate). Este NÃO é código de produção —
é o **capstone**: o Melqui une RAG, agente, IaC segura e avaliação num sistema só.

## Objetivo de aprendizado
Integrar todos os labs anteriores num agente de suporte de TI Azure end-to-end,
entendendo integração de sistemas, segurança ponta a ponta e avaliação contínua.

## Como me guiar (modo professor)
- Explique **antes** de fazer. Apresente o conceito, depois o passo.
- Vá em **passos pequenos**. Um conceito/etapa por vez.
- **O Melqui escreve o código.** Você sugere, revisa e corrige — não entrega a solução pronta de uma vez.
- Reuse o que já foi construído nos labs 01, 02, 03 e 06 — não recomece do zero.
- Sempre puxe o **porquê**: por que esta escolha, qual a alternativa, qual o trade-off.
- Ao introduzir um serviço Azure, diga o **custo** e o **passo de teardown**.
- Ferramentas que tocam recursos reais devem ser **read-only** e seguras.
- Responda em **pt-BR**.

## Contexto
- Plano geral: `../../ai-103-plano.html`
- Fundamentos e roteiro deste lab: `./README.md`
- Critérios de conclusão: `./CHECKLIST.md`
- Domínios do exame cobertos: todos
```

- [ ] **Step 3: `RECURSOS.md`**

```markdown
# Recursos — 07 Capstone (suporte de TI Azure)

> Comece e termine pela documentação oficial. Itens com ⚠ precisam ser
> confirmados na página oficial (exame beta pode ter mudado caminhos).

## Oficiais (Microsoft Learn)
- Azure SDK for Python (visão geral): https://learn.microsoft.com/en-us/azure/developer/python/sdk/azure-sdk-overview
- Resource Health: https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview
- Foundry Agent Service ⚠ verificar: https://learn.microsoft.com/en-us/azure/ai-foundry/agents/

## SDK / Quickstarts
- Reuse os RECURSOS dos labs 01 (RAG), 02 (agente), 03 (IaC) e 06 (avaliação).

## Para aprofundar
- Well-Architected (operação de IA) ⚠ verificar: https://learn.microsoft.com/en-us/azure/well-architected/
```

- [ ] **Step 4: `CHECKLIST.md`**

```markdown
# Checklist de conclusão — 07 Capstone (suporte de TI Azure)

## Funciona
- [ ] RAG sobre documentação Azure respondendo com citações
- [ ] Ao menos 1 ferramenta que checa status de recurso (read-only)
- [ ] Infra do agente provisionada com IaC segura (lab 03)
- [ ] Avaliação contínua plugada (lab 06)
- [ ] Fluxo ponta a ponta demonstrável

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] Como as peças (RAG, agente, IaC, eval) se encaixam
- [ ] Onde estão os pontos de segurança no fluxo end-to-end
- [ ] Como a avaliação prova confiabilidade

## Encerramento
- [ ] Teardown concluído (recursos reais destruídos; código no GitHub)
```

- [ ] **Step 5: Verificar e commitar**

Run: `ls projetos/07-capstone-suporte-ti/ | wc -l`
Expected: `4`

```bash
git add projetos/07-capstone-suporte-ti/
git commit -m "docs: pacote de estudo 07-capstone-suporte-ti"
```

---

## Verificação final

- [ ] **Conferir estrutura completa**

Run: `find projetos -name "*.md" | wc -l`
Expected: `33` (1 índice + 8 pastas × 4 arquivos)

Run: `ls projetos`
Expected: `00-fundamentos 01-rag-corporativo 02-agente-multiferramenta 03-iac-segura-ia 04-extracao-documentos 05-assistente-multimodal 06-avaliacao-observabilidade 07-capstone-suporte-ti README.md`
```


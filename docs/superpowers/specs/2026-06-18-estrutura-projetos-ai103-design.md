# Design — Estrutura de estudo dos projetos AI-103

**Data:** 2026-06-18
**Autor:** Melqui (M&M Tecnologia) + Claude
**Status:** Aprovado, pronto para plano de implementação

## Objetivo

Criar uma estrutura de pastas que transforme os 7 projetos definidos no
`ai-103-plano.html` em "pacotes de estudo" autoguiados. Cada pacote deve permitir
que o Melqui abra o Claude dentro da pasta e seja **guiado no modo professor** —
entendendo *o que* está construindo e *por quê*, não apenas executando passos.

Foco pedagógico: isto é material de **estudo** para a certificação AI-103
(Azure AI Apps and Agents Developer Associate), não entrega de produção. O usuário
escreve o código; o Claude explica, revisa e provoca entendimento.

## Decisões tomadas (brainstorming)

| Tópico | Decisão |
|---|---|
| Local das pastas | `AI-103/projetos/` |
| Escopo desta entrega | Estrutura das 8 pastas + índice mestre, com os 4 arquivos populados em **nível de orientação**. Passo-a-passo profundo do build fica como stub, gerado quando o projeto for iniciado. |
| Arquivos por pasta | `README.md`, `CLAUDE.md`, `RECURSOS.md`, `CHECKLIST.md` |
| Ambiente | Simulado/free sempre que possível; Azure real só quando inevitável, sempre com custo + teardown |
| Organização | Opção A: pasta `00-fundamentos` para o setup compartilhado (semanas 1–2) + 7 pastas de projeto. Sem pasta `_comum/` de código (YAGNI). |
| Idioma | pt-BR em todo o material |

## Estrutura de pastas

```
AI-103/
├── ai-103-plano.html                  (já existe)
├── docs/superpowers/specs/            (este spec)
└── projetos/
    ├── README.md                      ← índice mestre
    ├── 00-fundamentos/                ← semanas 1–2: Python p/ IA + ambiente Foundry + auth keyless
    ├── 01-rag-corporativo/            ← D2·D1
    ├── 02-agente-multiferramenta/     ← D2·D1
    ├── 03-iac-segura-ia/              ← D1 (vantagem do Melqui)
    ├── 04-extracao-documentos/        ← D5·D2
    ├── 05-assistente-multimodal/      ← D3·D4
    ├── 06-avaliacao-observabilidade/  ← bônus, D1·D2
    └── 07-capstone-suporte-ti/        ← bônus, capstone, todos os domínios
```

Total: 1 índice mestre + 8 pastas × 4 arquivos = **33 arquivos**.

## Mapeamento dos projetos (fonte: ai-103-plano.html)

| Pasta | Projeto | Domínios | Semana(s) | Stack |
|---|---|---|---|---|
| 00-fundamentos | Setup: Python p/ IA + ambiente Foundry + auth keyless | Pré-req · D1 | 1–2 | Python, SDK Foundry, managed identity |
| 01-rag-corporativo | RAG corporativo com grounding e citações | D2·D1 | 5 | Azure AI Search, Azure OpenAI, Foundry, Python |
| 02-agente-multiferramenta | Agente multi-ferramenta com aprovação humana | D2·D1 | 6 | Foundry Agent Service, function calling, Python |
| 03-iac-segura-ia | Infra-as-Code segura para workload de IA | D1 | 3 | Bicep/Terraform, private endpoints, managed identity, RBAC |
| 04-extracao-documentos | Pipeline de extração de documentos | D5·D2 | 9 | Document Intelligence, Content Understanding, Python |
| 05-assistente-multimodal | Assistente multimodal (visão + fala) | D3·D4 | 7–8 | Vision, OCR, Speech (STT/TTS), Python |
| 06-avaliacao-observabilidade | Camada de avaliação e observabilidade | D1·D2 (bônus) | 4 | Evaluators, trace logging, Azure Monitor, Python |
| 07-capstone-suporte-ti | Agente de suporte de TI Azure (capstone) | Todos (bônus) | 6 e 10 | RAG, Agentes, IaC, Eval, Azure SDK |

### Ordem de execução real (segue o cronograma, difere da numeração)

```
00-fundamentos → 03-iac → 06-avaliacao → 01-rag → 02-agente
→ 07-capstone (início) → 05-multimodal → 04-extracao → 07-capstone (conclusão)
```

A lógica: fecha o gap de dev (fundamentos), depois ataca o domínio forte do Melqui
(D1/infra) para ganhar tração rápida, e só então o domínio mais pesado (D2).

## Conteúdo de cada arquivo (nível de orientação)

### `README.md` — coração pedagógico
1. Cabeçalho: nome, domínios mapeados, semana(s), stack, ambiente (free/real)
2. **O que você vai construir** (1 parágrafo)
3. **Por que este projeto existe** (relevância p/ exame + portfólio/mercado)
4. **Fundamentos** — cada conceito-chave nomeado + 1–2 linhas de "o que é e por que importa"
5. **Pré-requisitos** (aponta para `00-fundamentos`)
6. **Roteiro de construção** em alto nível + stub: *"passo-a-passo detalhado gerado quando você iniciar"*
7. **Ambiente free/simulado** — o que dá pra emular, free-tier, mocks
8. **Ao final você deve saber explicar…** — perguntas de autoavaliação

### `CLAUDE.md` — modo professor
- Contexto: projeto de estudo AI-103, objetivo de aprendizado específico da pasta
- Como guiar: explicar antes de fazer; passos pequenos; **o Melqui escreve o código, o Claude revisa**; nunca entregar a solução pronta de uma vez; provocar o "porquê"
- Restrições: pt-BR; priorizar free/simulado; sempre mostrar custo + passo de teardown
- Referências: link para o `README.md` da pasta e para o `ai-103-plano.html`

### `RECURSOS.md` — fontes oficiais
- Links Microsoft Learn + SDK/quickstarts específicos do projeto
- URLs oficiais onde há confiança; itens incertos marcados com **⚠ verificar** (exame beta;
  alguns links do plano podem ser placeholder). **Não inventar URLs.**

### `CHECKLIST.md` — definição de pronto
- O que precisa funcionar (itens verificáveis)
- Portfólio: README + diagrama de arquitetura + decisões de segurança/custo + linha de impacto
- Conceitos que o Melqui deve saber explicar
- **Teardown concluído** (recursos Azure destruídos)

## Índice mestre (`projetos/README.md`)
- Tabela: projeto → domínios → semana(s) → stack → status
- Ordem de execução real (bloco acima)
- Seção "como usar": *abra o Claude dentro da pasta do projeto → ele lê o `CLAUDE.md` e guia no modo professor*
- Convenções: pt-BR, free/simulado, custo + teardown sempre

## Princípios
- **Pedagógico primeiro**: entender > executar
- **YAGNI**: sem pasta `_comum/` de código; `00-fundamentos` cobre o setup compartilhado
- **Honestidade factual**: links de exame beta marcados para verificação, nunca fabricados
- **Free/simulado por padrão**: minimiza custo durante o estudo

## Fora de escopo (agora)
- Passo-a-passo detalhado do build de cada projeto (gerado on-demand ao iniciar cada um)
- Qualquer código de implementação dos labs
- Sincronização de progresso entre dispositivos (o plano HTML já usa localStorage)
- Pasta de utilidades compartilhadas de código (`_comum/`)
```


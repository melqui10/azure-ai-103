# Projetos de estudo — AI-103

Pacotes de estudo guiados para a certificação **AI-103 — Azure AI Apps and
Agents Developer Associate**. Cada pasta é autoguiada: abra o Claude **dentro
da pasta** e ele lê o `CLAUDE.md` para te guiar no **modo professor** (explica
antes de fazer; você escreve o código; ele revisa).

Plano completo (mercado, domínios, cronograma): `../ai-103-plano.html`.
Novo por aqui ou voltou sem lembrar do fluxo? Comece pelo `../COMECE-AQUI.md`.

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

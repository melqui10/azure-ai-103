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

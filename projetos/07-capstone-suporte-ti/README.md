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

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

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

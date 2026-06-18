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

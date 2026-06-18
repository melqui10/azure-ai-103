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

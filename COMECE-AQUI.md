# 🚀 Comece aqui — Estudo AI-103

> **Porta de entrada do seu estudo.** Voltou e não lembra por onde estava ou como
> isto funciona? Leia este arquivo. (Ou peça ao Claude: *"me explique como usar os projetos"* —
> ele lê este arquivo e te explica.)

Certificação alvo: **AI-103 — Azure AI Apps and Agents Developer Associate** (exame **beta**).

---

## 📦 O que foi feito (o que existe aqui)

```
AI-103/
├── COMECE-AQUI.md          ← você está aqui (como estudar)
├── ai-103-plano.html       ← o plano: mercado, 5 domínios, cronograma de 10 semanas
├── projetos/
│   ├── README.md           ← índice mestre (o mapa detalhado dos projetos)
│   ├── 00-fundamentos/     ← Python p/ IA + ambiente Foundry + auth keyless
│   ├── 01-rag-corporativo/        ← RAG, busca vetorial/híbrida, grounding
│   ├── 02-agente-multiferramenta/ ← function calling, memória, human-in-the-loop
│   ├── 03-iac-segura-ia/          ← Bicep/Terraform, private endpoints, RBAC
│   ├── 04-extracao-documentos/    ← Document Intelligence + Content Understanding
│   ├── 05-assistente-multimodal/  ← visão, OCR, fala (STT/TTS)
│   ├── 06-avaliacao-observabilidade/ ← evaluators, trace logging, dashboard
│   └── 07-capstone-suporte-ti/    ← une tudo (capstone)
└── docs/superpowers/       ← spec e plano de implementação desta estrutura
```

Cada pasta de projeto é um **pacote de estudo autoguiado** com 4 arquivos:

| Arquivo | Para quê serve | Quando ler |
|---|---|---|
| `README.md` | Ensina **o que** e **por quê** — fundamentos, conceitos, roteiro | Você lê **primeiro** |
| `CLAUDE.md` | Instruções para o **Claude** (modo professor) — não é pra você | O Claude lê sozinho ao abrir a pasta |
| `RECURSOS.md` | Links oficiais (Microsoft Learn, SDKs) | Quando precisar da doc real |
| `CHECKLIST.md` | Definição de "pronto" + o que você deve saber explicar | Durante e ao **fim** |

---

## 🧭 Por onde começo

Siga a **ordem de execução** (que segue o cronograma, **não** a numeração):

```
00-fundamentos → 03-iac → 06-avaliacao → 01-rag → 02-agente
→ 07-capstone (início) → 05-multimodal → 04-extracao → 07-capstone (conclusão)
```

Sempre comece pela **`00-fundamentos`** — ela monta o ambiente que todos os outros reusam.
A lógica da ordem: primeiro fecha o gap de dev, depois ataca seu domínio forte (D1/infra)
para ganhar tração, e só então o domínio mais pesado (D2).

---

## ▶️ Como usar — passo a passo de uma sessão

1. **Escolha o projeto** pela ordem acima.
2. **Abra o Claude *dentro* da pasta** (passo crítico):
   ```
   cd projetos/00-fundamentos
   claude
   ```
   Ali o Claude lê o `CLAUDE.md` daquela pasta e já entra no contexto certo.
3. **Leia o `README.md`** você mesmo — ou peça *"me explique os fundamentos deste projeto"*.
   É aqui que você entende os conceitos antes de codar.
4. **Peça o passo-a-passo detalhado:** *"Vamos começar o roteiro. Me guie no passo 1,
   explicando antes de cada coisa."* (O detalhe é gerado na hora, de propósito, pra não envelhecer.)
5. **Trabalhe no modo professor** (veja abaixo).
6. **Feche pelo `CHECKLIST.md`:** confirme que funciona, que documentou o portfólio e —
   o mais importante p/ a prova — que você **sabe explicar** os conceitos.

---

## 👩‍🏫 O que é "modo professor"

O `CLAUDE.md` de cada pasta instrui o Claude a:
- explicar o conceito **antes** de mostrar o passo;
- ir em **passos pequenos**;
- **deixar você escrever o código** e revisar — não despejar a solução pronta;
- sempre puxar o **porquê** e os trade-offs;
- avisar **custo + teardown** antes de subir qualquer recurso Azure.

Se ele começar a fazer tudo por você, diga: *"deixa eu escrever, só me revise."*

---

## ✅ Hábitos que valem a pena

- **Free/simulado primeiro.** Muitos labs você aprende sem gastar (ex.: `03-iac` com
  `what-if`/`plan`, `01-rag` com índice local antes do Azure AI Search). Só suba Azure
  real quando o conceito já estiver claro.
- **Teardown sempre.** Cada `CHECKLIST.md` tem um item de encerramento — destrua os
  recursos ao fim da sessão para não acumular custo.
- **Commit por etapa.** O repositório git já está pronto; vá commitando seu progresso.
  Vira histórico de portfólio.
- **Um lab alimenta o outro.** `04-extracao` produz markdown p/ o RAG do `01`; o
  `07-capstone` reúne `01+02+03+06`. Por isso a ordem importa.

---

## ⚠️ Pendência antes de mergulhar

Os `RECURSOS.md` têm links marcados com **⚠** e o `ai-103-plano.html` faz afirmações
sobre o exame (nome/código, 120 min, nota 700, `aka.ms/AI103-StudyGuide`, curso
`ai-103t00`) que **ainda não foram confirmadas** na fonte oficial — é exame beta.
Antes de confiar 100% no material, vale verificar isso no Microsoft Learn.

---

## 📊 Acompanhe o progresso

Abra o **`ai-103-plano.html`** no navegador: ele tem um medidor de prontidão com
checkboxes por semana (salvos no navegador). É o seu painel de progresso geral.

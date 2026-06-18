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

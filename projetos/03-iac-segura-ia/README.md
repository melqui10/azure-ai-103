# 03 · Infra-as-Code segura para workload de IA

**Domínios:** D1 (sua vantagem) | **Semana:** 3 | **Ambiente:** 100% free com `what-if`/`plan` (sem deploy)

## O que você vai construir
Bicep ou Terraform provisionando Foundry + Azure OpenAI com **private endpoints**,
**managed identity**, **keyless**, **RBAC**, **content safety** e **trace logging**.

## Por que este projeto existe
Seu diferencial brutal. É engenharia de IA pura que joga em cima do seu Architect
Expert. Ninguém que vem de "curso de IA" entrega infra de IA segura como você.

## Fundamentos (entenda antes de codar)
- **IaC (Bicep/Terraform):** infraestrutura declarativa, versionada. *Por que importa:*
  reprodutível, revisável, auditável.
- **Private endpoints / isolamento de VNet:** tráfego não passa pela internet pública.
  *Por que importa:* superfície de ataque menor; exigência corporativa.
- **Managed identity + keyless:** sem segredos no código. *Por que importa:* segurança e D1.
- **RBAC com menor privilégio:** dar só o papel necessário. *Por que importa:* contém raio de dano.
- **Content safety + trace logging:** guardrails e auditoria na infra. *Por que importa:*
  IA responsável é cobrada em D1.

## Pré-requisitos
- `00-fundamentos` concluído. Conhecimento prévio de Azure (você já tem).

## Roteiro (alto nível)
1. Modelar os recursos em Bicep ou Terraform.
2. Adicionar private endpoints + VNet.
3. Managed identity + atribuições RBAC mínimas.
4. Content safety + diagnóstico/trace logging.
5. Validar com `what-if` / `plan` (sem aplicar).

> Passo-a-passo detalhado: gerado quando você iniciar este lab.

## Ambiente free/simulado
- **Custo zero:** aprenda inteiramente com `az deployment ... what-if` (Bicep) ou
  `terraform plan` — valida o template **sem criar recurso nenhum**.
- Só faça `apply` se quiser ver real; destrua logo após (`terraform destroy` / delete RG).
- Teardown: `terraform destroy` ou excluir o resource group.

## Ao final você deve saber explicar
- O que um private endpoint muda no fluxo de rede?
- Como você garante menor privilégio com RBAC?
- O que o `what-if`/`plan` te mostra antes de gastar?

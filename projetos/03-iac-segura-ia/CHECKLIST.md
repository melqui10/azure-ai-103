# Checklist de conclusão — 03 IaC segura para IA

## Funciona
- [ ] Template Bicep/Terraform modela Foundry + Azure OpenAI
- [ ] Private endpoints + VNet no template
- [ ] Managed identity + RBAC mínimo
- [ ] Content safety + trace logging configurados
- [ ] `what-if`/`plan` roda limpo (sem erros)

## Portfólio (GitHub)
- [ ] README com o problema e diagrama de arquitetura
- [ ] Decisões de segurança e custo documentadas
- [ ] Uma linha de impacto mensurável

## Sei explicar (autoavaliação)
- [ ] O que um private endpoint muda no fluxo de rede
- [ ] Como garantir menor privilégio com RBAC
- [ ] O que o `what-if`/`plan` revela antes do deploy

## Encerramento
- [ ] Teardown concluído (se fez apply: `terraform destroy` / RG excluído)

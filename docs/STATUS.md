# InkVision — Estado atual & o que falta

Resumo público do estado do projeto. Para instruções reproduzíveis, consulte o [README em português](../README.pt-BR.md), o [guia de testes](../TESTING.md) e a [arquitetura](ARCHITECTURE.md).

## ✅ O que já está pronto

### Produto (Sprints 0–12)

- SaaS multi-tenant com perfis de cliente, artista, estúdio e administração.
- Fluxo de descoberta, solicitação, orçamento, conversa, arte, simulação, agendamento, pagamento e avaliação.
- Catálogo e portfólio, simulador visual e painéis adequados a cada perfil.
- Isolamento de dados, controle de acesso, auditoria e recursos de privacidade.
- Integrações de pagamento, storage, IA, e-mail e observabilidade por adapters, com configuração opcional.

### Simulador público `/simular`

O simulador oferece uma experiência local com posicionamento visual da arte. Integrações reais de IA dependem da configuração do seu ambiente e das condições do provedor.

## 🔌 Pronto para ATIVAR (só configurar env — código já existe)

Consulte [o modelo de ambiente](../.env.example) e o [guia de deploy](DEPLOY.md). Credenciais e configuração individual de serviços de terceiros devem ficar no gerenciador de segredos da sua própria infraestrutura.

## 🟡 O QUE FALTA (backlog priorizado p/ amanhã)

- Validar integrações opcionais nas condições reais de cada ambiente.
- Manter os testes automatizados e verificar a experiência de novos usuários.
- Continuar o refinamento da experiência e da documentação.

## ⚙️ Notas operacionais (para o dev local)

Use uma base local isolada e dados fictícios. O seed de demonstração é destinado a ambientes de teste; não utilize contas ou segredos de desenvolvimento em uma implantação pública. Siga [TESTING.md](../TESTING.md) para reproduzir os fluxos e [SECURITY.md](SECURITY.md) para as recomendações de segurança. Nenhuma conta, endereço de infraestrutura ou credencial real é necessária para consultar esta documentação.

---
trigger: model_decision
description: Regras essenciais de segurança para iniciantes (segredos em .env, validação de entradas e confirmação antes de ações destrutivas). Carregar ao criar configs, autenticação, APIs ou comandos que apagam dados.
---

# Segurança Básica

1. **Nunca coloque senhas, tokens ou chaves de API no código:**
   - Use sempre um arquivo `.env` local (já ignorado pelo `.gitignore`) e crie um `.env.example` sem valores reais para documentar quais chaves são necessárias.
2. **Confirmação antes de ações destrutivas:**
   - Nunca apague pastas inteiras, bancos de dados, tabelas ou arquivos importantes do usuário sem explicar o impacto e pedir confirmação explícita antes.
3. **Valide o que vem de fora:**
   - Dados enviados por formulários, URLs ou webhooks devem ser validados no servidor/backend antes de salvar ou executar ações.
4. **Zero exposição de erros internos:**
   - Em telas e respostas para usuários finais, mostre mensagens amigáveis — deixe detalhes técnicos apenas nos logs do servidor.

# Guia Rápido de Sobrevivência no Antigravity

Este guia reúne hábitos simples para você construir seus projetos com calma, sem quebrar o que já funciona e sem estourar sua cota de uso antes da hora.

---

## 1. Os 5 Hábitos que Economizam até 4× da Sua Cota

1. **Fique no mesmo chat enquanto estiver na mesma tarefa:**
   Toda vez que você abre um chat novo, a IA precisa reler tudo do zero (sem desconto de memória/cache). Só abra um chat novo quando mudar de assunto ou quando o chat atual ficar muito longo.
2. **Escolha o nível de raciocínio certo (Effort):**
   - **Medium (Padrão):** ótimo para 90% do dia a dia (no CLI: `agy --effort medium` ou `/effort medium`).
   - **Low:** perfeito para ajustes pequenos (mudar um texto, cor, botão).
   - **High:** guarde só para quando travar em um bug difícil ou planejar algo complexo do zero.
3. **Use `/btw` ou um Chat de Dúvidas Separado (regra de ouro para iniciantes!):**
   Às vezes a IA pergunta algo técnico que você não domina, como *"Você prefere salvar os dados em JSON, SQLite ou PostgreSQL?"*. Não chute e não transforme o chat do projeto em aula!
   - **Dúvida rápida de 1 pergunta:** digite `/btw o que é JSON vs SQLite e qual é melhor pro meu caso?` — a IA responde à parte sem sujar nem aumentar o chat principal.
   - **Quer entender melhor com várias perguntas:** abra um **Chat de Dúvidas separado** (fora do fluxo do projeto), tire suas dúvidas até decidir, e depois volte para o chat principal só com a resposta (*"Pode usar SQLite"*).
4. **Não discuta com a IA quando ela errar — use `Undo to this point`:**
   Se a IA foi para um caminho ruim, cada mensagem de discussão fica presa no histórico e é reenviada para sempre. Passe o mouse sobre a mensagem antes do erro e clique em **Undo to this point** (Desfazer até este ponto).
5. **Enxugue o chat quando ficar grande + desligue ferramentas paradas:**
   - No CLI, use `/compact mantenha as decisões, os arquivos alterados e o próximo passo` antes de ficar lento.
   - Em **Customizations -> Installed** (ou `agy mcp disable`), deixe ligados apenas os MCPs/plugins que você realmente está usando — sempre **entre chats**, nunca no meio de um chat.

---

## 2. Fluxo Seguro: Um Passo Pequeno por Vez

Evite pedir *"crie um sistema completo de vendas com login, pagamento e relatórios"* em uma única mensagem. Siga este caminho:

1. **Alinhar a Ideia (`docs/IDEIA.md`):** o que entra agora na primeira versão (v1) e o que fica para depois.
2. **Visual (se tiver tela — `docs/VISUAL.md`):** cores, estilo e referências antes de sair criando telas.
3. **1 funcionalidade pequena por vez:** peça uma peça, veja funcionar, e só então peça a próxima.
4. **Testar cada passo:** abra no navegador/terminal e confira se funciona mesmo.
5. **Revisão básica de segurança:** garanta que senhas e chaves de API estão no `.env` (nunca direto no código).
6. **Salvar versão:** faça um `commit` no Git (ou copie a pasta de backup) sempre que algo ficar funcionando bem.

---

## 3. Como Pedir Alterações, Corrigir Erros e Voltar Atrás (Rollback)

Quando algo já funciona e você quer mudar um detalhe, use este molde simples:
> *"Hoje [X] já está funcionando. Quero alterar apenas [Y] para fazer [Z]. Não mexa em [W]."*

### Como pedir correção de um erro (sem deixar a IA bagunçar o resto)
- ❌ **Evite:** *"Deu erro. Corrija tudo."* (a IA pode sair reescrevendo coisas que estavam funcionando).
- ✅ **Prefira:** *"Eu estava fazendo [X], apareceu [mensagem exata ou @arquivo_de_log], e eu esperava [Y]. Investigue a causa e corrija apenas o necessário, sem mexer no que já funciona."*

### Se algo quebrar (Rollback)
- **No chat:** passe o mouse na mensagem anterior ao problema e clique em **Undo to this point**.
- **Nos arquivos (código vs. banco de dados):** voltar código via Git (`commit` anterior) é seguro e rápido; já voltar **banco de dados** exige cuidado e backup quando já existem dados reais salvos pelos usuários.

---

## 4. Configuração Recomendada do Antigravity (Checklist de 2 Minutos)

Ajustes simples nas configurações do próprio Antigravity para gastar menos cota e trabalhar com segurança:

1. **Orchestrator & Modelo:**
   - Mantenha o modo **Orchestrator** (planeja no modelo mais forte e executa no mais rápido) — economiza cota e evita trocar de modelo manualmente no meio do chat.
   - Use **Medium** como padrão (`agy --effort medium` ou `/effort medium`), **Low** para ajustes simples e **High** só para bugs difíceis.
2. **MCPs e Plugins:**
   - Em **Customizations -> Installed** (ou `agy mcp disable`), desligue conectores que não está usando no momento — sempre **entre chats**, nunca no meio de uma conversa.
3. **Permissões (Segurança para Iniciantes):**
   - Deixe execução de comandos no terminal e acesso fora da pasta do projeto em **Pedir confirmação (Ask)** — assim você sempre vê antes de a IA rodar algo importante.
4. **Monitoramento:**
   - Acompanhe sua cota em **Settings** (App) ou use `/usage`, `/context` e `/compact <foco>` no CLI `agy`.
5. **Evoluir seu perfil quando quiser:**
   - Já pegou o jeito e quer mudar do *Modo Tutor* para *Piloto Automático*? Basta dizer **`"Quero mudar meu estilo"`** no chat (de preferência antes de iniciar uma tarefa nova).

---

## 5. Dicionário de Bolso (Jargões Traduzidos)

Não se assuste quando a IA falar em *Sidebar*, *Modal*, *CRUD*, *Soft Delete*, *RBAC*, *API*, *Build* ou *Deploy*. Reunimos todos os termos mais comuns em português claro no arquivo [`docs/GLOSSARIO.md`](docs/GLOSSARIO.md) — e você sempre pode perguntar `/btw o que significa <termo>?` no chat.

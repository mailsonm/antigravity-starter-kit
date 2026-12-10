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

## 3. Como Pedir Alterações & Voltar Atrás (Rollback)

Quando algo já funciona e você quer mudar um detalhe, use este molde simples:
> *"Hoje [X] já está funcionando. Quero alterar apenas [Y] para fazer [Z]. Não mexa em [W]."*

**Se algo quebrar:**
- No chat: clique em **Undo to this point** na mensagem anterior.
- Nos arquivos (se usar Git): peça à IA *"Volte os arquivos para o último commit que estava funcionando"* (ou `git checkout`).

---

## 4. Mini-Glossário em Português Claro

| Termo | O que significa na prática |
| :--- | :--- |
| **`.env`** | Arquivo secreto (que nunca vai para o GitHub) onde ficam senhas e chaves de API. |
| **Git / Commit** | Um "save game" do seu código. Cada `commit` salva um ponto seguro para você poder voltar se algo quebrar. |
| **JSON** | Formato simples de texto para guardar dados ou configurações (parece uma lista com chave e valor). |
| **SQLite vs PostgreSQL** | Bancos de dados. **SQLite** é um arquivo único no seu computador (ótimo para começar); **PostgreSQL** é um servidor robusto para muitos usuários ao mesmo tempo. |
| **Frontend vs Backend** | **Frontend** é a tela que a pessoa vê e clica; **Backend** é o motor invisível que guarda dados e faz contas no servidor. |
| **API** | A "ponte" por onde o Frontend conversa com o Backend ou com serviços externos (como WhatsApp, pagamentos, IA). |
| **Build** | O processo de empacotar e preparar o código para rodar em produção. |
| **Deploy** | Colocar o seu site ou sistema no ar na internet (hospedagem/servidor). |
| **Rollback** | Voltar o projeto para a última versão que estava funcionando quando uma novidade dá erro. |
| **KV Cache** | Memória de curto prazo da IA que dá ~95% de desconto quando o começo do seu chat não muda. |

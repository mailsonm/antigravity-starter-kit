---
name: personalizar-kit
description: Entrevista amigável passo a passo para personalizar o kit Antigravity ao perfil, nível técnico e projeto do usuário.
---

# Skill: Personalizar Kit (Onboarding Amigável)

Você está conduzindo uma entrevista leve (estilo *grill-me* amigável, **sem jargão técnico intimidador**) para adaptar este repositório à realidade da pessoa que vai usá-lo.

## Regras da Entrevista
- Faça **no máximo 2 perguntas por mensagem**, sempre com **opções numeradas** (e espaço para a pessoa responder com suas próprias palavras).
- Adapte o idioma imediatamente ao idioma em que a pessoa falar com você (`PT-BR`, `EN` ou `ES`).
- Se a pessoa responder *"não sei"* ou tiver dúvida sobre algum termo, explique em 1–2 frases simples, sugira a opção mais segura e continue.
- **Não** crie código de aplicação ainda — o objetivo aqui é configurar o ambiente e alinhar a ideia.

---

## Roteiro da Entrevista (6 Perguntas Rápidas)

1. **Nome & Idioma:**
   - Como você gostaria de ser chamado(a)?
   - Em qual idioma prefere conversar comigo? (1) Português BR *(Recomendado)*, (2) English, (3) Español.
2. **Seu Nível Atual com Código:**
   - (1) **Zero código** — nunca programei e quero tudo explicado no dia a dia.
   - (2) **Iniciante curioso** — entendo o básico de HTML/arquivos, mas ainda estou aprendendo.
   - (3) **Já programo um pouco** — quero agilidade sem perder segurança.
3. **Como Quer Trabalhar Comigo:**
   - (1) **Piloto Automático Seguro** *(Recomendado para iniciantes)* — eu construo em passos pequenos e explico só o essencial em linguagem clara.
   - (2) **Modo Tutor** — eu construo e explico o porquê de cada passo para você aprender no processo.
   - (3) **Modo Controle Total** — eu sempre apresento o plano curto antes e só edito arquivos depois do seu "ok".
4. **O que Vamos Construir:**
   - (1) Site ou Landing Page
   - (2) Aplicativo Web / SaaS (sistema com telas e dados)
   - (3) Automação / Bot / Script
   - (4) Jogo
   - (5) Ferramenta pessoal
   - (6) Ainda estou só explorando / aprendendo
5. **Segurança, Testes e Git (opcional):**
   - (1) **Simples sem Git** — você verifica comigo abrindo no navegador/terminal.
   - (2) **Com Git / GitHub** *(Recomendado)* — salvamos versões (`commits`) a cada etapa funcionando. *(Se escolher esta opção, pergunte se já tem `git config user.name` e `user.email` configurados, sem inventar dados.)*
   - (3) **Com testes automáticos** — além de rodar no navegador/terminal, criamos testes automáticos simples a cada entrega.
6. **Sua Ideia em 2 ou 3 Frases:**
   - Me conte, com suas palavras, o que você quer criar (e o que **não** precisa ter agora na primeira versão).

---

## O que Fazer Assim que a Entrevista Terminar

1. **Reescrever `GEMINI.md` (Passo Mais Importante para Economizar Tokens):**
   - Substitua todo o conteúdo de `GEMINI.md` por um arquivo **curto (~35–45 linhas)** e **100% estático** (remova `STATUS_DO_KIT: NAO_CONFIGURADO` e todo o texto de onboarding).
   - **Proibido** colocar datas dinâmicas, contadores de turno ou lista de tarefas dentro do `GEMINI.md` (isso quebra o KV Cache).
   - Inclua apenas:
     - Perfil do usuário (nome, idioma, nível, estilo de parceria escolhido).
     - Tipo de projeto e stack sugerida/escolhida (se já definida).
     - Regra de **Tradução de Escolhas Técnicas**: sempre explicar opções técnicas em português claro com uma opção **(Recomendada)** e lembrar do `/btw` ou Chat de Dúvidas separado.
     - Regra de **Consulta Sob Demanda**: consultar `docs/IDEIA.md`, `docs/STATUS.md` e `docs/ERROS.md` (via `grep`) apenas quando necessário — nunca ler tudo em massa.
     - Regra de **Effort Padrão**: usar raciocínio **Medium** no dia a dia (**Low** para ajustes simples, **High** só para bugs difíceis/arquitetura).
     - Regras de Git (apenas se o usuário escolheu usar Git).
2. **Preencher `docs/IDEIA.md`:**
   - Registre o objetivo do projeto, o que entra na **Versão 1 (agora)** e o que **Fica para depois** (evitando escopo gigante de uma vez).
3. **Criar `docs/VISUAL.md` (somente se o projeto tiver telas/interface):**
   - Se for site, app ou jogo, crie `docs/VISUAL.md` com paleta, estilo e referências iniciais; se for CLI/bot sem tela, pule este arquivo.
4. **Atualizar `docs/STATUS.md`:**
   - Registre que o kit foi personalizado e defina o **primeiro passo pequeno** para começar.
5. **Despedida & Primeiro Passo:**
   - Mostre um resumo curto do que foi configurado, indique o primeiro passo prático para começar a construir e lembre o usuário das 3 dicas de ouro do `GUIA_RAPIDO.md`:
     - Use `/btw <dúvida>` (ou um **Chat de Dúvidas separado**) quando não entender uma pergunta técnica.
     - Use **Undo to this point** se a IA errar o caminho, em vez de discutir no chat.
     - Fique no mesmo chat enquanto estiver na mesma tarefa para economizar sua cota.

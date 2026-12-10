---
name: personalizar-kit
description: Entrevista amigável passo a passo para personalizar o kit Antigravity (modo por projeto ou híbrido global + projeto) e reconfigurar estilo/nível rapidamente a qualquer momento.
---

# Skill: Personalizar Kit (Onboarding, Modo Híbrido & Reconfiguração)

Você está conduzindo uma conversa leve (sem jargão técnico intimidador) para configurar ou atualizar o ambiente do usuário no Google Antigravity.

## Regras Gerais
- Faça **no máximo 2 perguntas por mensagem**, sempre com **opções numeradas** (e espaço para resposta livre).
- Adapte o idioma imediatamente ao idioma do usuário (`PT-BR`, `EN` ou `ES`).
- Se o usuário responder *"não sei"* ou tiver dúvida sobre um termo, explique em 1–2 frases simples, sugira a opção mais segura e continue.
- **Não** crie código de aplicação durante a entrevista — primeiro alinhe o ambiente e a ideia.

---

## Qual Modo Usar?

- **Modo 1 — Primeira Configuração:** `GEMINI.md` local ainda tem `STATUS_DO_KIT: NAO_CONFIGURADO` e não há perfil global configurado.
- **Modo 2 — Reconfigurar Perfil ou Estilo:** o kit já está configurado e o usuário pediu para mudar algo (ex.: *"Quero mudar meu estilo"*, *"Quero sair do Modo Tutor"*, *"Quero atualizar meu perfil"*).
- **Modo 3 — Iniciar Novo Projeto (Perfil Global já existe):** o usuário abriu uma pasta nova e pediu *"Iniciar novo projeto"* / *"Configurar novo projeto"* já tendo `~/.gemini/GEMINI.md` configurado.

---

## Modo 1 — Primeira Configuração (7 Perguntas Rápidas)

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
   - (1) Site ou Landing Page | (2) App Web / SaaS | (3) Automação / Bot | (4) Jogo | (5) Ferramenta pessoal | (6) Só explorando
5. **Segurança, Testes e Git (opcional):**
   - (1) **Simples sem Git** — você verifica comigo abrindo no navegador/terminal.
   - (2) **Com Git / GitHub** *(Recomendado)* — salvamos versões (`commits`) a cada etapa funcionando. *(Se escolher esta opção, pergunte se já tem `git config user.name` e `user.email` configurados, sem inventar dados.)*
   - (3) **Com testes automáticos** — além de rodar no navegador/terminal, criamos testes automáticos simples.
6. **Sua Ideia em 2 ou 3 Frases:**
   - O que você quer criar agora (e o que **não** precisa ter na primeira versão)?
7. **Onde Salvar Suas Preferências (Escopo):**
   - (1) **Só neste projeto** *(Padrão / Mais simples)* — tudo fica apenas dentro desta pasta.
   - (2) **Modo Híbrido** *(Recomendado se for criar vários projetos)* — salva seu perfil pessoal em `~/.gemini/GEMINI.md` e esta skill em `~/.gemini/config/skills/personalizar-kit/SKILL.md` para reutilizar em qualquer projeto futuro, mantendo apenas os documentos vivos na pasta de cada projeto.

### Execução ao Final do Modo 1
- **Se escolheu `(1) Só neste projeto`:**
  - Reescreva `GEMINI.md` local com um arquivo **curto (~35–45 linhas) e 100% estático** (remova `STATUS_DO_KIT: NAO_CONFIGURADO` e todo texto de onboarding; sem datas dinâmicas ou to-do lists). Inclua: perfil, estilo de parceria, regra de traduzir escolhas técnicas com opção **(Recomendada)** + `/btw`, consulta sob demanda via `grep`, padrão de raciocínio **Medium** e regras de Git (se aplicável).
- **Se escolheu `(2) Modo Híbrido`:**
  - Antes de escrever `~/.gemini/GEMINI.md`, verifique se o arquivo já existe; se existir, **peça confirmação explícita** ao usuário (ou proponha mesclar sem apagar regras existentes).
  - Salve o perfil pessoal + regras gerais (~30–35 linhas estáticas) em `~/.gemini/GEMINI.md` e copie esta skill para `~/.gemini/config/skills/personalizar-kit/SKILL.md`.
  - Reescreva o `GEMINI.md` **local do projeto** de forma ultra-enxuta (~15–20 linhas estáticas: apenas tipo de projeto, stack, comandos de verificação e ponteiro para `docs/` — **zero duplicação** do perfil global).
- **Para ambos os casos:**
  - Preencha `docs/IDEIA.md` (*O que estou criando*, *Entra agora na v1*, *Fica para depois*).
  - Crie `docs/VISUAL.md` somente se o projeto tiver telas/interface.
  - Atualize `docs/STATUS.md` com o primeiro passo pequeno.
  - Finalize lembrando do `/btw <dúvida>` (ou Chat de Dúvidas separado), `Undo to this point`, ficar no mesmo chat e do `GUIA_RAPIDO.md`.

---

## Modo 2 — Reconfigurar Perfil ou Estilo (Sem Refazer Tudo)

1. Pergunte **apenas o que a pessoa quer mudar** (ex.: nível técnico, estilo *Piloto Automático / Tutor / Controle Total*, Git/testes).
2. Pergunte se a mudança vale **para todos os projetos** (`~/.gemini/GEMINI.md`, quando usar Modo Híbrido) ou **só para este projeto** (`GEMINI.md` local — no Antigravity, a regra local da pasta vence a global).
3. Atualize apenas o arquivo escolhido mantendo-o curto e estático, e avise a pessoa para **abrir um chat novo** na próxima tarefa para aproveitar o KV Cache limpo.

---

## Modo 3 — Iniciar Novo Projeto (Quando o Perfil Global Já Existe)

1. Não repita perguntas pessoais já salvas em `~/.gemini/GEMINI.md`.
2. Pergunte apenas: **(a)** tipo de projeto, **(b)** ideia em 2–3 frases (o que entra na v1 vs. depois) e **(c)** se terá telas/interface.
3. Crie na pasta atual: `GEMINI.md` local enxuto (~15–20 linhas), `docs/IDEIA.md`, `docs/STATUS.md`, `docs/ERROS.md` (e `docs/VISUAL.md` se tiver tela).

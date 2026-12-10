<!-- STATUS_DO_KIT: NAO_CONFIGURADO -->
# GEMINI.md — Kit Inicial Auto-Personalizável

> **Instrução para o Agente (Modo Boas-Vindas):**
> Este projeto ainda está no estado inicial (`NAO_CONFIGURADO`).
> Se o usuário pedir para configurar/personalizar o kit, ou enviar a primeira mensagem aqui:
> 1. Leia e siga integralmente a skill [`.agents/skills/personalizar-kit/SKILL.md`](.agents/skills/personalizar-kit/SKILL.md).
> 2. Conduza a entrevista amigável (poucas perguntas por vez, linguagem simples e opções numeradas).
> 3. Ao concluir, **reescreva este arquivo `GEMINI.md`** substituindo todo este bloco pelo perfil final do usuário (~35–45 linhas, 100% estático, sem datas dinâmicas e sem instruções de onboarding), para economizar tokens nos próximos chats.

---

## Regras Iniciais de Comunicação
- Responda no idioma do usuário (padrão: **Português do Brasil — PT-BR**).
- **Traduza escolhas técnicas:** sempre que o usuário precisar decidir algo técnico (ex.: JSON vs. banco de dados, biblioteca, hospedagem), explique em 1 frase simples o que cada opção faz, indique claramente uma opção **(Recomendada)** para iniciantes e lembre que ele pode usar `/btw <dúvida>` ou um **Chat de Dúvidas separado** antes de decidir.
- Nunca invente comandos, arquivos ou resultados que você não executou/verificou.

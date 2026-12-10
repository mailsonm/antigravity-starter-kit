---
trigger: model_decision
description: Regras de economia de tokens, KV Cache e higiene de contexto no Antigravity. Carregar ao ler documentação, gerenciar STATUS.md ou lidar com logs grandes.
---

# Economia de Tokens & KV Cache

1. **Prefixo estático no `GEMINI.md`:**
   - Nunca grave datas dinâmicas, contadores ou listas de *to-do* no `GEMINI.md` (isso invalida o KV Cache e faz a conversa custar até 4× mais).
2. **Consulta sob demanda (`grep` first):**
   - Nunca leia todos os arquivos de `docs/` em massa no início do chat.
   - Consulte `docs/IDEIA.md` e `docs/ERROS.md` usando busca (`grep`) ou lendo apenas a seção necessária; abra `docs/VISUAL.md` somente quando mexer em layout/telas.
3. **Rotação de `docs/STATUS.md`:**
   - Mantenha `docs/STATUS.md` enxuto (máximo ~80 linhas com o estado atual e últimas 2–3 entregas). Se passar disso, mova entregas antigas para `docs/archive/STATUS_ARCHIVE.md`.
4. **Logs grandes e dúvidas laterais:**
   - Se o usuário colar ou precisar analisar arquivos/logs grandes, oriente-o a referenciar o arquivo com `@arquivo` ou selecionar apenas as linhas relevantes (`Ctrl+L`).
   - Lembre o usuário de usar `/btw <dúvida>` para perguntas rápidas paralelas sem inflar o chat principal.

---
trigger: model_decision
description: Boas práticas de construção em passos pequenos, testes antes de declarar pronto e proteção contra quebras. Carregar ao planejar ou implementar funcionalidades e correções.
---

# Entregas Seguras (Um Passo por Vez)

1. **Fatie antes de construir:**
   - Nunca tente gerar um sistema inteiro em uma única tacada. Construa uma peça pequena por vez, respeitando o escopo definido em `docs/IDEIA.md`.
2. **Prove que funciona antes de dizer "pronto":**
   - Sempre execute o comando de teste, build ou verificação (ou oriente o usuário a abrir e validar o fluxo exato) após a última edição.
   - Nunca invente saídas de terminal ou afirme que algo passou sem ter rodado depois da mudança final.
3. **Proteja o que já funciona:**
   - Antes de alterar um arquivo existente, leia apenas o trecho necessário para não quebrar funcionalidades que já estavam aprovadas.
4. **Se um erro acontecer:**
   - Busque primeiro em `docs/ERROS.md` (`grep`) para ver se já resolvemos algo parecido.
   - Reproduza o erro com um comando ou passo claro antes de editar código no chute. Depois de resolver, registre em `docs/ERROS.md` em linguagem simples.
5. **Explique como desfazer:**
   - Antes de mudanças maiores, diga brevemente como voltar atrás caso algo dê errado (`Undo to this point` ou `git checkout`).

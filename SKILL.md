---
name: reddit-answers
description: Pesquisa no Reddit (só leitura) via Reddit Answers + threads com score e comentários. Usar quando o usuário pedir pesquisa no Reddit, dores do público, o que as pessoas dizem sobre X, dados/ângulos de hook, ou validar um tema. Funciona em qualquer projeto.
---

# Reddit Answers (global)

Ferramenta local: `~/.claude/skills/reddit-answers/reddit-answers` (script com sessão logada do usuário; o Claude in Chrome bloqueia reddit.com, então não usar ele).

## Regra

Só leitura. **Nunca postar, comentar, votar nem rascunhar post.** Poucas buscas, espaçadas (Reddit proíbe automação nos ToS).

## Uso

```bash
R="$HOME/.claude/skills/reddit-answers/reddit-answers"
"$R" research "pergunta em INGLÊS" -d <pasta-de-saida>/ [-s LocalLLaMA,LocalLLM] [-t 12] [--show]
```

- Pergunta sempre em inglês (rende mais threads).
- Saída em `<pasta>/`: `reddit-answers.md` (resposta da IA + citações), `reddit-top.tsv` (candidatos com score), `reddit-threads.md` (threads lidos: pontos, % upvoted, top comentários).
- Viralidade = pontos + % upvoted; % baixo = rejeição/controvérsia.
- `ERRO: sessão expirada` → pedir ao usuário: `! ~/.claude/skills/reddit-answers/reddit-answers login` (1x, loga na janela e dá Enter).
- Captcha/janela: `--show` traz o Chromium pra tela.
- Leia `reddit-answers.md` e `reddit-threads.md` e entregue um resumo (dores, números, ângulos), não o dump.

Detalhe e gotchas: `~/.claude/skills/reddit-answers/README.md`.

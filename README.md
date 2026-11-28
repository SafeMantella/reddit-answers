# reddit-answers

Skill para o [Claude Code](https://claude.com/claude-code) que pesquisa no Reddit, **só leitura**: pergunta ao Reddit Answers, busca os posts nos subreddits citados e lê os threads com score, % upvoted e comentários.

> ⚠️ **Risco de conta.** O script automatiza um navegador logado na sua conta. Os termos do Reddit restringem automação, e a conta pode ser limitada ou banida. Faça poucas buscas, espaçadas. Use por sua conta e risco. Projeto sem vínculo com o Reddit.

## Requisitos

- **Conta ativa no Reddit**, com acesso ao [Reddit Answers](https://www.reddit.com/answers/) (confira abrindo o link logado).
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) instalado e autenticado.
- **[Scrapling](https://github.com/D4Vinci/Scrapling) em um venv em `~/.claude/skills/scrapling/.venv`** (pasta vizinha da skill). O script usa o `patchright` e o Chromium desse ambiente. Veja [Instalar o Scrapling](#instalar-o-scrapling).
- Python 3.10 ou mais novo, `git`.
- Ambiente gráfico: o Reddit bloqueia navegador headless, então o Chromium abre fora da tela.
- Testado no macOS. Linux com ambiente gráfico não foi testado. Windows não é suportado pelo wrapper (use WSL com interface gráfica, também não testado).

## Instalar o Scrapling

```bash
python3 -m venv ~/.claude/skills/scrapling/.venv
~/.claude/skills/scrapling/.venv/bin/pip install "scrapling[fetchers]==0.4.15" "patchright==1.62.2" markdownify
~/.claude/skills/scrapling/.venv/bin/scrapling install   # baixa o navegador
```

Use as versões fixadas acima: são as testadas. O wrapper procura exatamente `../scrapling/.venv` a partir da pasta da skill.

Se você já tem um venv do Scrapling em outro lugar, crie um link em vez de instalar de novo:

```bash
mkdir -p ~/.claude/skills/scrapling
ln -s /caminho/do/seu/.venv ~/.claude/skills/scrapling/.venv
```

## Instalar com um prompt

Cole no Claude Code:

```text
Instale a skill reddit-answers globalmente:
1. Clone https://github.com/SafeMantella/reddit-answers em ~/.claude/skills/reddit-answers (se a pasta já existir, pare e me avise).
2. Leia o README.md, o SKILL.md e os scripts antes de rodar qualquer coisa.
3. Se ~/.claude/skills/scrapling/.venv não existir, crie o venv e instale o Scrapling como na seção "Instalar o Scrapling" do README.
4. Rode ~/.claude/skills/reddit-answers/reddit-answers --help para conferir a instalação.
5. Me diga o comando de login para eu rodar. Não peça minha senha nem tente logar por mim.
```

Depois faça o login (uma vez) digitando no Claude Code:

```text
! ~/.claude/skills/reddit-answers/reddit-answers login
```

Uma janela do Chromium abre. Entre na sua conta, volte ao terminal e aperte Enter. Se o seu terminal não aceitar o Enter pelo `!`, rode o mesmo comando (sem o `!`) em um terminal comum.

Reinicie o Claude Code para a skill aparecer.

## Instalar na mão

Depois de [instalar o Scrapling](#instalar-o-scrapling):

```bash
git clone https://github.com/SafeMantella/reddit-answers ~/.claude/skills/reddit-answers
~/.claude/skills/reddit-answers/reddit-answers login
```

Cada execução confere se o Chromium que o `patchright` espera está baixado.

## Usar no Claude Code

```text
/reddit-answers quais são as maiores reclamações sobre rodar LLM local?
```

Ou peça em linguagem normal: "pesquisa no Reddit o que falam sobre X".

## Usar sem o Claude Code

```bash
~/.claude/skills/reddit-answers/reddit-answers research "biggest complaints about running local LLMs" -d saida/ -t 8
```

| Opção | O que faz |
|---|---|
| `-d pasta/` | pasta de saída (obrigatória) |
| `-s sub1,sub2` | subreddits da busca (padrão: os citados pelo Answers) |
| `-t N` | quantos threads ler (padrão: 12) |
| `--show` | mostra a janela do navegador (para resolver captcha) |

Perguntas em inglês rendem mais threads.

## Saída

| Arquivo | Conteúdo |
|---|---|
| `reddit-answers.md` | resposta da IA do Reddit + threads citados |
| `reddit-top.tsv` | candidatos com score e número de comentários |
| `reddit-threads.md` | threads lidos: pontos, % upvoted, melhores comentários |
| `reddit-structure.txt` | elementos da página (depuração) |

## Privacidade

- Sua sessão fica em `.profile/`, dentro da pasta da skill, ignorada pelo git. **Quem tiver essa pasta tem acesso à sua conta: não compartilhe.**
- O script não lê o perfil do seu navegador do dia a dia e não pede sua senha.
- Para sair, apague `.profile/`.

## Problemas comuns

| Mensagem | Solução |
|---|---|
| `ERRO: sessão expirada` | rode `reddit-answers login` de novo |
| `ERRO: rate limit do Reddit` | espere alguns minutos |
| `ERRO: Reddit bloqueou/pediu captcha` | rode com `--show` e resolva na janela |
| `ERRO: Answers não devolveu resposta` | veja `reddit-answers-erro.png` na pasta de saída |

## Limitações

- Depende do layout do Reddit; mudanças no site podem quebrar o script.
- Threads citados só pelo Answers aparecem com score `-1` no `.tsv`; o valor real está em `reddit-threads.md`.

## Atualizar e remover

```bash
git -C ~/.claude/skills/reddit-answers pull   # atualizar
rm -rf ~/.claude/skills/reddit-answers        # remover (apaga também a sessão)
```

A remoção não apaga o venv do Scrapling.

## Licença

[MIT](LICENSE).

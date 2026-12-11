# CLAUDE.md — regras para o Claude

Vale para o Claude e para qualquer outro agente. Espelho de
`/media/EXTRA/GitHub/AGENTS.md`. Não afrouxar.

## Regras

1. Nunca apagar pastas ou arquivos sem confirmação explícita do usuário
   para aquele item, nesta conversa. Preferir mover, renomear ou comentar.
2. Diffs pequenos e de uma causa só.
3. `git status` antes de `checkout`, `restore`, `reset`, `clean` ou `rm -rf`.
   - Em qualquer servidor: proibido editar arquivo, `git reset --hard`,
     `checkout --`, `clean` e `restore`.
   - Se o git local e o servidor divergirem, o servidor vence. Parar.
     Não sobrescrever o servidor, não forçar push, não contornar.
4. Sempre commitar no clone local, sem o usuário repetir "faz o git".
   1. Alterar só no repositório local.
   2. Commit.
   3. Push para o remoto git. Isso não grava arquivo no servidor.
   4. Não alterar arquivo em servidor nenhum neste fluxo.
   - Pull ou deploy no servidor só com pedido explícito na mesma mensagem,
     árvore limpa e fast-forward. Se divergir, abortar: o servidor vence.
   - Deploy leve, só com pedido explícito: build local e envio só do
     artefato já compilado. Não editar fonte no host. Não dar reset no git
     do servidor.
   - WhatsUp: op1 e op2 rodam versões diferentes. Branches `deploy/op1` e
     `deploy/op2`. Não fazer deploy, promote, pull, reset nem restart.
     Não copiar uma versão para o outro.
5. Resposta ao usuário: no máximo 500 caracteres, em tópicos.

---
name: coordenar-smw-openfactory
description: Guia para quem coordena a fábrica smw-openfactory (issues do GitHub → worktree → implementador → check → revisor → PR). Use ao escrever ou reescrever issues para a fábrica, planejar quais issues rodam em paralelo, disparar e acompanhar execuções, decidir o que fazer com uma execução bloqueada, conferir uma entrega pronta antes de recomendar aprovação, propor exceção ou limpar worktrees. Vale para qualquer agente no papel de coordenador.
---

# Coordenar a smw-openfactory

A fábrica é código: uma máquina de estados que pega uma issue, cria uma worktree, chama o
implementador, roda o check, chama o revisor e, com a aprovação da pessoa, abre o PR. Quem
coordena decide **o que** entra, **em que ordem** e **se a entrega serve**. O código executa.

**Nunca:** aprovar PR, fazer merge, mudar a configuração dos projetos sem pedido, apagar o que
não está salvo. Push e PR só com o "sim" da pessoa. O merge é sempre dela.

## Onde estão as coisas

| O quê | Onde |
|---|---|
| Checkout da fábrica | a pasta do repositório `smw-openfactory` (rode os comandos nela) |
| Projetos e modelos | `~/.smw-openfactory/projects.json` |
| Histórico de cada execução | `~/.smw-openfactory/runs/<id>/`: `run.json`, `events.jsonl`, `round-N-*.prompt.md`, `*.out.md`, `*.log` |
| Worktrees | `~/.smw-openfactory/worktrees/<projeto>/` |

Comandos: `node src/main.ts runs` (estado e sincroniza PRs), `node src/main.ts issues`,
`node src/main.ts run <n>` (sem TUI; o processo morre com a sessão que o iniciou),
`node src/main.ts approve <id>` (só com o "sim" da pessoa). GitHub pelo `gh`.

## 1. Escrever a issue

Use o modelo em [references/issue.md](references/issue.md). A regra que mais evita bloqueio:

> **Issue que mexe em decisão da fábrica sai com o desenho definido e com o que nunca pode
> acontecer escrito como critério.** Decisão da fábrica: veredito, cancelamento, retomada,
> publicação, o que é apagado, concorrência.

Sinais de desenho frágil, que o revisor vai achar rodada após rodada:
- decidir algo **lendo texto livre** (a decisão tem que vir de um dado simples e confiável);
- "consertar" a worktree com `reset --hard` ou `clean` (pode apagar trabalho da pessoa);
- flags espalhadas para cancelar ou travar (use um mecanismo único, conferido antes de cada etapa).

Declare **fora do escopo** os casos extremos que não valem a pena (disco cheio, PID reaproveitado).
Sem isso, o revisor os trata como bloqueantes.

**Tamanho: um mecanismo, uma parte do código.** Dividir só **ao escrever**, quando há dois
mecanismos que **entregam valor sozinhos** (consumidores e arquivos diferentes, cada um útil sem o
outro: o cálculo puro e a integração na TUI, o motor e a tecla). Sinais:
- o "Resultado esperado" tem itens que tocam partes diferentes (motor e TUI, consulta e rolagem);
- o "Nunca pode acontecer" mistura garantias de mecanismos diferentes.
As issues que bateram no teto quase sempre juntavam assuntos (#7, #39, #41). As pequenas passam de primeira.

**Critérios: alvo até 6, teto 10.** O número de critérios não é motivo para dividir. Passou de 10,
**simplifique a promessa** (garantia mais estreita, menos casos), não crie outra issue.

**Nunca dividir como reação a bloqueantes.** Dividir por causa de bloqueante cria issues infinitas.

**Garantia num ponto só.** Se um "nunca X" precisa ser conferido em vários lugares ("antes de cada
etapa"), cada `await` vira uma janela e o revisor acha uma nova a cada rodada. Desenhe um portão
único por onde tudo passa (ex.: o `runProc` recusa iniciar processo depois do encerramento; o
`setState` só aceita `interrupted` depois dele).

**Revisão do desenho antes de disparar.** Toda issue que mexe em decisão da fábrica passa por um
revisor que lê só a issue e o código e tenta quebrar o desenho (prompt em
[references/revisao-de-desenho.md](references/revisao-de-desenho.md); ~1 min com o Pi em `high`).
Três rodadas de ~6 min na fábrica custam bem mais.

**Uma revisão de desenho só, e a issue não cresce.** Para cada bloqueante, nesta ordem:
1. contradição ou ambiguidade no que a issue já promete → corrija o texto, sem critério novo;
2. risco novo → **fora do escopo**, numa linha;
3. risco barato de evitar → **medida no Desenho**, sem critério de prova;
4. risco que é o centro da issue → critério só **trocando** outro (o número da criação é o teto).
Se nenhum resolve, a issue estava mal recortada: simplifique a promessa. Não divida, não revise de novo.
(Na #113, critérios acrescentados na revisão, de 8 para 14, geraram a cauda longa; trocá-los por
um teste do mecanismo único resolveu.)

Ideia ainda não decidida vira issue com a label `proposta` e o aviso "Proposta em avaliação.
Não executar." no topo. Aprovada: tira a label. Descartada: fecha como "not planned".

## 2. Planejar o paralelo

- Duas issues rodam juntas só se **não redesenham a mesma parte** (mesmo arquivo central ou mesmo
  ciclo de vida: motor, cancelamento, retomada). Tocar o mesmo arquivo em pontos distantes é aceitável.
- Dependência explícita ("Depende de: #N") vai no corpo da issue.
- Issue que cria uma **regra de lint** (ou muda o check) roda **sozinha**: código escrito em paralelo, antes da regra, passa no próprio check e quebra a main depois do merge (aconteceu com #171 × #173: a regra 8 entrou e o teste da #171 a violava). Se rodaram juntas, rode o check na main logo após os dois merges.
- Nunca dispare uma issue que já tem execução `ready` ou `published`: até o merge ela ainda aparece aberta na aba Issues.
- Uma fase só começa depois do **merge de todas** da fase anterior **e** de um `git pull --ff-only`
  no checkout: cada execução parte da `origin/main` do momento em que começa.
- Melhoria que afeta todas as revisões ou o motor vem antes do resto.
- Apresente o plano assim:
  ```text
  1. #13, #4 e #7 em paralelo
  2. #10 e #8 em paralelo
  3. #9
  ```

## 3. Acompanhar

- Antes de disparar, confira se a issue já está rodando (`runs`); não duplique.
- **Leia a primeira revisão** de cada execução que pediu ajustes. Se os bloqueantes têm **a mesma
  causa** (a mesma linha ou ideia), pare: mais correções não resolvem. Salve o patch, limpe e
  reescreva a issue com o desenho certo.
- Bloqueio por teto de correções: compare as rodadas.
  - Achados **diminuindo** até um caso extremo → candidata a exceção (seção 5).
  - Achados **novos do mesmo tipo** → problema de desenho → reescrever a issue.
  - **Cauda longa** (casos cada vez mais estreitos na mesma função) → estreite a garantia na issue,
    atualize a cópia em `run.json` (`issue.body`, sob lock, evento `issue-updated`), faça o commit
    da correção e rode `recheck <id>`. Mesma issue, mesmo código; nunca uma issue nova.
- Limites fixos: 1 revisão de desenho, 10 critérios, as 2 correções da fábrica; depois, a regra acima.
- Falha de ambiente (worker caiu, tempo esgotado, sem resposta) não é culpa do código: tente de novo.
- Velocidade: o tempo está quase todo nos modelos, não na fábrica. Meça pelo `events.jsonl` antes
  de propor troca de modelo ou de worker.

## 4. Conferir a entrega pronta

Antes de recomendar aprovação, sempre:
1. `git diff <baseSha>..HEAD` na worktree: faz só o que a issue pede? Algo fora do escopo?
2. Os critérios da issue estão cobertos, inclusive os de "nunca pode acontecer"? Procure o teste de cada um.
3. Cada teste de recusa pedido confere o motivo com uma entrada de um único defeito? Se passaria por outro motivo, não está pronto.
4. A última revisão: o que sobrou como sugestão é mesmo menor?
5. Rode o check na worktree se houver dúvida.
6. `git diff --stat <baseSha>..HEAD -- test/`: remoção com saldo positivo ou teste repetido → consolide antes de aprovar.

Leve à pessoa, curto: o que mudou (arquivos, +/−), o que conferiu, o que sobrou e a recomendação
(aprovar, aprovar com issue de seguimento, ou rodar de novo). Diga como aprovar (tecla `a` na TUI).

## 5. Exceções e limpeza

**Exceção** (publicar uma execução bloqueada): só com o "sim" da pessoa, só quando os achados
restantes são menores. Então: conferir de novo (worktree limpa, check passa), `git push` da branch,
`gh pr create` com "Closes #N" e um aviso no topo ("publicado por exceção, com aceite da pessoa"),
registrar no `run.json` (`state: published`, `pr`, motivo) e no `events.jsonl` (`by: coordenador`),
e abrir uma issue para o achado restante.

**Limpeza** de execuções terminadas:
- Nunca toque execuções ativas. Recuse worktree com mudanças não commitadas.
- Mergeada: só apague a branch local se o último commit for ancestral da `origin/main`.
- Bloqueada ou interrompida: **antes de apagar**, salve `git format-patch --stdout <base>..<último>`
  em `runs/<id>/codigo-descartado.patch`.
- `git worktree remove --force <pasta>` e `git branch -D <branch>`. Não apague branches remotas.

## Depois de cada merge

`git pull --ff-only` no checkout, rode os testes, limpe a worktree da execução mergeada e só então
dispare a próxima fase.

**O processo que está rodando usa o código de quando foi aberto.** Um merge que muda a própria
fábrica (prompts, revisor, motor) só vale para execuções disparadas por uma TUI ou um `run`
**iniciados depois do pull**. Antes de disparar uma fase que depende de uma mudança da fábrica,
confirme que a TUI foi reaberta. Sinal de que não foi: as revisões não seguem o formato novo. Lembre a pessoa de reabrir a TUI para carregar o código novo (sem fechar
enquanto houver execução ativa, se a fábrica ainda não encerra os agentes ao sair).

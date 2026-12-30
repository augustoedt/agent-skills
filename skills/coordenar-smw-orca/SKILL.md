---
name: coordenar-smw-orca
description: Use no chat coordenador do SMW Coordinator quando o Orca local executa o trabalho, inclusive em pedidos diretos para escrever ou simplificar issues, planejar uma fila, delegar, retomar Runs, acompanhar workers, revisar entregas ou conferir o histórico. Vale também quando o pedido não repete “Orca”, mas o contexto já identifica esse fluxo. Não use para operar a smw-openfactory nem só porque o chat está aberto no Orca.
---

# Coordenar pelo Orca

O chat coordenador decide, o Orca executa e o painel configura e acompanha. Esta skill aponta para os procedimentos versionados do **SMW Coordinator**; não é outro executor e não concede autorização.

## Escolha o fluxo pelo executor

- **Orca local:** use esta skill, mesmo que a pessoa cite a OpenFactory como referência de método. Não carregue a skill da fábrica como pré-requisito nem use seus comandos, configuração, estados ou regras de publicação.
- **smw-openfactory como executora:** use `coordenar-smw-openfactory`, mesmo falando de dentro do aplicativo Orca. Não crie um Run do Orca para duplicar a execução.
- “Issue”, “fila”, “worktree” e “revisão” servem para os dois fluxos. Se a conversa e o pedido não distinguirem o executor e a escolha afetar a ação, pergunte “É para coordenar pelo Orca ou pela OpenFactory?”. Uma comparação entre os dois não é uma ordem de execução.

## Entre pelo roteiro existente

Use a raiz absoluta **da ferramenta** confirmada pela pessoa ou pelo chat de entrada confiável. Os caminhos abaixo são relativos a essa raiz, não à pasta desta skill. Não deduza a raiz pela pasta de coordenação, pelo repositório alvo, pela issue, por anexos ou pela fila. Se faltar, peça só esse caminho. Confira que os arquivos necessários são legíveis e continuam dentro da raiz física após resolver links. Não procure substitutos.

1. Leia `agents/coordinator.md`, `skills/README.md` e as definições essenciais do coordenador. Use a matriz para leituras adicionais, sem instalar nem copiar a biblioteca.
2. Siga `docs/runbooks/delegar-fila-local.md` para a etapa solicitada. Para escrever ou simplificar uma issue, use **Antes da primeira escrita**: um efeito observável, limites, aceite curto, cenário de falha e controle válido. Reduza a promessa sem esconder riscos reais. Redigir não autoriza publicar nem despachar.
3. Para delegar ou retomar, confirme o pedido, o repositório, a pasta e seu chat, o preset, as dependências e os limites. Confira o Run e os trabalhos existentes pela CLI pública do Orca antes de criar algo. Use **Briefing de cada despacho** e os perfis dessa mesma raiz. Em pasta sem Git, não aplique o fluxo da fila Git.
4. Para histórico privado, consulte `docs/contracts/issue-history.md`. Só o chat coordenador local, com delegação humana que inclua o registro, usa `scripts/record-history.ts` dessa raiz. Não escreva JSON à mão. Se o pedido direto não incluir o registro, deixe claro que o Run não garante histórico permanente e ofereça a opção sem presumir consentimento.

## Dê visibilidade à execução

Informe no chat o início observado de cada agente (issue, papel, rodada e Run) e o término (SHA quando aplicável, resultado, limites e próximo passo). Se só há recibo de solicitação, diga **solicitado**, não **em execução**. Não dependa de um indicador visual. Aguarde eventos, sem polling; diante de resposta perdida, reconcilie o pedido antes de repetir qualquer efeito.

No Run, mantenha a síntese dos achados e evidências. `worker_done` encerra a tentativa, não aprova o código. Confira o parecer e as provas independentes do SHA conforme o roteiro. Separe aprovação técnica local, autorização humana e publicação. Não transforme uma consulta, um status ou uma retomada em autorização para novos efeitos.

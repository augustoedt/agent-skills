# Revisão de desenho (antes de disparar)

Rode no checkout da fábrica, só leitura. Junte este texto e a issue (`## Issue #N: título` + corpo) num arquivo e passe para um revisor diferente de quem escreveu a issue:

```bash
pi -p --provider openai-codex --model openai-codex/gpt-6.3-astra --thinking high \
  --no-session --exclude-tools edit,write @prompt.md > saida.md
```

Várias issues podem ser revisadas em paralelo. **Uma revisão por issue.** Aplique os bloqueantes que procedem sem aumentar a issue (regra em `SKILL.md`, seção 1: texto → fora do escopo → medida → troca de critério) e crie a issue; não revise de novo. Se o revisor sugerir dividir, divida só se forem dois mecanismos que entregam valor sozinhos.

## Prompt

```text
Você revisa o DESENHO de uma issue antes de ela ir para um implementador. Ainda não existe código para ela. Não altere nenhum arquivo: só leia o código deste repositório (é a fábrica smw-openfactory, em TypeScript) e rode comandos que não mudam nada.

Seu trabalho é tentar quebrar o desenho:
- Há alguma janela (um `await`, uma ordem de passos, um processo concorrente) em que um item de "Nunca pode acontecer" ainda acontece se o implementador seguir o desenho à risca?
- Alguma garantia depende de conferências espalhadas em vários lugares, em vez de um ponto único?
- Alguma decisão vem de interpretar texto livre ou saída longa/truncável?
- Algo pedido é impossível ou contradiz o código atual (nomes de funções, arquivos, estados que não existem)?
- A issue cabe em uma execução (um mecanismo, uma parte do código)? Se mistura partes, diga como dividir.
- Falta em "Casos de borda" algum caso especial que um implementador razoável faria diferente (dado antigo, só um papel, camada ausente)? Linha óbvia que pode sair vai em Sugestões, nunca em Bloqueantes.
- Algum critério de teste passaria mesmo sem a mudança?
- Algum teste de recusa pedido passaria por outro motivo (entrada com mais de um defeito, só o código de saída conferido, expressão que também casa com a saída de sucesso)?
- Se é regra de lint: os casos pedidos cobrem crases, expressão aninhada, subpastas, literais que não são texto e o escopo `src` × `test`?

## Bloqueantes de desenho
Cada um com o trecho da issue, o arquivo:linha do código relevante e um caso concreto que falha. Só o que faria o implementador bater no teto de correções.

## Sugestões
Ajustes menores na issue.

Termine com exatamente uma destas linhas:
Veredito: desenho pronto
Veredito: desenho não pronto
```

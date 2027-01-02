# Modelo de issue para a smw-openfactory

Curta, com objetivo e limites, não passo a passo. Português do Brasil.

```markdown
<Uma ou duas frases: o que acontece hoje e por que é um problema. Com um caso concreto.>

> **Histórico:** <só se for uma reescrita: o que a tentativa anterior fez e por que bateu no teto.>

**Depende de:** #N (<por quê>)          ← só se houver

**Resultado esperado:** <o comportamento novo, do ponto de vista de quem usa.>

**Desenho:**                             ← obrigatório quando mexe em decisão da fábrica
- <o mecanismo escolhido: de onde vem a decisão, onde é conferido, o que acontece em caso de dúvida>

**Nunca pode acontecer:**                ← obrigatório quando mexe em decisão da fábrica
- <ex.: um texto mal formatado mudar o veredito; apagar commit ou arquivo da pessoa; um agente iniciar depois do encerramento>

**Fora do escopo:** <casos extremos que não valem a pena agora>

**Casos de borda:**                      ← só casos dentro do escopo que um implementador poderia fazer diferente
| Caso | Entrada | Resultado esperado |
|---|---|---|
| <nome curto, vira o nome do caso no teste> | <valores concretos> | <texto, valor ou código de saída exato> |

Os casos acima entram num único teste em tabela e contam como um critério.

**Critérios:**
- <comportamento verificável, cada um com o seu teste>
- Teste para cada item de "Nunca pode acontecer".
- Testes no arquivo do módulo; os que perderem o sentido são apagados.
```

## Conferência antes de publicar a issue

- [ ] Dá para dizer quais arquivos ela deve tocar? (Use isso no plano de paralelo.)
- [ ] Se mexe em veredito, cancelamento, retomada, publicação, exclusão ou concorrência: tem **Desenho** e **Nunca pode acontecer**?
- [ ] A decisão vem de um dado simples (uma linha, um estado, um commit), e não de interpretar texto livre?
- [ ] Nada nela pede `reset --hard`, `clean` ou apagar sem salvar antes?
- [ ] Casos extremos estão em **Fora do escopo**?
- [ ] **Casos de borda**: cada regra geral com um caso especial (só um papel trocado, dado antigo sem o campo novo, camada ausente) tem a sua linha, com resultado exato? 2 a 5 linhas, só o ambíguo; o extremo que não vale a pena vai para **Fora do escopo**. (Origem dos `wrong-result` em #276, #278 e #292.)
- [ ] Se mexe em teclado ou eventos externos: o teste usa os eventos reais (ex.: `readline.emitKeypressEvents` com as sequências de verdade), nunca objetos montados à mão?
- [ ] Cabe numa execução (uma ou duas rodadas)? Se não, simplifique a promessa; divida só se forem dois mecanismos que entregam valor sozinhos.
- [ ] No máximo 10 critérios (alvo até 6)?
- [ ] Um mecanismo e uma parte do código só? "Resultado esperado" com itens de partes diferentes, ou "Nunca" com garantias de mecanismos diferentes → divida (só ao escrever, nunca por causa de bloqueantes).
- [ ] Cada "Nunca pode acontecer" é garantido num **ponto único** (portão), e não por conferências espalhadas?
- [ ] Cada critério pede **um** teste novo, e só se nenhum teste existente já confere aquilo (casos parecidos viram uma tabela). Remoção apaga os testes do que saiu.
- [ ] Algum critério de teste passaria sem a mudança (ex.: trocar a função real por um booleano)? Exija que o teste falhe com o código antigo.
- [ ] Critério de **recusa ou erro** ("sai com código 2", "rejeita X"): o teste usa uma entrada com **um único defeito** e confere o **motivo** (a mensagem, no canal certo), não só o código? (Na análise das #100–#165, o tipo de bloqueante mais comum: 8 issues com teste de recusa que passava por outro motivo.)
- [ ] O valor esperado de cada teste pedido vem da **saída real** (processo, arquivo gravado, resposta do comando) ou de um **literal**, nunca da mesma função ou constante que a implementação usa? (`test-mirrors-implementation`: #20, #186, #113, #131.)
- [ ] Se o teste usa um dublê (`gh` falso, worker falso): o critério diz o que o dublê precisa simular e confere que ele **foi chamado** pelo processo testado (ou que não foi, quando não deve)? (`test-double-gap`: #20, #171, #191.)
- [ ] Issue de **regra de lint**: os critérios listam, com `lintText`, as variantes que costumam escapar: texto entre crases (`TemplateLiteral`), a expressão aninhada em outra, subpastas do caminho, literal que não é texto (`0n`, `null`, número) e o escopo `src` × `test` (inclusive `test/helpers.ts`)? (4 de 5 issues de lint foram bloqueadas por seletor impreciso.)
- [ ] Critério de mutação fala do **comportamento** que precisa falhar (ex.: "o adapter aceitar uma medição inválida"), nunca de cada linha de código? Com validação em camadas, remover uma linha que outra camada cobre é inofensivo, e o revisor acharia "falhas" sem fim.
- [ ] Se usa uma estrutura comum (adapter, interface, formato do `run.json`): ela só **acrescenta** (adapter novo, campo opcional) e herda a suíte de contrato? Se precisa mudar o significado ou remover algo da estrutura, isso é **outra issue**, explícita, que diz o que quebra e como migrar.
- [ ] Ao dividir uma issue: todas as partes foram criadas na hora, e o "Depende de" das issues dependentes aponta para a parte certa? A original só fecha quando a última parte existe.
- [ ] Tem a linha `Arquivos: a, b` (uma linha, começando com `Arquivos:`) com os arquivos **centrais** estimados (os do Desenho, sem testes novos), e `Depende de: #N` numa linha própria quando houver ordem? A fábrica lê essas duas linhas para sugerir a ordem (`plan recommend`, #191); nunca o resto do texto. Se mexe em `eslint.config.mjs`, `tsconfig.json` ou `package.json`, liste-os: a issue roda sozinha.
- [ ] Passou por **uma** revisão de desenho (`revisao-de-desenho.md`), com cada bloqueante aplicado sem aumentar a issue (texto → fora do escopo → medida → troca de critério)?
- [ ] Sem nenhuma menção a ferramentas de IA como autoras.

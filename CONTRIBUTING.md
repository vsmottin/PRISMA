# Como contribuir

Você pode ajudar o PRISMA mesmo que esteja começando com RISC-V, Logisim ou GitHub. Perguntas, correções de texto, traduções, exemplos e melhorias nos circuitos são bem-vindos.

## Por onde começar

- Procure uma issue com a etiqueta [`good first issue`](https://github.com/vsmottin/PRISMA/labels/good%20first%20issue): uma tarefa pequena, com instruções para quem está começando.
- Veja também [`help wanted`](https://github.com/vsmottin/PRISMA/labels/help%20wanted): tarefas em que o projeto precisa de ajuda e que podem exigir mais contexto.
- Encontrou algo confuso ou um erro? [Abra uma issue](https://github.com/vsmottin/PRISMA/issues/new). Não precisa ter uma solução.

Antes de começar uma tarefa, confira se alguém já está trabalhando nela e deixe um comentário dizendo que gostaria de ajudar. Se precisar de orientação, pergunte na própria issue.

## Relatar um problema ou sugerir uma ideia

Procure primeiro nas [issues existentes](https://github.com/vsmottin/PRISMA/issues) para evitar duplicatas. Ao abrir uma nova, explique:

- Qual arquivo, componente ou _datapath_ está envolvido.
- O que você esperava e o que aconteceu.
- Como reproduzir o problema, incluindo o programa usado e a versão do Logisim, quando houver.

Imagens e exemplos pequenos ajudam. Para ideias maiores, converse em uma issue antes de investir na implementação. Uma correção pequena pode ir direto para um _pull request_ (PR).

## Enviar uma mudança

1. Faça um _fork_ do repositório, clone sua cópia e crie uma _branch_ para a mudança. Para editar apenas um texto, você também pode usar o editor do GitHub.
2. Mantenha o PR focado em uma mudança. Siga as [convenções do projeto](CONVENTIONS.md) ao editar circuitos ou sua documentação.
3. Confira o resultado seguindo as orientações abaixo.
4. Abra um PR explicando o que mudou, por quê e como você verificou. Inclua o link da issue, se houver.

Pode abrir um PR como rascunho para pedir ajuda antes de terminar. Se não conseguiu verificar alguma parte, diga isso na descrição.

## Como verificar

**Textos e traduções:** revise a prévia do Markdown e confira os links. Edite os arquivos originais, `_localized/` e `_site/` são gerados automaticamente. Mudanças na documentação passam pela verificação automática do site no PR.

**Circuitos:** abra o componente e os _datapaths_ afetados no Logisim Evolution incluído no repositório:

```bash
java -jar logisim-evolution-4.1.0-all.jar
```

É necessário ter Java instalado. Siga as [instruções de execução](README.md#execução), use um programa adequado de [`codigos/`](codigos/) e confira os registradores ou a memória esperados. Descreva no PR qual programa usou e os resultados esperados e observados. Se corrigiu um erro, inclua um exemplo que permita reproduzi-lo. Atualize a documentação e a imagem do circuito quando a mudança as afetar.

## Respeito e colaboração

Siga nosso [Código de Conduta](CODE_OF_CONDUCT.md). Dúvidas são bem-vindas: ninguém precisa saber tudo para contribuir.

# Escola: cadastro de alunos em Java

Um programa de janela para cadastrar alunos: nome, sexo, idade, matrícula e ano de ingresso. Os dados ficam em um arquivo de texto, sem precisar de banco de dados.

O projeto foi construído em passos pequenos, um commit por funcionalidade: primeiro a tela, depois os botões, o arquivo e, por fim, a separação em camadas.

![Tela do cadastro, com alunos fictícios](escola-cadastro-de-alunos.png)

> **Situação:** projeto de estudo. Salvar com o sexo em branco, ou com texto no lugar de um número, ainda dá erro. Não use com dados reais.

## Como executar

É preciso ter o JDK 17 e o Maven. Testado no Windows:

```bash
git clone https://github.com/jocile/escola.git
cd escola
mvn package
java -jar target/escola-1.0-SNAPSHOT.jar
```

Rode dentro da pasta do projeto: o programa lê e grava o `Alunos.txt` ali. Sem o arquivo, ele começa com a lista vazia.

## Organização e decisões

| Pacote | Responsabilidade |
| --- | --- |
| `visao` | a janela, feita com Swing no editor visual do NetBeans |
| `entidades` | `Aluno`, `Professor` e `Disciplina` (as duas últimas ainda sem tela) |
| `dao` | leitura e gravação do arquivo: a classe abstrata `DAO` e a `AlunoDAO` |

- Java 17 com Swing, sem biblioteca externa.
- O arquivo separa os campos por `;`, com uma linha de cabeçalho.

## Exercício sugerido: ache o commit que quebrou

Uma versão antiga apagava os alunos ao salvar. O defeito já foi corrigido, mas continua no histórico.

1. Vá para a versão com defeito, com `git switch --detach dad18f7`. Compile, cadastre um aluno e abra o `Alunos.txt`. Os alunos antigos sumiram.
2. Desfaça a mudança nos dados com `git restore Alunos.txt` e repita o teste no commit `29bf8f1`. Ali eles continuam no arquivo (só o cabeçalho some, que é outro defeito).
3. Descubra, com `git log`, `git bisect start dad18f7 29bf8f1` e `git show`, qual commit trouxe o defeito e por quê.

## Origem e licença

Projeto de estudo de Jocilé Serra, de junho de 2023. Licença [MIT](LICENSE).

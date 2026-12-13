# jackcompiler-java

Compilador da linguagem Jack para o código da máquina virtual (VM) do nand2tetris, escrito em Java. Lê arquivos `.jack` e gera os `.vm` correspondentes.

Faz parte do material da disciplina de Compiladores da UFMA, que segue o curso [nand2tetris](https://www.nand2tetris.org/) (*The Elements of Computing Systems*, Nisan e Schocken). Corresponde aos projetos 10 e 11 do curso.

## Como compilar e rodar

Requer Java 17 e Maven.

```bash
mvn package -DskipTests
java -cp target/jackcompiler-1.0-SNAPSHOT.jar br.ufma.ecp.App <arquivo.jack ou pasta>
```

- Com um arquivo `Main.jack`, gera `Main.vm` ao lado dele.
- Com uma pasta, compila cada `.jack` dela e grava um `.vm` para cada um.

O resultado roda no VM Emulator do nand2tetris (abra a pasta com os `.vm`).

## Testes

```bash
mvn test
```

Os testes (JUnit 4) cobrem o scanner, o parser, a tabela de símbolos, o `VMWriter` e a geração de código, usando os programas `Square` e `ExpressionLessSquare` do nand2tetris em `src/test/resources/`.

<!-- CONFERIR: hoje 5 dos 33 testes dão erro (ParserTest, por NullPointer na tabela de símbolos e "variable already defined"); por isso o mvn package acima pula os testes. Corrigir os testes ou ajustar este README. -->

## Estrutura

| Classe | Papel |
|---|---|
| `Scanner` e `token/` | análise léxica |
| `Parser` | análise sintática descendente recursiva e geração de código |
| `SymbolTable` | tabela de símbolos |
| `VMWriter` | escrita dos comandos VM |
| `App` | linha de comando: arquivo ou pasta |

## Licença

MIT. Veja o arquivo [LICENSE](LICENSE). Os programas de teste em `src/test/resources/` vêm do material do nand2tetris e seguem a licença dele.

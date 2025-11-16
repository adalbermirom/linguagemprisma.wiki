 

`Caso não tenha instalado prisma, vá até a página:`
[Github](https://github.com/adalbermirom/linguagemprisma.git)

 

Para começar vamos precisar de:

* um editor de texto simples;
* Runtime Prisma instalado;

Você pode usar o editor de sua preferência: Geany, Visual Code, Sublime, NotePad++, ou outro. 


 *Para o seu editor reconhecer a sintaxe da linguagem Prisma é preciso um arquivo de configuração. Atualmente, eu tenho para o Geany, aplicativos baseados no Gtksourceview, e Visual Code.*


Para o Geany, vá na pasta "install_utils/geany".


Outros arquivos de highlighting serão disponibilizados em breve. Você, também pode contribuir, criando um arquivo de configuração para outro editor.


***


## Função imprima()

Abra seu gerenciador de arquivos, crie uma pasta específica para os exemplos no diretório home ou em documentos. Pode ser `programas`.


Crie um novo arquivo com o nome de `ola.prisma`, abra no editor e digite o seguinte comando dentro:

```lua
 imprima  "Ola mundo em linguagem Prisma!";
```

Abra o terminal na mesma pasta onde está o exemplo e ditige:
`prisma ola.prisma` 

Saída: 
`Ola mundo em linguagem Prisma!`
 

 *Uma única linha aqui, já é um programa, que mostra a mensagem na janela do terminal ou cmd do Windows.*

***

Vejamos

* Você acabou de aprender uma função: `imprima` que serve para mostrar valores na tela do terminal.

* O texto entre aspas é chamado de string, que significa 'cadeia' de caracteres.

> O interpretador não interpreta nada do que está dentro de uma string

> ela é tratada como um objeto que se pode manipular e ser exibido na tela.

 

A função imprima dispensa o uso dos parênteses:

* Quando o único argumento for uma string.

* Quando o único argumento for uma tabela.

*Veremos sobre strings e tabelas com mais detalhes futuramente.*


Reescreva o comando anterior da seguinte forma:

```lua
imprima ("Ola mundo em Prisma!"); //--> execute e veja que o resultado será o mesmo.
```
 

Tente agora:
```lua
imprima ( "Ola mundo \n em \n Prisma" );

```

 
`Deve ter notado uma grande diferença`

Cada trecho saiu em uma linha diferente. Isso foi devido ao `\n`.

O `\n` é chamado de caractere de escape nova linha. 

Quando há um desses dentro de uma string, ele não é impresso, em vez disso o texto vai para linha seguinte. 


Há diversos caracteres de escape, vejamos quais são eles:

 
## Sequências de escape em Prisma:

`\a` – campainha (dá certo só no Windows):
```lua
  es.escreva('\a\a\a\a pressione enter\n');
```

 

`\n` – nova linha: 
```lua
es.escreva('exemplo\nde\nescape de\nnova linha:\\n');
```

 
`\b` – backspace (apaga um caractere anterior):
```lua
es.escreva('exemplo de escape backspace apagando o n 3: 123\b45');
```
 

`\f` – avanço de página:
```lua
es.escreva('\n\nexemplo de\fescape\favanço de\fpágina\n\n');
```
 

 `\r` – Retorno do carro (volta para o inicio da linha):
```lua
es.escreva('------------------------------- Carro!!!\rExemplo de escape retorno do ');
```
 

 `\t` – tabulação horizontal:
```lua
es.escreva('\n\n Exemplo de \t tabulação \t horizontal\n em Prisma \t usando \t a função es.escreva!!!\n\n');
```

`\v` – tabulação vertical:
```lua
es.escreva'\nEste é um exemplo\vde\vtabulação\vvertical\n\n';
```
 

`\’` – aspas simples:
```lua
es.escreva('Entre aspas simples: \'ola mundo!!!\'\n\n');
```
 

`\”` – aspas duplas:
```lua
es.escreva'\"aspas duplas\"\n\n';
```
 

 `\\` – barra invertida:
```lua
es.escreva("usando barras: \\ entre barras \\ \n\n");
```

Escape da tabela ASCII (0-255)

 `\nnn`  (preencha com zero à esquerda se tiver menos de 3 digitos)

```lua
es.escreva"Usando tabela ASCII: \065\066\067\n\n";
```
*Obs. o código do escape é em decimal não em octal!*

Tabela ASCII em hexa decimal: 
`\xhh`
```lua
es.escreva"Usando tabela ASCII em hexa: \x41\x42\x43\n\n";
```


***


## Função es.escreva()

Você deve ter notado que usamos a função es.escreva() nos exemplos acima.

Ela é muito parecida com o imprima, mas há algumas diferenças:

* Ela imprime a mensagem e o cursor fica na mesma linha.
* Ela aceita vários argumentos, mas não insere espaços entre eles ao imprimir, diferente do imprima.
* Esta função fica dentro da biblioteca padrão de entrada/saída `es`, por isso devemos usar es.escreva() e não somente escreva();
 
Exemplo:
```lua
es.escreva('Ola ', 'mundo ', 'em ', 'Prisma!');
```

Podemos usar tanto a função imprima quanto a função es.escreva, depende do propósito.

Podemos imprimir também números, além de texto (strings)

```lua
imprima ( 2048 ); //--> saída: 2048 + nova linha
es.escreva ( 5 ); //-->saída: 5
```

***

## Comentários

Muitas vezes queremos escrever algumas dicas dentro do código fonte, essas dicas não podem ser interpretadas como comandos.

Use duas barras '//' para comentários de uma linha.

```lua
//tudo o que estiver aqui até o final da linha será ignorado pelo compilador/interpretador!
imprima(sis.nome); //--> saída 'linux' ou 'win64', depende do sistema. Isso é um comentário!
```

Use `/*` para abrir e `*/` para fechar um comentário de várias linhas:

```lua
/* Este é um 
comentário de
várias linha!
*/
imprima("Fim");
```

Os comentários estilo Lua são suportados também por Prisma:

* `--` linha única.
* `--[[  ]]` para várias linhas.`

```lua
-- Comentário de uma linha.
--> Assim também funciona, pois o > faz parte do comentário e será ignorado pelo interpretador ou compilador!
--[[
    Este é um 
    comentário 
    de várias linhas 
    estilo Lua
]]

--[==[
   se tiver colchetes [[ internamente use '=' quantos precisar, 
   para não dar conflito.
   Lembre-se de fechar com a mesma quantidade de '=' que abriu!
]==]

```

## Função principal()

A função principal é especial. 

Ela é chamada automaticamente pelo interpretador Prisma, recebendo um argumento: a lista de argumentos passada no terminal.

Nos exemplos simples,  não vamos usá-la para simplificar o entendimento.

Mas em programas grandes é importante o seu uso, pois fica melhor organizado o código.

Veja:

```lua
função principal(arg)
    imprima(arg[0]); //-->saída é o nome do próprio programa
fim

```

Usando funções após a principal()
```lua

local soma, sub, mul, div, resto; //--> declare antes da principal como local e implemente após ela.

função principal (arg)
    local ret = soma (1, 2);
    imprima(ret); //--> saída: 3

    imprima (sub(5, 3)); //--> saída: 2
    imprima (mul(2, 3)); //--> saída: 6
    imprima (div(10, 2)); //--> saída: 5
    imprima (div(7, 2)); //--> saída: 3.5
    imprima (resto(7,2)); //--> saída: 1;
fim

funcao soma(a, b)
    retorne a + b;
fim

funcao sub(a, b)
    retorne a - b;
fim

funcao mul(a, b)
    retorne a * b;
fim

funcao div(a, b)
    retorne a / b;
fim

funcao resto(a, b)
    retorne a % b;
fim



```





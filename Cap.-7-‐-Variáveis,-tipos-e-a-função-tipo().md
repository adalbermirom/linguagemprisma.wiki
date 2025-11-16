Ao trabalharmos com uma linguagem de programação, devemos saber quais são os tipos de dados suportados, isto é, que dados podem ser usados nesta linguagem. 

Já vimos dois tipos de dados nos primeiros programas, o tipo string `"texto entre aspas"` e o tipo número `2048` por exemplo.

## Variáveis

Variáveis são nomes criados pelo programador para representar um dado dentro da linguagem. 

Geralmente a variável representa o endereço na memória do valor atribuído.

Exemplo: 
```lua
local x = 10;
imprima(x);
```
> Perceba que `x` recebe o valor de 10.

> Ao usar a variável `x` como argumento na função `imprima`, o valor `10` é mostrado na tela e não a palavra x.

Esse processo de guardar um valor em uma variável é chamado de atribuição.

Podemos alterar o valor, durante a execução do programa:
```lua
    local n = 1;
    n = n + 10; //--> agora n é 11 ( n é igual ao valor atual de n: 1 mais 10 = 11 )
    n = 1000 - 1000; //--> n é 0;
```

> Note que ao atribuirmos um novo valor a uma variável já existente, o valor antigo se perde e o novo fica em seu lugar!

O nome `variável` vem do fato dela poder `variar` seu valor.

Quando não podemos mudar o valor de uma variável, ela é chamada de constante em outras linguagens.

Prisma não tem constante, tudo é variável, a não ser que usemos metatabelas, mas isso é bem avançado, conteúdo futuro.


### Regras para declarar uma variável

Uma variável pode ser criada com qualquer nome que não seja uma palavra reservada.

No entanto, devemos seguir alguns critérios:

* Nunca inicie com um número, exemplo: ` 1x = 2` dá erro. 

* Pode iniciar por Underline (sublinhado) ou letra: `_ARQ_ = "test.txt";`, `total_custos = 125;`, `mes4 = "abril"`

* Escolha nomes que façam sentido, exemplo: `custo_total = 1900.00;`

* Para nomes compostos, pode usar este estilo: `nome_cliente = "João";` ou `nomeCliente = "João";`

* Cuidado com conflitos na hora de escolher um nome de variável. Por exemplo, a variável global _VERSAO já existe, se você usar este nome vai apagar o valor original.

* Sempre que puder use variáveis locais, basta colocar a palavra chave `local` antes.



Podemos atribuir vários valores na mesma linha:
```lua

local a, b, c = 1, 2, 3;
imprima(a); //--> saída: 1
imprima(b); //--> saída: 2
imprima(c); //--> saída: 3

//--> recebendo vários retornos de uma função:
local pasta, nome, ext = sis.nome_arquivo("C:\\User\\conf.bat");
imprima(pasta); //--> saída: C:\User\
imprima(nome);  //--> saída: conf
imprima(ext);  //--> saída: bat

//--> se tiver mais variáveis do que valores, as variáveis que sobram ficam com valor nulo:
local x, y, z = 1, 2;
imprima(x);//--> 1
imprima(y);//--> 2
imprima(z); //--> nulo

//--> se houver mais valores que variáveis, os valores a mais se perdem:
local a, b = 1, 2, 3; //--> 3 se perdeu
imprima(a, b); //--> 1   2

```


***

Variáveis em Prisma não possuem tipos fixos, são tipadas dinamicamente.

Não é necessário declarar qual tipo uma variável irá armazenar, como é feito em C por exemplo: `int x = 12;`.

Basta inicializá-la, exemplo:

```lua
local x = 12;  //--> x é um número
x = 3.333333 ; //--> outro número
x = "uma frase qualquer" ; //--> uma string
x = {}; //--> uma tabela.
```
Observe que a variável `x` trocou de valor várias vezes, e cada valor com um tipo diferente.

Você pode declarar uma variável `local` sem atribuir um valor e só atribuir mais tarde.

O valor dela será nulo antes de receber um valor válido:
```lua
local nome;
imprima(nome); //--> nulo

imprima('Digite seu nome:');
nome = leia();
imprima('Olá, ' .. nome);
```

## Variáveis globais

Quando iniciamos uma variável sem usar a palavra `local`, ela é automaticamente definida como variável `global`.

Isso quer dizer que ela pode ser usada em qualquer parte do programa, mesmo em uma biblioteca externa.

Exemplo: `_MINHA_GLOBAL = -12;` agora ela pode ser usada em qualquer parte do programa durante a execução.

Como vimos anteriormente, é uma boa prática usar variáveis locais: `local conteudo = ...`

Use variáveis globais somente se souber o que está fazendo e realmente precise.

 > Por convenção usamos variáveis globais com letras maiúsculas: `_VERSAO` `TEMPO_MAX` `QTD_VIDAS`.






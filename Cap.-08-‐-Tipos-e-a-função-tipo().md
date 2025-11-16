## Tipos de dados

 
Diferentemente de outras linguagens que têm muitos tipos de dados, em Prisma, o número deles é bem reduzido e isso favorece a rapidez do aprendizado.

Os tipos de dados em Prisma são:

`número, string , tabela, funcao , userdata, boolean, nulo, thread;`


 > Para sabermos o tipo de um dado existe a função tipo(); ex.: `imprima ( tipo( 5 ) ) ; //--> numero`


Agora analisaremos cada um deles com exemplos, se possível tente assimilar ao máximo o conceito e utilidade:

 
### Tipo numero

É qualquer número, não diferencia entre decimal fracionado e inteiros.

ex:
 ```lua
local x = 12; 
local y = 3.14;

imprima( tipo(x) , tipo(y) ); //-->  numero       numero

```
 
 * A funcao tipo() retorna o tipo de variável.*

> Não use vírgula para separar as casas decimais, em programação é usado o ponto!

Podemos fazer operações aritméticas com números:
```lua
local x = 10;
imprima(x + x); //soma --> 20
imprima(x - 1); //subtração --> 9
imprima(x * 3); //multiplicação --> 30
imprima(7 / 2); //divisão fracionada --> 3.5
imprima(7 /. 2); //divisão inteira --> 3
imprima(7 % 2); //resto --> 1 ( 2x3 = 6 resta 1)
imprima( x ^ 2); //potência de 2 --> 100 (10 x 10 = 100)

```
Ainda temos os operadores bitwise, o veremos mais futuramente.


### Tipo string

 
Qualquer sequência de caracteres entre aspas simples ou duplas, ou entre duplo colchetes(multilinha);

Exemplos:

```lua
local x = "\n\n Isto é uma string\n" ; 
//aceita caracteres de escape \n = nova linha;
 
local y = '\n\nIsto é uma string entre aspas simples';

//--> sempre feche a string como o mesmo caractere de abertura!
 
local z = [[esta
 
é uma
 
string multilinha
 
não aceita caracteres de escape ela é visualizada
 
tal como se encontra aqui!
 
]]
 
imprima ( tipo(x), tipo(y) , tipo (z) )
// -->saida = string        string        string
```

Se quisermos usar os colchetes em uma string multilinha, podemos colocar o sinal de `=` para evitar conflitos:
```lua
local s = [===[
Olá, posso usar [[ e ]] ou [=[ e ]=] aqui dentro, 
desde que não tenha os '=' na mesma quantidade
que foi aberta a string multilinha.
]===];

imprima(tipo(s)); //--> string

```

***

### Tipo tabela

Poderoso recurso para manipulação de dados em massa.

Variável capaz de armazenar mais de um valor e esses valores ficam guardados em subdivisões dentro da tabela através de índices ou campos. 

Não é necessário declarar o tamanho da tabela como na maioria das linguagens.

> Tabelas podem ser conhecidas como vetores, matrizes, arrays, listas, hashmaps etc. em outras linguagens.

Exemplos:

```lua
//--inicializando uma tabela vazia, use chaves vazias:
local tab = {};
 
//--inicializando uma tabela com alguns índices:
local tab2 = { "um elemento string" , 12 , 14 , "Quinta" , "nome" };
 
//-- por padrão tabelas em prisma iniciam pelo índice 1 
//-- e não zero como na maioria das linguagens.

//-- acessando cada valor pelo índice:
imprima( tab2 [1] , tab2 [2] , tab2 [3] , tab2 [4] , tab2 [5]  );
 
//-- ou use o comando desempacote:
 
imprima( desempacote( tab2) );
 
//-- atribuindo novos elementos à tabela:
 
tab[1] = "primeiro elemento";
 
tab[2] = "segundo elemento";
 
//-- fazendo um tabela com campos:
//--índices serão 'strings' e não números:
 
local tab3 = { ["dia"] = 15 , ["mes"] = 12 , ["ano"] = 2014 };
 
imprima( tab3[ 'dia' ] .. '-' .. tab3['mes'] .. '-' tab3['ano'] ) 
//-- saída = 15-12-2014;
 
//-- logicamente existe um jeito muito 
//-- mais prático de fazer isso acima, veja:
 
tab3 = {}; //--criamos outra tabela vazia na variável tab3.
 
tab3.dia = 15; tab3.mes = 12 ; tab3.ano = 2014;
 
imprima( tab3.dia .. '-' .. tab3.mes .. '-' .. tab3.ano ) // --> 15-12-2014
 
//-- poderia ser também = tab3 = { dia = 15 , mes = 12 , ano = 2014 };

imprima( tipo(tab3) ); //--> tabela

```

Tabela é um recurso tão poderoso, que podemos armazenar qualquer valor, menos `nulo`.

Podemos armazenar uma função em um campo de tabela, um método:

```lua
local io = {};
io.puts = funcao(s)
    imprima(s);
fim

io.puts("Ola mundo!"); //--> Ola mundo!

```
> observe que usamos o '.' para acessar o método puts em 'io'

Se usarmos os `:` para acessar o método de uma tabela, ela será enviada para a função automaticamente por meio da palavra chave `este`.

```lua
local conta = { saldo = 0 };
funcao conta:deposito(valor)
    este.saldo = este.saldo + valor;
fim

funcao conta:saque(valor)
    este.saldo = este.saldo - valor;
fim


conta:deposito(1000);
imprima(conta.saldo); //--> 1000

conta:saque(100);
imprima(conta.saldo); //--> 900

```

> Note que usamos `:` para acessar somente as funções.
> Os campos que não são funções acessamos normalmente com um `.`

A versão Prisma atual permite uma nova maneira de acessar métodos, usando a sequência `->`

Exemplo:

```lua
   
  local cliente = {};
  funcao cliente->defina_dados(nome, email)
      este.nome = nome;
      este.email = email;
  fim

  funcao cliente->obtenha_dados()
      retorne este.nome, este.email;
  fim

  cliente->defina_dados("João", "joao@simples.com.br");
  
  local nome, email = cliente->obtenha_dados();
  imprima(nome); //--> João
  imprima(email);//--> joao@simples.com.br

  //--podemos usar os : também
  
  imprima( cliente:obtenha_dados()); //--> João    joao@simples.com.br
  
```

Qual usar?  `:` ou `->`

* Qualquer um, use o que achar melhor.



***


### Tipo função


São trechos automatizados de rotinas de execução.

* Funções podem receber parâmetros. 
* Podem retornar valores

São muito úteis para organizar o programa em blocos de rotinas.

Exemplos:

```lua
//--declarando uma função soma use a palavra reservada funcao:
 
local funcao soma ( a , b)  //--recebe a e b
  retorne a + b ; //-- retorna o valor de a somado com b
fim
 
local funcao quadrado ( a )
   retorne a * a; //-- retorna a multiplicado por a
fim
 
local funcao raizquadrada ( a )
    retorne a^ ( 1/2 ); 
//-- retorna a elevado a 0.5 , o que 
//-- equivale a raiz quadrada de "a";
fim
 
//-- chamando as funcoes criadas
 
imprima( "soma de 2 e 5 = " , soma( 2 , 5 )  ); 
//--> soma de 2 e 5 =    7
 
imprima ( "5 ao quadrado = " , quadrado( 5 ) ); 
//--> 5 ao quadrado =    25
 
imprima( "raiz quadrada de 25 = " , raizquadrada( 25 ) ); 
//--> raiz quadrada de 25 =    5
 
imprima( tipo( raizquadrada )  ); //-->  funcao

```
 

Funções em Prisma podem retornar mais de um valor:

```lua
local funcao duploquadrado ( a , b )
     retorne a*a , b*b;
fim
//--Cada retorno deve estar separado por vírgula e no final um ponto e vírgula;
 
 //--recebendo os retorno separados por vírgulas
 
local n1 , n2 = duploquadrado ( 2 , 4 ); 
//-- retorna o numero 2 e o numero 4 elevados ao quadrado;
 
//-- repare que para cada retorno deve ter 
//-- uma variável à esquerda separada por vírgula.
 
imprima( n1 , n2 );
 
leia();
```

> Se uma função retornar mais de um valor e você se esquecer de colocar mais de uma variável à esquerda do `=` , só o primeiro valor será atribuído os demais se perderão.



### Tipo userdata

 
É um tipo de dado que armazena um ponteiro para uma variável em C.

Só é utilizado para acessar dados e funções vindos da linguagem C. 

Exemplo:
```lua
 local c = inclua'pcrypto'
 local ctx = c.inicie('sha256');
 imprima(tipo(ctx)) //--> userdata / ou o tipo retornado pelo metamétodo __tipo se estiver ativado.
```

***

### Tipo booleano

 

Armazena apenas dois valores: falso e verdadeiro ( em inglês: false , true );

Exemplo:

```lua
imprima ( tipo(falso) ); //-- > booleano
local a = 1;
local b = 2;
local c = a > b;
imprima(c, tipo(c)); //--> falso    booleano
```

***

 
### Tipo nulo


É qualquer valor inexistente, vazio.

Exemplo:

```lua
imprima (   tipo( x )    ); //--> nulo
//-- se x não foi declarada ainda então não existe,
//-- logo a saída será nulo.
```

O valor nulo é considerado falso em testes de condição em Prisma.

```lua
local x = nulo;
se x entao 
   imprima 'existe' 
senao 
   imprima 'nao existe' 
fim 
```

Para matar uma variável basta atribuir a ela o valor nulo:

```lua
local x = 20; //--x existe, possui um valor
x = nulo; //-- x não existe mais, seu valor é nulo;
```

 








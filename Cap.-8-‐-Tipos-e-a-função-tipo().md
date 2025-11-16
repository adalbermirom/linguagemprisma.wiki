## Tipos de dados

 
Diferentemente de outras linguagens que têm muitos tipos de dados, em Prisma, o número deles é bem reduzido e isso favorece a rapidez do aprendizado.

Os tipos de dados em Prisma são:

`número, string , tabela, funcao , userdata, boolean, nulo, thread;`


 > Para sabermos o tipo de um dado existe a função tipo(); ex.: `imprima ( tipo( 5 ) ) ; //--> numero`


Agora analisaremos cada um deles com exemplos, se possível tente assimilar ao máximo o conceito e utilidade:

 
### numero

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


### string

 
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


 





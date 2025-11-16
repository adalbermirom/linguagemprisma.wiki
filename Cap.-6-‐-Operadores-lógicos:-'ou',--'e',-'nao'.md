
Em especial, dê uma atenção ao operadores lógicos, verá o quanto será recompensador, pois problemas complexos serão facilmente resolvidos com o uso de um operador lógico, ok!

***

## Operador lógico `ou`

O `ou` retorna o primeiro valor válido dentre vários, ou então nulo caso nenhum seja válido.

Muito útil para testar se uma variável já existe e atribuir ou não um valor a ela. 

Veja:
```lua
 local x = x ou 1; 
 imprima(x);
```



Interprete assim: x é igual ao próprio x, se ele já tiver valor ou a 1 se ele ainda não tiver valor.


> Você deve ter notado que para criar uma variável, usamos a palavra `local`, isso garante que ela seja visível apenas dentro de seu bloco. O bloco pode ser uma função, um laço condicional ou de repetição, ou ainda o bloco do arquivo principal.

> Usando a palavra `local` garantimos eficiência em nosso programa. Variáveis locais são acessadas com mais rapidez.

> Com o seu uso também ganhamos segurança pois uma variável local não pode ser modificada fora do seu bloco.


*Você pode colocar vários operadores ‘ou’ em sequência, veja:*

```lua
local x = T  ou B ou "Eu sou válido";
imprima ( x ); 
```

* T não é válido, então o teste passa para B.
* B não é válido, o teste passa para "Eu sou válido"
* "Eu sou válido" é um valor válido logo x vai ser igual a "Eu sou válido"

> Um valor válido é qualquer valor diferente de falso e nulo. 
 
> Se você testar vários valores e todos forem nulo, o retorno é nulo. 

Se você testar vários valores e um for falso e o restante for nulo, então falso é atribuído, veja:

```lua
 local z = falso;
 local b = nulo;
 local t = nulo; 

 x = b ou t ou k ou z;
 
imprima( x ) ; //--> saída: falso;

```
 

 *O ou pode ser usado em testes de condições com o comando ‘se’ que veremos mais adiante, veja:*

```lua
 local a = 1 ; b = 3;
 
 se a > 0 ou 3 > 0 entao
     imprima(" a ou b é maior que zero \n");  
 senao 
     imprima("Nem a, nem b é maior que zero \n");
 fim
```

***


## Operador lógico `e`


O operador `e` retorna o primeiro valor inválido ( falso ou nulo).

```lua
local x = "valor valido" e TT ;  

//--> TT é nulo já que não atribuímos nada a ele ainda
 
imprima (x); //saída nulo
 
local a = falso;
local b = 2; // somente b é valido
 
x = b e a;
 
imprima( x); //saída falso
 
x = falso e nulo;
 
imprima (x); //saída falso

```
  

Caso não tenha nenhum valor inválido o último valor é retornado, veja:
```lua

local x = 2 e 4 e 5;
 
imprima (x) // saída 5
```

Podemos usar o operador `e` em um teste de condição, neste caso ambos os valores devem ser válidos para a condição ser satisfeita:

```lua
local a = 1;  
local b = 10;
 
se a < 100 e b < 100 entao
     imprima("Os dois numeros são menores que 100\n");
senao
     imprima("Um dos números nao é menor que 100\n");
fim
```


***



## Operador lógico `nao`

 

O operador lógico `nao` é unário, não exige dois valores para a operação, apenas um, antecedendo-o: `nao var`

Este operador retorna o oposto do valor:

* se o valor for válido, retorna falso;
* Se o valor for inválido (nulo ou falso) retorna verdadeiro.

Veja:

```lua
local y = verdadeiro.
local x = nao y;
 
imprima( x ); //--> saída: falso;


imprima ( nao nulo ); //--> saída: verdadeiro;
 
imprima( nao falso ); //--> saída: verdadeiro;
 
imprima ( nao verdadeiro ); //--> saída: falso;
 
local a = 1;
 
imprima ( nao a ); //--> saída: falso;

```

É muito útil em condições:

```lua
local a, msg_err = es.abra( 'arquivo.txt' , 'leitura' );
 
se nao a entao 
    imprima (msg_err) 
fim

```

Caso haja um erro ao tentar abrir o arquivo o retorno é nulo. 

Sendo nulo o operador `nao` irá retornar o contrário, isto é, verdadeiro.

Assim a condição é satisfeita e a mensagem de erro é impressa.

 
 
 
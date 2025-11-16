

O escopo pode ser: global ou local.

Em Prisma, qualquer variável declarada é global, isto é, seu valor pode ser usado em qualquer parte do programa ou dos módulos do programa principal.

Já a variável de escopo local ao ser declarada deve ser antecedida pela palavra reservada `local`

Exemplo: 
```lua
local x = 1;
```

Deste modo este tipo de variável não é visível fora do bloco ao qual pertence. 

O bloco pode ser uma função, um laço condicional ou de repetição, um bloco simples ou um programa Prisma.

A vantagem em se declarar uma variável local é a segurança para que ela não seja modificada por uma função externa acidentalmente.


Para entender melhor vejamos os exemplos:

```lua
//--exemplo de variáveis locais e globais:
 
funcao mostre_var ( )
       imprima ( var1 , var2 );
fim 
 
funcao inicie_var ( )
     var1 = "Ola!" ;
     local var2 = "Mundo!";
fim 
 
 
funcao principal ( )
      inicie_var( ); //--chamando inicie_var
      mostre_var ( );//--> Ola!    nulo

    retorne 0;
fim
 
```

 
O resultado será: Ola! nulo


A segunda variável é local por isso não é visível fora da função `inicie_var()` e seu valor fora dela é inexistente: nulo.

 

Para controlar o escopo das variáveis sem precisar fazer uma função toda vez, podemos criar um bloco de comandos com as palavras reservadas inicio fim, veja:

```lua 
inicio  //--bloco
   local var1 = 1;
   local var2 = 2;
 
  imprima ( var1 , var2 ); //--> 1   2
fim 
 
imprima ( var1 , var2 ); //--> nulo    nulo

```

> Ao tentar imprimir var1 e var2 fora do bloco, o resultado é nulo para as duas, pois são locais.


 
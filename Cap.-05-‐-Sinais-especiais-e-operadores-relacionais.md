São eles:

## Concatenar strings:
`..` Serve para concatenar textos (strings)
```lua
local s = "Lingua" .. "gem" .. " " .. "Prisma";
poe(s); //--> saída: Linguagem Prisma
```

***
## Número variado de argumentos em função:

`...` Indica parâmetros variados. A função `imprima`, por exemplo aceita um número variado de argumentos.

Ela poderia ser declarada assim: `funcao imprima(...)`

Não se preocupe veremos com mais calma esse operador.

***

## Operador de tamanho \#

Este operador serve para retornar o tamanho de strings e tabelas.

```lua
local s = 'abc';
local tab = {1,2,3,4,5,6};
imprima( #s); //--> 3
imprima( #tab); //--> 6
```

***

# Operadores relacionais:

São muito úteis para testes de condições, retornam verdadeiro ou falso.

## Igualdade

`==` Serve para testar a igualdade de valores.

```lua
  imprima( 10 == 20 ); //--> saída: falso
```

## Maior ou igual a

`>=` testa se um número é maior ou igual a outro.

```lua
   local a = 10;
   local b = 20;
   imprima ( b >= a ); //-->saída verdadeiro
```

## Menor ou igual a

`<=` Testa se um número é menor ou igual a outro
```lua
    local n1 = -1;
    imprima ( n1 <= 0 ); //--> saída: verdadeiro. (um número negativo sempre é menor que zero)
```

## Diferente

`<>` Testa se dois valores são diferentes

```lua
   imprima ( 10 <> 10 ); //--> falso (10 não é diferente de 10)
```

## Menor que

`<` Testa se um valor é menor que outro.

```lua
  imprima( 10 < 20 ); //--> verdadeiro
```

## Maior que

`>` Testa se um valor é maior que outro.

```lua
    imprima( 20 > 10 ); //--> verdadeiro
```

## Veja um exemplo de lógica condicional usando os operadores relacionais:

```lua
   local x = 10;
    se x < 0 entao
        imprima('X é menor que zero!');
    senaose x == 0 entao
        imprima('X é igual a zero!');
    senao
        imprima('X é maior que zero!');
    fim
```

> Observe que usamos o se, o senão e o senãose para criar uma lógica condicional em nosso exemplo.

> Se você mudar o valor de x, mudará também qual frase será mostrada dependendo de qual valor colocar em x.


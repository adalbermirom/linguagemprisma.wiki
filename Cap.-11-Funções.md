## O que é função?

Função é um bloco de código executável feito para ser reaproveitado em outras partes do programa principal. A função pode receber valores (argumentos), manipular esses valores e, pode também, devolver valores (retornos).

As funções são essenciais para modularizar o programa, com isso temos um programa bem organizado, fácil de ler e manter.

## Como usar funções

Para fazer uma função usamos a palavra reservada 'funcao', veja:

 **Estrutura básica –** `funcao nome ( parâmetros ) …códigos… fim `

```lua
    funcao diga_ola()
        imprima("olá");
    fim

    funcao principa()
        dia_ola(); //--> chamando a função, saída: olá
    fim
```

### Definindo parâmetros:
 

Veja um outro exemplo de função, agora recebendo valores:

 
```lua
//--> exemplo funcao recebendo valores
funcao diga_ola (txt)
    S(txt); //verifica se o argumento é string!
    imprima('Olá, ' .. txt);//--> os dois pontos '..' faz a concatenação das strings.
fim //fim funcao
 
funcao principa()
    diga_ola("Prisma!"); //--> saida: Olá, Prisma!
    retorne 0;
fim

```

No exemplo acima, definimos um parâmetro chamado txt, ele fica dentro dos parênteses do cabeçalho da função, e é sempre de escopo local.

Dentro do corpo da função diga_ola, usamos a função imprima para imprimir o argumento passado na variável txt.

  ***Obs. Nunca coloque ponto e vírgula após fechar o parênteses da função. ( funcao ( msg ); // errado )***


### Devolvendo valores com o comando 'retorne'

 

Além de receber valores uma função pode retornar valores, veja:

```lua
funcao soma (  n1 , n2 )
  N(n1, n2); //--> verificando se os argumentos são números.
  local resultado = n1 + n2 ;
  retorne resultado; //-->retornando o valor da variável resultado
fim //fim funcao

funcao principal()
    a = soma ( 9 , 3 ); //--> A soma de 9 e 3 é retornada para a variável a;
    imprima ( a ); //--> imprime o valor retornado;
    retorne 0;
fim
```
 
> Observe que uma função pode receber muito mais do que dois parâmetros

> Dica – sempre nomeie as funções de acordo com a tarefa que elas realizam, isso ajuda a ler e entender um programa futuramente.

Ex.: raiz_quadrada ( ) ; le_texto ( ) ; dobro ( ) ; etc.

 

Uma vantagem em Prisma é que uma função pode retornar mais de um resultado ao mesmo tempo, isso é feito por meio do uso de vírgulas. Veja:

```lua
funcao maior_para_menor ( n1 , n2 )
    N(n1); 
    se nao n2 entao retorne n1; fim //caso n2 seja omitido retorna n1.
    local primeiro, segundo;
    se n1 > n2 entao 
        primeiro = n1 ;
        segundo = n2;
    senao
        primeiro = n2;
        segundo = n1;
    fim //--> fim se
 
    retorne primeiro , segundo; //--> retorna dois valores;
fim //--> fim funcao
 
 
funcao principal()
//--> recebendo os dois valores em ordem do maior para o menor
    local valor1 , valor2 = maior_para_menor ( 80, 100 ); 
    imprima( valor1, valor2 );
    retorne 0;
fim
```
> Veja que para cada retorno deve haver uma variável à esquerda do operador de atribuição ‘=’, e cada variável deve estar separada por vírgula.

 ***Caso um parâmetro fosse omitido ao chamar a função, o segundo parâmetro ficaria com valor nulo, veja:***

```lua 
     local valor1 , valor2 = maior_para_menor ( 9 ) ;
```

> Não foi passado o argumento 'n2' na função, então seu valor é nulo. A função acima possui um tratamento especial de erro, caso n2 não seja passado, o retorno é n1 apenas, logo, a variável valor2 não receve valor algum, nulo.

 ***E se o número de variável não for igual ao número de retorno?***
```lua
 local valor = maior_para_menor ( 1, 2 );
```

> Neste caso somente o primeiro retorno foi passado para a variável valor, o segundo retorno foi descartado!

> Se o número de argumentos passados for maior do que os parâmetros exigidos pela função, os argumentos extras são descartados.



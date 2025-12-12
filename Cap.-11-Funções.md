## O que é função?

Função é um bloco de código executável feito para ser reaproveitado em outras partes do programa principal. A função pode receber valores (argumentos), manipular esses valores e, pode também, devolver valores (retornos).

As funções são essenciais para modularizar o programa, com isso temos um programa bem organizado, fácil de ler e manter.

---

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

---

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

---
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

 

Uma vantagem em Prisma é que uma função pode receber e retornar mais de um valor ao mesmo tempo, isso é feito por meio do uso de vírgulas. Veja:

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


---

### Recursividade em funções

 
Este efeito é obtido quando uma função chama a si mesma. Não é muito recomendado usar este recurso pelo perigo de erro difícil de ser detectado e estouro da pilha, também pelo simples fato de o mesmo poder ser feito de outra forma mais segura.

Observe o exemplo abaixo, veja que a função chama a si mesma:
```lua
//--> exemplo de recursividade em Prisma,
//--> quando uma função chama a si mesma:
 
funcao soma ( valor )
    local valor = valor ou 0; //--> proteção caso não seja passado nenhum argumento.
    se valor == 0  entao    
        imprima ( valor ) ; 
        retorne valor;
    senao
        valor = valor + soma( valor - 1 ) ;
        imprima ( valor );
               
        retorne valor;
    fim //--fim se
fim //--fim funcao
 
funcao principal()
    soma ( 3 ) ;//--> o resultado é a soma de 3 + 2 + 1 + 0 que é 6
    retorne 0;
fim
```

Note que a sequência de impressão na tela é: 0 1 3 e 6; em cada linha. Isso ocorre porque a função busca um resultado em seu retorno até chegar a zero, então de trás para frente ela vai somando os resultados.

 ***Para entender, imagine ao passar o número 3 todo o processo que a função faz:***

- 1 – função soma é chamada com o parâmetro numero 3: 
compara 3 com 0 não é igual, entao: valor é igual a valor + soma ( 3 – 1 );

- 2 – função soma chamada novamente mas com o parâmetro número 2 ( que é o resultado de 3 – 1);
compara 2 com 0 não é igual então: valor é igual valor + a soma ( 2 – 1 );

- 3 – soma é chamada novamente de dentro dela mesma com o valor 1 ( resultado de 2 -1 )
compara 1 com 0 não é igual então: valor é igual a valor + soma( 1 – 1 );

- 4 – soma é chamada novamente com valor 0 como parâmetro ( resultado de 1 – 1 )
compara 0 com 0, é igual então retorna valor que é 0;

- ao chegar ao resultado zero, todas as chamadas da função soma vão retrocedendo o valor somando o último com o anterior, 0 + 1 + 2 + 3 chegando no resultado final 6, por isso na tela apareceu os números nesta ordem:

```lua
0

1
 
2
 
3
 
6
```

 

> Como dito antes não é recomendado o uso da recursividade pelo fato de que as possibilidades de gerar um erro oculto são maiores, e porque o mesmo resultado pode ser obtido de uma outra forma mais segura. 

É totalmente dispensável o uso da recursividade, até mesmo pela sua complexidade (Em pouquíssimos casos ela será uma boa opção.)

 ***Veja a função anterior de outra forma mais segura:***

```lua
funcao soma ( valor )
    N(valor); //--verifica se valor é um número.
    local temp = 0;
    para i = 0 , valor  inicio 
        temp = temp + i;
        imprima (temp);
    fim //--fim para
    retorne temp;
fim //--fim funcao

funcao principal() 
    soma ( 3 );
    retorne 0;
fim

```

 ***Veja que o comando para torna a recursividade obsoleta, sem necessidade.***

 

 ***Um detalhe ao se falar de funções é que quando o único argumento for uma string ou tabela, podemos dispensar o uso de parênteses, veja:***
```lua
 imprima 'ola mundo';

 funcao imp_tabela( tab )
     para i = 1 , #tab inicio
         imprima( tab[i] );
     fim //--fim para
 fim //--fim funcao 
 
funcao principal()
    imprima'Olá mundo em Prisma!';
    imp_tabela {"Maria", "Joao", 
            "Marcos", "Paulo",
            "Gabriela"};
    retorne 0;
fim
 
//--note que funciona se a string ou tabela 
//--for passada diretamente como único argumento.
//--com uma variável não daria certo.
```
 

 

 ***Além de tudo que vimos acima sobre funções, um aspecto interessante é que elas podem ser passadas como argumentos para outras funções ou retornar funções, veja:***
```lua
local funcao recebe_funcao (   func , param )
    retorne func( param );
fim
 
local funcao quadrado ( num )
    retorne num*num; //--retorna o número vezes ele mesmo,
fim
 
local funcao cubo ( num )
    retorne num*num*num;
fim
 
funcao principal()
    local a = recebe_funcao ( quadrado , 2 );
    //passamos a função quadrado com primeiro parâmetro, e 2 como segundo.
    imprima ( a ) ; //saida será 4;
 
    local b = recebe_funcao ( cubo , 2 );
    imprima( b ) ; //saída será 8 ( 2 * 2 * 2 );
    retorne 0;
fim
```

---
 
### Número variado de parâmetros em funções

 

 **Lembre-se da função imprima() que pode receber um, dois, três, ou indefinidamente mais argumentos (claro que não infinito).**

 Para fazermos isso em Prisma usamos o sinal de reticências '...' dentro dos parênteses no cabeçalho da função. Veja:

```lua
local funcao some_todos (  ...  ) 
    local tabela_num = { ... }; //-- pegamos todos os argumentos em uma tabela!
    local tmp = 0; 
    para i = 1 , #tabela_num inicio
        tmp = tmp + tabela_num[i];
    fim //--fim para
    retorne tmp;
fim //--fim funcao
 
funcao principal()
    imprima(  some_todos( 2 , 3 , 5 )  );
    imprima( some_todos( 2 , 3 , 6, 54, 32 , 556 , 7)  );
    retorne 0;
fim
```
 ***Não importa se é um ou cem argumentos passados, a função retornará a soma de todos.***


> Veja que os '...' representam o número variado de argumentos que podemos colocar entre chaves e com isso criar uma tabela com todos os argumentos passados, não importa se um ou cem ou mais.

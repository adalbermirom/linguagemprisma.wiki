
Ao escrever um programa podemos querer que ele tome decisões, por exemplo, fechar se o usuário digitar `S` ou executar repetidas vezes uma função até chegar ao fim de um arquivo.

Enfim, para isso existem os laços de controle e repetição. 

Esses comandos são tão necessários que qualquer linguagem os possui, e com Prisma não é diferente.

### se, senão e senãose

Para exemplificar, tomemos o primeiro exemplo acima, fechar o programa ao digitar `S`.


#### Usando o comando `se` 


`A estrutura básica é: se condiçao entao …código… fim`

```lua
  imprima ("Digite S para Sair do programa, ou aperte Enter para continuar");
 
  local opcao = leia ( ); 
  //--lê o que for digitado pelo usuário e armazena o valor em opcao
 
  se opcao == 'S' ou opcao == 's' entao
      imprima("Você escolheu sair...");
      sis.saia(1)
  fim
 
  imprima ("Você escolheu continuar...");
  leia ( );

```

> Não esqueça de fechar o comando `se` com um `fim` respectivo. 

> Não se esqueça de usar a palavra `entao` depois da condição.


Se o usuário digitar o S ou s o programa é fechado imediatamente.

> Note que mesmo o usuário não digitando nada o programa não tem muito o que fazer depois, e logo fecha.

 
Colocando uma exceção para o comando se, usando o `senao`:

 
`Estrutura básica é: se condição entao …código… senao …código da exceção… fim`

```lua
imprima ("digite um número:");
 
local numero = leia ( ); //--lê o que é digitado pelo usuário e guarda o valor em número
 
numero = convnumero (numero);//--converte string para número
se numero < 0 entao
       imprima ("Numero menor que zero\n");
senao
      imprima( "Numero maior ou igual a zero\n");
fim
```
 

No caso se a verificação numero < 0 retornar verdadeiro, a primeira função imprima será executada.

Caso ela retorne falso a função depois do senao será executada.

> É fácil entender, interprete desta maneira: se numero digitado pelo usuário for menor que zero realiza a primeira opção senão realize a exceção que é o segundo imprima.


#### Usando o ‘se’ o ‘senaose’ e ‘senao’:

Estrutura básica: `se condição entao …código… senaose condição entao …codigo2 … senao …exceção… fim`

Pode-se omitir o senao e usar somente o fim se não quiser nenhuma exceção, ficando assim:

`se condição entao …código… senaose condição entao …codigo2 … fim`

 

O senaose é justamente para testar uma série de condições subsequentes, caso uma delas seja verdadeira, o código do seu corpo é executado e as demais ignoradas. 

Veja um exemplo:
```lua
imprima( "Digite A B  ou C");
 
local letra = leia ( ); //--lê os dados digitados pelo usuário e armazena em letra
 
se letra == 'a' entao
     imprima ("digitou A");
senaose letra == 'b' entao
     imprima ("digitou B");
senaose letra == 'c' entao
     imprima("digitou C");
senao
     imprima("nao digitou A nem B nem C");
fim
 
leia ();
```

> As boas práticas de programação nos dizem para evitar o `senao` o máximo que puder. 
> Evitar também muitos `se` `senao` aninhados.

Por exemplo:

```lua
local funcao leia_arquivo(arq)
    local a, err = es.abra('test.txt', 'leitura');
    local txt;
    se a entao 
        txt = a:leia('*t'); //--> lê tudo
        a:feche();
    senao
        retorne falso, err;
    fim
    retorne txt;
fim
```

A função acima pode ser simplificada para:

```lua
local funcao leia_arquivo(arq)
    local a, err = es.abra('test.txt', 'leitura');
    se nao a entao 
        retorne falso, err;
    fim
    
    local txt = a:leia();
    a:feche();
    retorne txt;
fim
```

> Observe que a segunda função ficou bem mais legível, apenas eliminando o senão.

Lógico que em algumas situações será preciso usar muitos `se` e `senaose` em sequência.

Imagina processar os argumentos de linha de comando:

```lua
se nao args[1] entao //-- não há argumentos passados na linha do terminal.
    imprima('Faltou argumentos');
    imprima('Use: prog op [arquivo]');
    imprima('Em que op pode ser:\n --v : versão\n --h : ajuda\n --x : processar o arquivo');
    sis.saia(1);
fim

local op = arg[1];

se op == '--v' entao
    mostre_versa();
senaose op == '--h' entao
    mostre_ajuda();
senaose op == '--x' entao
    processe_arquivo(arg[2]);
senao
    erro('Opção não suportada');
fim

```

### Comando `enquanto`

 
Repete um bloco enquanto o retorno da condição for verdadeiro, sua estrutura básica é:
```
enquanto condição inicio

….código …..

fim
```
Exemplo:

```lua
local teste = ""; //--string vazia
cont =  1;
enquanto teste <> 's' inicio //--enquanto 'teste' for diferente de 's' o laço continua
    imprima ("Digite s para sair, ou tecle enter para continuar " , cont  );
    cont = cont + 1; //-- acrescenta 1 no valor atual de cont
    teste = leia (); //--lê os dados digitados pelo usuário e armazena em teste
fim
```
 
Usando o comando quebre:

Se preferir você pode fazer um laço enquanto infinito e controlar a repetição por dentro do laço usando o `quebre`:

```lua
 local teste = ""
 
 cont =  1;
 
 enquanto verdadeiro inicio //--o laço é infinito já que verdadeiro é sempre verdadeiro

   imprima ("Digite s para sair, ou tecle enter para continuar " , cont  );
   cont = cont + 1;
   teste = leia ( );                
   se teste == 's' entao  //--aqui fazemos o controle do laço de repetição
       quebre; //--este comando quebra o laço, o faz parar.
   fim; 
fim
```
> Ao usar quebre o laço é interrompido imediatamente.

### Comando repita

Seu funcionamento é semelhante ao enquanto, repete um bloco até que a condição seja verdadeira.

Sua estrutura básica é:
`repita …. comando … ate condicao`

Exemplo:
```lua
local teste = "";
 
x = 1;
 
repita
    imprima( "Digite s para sair ou aperte enter para continuar" , x );
    teste = leia ( );
    x = x + 1;
ate teste == 's'; 
//-- quando teste for igual a 's' o laço é interrompido
```

Outro exemplo imprimindo de 1 a 1000:

```lua
local n = 1;
repita
    imprima ( n );
    n = n + 1;
ate n == 1000; //--imprime de 1 até 1000 e para a repetição
```

> O `repita` garante que ao menos uma vez o laço será executado, pois a condição está no final.

***

### Comando `para` (numérico)

Este modelo de `para` é chamado de numérico porque consiste na repetição de um número inicial até um número final.

Nele é preestabelecido o número de repetições no próprio cabeçalho do comando. 

Para entender melhor veja:

Estrutura básica: `para var_inicial, var_final inicio ….comandos …. fim`

Exemplo:
```lua
 para i = 1 , 1000 inicio
    imprima ( i );
 fim
```

Veja que o comando em si é bem simples, leia o exemplo acima da seguinte forma:

Para o valor inicial de i que é 1 incremente até chegar ao valor 1000 ;

> Note que i é uma variável local ao bloco do comando para, poderia ser um nome de sua escolha (desde que válido, lembre-se das regras ao declarar uma variável em Prisma), exemplo: `para cont = 1 , 1000 inicio …código… fim;`

Este primeiro exemplo foi o modo simples, existem outros modos do comando para. 

Não se preocupe, veremos todos eles com calma, você dominará cada um aos poucos.


#### Adicionando um incremento ao comando `para`


As vezes você pode querer que a repetição seja de 2 em 2 em vez de 1 em 1.

Neste caso devemos usar um terceiro parâmetro no comando para, o incremento. Ele foi omitido no primeiro exemplo. 

Veja:

Estrutura básica – `para var_inicial , var_final , incremento inicio …comandos… fim`

```lua 
para i = 1 , 100 , 2 inicio
    imprima ( i );
fim
```
> O número 2 é o tipo de incremento que significa o acréscimo de 2 ao valor de i a cada repetição, teremos então na execução: 1 3 5 … e assim por diante sempre somando 2 . 

> Poderia ser outro número de sua preferência, por exemplo se quisesse contar de 10 em 10 deveria usar 10 no lugar de 2.

> Note que ao omitir o terceiro parâmetro o valor padrão é 1.

> Nunca use o sinal de mais `+` para o incremento, ou gerará erro! 

> Veja que os exemplos do comando para aqui são simples, apenas imprimem o valor do incremento a cada repetição, mas você pode adaptar e colocar qualquer comando válido no bloco de repetição.

> Visto que o comando para é muito poderoso em determinadas tarefas, veremos mais adiante.


#### Determinando um decremento ao `para`


Em algumas situações você vai preferir que o comando `para` inicie em um valor alto, 100 por exemplo, e diminua até chegar ao valor mínimo: 1 ou 0, por exemplo.

Veja:

Estrutura básica – `para valor_maximo, valor_minimo , decremento inicio … código … fim`
```lua
para i = 100 , 1 , -1 inicio
      imprima ( i );
fim
```

> Note que usamos o sinal de menos para o decremento. O valor do decremento foi -1, isto é, diminui 1 de i a cada repetição, mas poderia ser outro valor como -2, -3 ou -10, para diminuir 2, 3 ou 10 de i a cada repetição, isso depende do propósito do programa e do programador.


***
### Comando `para` no modo especial (genérico)


Trata-se de um modo bem específico de uso do comando `para` em que usamos iteradores especiais (funções de incrementos que percorrem algum tipo de dado em sequência).

Primeiro modo, lendo os índices de uma tabela:

Estrutura básica – `para var_indice , var_valor em ipares( matriz ) inicio … código … fim`

```lua
//-- Declarando uma tabela, lembre-se que em prisma 
//-- o primeiro elemento é o índice 1 e não zero como nas outras linguagens  
 
local tab = { "amarelo", "azul", "branco",
            "cinza" , "marrom" , "verde",
           "vermelho" };
//a tabela pode ser feita em várias linhas!
 
para indice, valor em ipares(tab) inicio
      imprima (  indice ,  '=' , valor );//--imprime o índice e o valor correspondente
fim
```

> Note que indice e valor são variáveis locais que receberão valores da tabela a cada repetição. A função ipares() retorna uma função iteradora que percorre os índices e valores de uma tabela em Prisma.

> Note também que não usamos a vírgula no cabeçalho do comando `para`, em vez disso, usamos a palavra reservada `em`.

> ipares vem de índice pares.


Este exemplo do `para` genérico funciona muito bem em tabelas que possuem apenas índices numéricos.

Mas não funciona quando o índice é um campo, por exemplo, tab [ 'nome' ] = 'Amanda'; 

No exemplo acima não imprimiria Amanda, somente as chaves numéricas.

Não se preocupe! Para isso temos outra função: o `pares`. Simples, não é?

veja:

estrutura básica – `para chave , valor em pares (tabela) inicio …comandos … fim`

```lua
//-- exemplo do uso da função pares() no comando 'para' genérico:
 
local dados = { 12, 123, 1234, nome = "Amanda",
          idade = 23 , telefone = '65 xxxx-xxxx',
          12345 };
dados.novocampo = "novocampo";
 
para chave, valor em pares ( dados ) inicio
    imprima ( chave , valor ); //-- imprimirá cada campo e valor da tabela criada acima
fim
```

> Note que a tabela criada no exemplo acima é mista, ou seja, possui valores indexados de forma numérica e pares de campo com valor, ainda incluímos um novo campo depois da criação da tabela dados.

> Veja que a atribuição de chave/valor na função pares() vai na ordem de índices numéricos ( na sequência 1-2-3 …) para depois os campos. Estes são impressos na sequência de criação.

Nós podemos criar também nossas próprias funções iteradoras, um exemplo do ipares customizado:

```lua
funcao itens(t)
    //-- verificando se é tabela:
    se tipo(t) <> 'tabela' entao
        erro('Espera-se tabela em vez de: '..tipo(t));
    fim
    
    local idx = 1; //-- este valor vai ser capturado pela função iter.
    local funcao iter()
        local valor = t[idx];
        idx = idx + 1; //incrementa idx para pegar o próximo valor.
        retorne valor;
    fim
    
    retorne iter;//-- retornamos a função iteradora
fim

local frutas = {'maçã', 'limão', 'manga', 'morango', 'pêssego'};
para val em itens(frutas) inicio
    imprima(val);
fim

```

> A função itens() é uma função geradora, pois ela cria e retorna uma outra função interna.

> A função iter() retornada pela função itens() é uma função de fecho (closure), ela captura as variáveis locais do escopo onde ela está.

> A variável local capturada pela função de fecho (closure) é chamada de upvalue (um valor do escopo acima).






## se, enquanto, repita, para

 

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



 
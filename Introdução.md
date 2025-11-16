# INTRODUÇÃO À LINGUAGEM PRISMA BR

![prisma-logo](https://linguagemprisma.br4.biz/blog/wp-content/uploads/2015/08/logo_prisma148.png)
 
`Por Adalberto Amorim Felipe`

 
*Novembro, 2025*

 

 
## Introdução


Este manual básico é dirigido tanto a iniciantes, quem nunca programou, quanto a quem quer aprofundar nos conceitos técnicos da linguagem. Pode ser usado como fonte de consulta. Pretendo ir do básico ao avançado. Espero que seja útil.

*Em primeiro lugar você deve conhecer alguns aspectos sobre a linguagem Prisma:*

 
### O que é Prisma?

 

#### É um conjunto que inclui:

* linguagem de programação e suas regras;

* interpretador;

* bibliotecas e arquivos externos.



### Vejamos cada item anterior:

#### Linguagem de programação e suas regras:

Uma linguagem de programação deve ter suas regras de sintaxe, as palavras reservadas, funções da biblioteca padrão. Enfim, o modo como escrevê-la, os símbolos permitidos e para que servem, o que pode e o que não pode.

É exatamente as regras e mecanismos de funcionamento da linguagem que você deve dominar para fazer os programas, os aspectos da linguagem. Esses aspectos são a essência da linguagem. Podemos citar uma característica importante da linguagem Prisma: ela possui comandos em português em vez do inglês que é de costume, isso facilita muito para falantes do portguês aprenderem a programar.

Definidos teoricamente os aspectos da linguagem, basta criar um meio de fazê-la funcionar, afinal, não queremos algo somente na teoria mas na prática também.

#### Interpretador:

`É o interpretador que torna possível uma programa Prisma ser executado.`

Diversas linguagens possuem como mecanismo de execução a compilação do código-fonte para código nativo do processador.

Prisma é diferente, ela possui um mecanismo de interpretação, isto é, há o programa feito em C que interpreta os comandos do código-fonte, gerando código-byte que a máquina virtual prisma irá executar. 

O interpretador pode ser chamado da seguinte forma por linha de comando: `prisma programa_prisma.prisma`. Na sequência temos o carregamento do arquivo fonte chamado `programa.prisma` que é convertido internamente para byte-codes (códigos em bytes) e após isso é executado. Pode-se, ainda, compilar o código-fonte do programa prisma para byte-codes usando o prismac, seu modo de chamar é: `prismac -o programa_compilado.pric programa_fonte.prisma`, será gerado um arquivo binário chamado programa_compilado.pric.

#### Mas, afinal, o que é código-fonte? 

`É o arquivo texto que contém as frases dos comandos do programa`

Simples, todo programa em linguagem de alto-nível é escrito, isto é, o programa é feito em frases, geralmente frases no imperativo, por exemplo: `escreva"ola", x = leia ( ); ig.feche ( );`.

Estas frases devem seguir as regras da linguagem. Portanto o código fonte é o arquivo texto que contém as frases dos comandos do programa que se quer fazer. O prismac converte esse texto para código byte, isto é, as instruções (frases) são traduzidas para zeros e uns, cuja organização pode ser compreendida e interpretada pelo prisma ( o interpretador ).

Enfim, o interpretador é o que torna a execução de um programa prisma possível, sem ele não há como executar os programas feitos nesta linguagem. Várias outras linguagens são assim, podemos citar Python, C#, Java, Ruby, Lua, Lisp, Php entre outras. O fato de uma linguagem ser interpretada garante algumas vantagens e perde outras, perde principalmente no uso da memória e velocidade, mas ganha em portabilidade e simplicidade na criação dos programas.

Prisma é, na verdade, uma modificação dos fontes de Lua5.2, uma linguagem brasileira de fama internacional muito usadas em jogos, pois é das linguagens de scripts a mais veloz e leve. Como Prisma tem nela sua origem herda esses traços, sendo mais leve que Java, por exemplo, mais simples de se aprender que Python. Prisma tem um enorme potencial que se encontra no fato de que quase tudo feito em C pode ser estendido a Prisma. Por exemplo, é simples implementar funções do gtk em Prisma, assim como em Lua.

#### Bibliotecas e arquivos externos

Nem todo recurso necessário será encontrado no interpretador Prisma diretamente. Por exemplo, se você quiser listar os arquivos de um diretório, não conseguirá fazer isso somente usando o interpretaddor Prisma, deverá usar funções que estão em outro arquivo, que é uma biblioteca em prisma de diretórios e arquivos, chamada `dir`.

Bibliotecas servem para isso, criar funções que ainda não existem em Prisma, estendendo novas funcionalidades. Inclusive, você pode criar novas bibliotecas, seja na própria linguagem Prisma ou em C. As bibliotecas, chamadas também de módulos, podem ter as seguintes extensões: `.pris` para módulo feito puramente em Prisma, e `.so` para módulos nativos em C.

`Adiante veremos com detalhe como fazer suas próprias bibliotecas.`

Por fim, você precisa saber que para programar em Prisma deve estudar a linguagem – a parte do manual que trata da linguagem em si. Já para programar com um tipo específico de biblioteca precisa estudar sobre a biblioteca a ser usada, seja ela um módulo de funções gráficas, base de dados, ou network, etc.

Aqui, mais especificamente, veremos sobre a linguagem em si!

 
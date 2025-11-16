## Prisma - a fantástica linguagem de programação

![prisma-logo](https://linguagemprisma.br4.biz/blog/wp-content/uploads/2015/08/logo_prisma148.png)


Prisma é uma linguagem de programação interpretada com comandos em português do Brasil. Ela pode ser muito útil para aprendizagem de iniciantes em cursos de programação, ou, mesmo para ser usada profissionalmente, visto que possui características das linguagens mais atuais, como Python, Ruby, Perl, etc.
### Exemplos:
#### Hello world em Prisma:

```lua
    //----- olá mundo em Prisma:
    imprima('Olá mundo em Prisma!');
```

#### Usando a função main() versão Prisma:
```lua
//--isto é um comentário:
funcao principal(args)
    imprima("Olá mundo em Prisma!");
    retorne 0;
fim
```

#### Acentos opcionais em palavras chave a partir de Prisma 1.0.107
```lua
    função soma(a, b)
        retorne a+b;
    fim
    local res = soma(2, 10);
    imprima(res); //-------> 12
```

#### Veja um exemplo de leitura de arquivo:
```lua
#!/usr/local/bin/prisma

local funcao leia_arquivo(nome_arq)
    local a, erro_arq = es.abra(nome_arq, 'leiturabin');
    se nao a entao 
        retorne falso, erro_arq; //----- é possível retornar mais de um valor!
    fim
    local txt = a:leia('*t');//----- lê todo o conteúdo do arquivo de uma só vez.
    a:feche();//----- fechando o arqivo aberto.
    retorne txt;
fim
se nao args[1] entao //----- não há argumentos.
    imprima('Use: leia_arquivo arquivo');    
fim
    
local conteudo, erro_arq = leia_arquivo(args[1]);
se nao conteudo entao
    erro(erro_arq);
fim

imprima(conteudo);//----- imprime o conteúdo do arquivo aberto.
```

#### Exemplo de fatorial:
```lua
//--exemplo de fatorial
funcao fatorial(n)
  se n == 0 entao
    retorne 1
  senao
    retorne n * fatorial(n - 1)
  fim
fim

imprima( fatorial(9) ); //-------> 362880
```

#### Exemplo de fibonacci:
```lua

//--- série de Fibonacci
funcao fib(n)
      a, b = 0, 1
              enquanto a < n inicio
               es.escreva(a, ' ')
               a, b = b, a+b
            fim
      imprima()
fim

fib(1000)

//--> 0 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987
```

# Manual da Linguagem

## Introdução

Esta linguagem é uma linguagem interpretada baseada em arquivos `.nep`.

Os programas podem ser executados diretamente pelo interpretador:

```bash
neptune programa.nep
```

Também existe o modo interativo:

```bash
neptune --c
```

Os exemplos abaixo mostram a sintaxe disponível.

---

# 1. Variáveis

Variáveis podem ser criadas utilizando `var`.

```nep
var idade = 20
var vida = 100
var nome = "Jogador"
```

Também é possível alterar uma variável depois:

```nep
var vida = 100

vida = 80
vida = vida - 10
```

---

# 2. Tipos de valores

A linguagem suporta valores numéricos:

```nep
var numero = 100
var decimal = 10.5
```

Textos:

```nep
var texto = "Ola mundo"
```

Valores booleanos:

```nep
var ativo = true
var morto = false
```

---

# 3. Operadores matemáticos

Adição:

```nep
var resultado = 10 + 5
```

Subtração:

```nep
var resultado = 10 - 5
```

Multiplicação:

```nep
var resultado = 10 * 5
```

Divisão:

```nep
var resultado = 10 / 5
```

Resto da divisão:

```nep
var resultado = 10 % 3
```

Também é possível combinar operações:

```nep
var resultado = (10 + 5) * 2
```

---

# 4. Operadores de comparação

Maior:

```nep
if(10 > 5)do
    echo("verdadeiro")
end
```

Menor:

```nep
if(5 < 10)do
    echo("verdadeiro")
end
```

Maior ou igual:

```nep
if(10 >= 10)do
    echo("verdadeiro")
end
```

Menor ou igual:

```nep
if(5 <= 10)do
    echo("verdadeiro")
end
```

Igual:

```nep
if(10 == 10)do
    echo("igual")
end
```

Diferente:

```nep
if(10 != 5)do
    echo("diferente")
end
```

---

# 5. Saída

Use `echo()` para mostrar valores no terminal.

Texto:

```nep
echo("Ola mundo")
```

Número:

```nep
echo(100)
```

Variável:

```nep
var vida = 100

echo(vida)
```

Também é possível utilizar expressões:

```nep
echo(10 + 20)
```

---

# 6. Entrada

Use `cin()` para receber uma entrada.

```nep
var idade

cin(idade)

echo(idade)
```

Também pode ser utilizado com texto:

```nep
var nome

cin(nome)

echo(nome)
```

---

# 7. Condicional `if`

A estrutura básica é:

```nep
if(condicao)do
    codigo
end
```

Exemplo:

```nep
var vida = 100

if(vida > 0)do
    echo("vivo")
end
```

---

# 8. `else`

É possível criar uma alternativa:

```nep
var vida = 0

if(vida > 0)do
    echo("vivo")
else
    echo("morto")
end
```

---

# 9. Condições dentro de condições

```nep
var vida = 100
var mana = 50

if(vida > 0)do

    if(mana > 0)do
        echo("pode usar habilidade")
    else
        echo("sem mana")
    end

end
```

---

# 10. `while`

O `while` repete um bloco enquanto a condição for verdadeira.

```nep
var contador = 0

while(contador < 5)do
    echo(contador)
    contador = contador + 1
end
```

---

# 11. `for`

A linguagem possui suporte a `for` seguindo a ideia de iteração utilizada em linguagens como Lua.

Exemplo:

```nep
for(i = 1, 10)do
    echo(i)
end
```

Outro exemplo:

```nep
for(i = 1, 5)do
    var resultado = i * 2
    echo(resultado)
end
```

---

# 12. Funções

Funções são criadas utilizando `efunc`.

```nep
efunc ola()do
    echo("Ola")
end
```

Para chamar:

```nep
ola()
```

---

# 13. Funções com parâmetros

```nep
efunc somar(a,b)do
    var resultado = a + b
    echo(resultado)
end
```

Chamada:

```nep
somar(10,20)
```

---

# 14. Retorno de funções

Uma função pode retornar um valor utilizando `return`.

```nep
efunc somar(a,b)do
    return(a + b)
end
```

O resultado pode ser armazenado:

```nep
var resultado = somar(10,20)

echo(resultado)
```

Funções que serão utilizadas como valores precisam retornar um valor.

---

# 15. Tabelas

Tabelas podem ser criadas com `vartable`.

```nep
vartable jogador {
    var vida = 100
    var mana = 50
    var ouro = 20
}
```

Uma tabela pode conter diferentes valores.

```nep
vartable objeto {
    var nome = "espada"
    var dano = 25
    var preco = 100
}
```

---

# 16. Estruturas

A linguagem possui `struct` para representar estruturas de dados.

Exemplo:

```nep
struct Jogador
```

Estruturas podem ser utilizadas para organizar dados relacionados.

---

# 17. Bibliotecas `.nep`

Arquivos `.nep` podem ser utilizados como bibliotecas.

Para importar uma biblioteca:

```nep
/Include("biblioteca.nep")
```

Também é possível:

```nep
/Include(biblioteca.nep)
```

---

# 18. Definindo uma biblioteca

Um arquivo que será utilizado como biblioteca pode definir seu identificador:

```nep
/define(math)
```

Depois podem ser colocadas funções dentro dele:

```nep
/define(math)

efunc somar(a,b)do
    return(a + b)
end

efunc multiplicar(a,b)do
    return(a * b)
end
```

---

# 19. Chamando funções de uma biblioteca

Depois de importar:

```nep
/Include("math.nep")
```

as funções podem ser acessadas utilizando o identificador definido pela biblioteca.

```nep
var resultado = math.somar(10,20)

echo(resultado)
```

Outro exemplo:

```nep
var resultado = math.multiplicar(5,4)

echo(resultado)
```

A estrutura é:

```text
biblioteca.funcao()
```

Com parâmetros:

```text
bi
```

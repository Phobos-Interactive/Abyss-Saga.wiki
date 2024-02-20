As convenções de código deste projeto são baseadas no [guia de estilo oficial da documentação do Godot](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html).

## Indentação

Como é padrão da ferramenta, a indentação é feita com _tabs_ (um _tab_ por nível).

## Espaços em branco

* Um espaço antes e depois de operadores matemáticos, lógicos e de atribuição;

    Exemplo: `x = (1 + 2) * y`

* Sem espaço entre o nome da função e os atributos;

    Exemplo: `print("Hello world")`

* Espaço após a vírgula. Por exemplo, ao listar elementos de um _array_ ou na passagem de parâmetros de uma função.

    Exemplo: `n = [1, 2, 3]`

## Nomes

### Classes e nós da Godot:

PascalCase (todas palavras iniciam com maiúsculo, palavras todas juntas)

### Arquivos:

snake\_case (tudo minúsculo, underline para separar palavras)

O nome do arquivo correspondente a uma classe é o nome da classe convertido para snake_case.

Exemplo:    
> Nome da classe: ClasseExemplo    
> Nome do arquivo: classe_exemplo.gd

### Funções e variáveis:

snake\_case, mantendo consistência com os métodos e variáveis da _engine_.

Nomes de funções e variáveis privadas iniciam com um \_ (underline)

Exemplo:

```GDScript
var variavel_publica    
var _variavel_privada
```

## Strings

Usa-se aspas duplas para denotar uma _string_, a não ser que ela tenha que incluir aspas duplas (nesse caso usa-se aspas simples para não haver conflito).

## Comentários

* Comentários de uma linha de texto iniciam com # e um espaço;    
`# Comentário de texto`

* Para comentar uma linha de código apenas se adiciona um #, sem espaço (`Ctrl + K` na _engine_);    
`#var comentario_de_codigo`

* Para comentar uma seção de código inteira, adiciona-se uma linha com `#region` antes da seção e uma linha com `#endregion` depois da seção.    
```GDScript
#region    
    func comentario_de_regiao():    
        pass    
#endregion
```

## Espaçamentos

* Espaçamento de duas linhas vazias entre funções;

* Espaçamento de uma linha vazia entre seções do código dentro da função.
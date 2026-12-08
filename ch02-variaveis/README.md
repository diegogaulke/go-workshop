# Capítulo 2: Variáveis

*Parte do [Workshop Prático de Go (Golang) para Iniciantes](../README.md) — escrito por **Diego Bernardes Gaulke**.*

---

Variáveis em Go são **estaticamente tipadas**. Isso significa que o tipo de uma variável é verificado em tempo de compilação e não pode mudar depois de declarado.

## Declaração explícita com `var`

A forma mais explícita de declarar uma variável é usando a palavra reservada `var`, seguida do nome e do tipo:

```go
var idade int
```

Você também pode inicializar a variável já na declaração:

```go
var idade int = 30
```

Se você informar um valor inicial, o Go consegue **inferir o tipo** automaticamente, permitindo omitir o tipo:

```go
var nome = "Gopher" // o compilador infere que é string
```

---

## Declaração curta (`:=`)

Dentro de funções, a forma mais comum e idiomática de criar variáveis em Go é usando o operador de declaração curta (`:=`), sem precisar escrever `var`:

```go
idade := 30
nome := "Gopher"
```

> **Atenção:** O operador `:=` só funciona **dentro de funções**. No escopo de pacote (fora de funções), você precisa usar `var`.

---

## Declarando múltiplas variáveis

É possível declarar mais de uma variável na mesma linha:

```go
var largura, altura int = 800, 600
```

Ou agrupar várias declarações em um bloco `var (...)`, o que deixa o código mais limpo e legível:

```go
var (
	cidade = "Blumenau"
	estado = "SC"
	ativo  = true
)
```

---

## Valores padrão (*Zero Values*)

Em Go, nenhuma variável fica com "lixo de memória". Toda variável declarada sem valor inicial recebe automaticamente um **valor padrão** (*zero value*):

| Tipo | Valor padrão |
| :--- | :--- |
| Numéricos (`int`, `float64`, etc.) | `0` |
| `string` | `""` (texto vazio) |
| `bool` | `false` |

---

## Constantes (`const`)

Quando um valor não deve mudar durante a execução do programa, usamos `const` no lugar de `var`:

```go
const pi = 3.14159
const linguagem = "Go"
```

Constantes não podem ser declaradas usando `:=`.

---

## Exemplo prático

Crie um arquivo `main.go` e execute com `go run main.go` para ver todos esses conceitos funcionando juntos:

```go
package main

import "fmt"

const curso = "Workshop de Go"

func main() {
	var versao int
	var linguagem = "Golang"
	ano := 2026
	largura, altura := 1920, 1080

	fmt.Println("Curso:", curso)
	fmt.Println("Linguagem:", linguagem)
	fmt.Println("Versão (zero value):", versao)
	fmt.Println("Ano:", ano)
	fmt.Printf("Resolução: %dx%d\n", largura, altura)
}
```

> **Dica prática:** Em Go, **variáveis locais declaradas e não utilizadas geram erro de compilação**. Essa regra existe para manter o código limpo e evitar código morto no projeto.

---

[← Anterior: Início](../ch01-start) | [Índice](../README.md) | [Próximo: Tipos de Dados →](../ch03-tipos-de-dados)

*Material mantido por **Diego Bernardes Gaulke**.*

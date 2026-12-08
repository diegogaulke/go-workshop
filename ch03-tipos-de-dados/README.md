# Capítulo 3: Tipos de Dados Básicos

*Parte do [Workshop Prático de Go (Golang) para Iniciantes](../README.md) — escrito por **Diego Bernardes Gaulke**.*

---

Go é uma linguagem fortemente tipada e oferece um conjunto enxuto e bem definido de tipos básicos.

## 1. Booleanos (`bool`)

Representam valores lógicos verdadeiros ou falsos (`true` ou `false`).

```go
ativo := true
finalizado := false
```

---

## 2. Textos (`string`)

Representam sequências imutáveis de caracteres codificados em UTF-8 (*Unicode Transformation Format - 8-bit* — Formato de Transformação Unicode de 8 bits).

```go
saudacao := "Olá, Gopher!"
textoMultilinha := `Você pode usar crases
para escrever textos
em várias linhas.`
```

---

## 3. Inteiros (`int` e `uint`)

Os inteiros se dividem entre **com sinal** (aceitam negativos) e **sem sinal** (`uint`, apenas zero e positivos):

* **Com sinal:** `int8`, `int16`, `int32`, `int64` e `int`
* **Sem sinal:** `uint8`, `uint16`, `uint32`, `uint64`, `uint` e `uintptr`

> **Qual usar no dia a dia?** Use **`int`** por padrão. Ele se adapta automaticamente à arquitetura da máquina (32 ou 64 bits) e evita conversões desnecessárias com a biblioteca padrão. Só escolha tamanhos fixos (como `int32` ou `uint8`) quando precisar otimizar memória ou lidar com protocolos binários.

### Aliases importantes: `byte` e `rune`
* **`byte`** é um *alias* (apelido) para `uint8` — usado para representar dados binários brutos.
* **`rune`** é um *alias* para `int32` — usado para representar um único caractere Unicode (como letras acentuadas ou emojis).

---

## 4. Ponto Flutuante (`float32` e `float64`)

Representam números decimais (com casas após a vírgula):

* `float32`: precisão simples.
* `float64`: precisão dupla.

> **Qual usar no dia a dia?** Use **`float64`** por padrão — é o tipo que o Go infere automaticamente ao declarar um número decimal com `:=`.

---

## 5. Números Complexos (`complex64` e `complex128`)

Usados principalmente em computação científica e engenharia matemática, combinando uma parte real e uma imaginária:

```go
var c complex128 = 2 + 3i
```

---

## Exemplo prático

Crie um arquivo `main.go` e execute com `go run main.go`. Repare no verbo `%T` dentro do `fmt.Printf`: ele imprime o **tipo** da variável.

```go
package main

import "fmt"

func main() {
	var b bool = true
	var i int = 42
	var x int32 = 35000
	var s string = "Hello, World!"
	var f float64 = 3.14159
	var r rune = '🚀'

	fmt.Printf("b = %v (tipo: %T)\n", b, b)
	fmt.Printf("i = %v (tipo: %T)\n", i, i)
	fmt.Printf("x = %v (tipo: %T)\n", x, x)
	fmt.Printf("s = %q (tipo: %T)\n", s, s)
	fmt.Printf("f = %.2f (tipo: %T)\n", f, f)
	fmt.Printf("r = %c (código Unicode: %v, tipo: %T)\n", r, r, r)
}
```

---

[← Anterior: Variáveis](../ch02-variaveis) | [Índice](../README.md) | [Próximo: Arrays, Slices e Mapas →](../ch04-arr-slice-map)

*Material mantido por **Diego Bernardes Gaulke**.*

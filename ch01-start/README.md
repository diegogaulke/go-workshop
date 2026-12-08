# Capítulo 1: Início e Configuração do Ambiente

*Parte do [Workshop Prático de Go (Golang) para Iniciantes](../README.md) — escrito por **Diego Bernardes Gaulke**.*

---

## Instalação

Instalar o Go é simples e direto em qualquer sistema operacional (Linux, macOS ou Windows):

1. Acesse a página oficial de downloads em [go.dev/dl](https://go.dev/dl/) e baixe o instalador para o seu sistema.
2. Siga as instruções do instalador padrão.
3. Abra o terminal e confirme se a instalação funcionou:

```bash
go version
```

Se tudo deu certo, você verá a versão instalada (por exemplo, `go version go1.23.x ...`).

---

## Workspace e Go Modules

Antigamente, o Go exigia que todos os projetos ficassem dentro de uma pasta específica definida pela variável de ambiente `GOPATH`. **Isso não é mais necessário.**

Hoje, o Go utiliza **Go Modules**, o que permite criar seus projetos em qualquer pasta do computador. O `GOPATH` ainda existe nos bastidores (por padrão em `~/go` no Linux/macOS), mas serve apenas para armazenar cache de dependências e binários instalados.

Para começar um projeto moderno em Go, criamos uma pasta e inicializamos um módulo:

```bash
mkdir hello-go
cd hello-go
go mod init github.com/diegogaulke/hello-go
```

Esse comando cria um arquivo `go.mod`, que funciona como a identidade do seu projeto e gerencia as dependências dele.

---

## Pacotes e o `package main`

Todo código em Go é organizado em **pacotes**.

O pacote `main` tem um papel especial: ele avisa ao compilador que aquele código deve gerar um **programa executável** (e não uma biblioteca para ser importada por outros projetos). Ele é o ponto de entrada da aplicação.

```go
package main
```

---

## Hello World

Dentro da pasta `hello-go`, crie um arquivo chamado `main.go` com o seguinte conteúdo:

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
```

Entendendo cada parte do código:

* **`package main`**: Define que este arquivo faz parte do pacote executável principal.
* **`import "fmt"`**: Importa o pacote `fmt` da biblioteca padrão do Go, que fornece funções de formatação e I/O (*Input/Output* — Entrada e Saída).
* **`func main()`**: É a função executada automaticamente quando o programa inicia.
* **`fmt.Println(...)`**: Função do pacote `fmt` que imprime o texto no terminal e quebra a linha ao final.

---

## Executando e Compilando

Você tem duas formas principais de rodar o seu código pelo terminal:

### 1. Executar direto (ideal durante o desenvolvimento)
O comando `go run` compila e executa o código em um único passo, sem deixar um arquivo binário salvo na pasta:

```bash
go run .
```

### 2. Compilar um executável (ideal para distribuição)
O comando `go build` gera um binário nativo com o nome do seu módulo (`hello-go` no Linux/macOS ou `hello-go.exe` no Windows):

```bash
go build
```

Depois, basta executar o binário gerado:

```bash
./hello-go
```

> **Dica prática:** O Go também permite compilar para outros sistemas operacionais diretamente da sua máquina (por exemplo, gerar um executável Windows estando no Linux ou macOS), o que facilita muito a entrega de aplicações em produção.

---

[← Voltar ao Índice](../README.md) | [Próximo: Variáveis →](../ch02-variaveis)

*Material mantido por **Diego Bernardes Gaulke**.*

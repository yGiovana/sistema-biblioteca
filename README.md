# 📚 Sistema de Biblioteca

Sistema de biblioteca em Java, para o terminal, que modela livros, exemplares, usuários e empréstimos. Foi feito para praticar **orientação a objetos** e também para treinar o uso do **Git**.

## Funcionalidades

- Cadastro de biblioteca, livro, autor e exemplar pelo terminal
- Modelagem de usuários, bibliotecários e empréstimos
- Mudança de status do exemplar: `emprestado` ao criar o empréstimo e `disponivel` na devolução

O programa do terminal cobre os cadastros. Usuários, bibliotecários e empréstimos existem como classes, ainda sem menu.

## Como rodar

É preciso ter o JDK 17 ou superior. Na raiz do projeto:

```bash
javac -encoding UTF-8 -d out -sourcepath src src/q02/SistemaBiblioteca.java
java -cp out q02.SistemaBiblioteca
```

Exemplo do resultado, depois de preencher os dados:

```
Cadastro realizado com sucesso
Biblioteca: Rua A, 10 | Tel: 9999-0000
Livro: Dom Casmurro | Ano: 1899 | Gênero: Romance
Autores: [Machado de Assis]
Exemplar: EX-01 | Status: disponivel | Dom Casmurro
```

## Estrutura

| Classe | Responsabilidade |
|---|---|
| `Biblioteca` | Endereço e telefone da unidade |
| `Livro` | Título, autores, ano e gênero |
| `Exemplar` | Cópia física de um livro e seu status |
| `Usuario` | Dados do usuário e histórico de empréstimos |
| `Bibliotecario` | Funcionário e unidade em que trabalha |
| `Emprestimo` | Exemplar, usuário e datas do empréstimo |
| `SistemaBiblioteca` | Programa executado no terminal |

As classes do modelo ficam no pacote `q01`, e o programa, no `q02`.

## Conceitos aplicados

- **Encapsulamento** com atributos privados, getters e setters
- **Associação entre objetos**, como o exemplar, que conhece seu livro e sua biblioteca
- **Coleções** com `List` e `ArrayList`
- **Datas** com `LocalDate`

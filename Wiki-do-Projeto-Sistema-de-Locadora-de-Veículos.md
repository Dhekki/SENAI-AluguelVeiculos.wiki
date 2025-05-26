# 🗂️ Visão Geral

Bem-vindo à wiki do projeto **Sistema de Locadora de Veículos**!

Este projeto é desenvolvido por alunos do **SENAI** como parte do curso **Técnico em Desenvolvimento de Sistemas**. O sistema, escrito em **linguagem C**, simula uma empresa de aluguel de carros, incluindo funcionalidades de cadastro, locação, listagens e encerramento de contratos.

---

## 👥 Equipe

- **Ryan Cerqueira Brandão**
- **Gabriel Costa de Jesus**
- **Edney Novais**
- **Hiram Bahia**
- **Gabriel Oliveira**

---

## 🎯 Objetivos

- Criar um sistema funcional de locação de veículos;
- Utilizar modularização e boas práticas de programação em C;
- Praticar estruturas como `struct`, arrays e funções;
- Simular um fluxo real de uma empresa de aluguel de veículos.

---

## 📚 Funcionalidades

| Função                               | Descrição                                                |
|-------------------------------------|----------------------------------------------------------|
| `cadastrarCliente()`                | Cadastro de novos clientes                              |
| `cadastrarVeiculo()`                | Cadastro de veículos disponíveis                        |
| `removerVeiculo()`                  | Remoção de veículos do sistema                          |
| `listarVeiculo()`                   | Lista os veículos cadastrados                           |
| `listarLocacoesAtivas()`            | Exibe todas as locações em andamento                    |
| `buscarLocacoesAtivasPorCliente()`  | Busca locações de um cliente específico                 |
| `buscarLocacoesAtivasPorVeiculo()`  | Busca locações por veículo específico                   |
| `encerrarLocacao()`                 | Encerra uma locação ativa                               |
| `listarLocacoesEFaturamentoPorPeriodo()` | Exibe relatório de locações e faturamento por data |
| `simular()`                         | Simula uma locação e exibe os custos previstos          |
| `encerrar()`                        | Encerra o programa com mensagem de agradecimento        |

---

## 🔄 Como Executar

### Linux / macOS

```bash
gcc main.c cliente.c veiculo.c locacao.c utils.c -o locadora
./locadora


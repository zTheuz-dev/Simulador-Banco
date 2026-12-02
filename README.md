# 🏦 Simulador de Banco

Sistema bancário simples no terminal, feito em **Python**.

> Desafio de projeto de sistema bancário da [DIO](https://www.dio.me).

## Funcionalidades

- Depositar e sacar
- Ver extrato com todas as movimentações e o saldo
- Cadastrar usuários (sem repetir CPF)
- Criar contas vinculadas a um usuário e listar as contas

Regras de saque:

- Limite de **R$ 500,00** por saque
- No máximo **3 saques** por sessão
- Não é possível sacar mais que o saldo

## O que pratiquei

- Separar o programa em funções
- Argumentos somente posicionais (`/`) e somente nomeados (`*`)
- Listas e dicionários para guardar usuários e contas
- Tratamento de entrada inválida com `try/except`

## Como rodar

Pré-requisito: Python 3.8 ou mais recente.

```bash
python app.py
```

Use as letras do menu: `d` depositar, `s` sacar, `e` extrato, `nu` novo usuário, `nc` nova conta, `lc` listar contas, `q` sair.

## Limitações conhecidas

- Os dados ficam só na memória e se perdem ao sair.
- Saldo e extrato são únicos, não separados por conta.

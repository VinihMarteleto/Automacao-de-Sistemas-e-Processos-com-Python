# Automação de Sistemas e Processos com Python

## Descrição do Projeto

Este projeto foi desenvolvido para automatizar o envio de um relatório diário de vendas para a diretoria de uma empresa.

Todos os dias o sistema disponibiliza as vendas do dia anterior em uma pasta no Google Drive. O objetivo da automação é acessar essa pasta, obter os dados necessários e enviar automaticamente um e-mail contendo:

- Faturamento total do dia
- Quantidade de produtos vendidos

Com isso, o processo que antes era manual passa a ser executado automaticamente logo no início do expediente.

---

## Tecnologias utilizadas

- Python
- PyAutoGUI
- Pandas
- Webbrowser

---

## Funcionalidades da Automação

A automação realiza os seguintes passos:

1. Acessa o Google Drive onde está armazenado o relatório de vendas.
2. Baixa o arquivo com os dados do dia anterior.
3. Analisa o arquivo para calcular:
   - Faturamento total
   - Quantidade de produtos vendidos
4. Abre o e-mail automaticamente.
5. Envia um e-mail para a diretoria com o resumo das vendas.

---

## Biblioteca utilizada

A automação foi construída utilizando a biblioteca **PyAutoGUI**, que permite controlar o mouse e o teclado por meio de scripts Python.

Documentação oficial:
https://pyautogui.readthedocs.io/en/latest/quickstart.html

---

## Objetivo do projeto

Este projeto demonstra na prática como utilizar Python para automatizar tarefas repetitivas do dia a dia corporativo, aumentando produtividade e reduzindo erros manuais.

---

## Autor

Vinicius Gonçalves Marteleto

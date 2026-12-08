<div align="center">

# 🧮 Atividades com Vetores — Portugol

**Exercícios de lógica de programação com vetores, mais um notebook de consumo de APIs de imagens**

![Portugol](https://img.shields.io/badge/Portugol-2F81F7?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

</div>

---

## 📌 Contexto

Atividades de lógica de programação desenvolvidas durante o **bootcamp de Análise de Dados da Generation Brasil**, praticando **vetores** em **Portugol** (Portugol Studio): ordenação, leitura de valores, filtros por índice e por paridade, soma e média. O repositório também guarda um notebook em Python de consumo de APIs de imagens.

## 🎯 Objetivo

- Ordenar um vetor comparando e trocando elementos vizinhos
- Ler valores digitados pelo usuário e armazená-los em um vetor
- Percorrer o vetor com condições: índices ímpares e elementos pares
- Calcular soma e média dos elementos
- Baixar várias imagens de APIs públicas de uma vez e salvá-las em arquivos

## 📁 O que tem no repositório

- [`Atividades - Vetores 1.por`](Atividades%20-%20Vetores%201.por) — ordena o vetor `{2, 5, 1, 3, 4, 9, 7, 8, 10, 6}` em ordem decrescente e exibe o resultado
- [`Atividades - Vetores 2.por`](Atividades%20-%20Vetores%202.por) — lê 10 números digitados e exibe os elementos dos índices ímpares, os elementos pares, a soma e a média
- [`api/desafio_01.ipynb`](api/desafio_01.ipynb) — notebook “Versão 2: várias imagens”: baixa 5 imagens de cachorro e 5 de gato das APIs Dog CEO e The Cat API e salva em `imagens/multiplas/`

## 🔎 Conteúdos e achados

### Vetores 1 — ordenação

Dois laços `para` aninhados comparam cada elemento com o vizinho seguinte (`vetor[j] < vetor[j + 1]`) e trocam os valores usando uma variável auxiliar — o método de ordenação por trocas vizinhas (bubble sort). Como a troca acontece quando o elemento atual é **menor** que o próximo, o vetor final fica em **ordem decrescente**: de 10 até 1.

### Vetores 2 — leitura, filtros, soma e média

O programa pede 10 números (`leia`), acumula a soma durante a leitura e depois:

- Exibe os elementos dos **índices ímpares** (1, 3, 5, 7 e 9), avançando de 2 em 2
- Exibe os **elementos pares**, testando `vetor[i] % 2 == 0`
- Calcula e exibe a **soma** e a **média** dos 10 valores

### Notebook de APIs (`api/desafio_01.ipynb`)

Com `QUANTIDADE = 5`, o notebook pede várias imagens de uma vez — `/random/5` na Dog CEO e `?limit=5` na The Cat API —, salva cada uma com nome próprio (`dog_1` a `dog_5` e `cat_1` a `cat_5`, mantendo a extensão original), exibe as imagens e oferece baixar tudo em um arquivo `multiplas.zip`. As saídas registradas mostram os 10 arquivos salvos com sucesso.

## ▶️ Como abrir/executar

- **Arquivos `.por`:** abra no **Portugol Studio** e execute o programa; na atividade 2, digite os 10 números quando forem pedidos
- **Notebook:** abra [`api/desafio_01.ipynb`](api/desafio_01.ipynb) no **Google Colab** (botão “Open in Colab” na primeira célula) ou em um ambiente **Jupyter** com Python 3 e execute as células de cima para baixo. No Colab, os arquivos ficam em `/content` e são apagados quando a sessão termina — baixe o `multiplas.zip` para guardar as imagens

## 🛠️ Ferramentas

- **Portugol (Portugol Studio)** — linguagem e ambiente das atividades com vetores
- **Python** — linguagem do notebook de APIs
- **requests** — chamadas HTTP às APIs Dog CEO e The Cat API
- **Google Colab** — ambiente de execução do notebook

---

<div align="center">

⭐ Projeto de **Gabriel Fonseca Mangueira** — analista de dados júnior em formação

Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/gabrielfonsecam/) 🤝

</div>

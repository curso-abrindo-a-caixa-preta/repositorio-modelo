# Dados

## dom_casmurro.txt

- **Obra:** *Dom Casmurro*, de Machado de Assis, publicado pela Garnier em 1899
- **Licença:** domínio público
- **Fonte:** texto de referência da Obra Completa de Machado de Assis (Nova Aguilar, 1994), digitalizado pelo portal Machado de Assis do MEC e redistribuído no corpus `machado` do NLTK
- **Usado em:** aula 1

**O que foi alterado em relação à fonte**

- Convertido de Windows-1252 para UTF-8
- Retirado o cabeçalho com a referência bibliográfica e a palavra FIM no final
- Juntadas as linhas quebradas no meio dos parágrafos: cada parágrafo ocupa uma linha, e os parágrafos são separados por uma linha em branco
- Acrescentadas duas linhas no topo, com título, autor e ano

O texto do livro não foi mudado. O arquivo tem 148 títulos de capítulo, de `CAPÍTULO PRIMEIRO` a `CAPÍTULO CXLVIII`, cada um sozinho numa linha.

## folha_agua_titulos.csv

- **Obra:** títulos de notícias do site da Folha de S.Paulo, de janeiro de 2015 a setembro de 2017
- **Licença:** o conjunto de dados está sob CC0; os títulos continuam sendo da Folha de S.Paulo
- **Fonte:** dataset `emdemor/news-of-the-brazilian-newspaper`, no Hugging Face, montado a partir da coleta "News of the Brazilian Newspaper" publicada no Kaggle
- **Usado em:** aula 2, como plano B se o download do dataset completo falhar

**O que foi alterado em relação à fonte**

- Ficaram só os 551 títulos que contêm `falta de água`, `crise hídrica`, `racionamento`, `cantareira` ou `sabesp`, sem diferenciar maiúsculas
- Ficaram só as colunas `date`, `category` e `title`. O texto das notícias não está aqui

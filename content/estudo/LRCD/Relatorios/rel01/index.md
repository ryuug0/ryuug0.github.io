---
# Só mude aqui!!!!
author: "Hugo Filho"
title: "Relatório 01"
bibliography: referencias.bib
# A partir daqui nao faca alteracoes!!!!!
link-citations: true
csl: associacao-brasileira-de-normas-tecnicas-ipea.csl
subtitle: "<a href='https://bendeivide.github.io/courses/epaec/' target='_blank'>Estatística e Probabilidade</a> </br> <a href='https://bendeivide.github.io' target='_blank'>Prof. Ben Dêivide (DEFIM/CAP/UFSJ)</a>"
output:
  blogdown::html_page:
    toc: true
    number_sections: true
---

<div class="logos" style="display: flex; justify-content: center; align-items: center; height: 200px; gap: 20px;">

<a href="https://ufsj.edu.br">
<img src="imagens/ufsj.png" width="220px">
</a>
<a href="https://ufsj.edu.br/defim">
<img src="imagens/defim.png" width="220px">
</a>

</div>

## 📌 Introdução

A prática consiste na aplicação do conteúdo visto no curso **R Básico**.

## 🎯 Objetivos

### Objetivo geral

Realizar um introdução ao R, fundamentado nas 26 aulas do curso R Básico 2024.

### Objetivos específicos

Resolver um sistema linear através do Método De Gauss, implementando o conteúdo visto durante o curso.

------------------------------------------------------------------------

## 📚 Fundamentação Teórica

O método da Eliminação de Gauss consiste em anular o triângulo inferior de uma matriz A através de operações elementares entre as linhas.

------------------------------------------------------------------------

## ⚙️ Metodologia

A partir de uma matriz A:

``` r
A<-matrix(c(2,3,-1,4,4,-3,2,-3,1),3,3, byrow=TRUE)
A
```

------------------------------------------------------------------------

## 🔍 Resultados e Discussão

Procure não apenas descrever, mas **interpretar os dados**.

### 💬 Exemplo de como citar uma referência bibliográfica

Depois de inserido as informaçõe no arquivo **referencias.bib**, use:

- Segundo Batista e Oliveira ([2022](#ref-Rbasico2022))
- Tudo é um objeto em R ([Batista e Oliveira, 2022](#ref-Rbasico2022))

### 📊 Análise de Dados

## 🧠 Considerações finais

## Aprenda Quarto

Acesse [Quarto](https://quarto.org/).

## 📖 Referências

<div id="refs" class="references csl-bib-body" entry-spacing="0">

<div id="ref-Rbasico2022" class="csl-entry">

BATISTA, B. D. O.; OLIVEIRA, D. A. B. J. **R básico**. 1. ed. Ouro Branco, MG: \[s.n.\], 2022. p. 321

</div>

</div>

---
# Só mude aqui!!!!
author: "Hugo Araújo Souza Filho"
title: "Relatório de Aula Prática 04"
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

<link href="{{< blogdown/postref >}}index_files/htmltools-fill/fill.css" rel="stylesheet" />
<script src="{{< blogdown/postref >}}index_files/htmlwidgets/htmlwidgets.js"></script>

<script src="{{< blogdown/postref >}}index_files/plotly-binding/plotly.js"></script>

<script src="{{< blogdown/postref >}}index_files/typedarray/typedarray.min.js"></script>

<script src="{{< blogdown/postref >}}index_files/jquery/jquery.min.js"></script>

<link href="{{< blogdown/postref >}}index_files/crosstalk/css/crosstalk.min.css" rel="stylesheet" />
<script src="{{< blogdown/postref >}}index_files/crosstalk/js/crosstalk.min.js"></script>

<link href="{{< blogdown/postref >}}index_files/plotly-htmlwidgets-css/plotly-htmlwidgets.css" rel="stylesheet" />
<script src="{{< blogdown/postref >}}index_files/plotly-main/plotly-latest.min.js"></script>

<div class="logos" style="display: flex; justify-content: center; align-items: center; height: 200px; gap: 20px;">

<a href="https://ufsj.edu.br">
<img src="imagens/ufsj.png" width="220px">
</a>
<a href="https://ufsj.edu.br/defim">
<img src="imagens/defim.png" width="220px">
</a>

</div>

## Introdução

O Brasil possui disparidades populacionais gigantescas entre seus estados. Enquanto algumas regiões concentram dezenas de milhões de habitantes e extensas áreas urbanizadas, outras apresentam uma ocupação territorial muito mais dispersa e vazia.

Essas diferenças impactam diretamente tudo o que envolve infraestrutura e planejamento, como transporte, saúde e educação. Por isso, colocar esses dados no papel (ou na tela) ajuda a entender de fato como o país está organizado demograficamente.

Neste relatório, utilizei dados públicos puxados direto do IBGE para construir gráficos e mapas no R. O objetivo é sair da tabela crua e visualizar essa distribuição populacional de forma clara, direta e visual.

------------------------------------------------------------------------

## Obtenção dos Dados

Os dados não foram baixados manualmente. Utilizei a API pública do SIDRA/IBGE para importar os indicadores oficiais direto para o ambiente do R. Já a malha geográfica dos estados foi obtida utilizando o pacote oficial `geobr`, que evita problemas de instabilidade com links FTP na hora de plotar o mapa.

Os pacotes utilizados foram:

``` r
library(sidrar)
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(plotly)
```

    ## 
    ## Attaching package: 'plotly'
    ## 
    ## The following object is masked from 'package:ggplot2':
    ## 
    ##     last_plot
    ## 
    ## The following object is masked from 'package:stats':
    ## 
    ##     filter
    ## 
    ## The following object is masked from 'package:graphics':
    ## 
    ##     layout

``` r
library(sf)
```

    ## Linking to GEOS 3.14.1, GDAL 3.13.1, PROJ 9.8.1; sf_use_s2() is TRUE

``` r
library(geobr)

#########################################################
# Obtendo dados do SIDRA
#########################################################
# Importando a população residente (Tabela 6579)
pop <- get_sidra(
  api = "/t/6579/n3/all/v/9324/p/2021" 
)
```

    ## All others arguments are desconsidered when 'api' is informed

``` r
#########################################################
# Obtendo malha territorial do IBGE via geobr
#########################################################
estados <- read_state(year = 2020, showProgress = FALSE)
```

    ## ℹ Using year/date 2020

------------------------------------------------------------------------

## Tratamento dos Dados

Foi necessário limpar os nomes, converter os códigos dos estados para números e classificar todo mundo por região para facilitar a análise visual. Também criei uma flag para separar rapidamente quem está acima ou abaixo da média nacional.

``` r
#########################################################
# Organizando variáveis
#########################################################
pop <- pop |>
  select(
    estado = `Unidade da Federação`,
    code_state = `Unidade da Federação (Código)`,
    populacao = Valor
  ) |>
  mutate(code_state = as.numeric(code_state))

#########################################################
# Agrupando por regiões
#########################################################
pop <- pop |>
  mutate(
    regiao = case_when(
      code_state >= 10 & code_state < 20 ~ "Norte",
      code_state >= 20 & code_state < 30 ~ "Nordeste",
      code_state >= 30 & code_state < 40 ~ "Sudeste",
      code_state >= 40 & code_state < 50 ~ "Sul",
      code_state >= 50 & code_state < 60 ~ "Centro-Oeste"
    )
  )

#########################################################
# Criando variável auxiliar de média e o Join espacial
#########################################################
media_brasil <- mean(pop$populacao, na.rm = TRUE)
pop <- pop |>
  mutate(
    acima_media = ifelse(populacao > media_brasil, "Sim", "Não")
  )

# O geobr já traz a coluna 'code_state' no formato correto
mapa <- estados |> left_join(pop, by = "code_state")
```

------------------------------------------------------------------------

## Construção dos Gráficos

### Gráfico de Barras

É o método mais tradicional e eficiente para bater o olho e comparar quem é o maior e quem é o menor.

``` r
ggplot(
  pop,
  aes(
    reorder(estado, populacao),
    populacao,
    fill = regiao
  )
) +
  geom_col() +
  coord_flip() +
  theme_minimal() +
  labs(
    title = "População por Estado Brasileiro",
    x = "Estado",
    y = "População",
    fill = "Região"
  )
```

<img src="{{< blogdown/postref >}}index_files/figure-html/barras-1.png" alt="" width="672" />

------------------------------------------------------------------------

### Gráfico de Dispersão

O gráfico de dispersão plota os estados em eixos. Dá para perceber claramente os agrupamentos e como a região Sudeste descola das demais.

``` r
ggplot(
  pop,
  aes(
    regiao,
    populacao,
    color = regiao
  )
) +
  geom_point(size = 4) +
  geom_jitter(
    size = 3,
    width = 0.2
  ) +
  labs(
    title = "Distribuição Populacional por Região",
    x = "Região",
    y = "População"
  ) +
  theme_minimal()
```

<img src="{{< blogdown/postref >}}index_files/figure-html/dispersao-1.png" alt="" width="672" />

------------------------------------------------------------------------

### Histograma (Escala Logarítmica)

Se plotarmos a população em uma escala linear padrão, o gráfico fica com um “buraco” no meio. Isso acontece porque o estado de São Paulo, com mais de 46 milhões de habitantes, puxa o limite do gráfico lá para a frente e espreme os outros estados no primeiro bloco.

Para resolver essa distorção, apliquei uma escala logarítmica (log10) no eixo X. Agora o formato real da distribuição populacional do Brasil aparece com clareza.

``` r
ggplot(pop, aes(x = populacao)) +
  geom_histogram(
    bins = 12,
    fill = "steelblue",
    color = "white"
  ) +
  scale_x_log10(labels = scales::label_number(scale_cut = scales::cut_short_scale())) +
  labs(
    title = "Distribuição da População dos Estados",
    subtitle = "Escala Logarítmica aplicada para mitigar a distorção causada por SP e MG",
    x = "População (escala log10)",
    y = "Quantidade de Estados"
  ) +
  theme_classic()
```

<img src="{{< blogdown/postref >}}index_files/figure-html/histograma-1.png" alt="" width="672" />

------------------------------------------------------------------------

### Boxplot

O boxplot evidencia a assimetria dentro de cada região. O Sudeste se estica para cima justamente por causa de São Paulo e Minas Gerais, enquanto o Sul é muito mais uniforme.

``` r
ggplot(
  pop,
  aes(
    regiao,
    populacao / 1000000,
    fill = regiao
  )
) +
  geom_boxplot() +
  labs(
    title = "Distribuição Populacional por Região",
    x = "Região",
    y = "População (milhões de habitantes)"
  ) +
  theme_classic()
```

<img src="{{< blogdown/postref >}}index_files/figure-html/boxplot-1.png" alt="" width="672" />

------------------------------------------------------------------------

### Mapa Temático

O mapa temático mostra espacialmente a concentração da população brasileira no litoral e nas regiões mais ao sul/sudeste.

``` r
ggplot(mapa) +
  geom_sf(aes(fill = populacao)) +
  scale_fill_viridis_c(
    labels = scales::comma
  ) +
  labs(
    title = "População dos Estados Brasileiros",
    fill = "População"
  ) +
  theme_void()
```

<img src="{{< blogdown/postref >}}index_files/figure-html/mapa-1.png" alt="" width="672" />

------------------------------------------------------------------------

### Gráfico Interativo

Transformei o gráfico de barras em interativo usando o `plotly`. Isso permite passar o mouse, ler os valores exatos e dar zoom no que interessa.

``` r
g <- ggplot(
  pop,
  aes(
    reorder(estado, populacao),
    populacao,
    fill = regiao
  )
) +
  geom_col() +
  coord_flip() +
  theme_minimal() +
  labs(
    title = "População por Estado (Interativo)",
    x = "Estado",
    y = "População"
  )

ggplotly(g)
```

<div class="plotly html-widget html-fill-item" id="htmlwidget-1" style="width:672px;height:480px;"></div>
<script type="application/json" data-for="htmlwidget-1">{"x":{"data":[{"orientation":"h","width":[0.90000000000000036,0.89999999999999858,0.89999999999999858,0.89999999999999947],"base":[0,0,0,0],"x":[2839188,3567234,7206589,3094325],"y":[7,12,17,8],"text":["reorder(estado, populacao): Mato Grosso do Sul<br />populacao:  2839188<br />regiao: Centro-Oeste","reorder(estado, populacao): Mato Grosso<br />populacao:  3567234<br />regiao: Centro-Oeste","reorder(estado, populacao): Goiás<br />populacao:  7206589<br />regiao: Centro-Oeste","reorder(estado, populacao): Distrito Federal<br />populacao:  3094325<br />regiao: Centro-Oeste"],"type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(248,118,109,1)","line":{"width":1.8897637795275593,"color":"transparent"}},"name":"Centro-Oeste","legendgroup":"Centro-Oeste","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"h","width":[0.89999999999999858,0.89999999999999858,0.89999999999999858,0.89999999999999858,0.89999999999999858,0.89999999999999858,0.89999999999999858,0.90000000000000036,0.89999999999999858],"base":[0,0,0,0,0,0,0,0,0],"x":[7153262,3289290,9240580,3560903,4059905,9674793,3365351,2338474,14985284],"y":[16,9,20,11,13,21,10,6,24],"text":["reorder(estado, populacao): Maranhão<br />populacao:  7153262<br />regiao: Nordeste","reorder(estado, populacao): Piauí<br />populacao:  3289290<br />regiao: Nordeste","reorder(estado, populacao): Ceará<br />populacao:  9240580<br />regiao: Nordeste","reorder(estado, populacao): Rio Grande do Norte<br />populacao:  3560903<br />regiao: Nordeste","reorder(estado, populacao): Paraíba<br />populacao:  4059905<br />regiao: Nordeste","reorder(estado, populacao): Pernambuco<br />populacao:  9674793<br />regiao: Nordeste","reorder(estado, populacao): Alagoas<br />populacao:  3365351<br />regiao: Nordeste","reorder(estado, populacao): Sergipe<br />populacao:  2338474<br />regiao: Nordeste","reorder(estado, populacao): Bahia<br />populacao: 14985284<br />regiao: Nordeste"],"type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(163,165,0,1)","line":{"width":1.8897637795275593,"color":"transparent"}},"name":"Nordeste","legendgroup":"Nordeste","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"h","width":[0.90000000000000036,0.90000000000000036,0.89999999999999858,0.89999999999999991,0.89999999999999858,0.90000000000000013,0.90000000000000036],"base":[0,0,0,0,0,0,0],"x":[1815278,906876,4269995,652713,8777124,877613,1607363],"y":[5,3,15,1,19,2,4],"text":["reorder(estado, populacao): Rondônia<br />populacao:  1815278<br />regiao: Norte","reorder(estado, populacao): Acre<br />populacao:   906876<br />regiao: Norte","reorder(estado, populacao): Amazonas<br />populacao:  4269995<br />regiao: Norte","reorder(estado, populacao): Roraima<br />populacao:   652713<br />regiao: Norte","reorder(estado, populacao): Pará<br />populacao:  8777124<br />regiao: Norte","reorder(estado, populacao): Amapá<br />populacao:   877613<br />regiao: Norte","reorder(estado, populacao): Tocantins<br />populacao:  1607363<br />regiao: Norte"],"type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,191,125,1)","line":{"width":1.8897637795275593,"color":"transparent"}},"name":"Norte","legendgroup":"Norte","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"h","width":[0.89999999999999858,0.89999999999999858,0.89999999999999858,0.89999999999999858],"base":[0,0,0,0],"x":[21411923,4108508,17463349,46649132],"y":[26,14,25,27],"text":["reorder(estado, populacao): Minas Gerais<br />populacao: 21411923<br />regiao: Sudeste","reorder(estado, populacao): Espírito Santo<br />populacao:  4108508<br />regiao: Sudeste","reorder(estado, populacao): Rio de Janeiro<br />populacao: 17463349<br />regiao: Sudeste","reorder(estado, populacao): São Paulo<br />populacao: 46649132<br />regiao: Sudeste"],"type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(0,176,246,1)","line":{"width":1.8897637795275593,"color":"transparent"}},"name":"Sudeste","legendgroup":"Sudeste","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null},{"orientation":"h","width":[0.89999999999999858,0.89999999999999858,0.89999999999999858],"base":[0,0,0],"x":[11597484,7338473,11466630],"y":[23,18,22],"text":["reorder(estado, populacao): Paraná<br />populacao: 11597484<br />regiao: Sul","reorder(estado, populacao): Santa Catarina<br />populacao:  7338473<br />regiao: Sul","reorder(estado, populacao): Rio Grande do Sul<br />populacao: 11466630<br />regiao: Sul"],"type":"bar","textposition":"none","marker":{"autocolorscale":false,"color":"rgba(231,107,243,1)","line":{"width":1.8897637795275593,"color":"transparent"}},"name":"Sul","legendgroup":"Sul","showlegend":true,"xaxis":"x","yaxis":"y","hoverinfo":"text","frame":null}],"layout":{"margin":{"t":40.840182648401829,"r":7.3059360730593621,"b":37.260273972602747,"l":136.62100456621008},"paper_bgcolor":"rgba(255,255,255,1)","font":{"color":"rgba(0,0,0,1)","family":"","size":14.611872146118724},"title":{"text":"População por Estado (Interativo)","font":{"color":"rgba(0,0,0,1)","family":"","size":17.534246575342465},"x":0,"xref":"paper"},"xaxis":{"domain":[0,1],"automargin":true,"type":"linear","autorange":false,"range":[-2332456.6000000001,48981588.600000001],"tickmode":"array","ticktext":["0e+00","1e+07","2e+07","3e+07","4e+07"],"tickvals":[0,10000000,20000000,30000000,40000000],"categoryorder":"array","categoryarray":["0e+00","1e+07","2e+07","3e+07","4e+07"],"nticks":null,"ticks":"","tickcolor":null,"ticklen":3.6529680365296811,"tickwidth":0,"showticklabels":true,"tickfont":{"color":"rgba(77,77,77,1)","family":"","size":11.68949771689498},"tickangle":-0,"showline":false,"linecolor":null,"linewidth":0,"showgrid":true,"gridcolor":"rgba(235,235,235,1)","gridwidth":0.66417600664176002,"zeroline":false,"anchor":"y","title":{"text":"População","font":{"color":"rgba(0,0,0,1)","family":"","size":14.611872146118724}},"hoverformat":".2f"},"yaxis":{"domain":[0,1],"automargin":true,"type":"linear","autorange":false,"range":[0.40000000000000002,27.600000000000001],"tickmode":"array","ticktext":["Roraima","Amapá","Acre","Tocantins","Rondônia","Sergipe","Mato Grosso do Sul","Distrito Federal","Piauí","Alagoas","Rio Grande do Norte","Mato Grosso","Paraíba","Espírito Santo","Amazonas","Maranhão","Goiás","Santa Catarina","Pará","Ceará","Pernambuco","Rio Grande do Sul","Paraná","Bahia","Rio de Janeiro","Minas Gerais","São Paulo"],"tickvals":[1,2,3,4.0000000000000009,5,6,7,8,9,10,11,12,13,14,15.000000000000002,16,17,18,19,20,21,22,23,24,25,26,27],"categoryorder":"array","categoryarray":["Roraima","Amapá","Acre","Tocantins","Rondônia","Sergipe","Mato Grosso do Sul","Distrito Federal","Piauí","Alagoas","Rio Grande do Norte","Mato Grosso","Paraíba","Espírito Santo","Amazonas","Maranhão","Goiás","Santa Catarina","Pará","Ceará","Pernambuco","Rio Grande do Sul","Paraná","Bahia","Rio de Janeiro","Minas Gerais","São Paulo"],"nticks":null,"ticks":"","tickcolor":null,"ticklen":3.6529680365296811,"tickwidth":0,"showticklabels":true,"tickfont":{"color":"rgba(77,77,77,1)","family":"","size":11.68949771689498},"tickangle":-0,"showline":false,"linecolor":null,"linewidth":0,"showgrid":true,"gridcolor":"rgba(235,235,235,1)","gridwidth":0.66417600664176002,"zeroline":false,"anchor":"x","title":{"text":"Estado","font":{"color":"rgba(0,0,0,1)","family":"","size":14.611872146118724}},"hoverformat":".2f"},"shapes":[],"showlegend":true,"legend":{"bgcolor":null,"bordercolor":null,"borderwidth":0,"font":{"color":"rgba(0,0,0,1)","family":"","size":11.68949771689498},"title":{"text":"regiao","font":{"color":"rgba(0,0,0,1)","family":"","size":14.611872146118724}}},"hovermode":"closest","barmode":"relative"},"config":{"doubleClick":"reset","modeBarButtonsToAdd":["hoverclosest","hovercompare"],"showSendToCloud":false},"source":"A","attrs":{"af1f3205affb":{"x":{},"y":{},"fill":{},"type":"bar"}},"cur_data":"af1f3205affb","visdat":{"af1f3205affb":["function (y) ","x"]},"highlight":{"on":"plotly_click","persistent":false,"dynamic":false,"selectize":false,"opacityDim":0.20000000000000001,"selected":{"opacity":1},"debounce":0},"shinyEvents":["plotly_hover","plotly_click","plotly_selected","plotly_relayout","plotly_brushed","plotly_brushing","plotly_clickannotation","plotly_doubleclick","plotly_deselect","plotly_afterplot","plotly_sunburstclick"],"base_url":"https://plot.ly"},"evals":[],"jsHooks":[]}</script>

------------------------------------------------------------------------

## Comparação entre Base R e ggplot2

### Base R

O R nativo entrega o gráfico rápido e direto.

``` r
barplot(
  pop$populacao,
  names.arg = pop$estado,
  las = 2,
  col = "steelblue",
  main = "População por Estado",
  cex.names = 0.6
)
```

<img src="{{< blogdown/postref >}}index_files/figure-html/base_r-1.png" alt="" width="672" />

------------------------------------------------------------------------

### ggplot2

O `ggplot2` exige um pouco mais de código, mas entrega um resultado visualmente muito superior.

``` r
ggplot(
  pop,
  aes(
    reorder(estado, populacao),
    populacao
  )
) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  labs(
    title = "População por Estado",
    x = "Estado",
    y = "População"
  ) +
  theme_minimal()
```

<img src="{{< blogdown/postref >}}index_files/figure-html/ggplot_comp-1.png" alt="" width="672" />

------------------------------------------------------------------------

### Qual a diferença na prática?

O Base R é aquela ferramenta rápida para quebrar galho durante a análise. Escreve uma linha, a tela cospe o gráfico e pronto.

O `ggplot2` é para construir um produto final. Ele permite personalização e cria visualizações com cara de relatório profissional. Se o objetivo é apresentar os dados, o `ggplot2` ganha pela estética e flexibilidade.

------------------------------------------------------------------------

## Interpretação dos Resultados

Olhando o conjunto das análises, fica nítido que o Brasil tem a sua população altamente ancorada no Sudeste. São Paulo não é apenas o estado mais populoso; ele distorce completamente a média nacional, forçando ajustes matemáticos para conseguirmos ver o resto do país.

Por outro lado, os estados da região Norte, que detêm a maior faixa territorial do Brasil, apresentam populações menores e dispersas. O contraste regional é enorme.

## Conclusão

Utilizar o R para tratar esse problema eliminou o trabalho braçal de baixar planilhas. O ecossistema puxa os dados pela API, faz o join espacial e cospe o mapa pronto.

De todas as abordagens, o **mapa temático** e o **histograma logarítmico** foram os recursos mais valiosos desta análise, traduzindo a desigualdade demográfica do Brasil de uma maneira que números brutos em uma tabela não conseguiriam mostrar.

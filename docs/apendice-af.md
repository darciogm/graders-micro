# Apêndice B — Avaliação Final (AF): Documentação e Análise { #apendice-af }

## Enunciado

A AF foi aplicada em 24/11/2025, em 4 cadernos com 6 questões totalizando 10,0 pontos (escala 0--10). A distribuição temática foi mais diversificada que a AI: Caderno 1 (3,0 pts) com Q1 (cupom de leite, restrição orçamentária não-linear) e Q2 (bem de Giffen, efeito renda e substituição); Caderno 2 (3,0 pts) com Q3 (equilíbrio parcial com \(N\) firmas) e Q4 (subsídio ao consumidor, excedentes e peso morto); Caderno 3 (2,0 pts) com Q5 (monopólio com preço uniforme, discriminação perfeita e restrição de arbitragem); e Caderno 4 (2,0 pts) com Q6 (escolha sob incerteza, loterias, \(u(w) = \sqrt{w}\) e prêmio de seguro).

## Rubrica de Correção

A rubrica da AF cobriu os 15 subitens das 6 questões, seguindo a mesma estrutura de quatro níveis da AI. O processo de calibração incluiu piloto com amostra aleatória e recalibragem remota nos primeiros dias, com anuência de todos os docentes. Para detalhes, ver [Metodologia de Correção](metodologia.md).

## Solução / Gabarito

O gabarito da AF contém resoluções completas, incluindo análise gráfica de restrições orçamentárias não-lineares, derivação de equilíbrio com \(N\) firmas, análise de bem-estar com subsídios, discriminação de preços sob restrição de arbitragem e cálculo de prêmios de seguro com função utilidade côncava.

## Estatísticas Descritivas

As estatísticas completas da AF, incluindo desagregação por caderno e por turma, estão na seção [Resultados — AF](resultados-af.md). Em resumo: média geral de 3,40, mediana 3,35, desvio padrão 1,11, com 263 alunos avaliados. O aproveitamento por caderno variou de 19,1% (C1, Consumidor) a 46,2% (C4, Incerteza) --- informação diagnóstica valiosa para o planejamento pedagógico.

## Análise Gráfica

<figure markdown>
![Histograma das notas da AF por turma](figuras/hist_af.png)
<figcaption>Histograma das notas da AF por turma (escala 0--10). A média geral (3,40) ficou abaixo do limiar de aprovação (5,0), refletindo a maior exigência da prova. Nenhum aluno ultrapassou 6,80.</figcaption>
</figure>

O histograma da AF revela distribuição concentrada à esquerda, com média quase dois pontos abaixo do limiar de aprovação. A ausência de notas acima de 6,80 indica que mesmo os melhores alunos encontraram desafio significativo. A Turma C se destaca pela menor dispersão (DP = 0,93), sugerindo preparação mais homogênea, enquanto a Turma A apresentou a maior amplitude.

<figure markdown>
![Boxplots por caderno da AF](figuras/boxplot_af_caderno.png)
<figcaption>Boxplots por caderno da AF. O Caderno 1 (Q1+Q2, Consumidor) apresenta a menor mediana e a maior concentração de notas próximas de zero. O Caderno 4 (Q6, Incerteza) tem a mediana mais alta. As linhas pontilhadas indicam a pontuação máxima de cada caderno.</figcaption>
</figure>

Os boxplots evidenciam a heterogeneidade de dificuldade entre blocos. O Caderno 1 (Consumidor) concentra a maior densidade de notas baixas, com mediana próxima de 0,5 em 3,0 pontos, confirmando que questões de interpretação econômica representaram o maior desafio. O Caderno 4 (Incerteza) apresenta mediana em torno de 0,9/2,0, com dispersão ampla que reflete domínio desigual do cálculo de utilidade esperada. O Caderno 2 (Equilíbrio e Subsídio) mostra a maior amplitude interquartil, indicando o desempenho mais variável.

<figure markdown>
![Aproveitamento médio por caderno da AF](figuras/aproveitamento_caderno.png)
<figcaption>Aproveitamento médio por caderno da AF como percentual da pontuação máxima. O Caderno 1 registrou apenas 19,1% de aproveitamento, enquanto o Caderno 4 alcançou 46,2%.</figcaption>
</figure>

O gráfico de aproveitamento percentual permite comparar cadernos com pontuações máximas distintas em base comum. A diferença de 27,1 pontos percentuais entre o Caderno 1 (19,1%) e o Caderno 4 (46,2%) indica que questões interpretativas de Teoria do Consumidor exigiram habilidades que os alunos ainda não dominavam --- em contraste com a natureza procedural das questões de incerteza. O Caderno 3 (34,2%) ficou próximo da média geral, enquanto o Caderno 2 (41,3%) se beneficiou do caráter algébrico de Q3.

<figure markdown>
![Boxplots por caderno da AF com destaques de cor](figuras/af/af_03_boxplot_por_questao.png)
<figcaption>Boxplots por caderno da AF com destaques de cor. O caderno de melhor desempenho (C4) aparece em verde; o de pior (C1) em vermelho. A dispersão é particularmente ampla no Caderno 2.</figcaption>
</figure>

Os boxplots com codificação cromática permitem identificar imediatamente os extremos de desempenho. O Caderno 4 (Incerteza, verde) apresenta a mediana mais alta e dispersão moderada, enquanto o Caderno 1 (Consumidor, vermelho) concentra a maior densidade de notas próximas de zero. Essa heterogeneidade é consistente com o diagnóstico da seção [Resultados — AF](resultados-af.md): questões de interpretação econômica foram o maior desafio da AF.

<figure markdown>
![Dispersão das notas individuais por caderno da AF](figuras/af/af_01_dispersao_por_questao.png)
<figcaption>Dispersão das notas individuais por caderno da AF (strip plot). Cada ponto representa um aluno; a linha horizontal indica a média do caderno.</figcaption>
</figure>

O strip plot revela a distribuição granular das notas em cada caderno, complementando os boxplots ao mostrar a concentração de observações. No Caderno 1, a aglomeração de pontos na faixa inferior confirma a dificuldade generalizada. No Caderno 4, a dispersão mais equilibrada indica domínio variável do cálculo de utilidade esperada, como discutido na seção [Resultados — AF](resultados-af.md).

<figure markdown>
![Heatmap de desempenho da AF](figuras/af/af_04_heatmap_desempenho.png)
<figcaption>Heatmap de desempenho da AF: cadernos (linhas) por faixas de nota (colunas). Cores mais intensas indicam maior concentração de alunos.</figcaption>
</figure>

O heatmap sintetiza a distribuição bidimensional: a concentração de tons intensos nas faixas 0--20% para C1 e C3 e nas faixas 40--60% para C4 corrobora a análise quantitativa. A leitura diagonal permite verificar que nenhum caderno apresenta massa relevante acima de 80%, confirmando que a AF testou competências de alta complexidade em todos os blocos.

<figure markdown>
![Distribuição da nota total da AF por faixas](figuras/af/af_05_distribuicao_faixas.png)
<figcaption>Distribuição da nota total da AF por faixas de aproveitamento. A maioria dos alunos situa-se entre 20% e 50% da pontuação máxima.</figcaption>
</figure>

O gráfico de barras por faixas evidencia que a maior concentração ocorre entre 20% e 50% de aproveitamento, com pouquíssimos alunos acima de 60%. Esse padrão é consistente com a média geral de 34,1% e confirma que a AF avaliou competências de síntese e interpretação que representam um patamar elevado de exigência, como analisado na seção [Resultados — AF](resultados-af.md).

<figure markdown>
![Histograma da nota total da AF com curva de densidade](figuras/af/af_02_histograma_nota_total.png)
<figcaption>Histograma da nota total da AF com curva de densidade (KDE). A distribuição é unimodal e assimétrica à direita, com moda entre 3,0 e 4,0 pontos.</figcaption>
</figure>

O histograma com sobreposição de densidade confirma a unimodalidade da distribuição e a assimetria positiva. A curva KDE suavizada permite visualizar que a moda situa-se em torno de 3,0--3,5 pontos (de 10), reforçando que a AF discriminou adequadamente entre níveis de domínio, sem acumular notas em extremos --- um indicador de qualidade tanto do instrumento quanto da correção.

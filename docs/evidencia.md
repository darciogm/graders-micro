# Evidência de Confiabilidade e Equidade Avaliativa { #evidencia }

As seções anteriores documentaram o processo e seus resultados descritivos. Esta seção submete esses dados a testes estatísticos formais, avaliando se as diferenças observadas entre turmas são compatíveis com variação aleatória ou se sugerem viés sistemático na correção.

## Consistência entre Turmas

Na ausência de dupla correção (monitor + docente sobre a mesma prova), a consistência entre turmas funciona como *proxy* indireto de equidade avaliativa. Como cada questão foi corrigida pelo mesmo monitor em todas as turmas, diferenças sistemáticas de severidade entre corretores se manifestariam como diferenças persistentes de médias entre turmas. A ausência dessas diferenças constitui evidência indireta --- ainda que não definitiva --- de consistência de correção. Para testá-la formalmente, aplicou-se ANOVA de um fator (turma) às notas totais de cada avaliação.

### Avaliação Intermediária (AI)

A ANOVA sobre as notas totais dos 265 alunos presentes retornou \(F(3,\,261) = 1{,}27\), \(p = 0{,}287\). O tamanho do efeito, medido por \(\eta^2 = 1{,}43\%\), indica que a turma explica menos de 1,5% da variância total das notas --- valor negligível segundo os critérios de Cohen (1988). A hipótese nula de igualdade de médias *não pode ser rejeitada*.

A análise por questão reforça essa conclusão: Q1 (\(p = 0{,}19\)), Q2 (\(p = 0{,}28\)), Q3 (\(p = 0{,}29\)) e Q5 (\(p = 0{,}24\)) não apresentaram diferenças significativas. A exceção foi Q4 (\(F = 4{,}51\), \(p = 0{,}004\), \(\eta^2 = 4{,}9\%\)), cuja variação pode refletir diferenças legítimas de preparo entre turmas, dado que o conteúdo (restrição orçamentária) representava a transição temática Firma \(\to\) Consumidor. Esse resultado sugere heterogeneidade de aprendizagem entre turmas, e não viés de correção.

O teste de Levene confirmou homogeneidade de variâncias (\(p = 0{,}41\)), descartando que turmas tenham sido avaliadas com critérios de severidade diferentes.

**Tabela: Decomposição de variância das notas totais por turma**

| **Avaliação** | **Var. total** | **Var. entre turmas** | **\(\eta^2\) (%)** | **\(F\)** | **\(p\)** |
|---------------|----------------|----------------------|---------------------|-----------|-----------|
| AI (\(N = 265\)) | 2,72 | 0,04 | 1,43 | 1,27 | 0,287 |
| AF (\(N = 263\)) | 1,72 | 0,05 | 2,99 | 2,66 | 0,048 |

### Avaliação Final (AF)

A ANOVA sobre as 263 notas retornou \(F(3,\,259) = 2{,}66\), \(p = 0{,}048\) --- marginalmente significativo ao nível de 5%. No entanto, o tamanho do efeito foi de apenas \(\eta^2 = 2{,}99\%\), igualmente negligível. Dada a multiplicidade de testes realizados nesta seção e o baixo tamanho de efeito, a significância estatística isolada deve ser interpretada com cautela (Gelman & Stern, 2006). Ademais, como a AF foi corrigida por caderno (cada monitor corrigiu o mesmo bloco em *todas* as turmas), diferenças residuais são mais plausivelmente atribuídas a desempenho diferenciado dos alunos, e não a variação entre corretores.

### Concordância ordinal

A ordenação das turmas por desempenho médio foi idêntica em ambas as avaliações: o coeficiente de correlação de Spearman entre os *rankings* de médias por turma retornou \(\rho = 1{,}000\) para todos os seis pares. Esse resultado indica estabilidade do ranking agregado entre turmas --- ou seja, a hierarquia relativa de desempenho médio foi preservada independentemente da avaliação e do conjunto de corretores envolvidos.[^1]

[^1]: Trata-se de concordância no nível agregado (médias por turma), não no nível individual de alunos. Com apenas quatro turmas, o teste tem poder limitado, mas a concordância perfeita é consistente com as demais evidências.

### Poder discriminatório dos instrumentos

Os desvios-padrão por questão situaram-se entre 18% e 33% da pontuação máxima, faixa que indica bom poder discriminatório: as provas distinguiram efetivamente entre níveis de domínio, sem efeito-piso nem efeito-teto.

## Consistência Longitudinal (AI \(\to\) AF)

A correlação de Pearson entre as notas de AI e AF para os 245 alunos com ambas as avaliações foi de \(r = 0{,}267\) (\(p < 0{,}001\)). Embora positiva e significativa, a magnitude moderada é esperada: as duas provas mediram competências parcialmente distintas (algébrica na AI vs. interpretativa na AF), e a consistência interna de cada prova --- atestada pela ANOVA --- não exige correlação forte entre provas de conteúdo diferente.

Uma regressão OLS com efeitos fixos de turma (\(\text{AF} = \alpha + \beta\cdot\text{AI} + \sum\gamma_j D_j + \varepsilon\)) retornou \(R^2 = 0{,}13\), com \(\hat\beta = 0{,}21\) (\(p < 0{,}001\)). O único efeito fixo significativo foi o da Turma D (\(\hat\gamma_D = -0{,}69\), \(p = 0{,}004\)), consistente com a maior queda observada no [Comparativo](comparativo.md). A ausência de efeitos fixos significativos nas demais turmas reforça que o processo de correção não introduziu viés entre elas.

## Aceitação e Estabilidade do Processo

A taxa de pedidos de revisão --- 0,7% na AI e 2,1% na AF --- é notavelmente baixa. Embora não exista um *benchmark* universal para taxas de contestação em avaliações de graduação, a literatura sobre aceitação de *feedback* avaliativo (Carless, 2006; Sadler, 2010) e sobre avaliação por pares (Boud & Falchikov, 2007) sugere que taxas de contestação entre 5% e 15% são comuns em contextos comparáveis. Embora os estudos citados não tratem especificamente de pedidos formais de revisão de nota, fornecem parâmetros sobre aceitação de avaliações e contestação de *feedback*. A comparação deve ser interpretada com cautela, dado que o contexto institucional difere, mas o dado é consistente com um processo percebido como justo e transparente pelos alunos.

## Limitações e Evidência Indireta

A principal limitação deste piloto é a ausência de um *benchmark* direto: as provas não foram corrigidas simultaneamente por professores, o que impede o cálculo de métricas clássicas de concordância inter-avaliadores (como ICC ou kappa de Cohen). A evidência apresentada é, portanto, *indireta*: baseia-se na homogeneidade entre turmas, na estabilidade do processo e na aceitação pelos alunos.

Essa limitação é inerente ao desenho operacional do projeto --- que não foi concebido como experimento, mas como implementação piloto. Para futuras edições, recomenda-se a inclusão de uma subamostra de dupla correção (monitor + docente) em pelo menos 10% das provas, o que permitiria estimar diretamente a concordância entre avaliadores.

Outra limitação refere-se ao tamanho das amostras por turma (\(N \approx 65\)). Com esse dimensionamento, o desenho possui poder adequado para detectar efeitos de magnitude moderada (\(\eta^2 \geq 5\%\)), mas não diferenças muito pequenas. Contudo, os efeitos observados (\(\eta^2 < 3\%\)) são considerados irrelevantes do ponto de vista educacional (Cohen, 1988), de modo que mesmo com amostras maiores dificilmente atingiriam relevância prática.

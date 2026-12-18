# Analise de acidentes em rodovias federais (PRF 2023–2025)
 
Análise exploratória, inferência estatística e modelos preditivos sobre os dados abertos de acidentes da Polícia Rodoviária Federal.
 
## Perguntas respondidas
 
1. A hora de um acidente se relaciona com ele ser grave? se sim, em que horas acidentes tendem a ser graves?
2. Os acidentes em pistas simples tendem a ter uma proporção de graves maior do que as outras pistas (duplas e multiplas)?
3. Se houver proporção maior de acidentes graves em pistas simples, os acidentes com colisão frontal podem ser um motivo?
4. Se houver um acidente em certo local, em certo clima e hora, qual a probabilidade dele ser grave?
5. Quantos acidentes devem ocorrer em uma certa br em um determinada semana?
 
> Definição de **acidente grave**: pelo menos 1 morto ou 1 ferido grave.

## Principais resultados

### 1. Hora do acidente e gravidade
O volume de acidentes se concentra no início da manhã e no fim da tarde, mas a proporção de acidentes graves é maior à noite e de madrugada.
- **Método:** teste qui-quadrado de independência e análise de resíduos ajustados z.
- **Resultado:** rejeita independência entre hora e gravidade, com excesso significativo de graves no período noturno e na madrugada.

### 2. Tipo de pista e gravidade
A proporção de acidentes graves é significativamente maior em **pista simples** do que em pista dupla ou múltipla.
- **Método:** teste z de duas proporções (unilateral) e intervalo de confiança de Newcombe (95%).
- **Resultado:** em um intervalo de confiança de 95%, as pistas simples apresentam entre 10,42 e 11,18 pontos percentuais a mais de gravidade do que as pistas duplas/múltiplas.

### 3. A influência das colisões frontais
Parte da maior gravidade em pistas simples é explicada pela maior frequência de colisões frontais, que têm alta letalidade.
- **Método:** teste z de duas proporções e regressão logística interpretável (probabilidade de acidente grave dado o tipo de pista).
- **Resultado:** a pista simples apresenta maior proporção de colisões frontais e maior odds ratio para gravidade na regressão logística.

### 4. Classificação de risco (acidente será grave?)
Modelos supervisionados foram treinados apenas com variáveis conhecidas antes do acidente (local, clima, horário, dia da semana e características da via), excluindo colunas pós-ocorrência como `tipo_acidente` para evitar vazamento de dados.
- **Modelos avaliados:** Regressão Logística, Random Forest e Gradient Boosting.
- **Desempenho:** Todos os modelos exibiram resultados bem proximos, com score do cross validation variando entre 0,629 e 0,634, apesar da proximidade, o melhor desempenho foi o do Gradient Boosting, o modelo tem melhor capacidade em determinar areas com mais risco do que prever casos individuais.

### 5. Previsão semanal de acidentes por BR (séries temporais)
Modelo de contagem usand HistGradientBoosting para estimar quantos acidentes são esperados em uma BR em determinada semana, usando apenas histórico anterior ao evento (como o total da semana anterior, a média das últimas 4 semanas e outras variáveis temporais).
- **Validação:** divisão temporal (treino até junho de 2025, teste a partir de julho de 2025).
- **Desempenho:** O modelo superou bastante o baseline de chutar proxima semana = semana anterior, e foi levemente melhor do que o baseline proxima semana = media das 4 ultimas semanas.
   
 ## Tecnologias
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels, scikit-learn.

## Dados

[Dados abertos da prf](https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf)

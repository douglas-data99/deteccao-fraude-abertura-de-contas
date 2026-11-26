# Detecção de fraude em abertura de contas bancárias

**Projeto de estudo com dados públicos**, por Douglas Caldeira Silva.

Comparo quatro modelos supervisionados e um não supervisionado para identificar pedidos fraudulentos de abertura de conta. A divisão é feita no tempo, o modelo é escolhido pela validação e o teste só é usado no fim. Depois calibro as probabilidades, escolho o ponto de corte pelo custo de erro, explico as decisões com SHAP e confiro o viés por idade.

O notebook completo, já executado com todas as saídas, está em [`notebooks/deteccao_fraude.ipynb`](notebooks/deteccao_fraude.ipynb).

## Dados

*Bank Account Fraud Dataset Suite* (NeurIPS 2022), da Feedzai, arquivo `Base.csv`:

- 1.000.000 de pedidos em 8 meses, 32 colunas.
- 1,10% de fraude no total, chegando a 1,40% nos meses de teste.
- Os dados são **sintéticos**: foram gerados a partir de dados reais e protegidos com privacidade diferencial. Não identificam pessoas nem bancos.
- Licença CC BY-NC-SA 4.0. Os dados **não estão neste repositório**. Veja abaixo como baixar.

> Jesus, S. et al. *Turning the Tables: Biased, Imbalanced, Dynamic Tabular Datasets for ML Evaluation*. NeurIPS 2022.

## Método

| Etapa | Como foi feito |
|---|---|
| Divisão | Treino: meses 0 a 4 (675.666 pedidos). Validação: mês 5 (119.323). Teste: meses 6 e 7 (205.011) |
| Desbalanceamento | Peso da classe rara (`class_weight` / `scale_pos_weight` ≈ 99), sem reamostragem |
| Ausentes | -1 quer dizer "não informado". Na Regressão Logística, vira indicador + mediana; nas árvores, fica o código original |
| Modelos | Regressão Logística, Random Forest, XGBoost, LightGBM e Isolation Forest (sem rótulo, como base de comparação) |
| Escolha | Maior AUC-PR na validação |
| Métricas | AUC-PR, AUC-ROC e recall com 5% de falso positivo (a métrica de referência do artigo) |

## Resultados no teste (meses 6 e 7)

| Modelo | AUC-PR | AUC-ROC | Recall a 5% FPR |
|---|---:|---:|---:|
| **XGBoost** (escolhido) | **0,181** | **0,886** | **52,6%** |
| LightGBM | 0,177 | 0,885 | 51,5% |
| Random Forest | 0,164 | 0,880 | 51,7% |
| Regressão Logística | 0,160 | 0,881 | 50,0% |
| Isolation Forest | 0,018 | 0,562 | 8,5% |

Um modelo que chuta teria AUC-PR de cerca de 0,014, a taxa de fraude do teste.

- **XGBoost** foi o melhor na validação e continuou o melhor no teste. A distância para o LightGBM é pequena.
- **Isolation Forest** quase não separa as fraudes. Nesta base, a fraude não é "estranha" o bastante para ser achada sem rótulo.

![Curvas no teste](figuras/02-curvas-teste.png)

### Calibração

Com o peso da classe, o XGBoost previa em média 16,6% de risco, contra 1,4% de fraude real. Uma regressão isotônica ajustada no mês 5 corrigiu isso:
- O **Brier** caiu de 0,074 para 0,013.
- A média prevista passou para 1,1%. Fica um pouco abaixo do real, porque a fraude subiu nos meses de teste.

### Ponto de corte

Os cortes foram escolhidos no mês 5 e aplicados aos meses 6 e 7. *R* é quantas vezes uma fraude perdida custa mais que barrar um cliente bom. É uma **hipótese**, não um dado da base.

| Regra | Fraudes pegas | Alertas que eram fraude | Legítimos barrados | Alertas a cada 1.000 pedidos |
|---|---:|---:|---:|---:|
| Teto de 5% de FPR | 48,6% | 14,3% | 4,2% | 48 |
| Custo, R = 10 | 33,7% | 20,4% | 1,9% | 23 |
| Custo, R = 25 | 53,1% | 12,9% | 5,1% | 58 |
| Custo, R = 50 | 68,2% | 8,5% | 10,5% | 113 |

### O que pesa na decisão (SHAP)

As variáveis com maior peso médio são:
1. sistema do aparelho (`device_os`)
2. situação de moradia (`housing_status`)
3. telefone fixo válido
4. tempo no endereço anterior e no atual
5. sessão mantida ativa (`keep_alive_session`)
6. semelhança entre nome e e-mail

O SHAP explica o modelo, não a causa da fraude.

![SHAP](figuras/04-shap.png)

### Viés por idade

No corte de 5% de FPR, o modelo barra **10,4% dos clientes legítimos com 50 anos ou mais**, contra **2,9% dos mais jovens**. A razão entre os dois é 0,28; o ideal seria 1. Antes de usar algo assim de verdade, seria preciso tratar esse viés, e isso não foi feito aqui.

## Limitações

- **Dados sintéticos:** o resultado não se transfere direto para outro banco.
- **Hiperparâmetros:** foram fixados sem busca exaustiva.
- **Mês 5:** serviu para escolher o modelo, calibrar e definir o corte. O teste ficou intocado.
- **Custo R:** é hipotético.
- **Deriva e viés:** não há acompanhamento de deriva nem correção do viés por idade.

## Como reproduzir

```bash
pip install -r requirements.txt
# token da API do Kaggle em KAGGLE_API_TOKEN (ou ~/.kaggle/kaggle.json)
kaggle datasets download sgpjesus/bank-account-fraud-dataset-neurips-2022 -f Base.csv -p dados --unzip
cd notebooks && jupyter nbconvert --to notebook --execute --inplace deteccao_fraude.ipynb
```

Leva cerca de 3 minutos num computador de 12 núcleos. As métricas ficam em `resultados/metricas.json` e as figuras em `figuras/`.

## Licença

O código é MIT. Os dados seguem a licença CC BY-NC-SA 4.0 da Feedzai e não são redistribuídos aqui.

# 🛢️ Deteção de Anomalias em Equipamentos — Oil & Gas

Protótipo de **manutenção preditiva**: o modelo aprende o comportamento *normal* de um equipamento
e alerta quando os sensores se desviam dele, **sem precisar de falhas rotuladas** para treinar.

> ⚠️ Projeto de demonstração. Usa **dados simulados** (bomba centrífuga) e um **dataset público sintético**
> (AI4I 2020, manufatura geral). Não são dados reais de campo de petróleo e gás.

## Funcionalidades

- **Simulador de bomba centrífuga** (vibração, corrente, temperatura do rolamento, pressões, RPM) com 3 tipos de falha:
  desgaste gradual, cavitação episódica e sobrecarga em degrau.
- **Dados próprios** (CSV/Excel): escolha de sensores, coluna de tempo e tratamento de valores em falta.
- **Detetores**: Autoencoder (MLP), Isolation Forest ou combinação dos dois, com features de janela móvel.
- **Alarme robusto**: só dispara após *N* leituras consecutivas acima do limiar (menos falsos alarmes).
- **Diagnóstico por sensor**: qual sensor mais contribui para o desvio num dado instante.
- **Modo tabular com rótulo de falha**: AUC, recall, precisão, matriz de contagens, curva precisão × recall,
  percentil de limiar sugerido e comparação com um Random Forest supervisionado.
- **Features físicas** opcionais: ΔT (processo − ar), potência (torque × ω) e esforço (torque × desgaste).
- Exportação dos resultados em CSV.

## Como executar

```bash
pip install -r requirements.txt
streamlit run main.py
```

## Resultados de exemplo

**Simulação** (3000 leituras, severidade 1.0, ruído 1.0, falha a 65%, treino normal 40%):

| Falha | Precisão | Recall | Atraso até ao 1.º alarme |
|---|---|---|---|
| Desgaste de rolamento | 100% | 87% | ~8 h 50 min |
| Cavitação | 64% | 75% | 30 min |
| Sobrecarga / desalinhamento | 100% | 100% | 30 min |
| Sem falha | 0 alarmes | n/a | n/a |

**AI4I 2020** (10 000 linhas, 3,4% de falhas, teste de 30% nunca visto, limiar no percentil 95):

| Modelo | AUC | Recall | Precisão |
|---|---|---|---|
| Isolation Forest, 5 sensores brutos | 0.84 | 19% | 11% |
| Isolation Forest + features físicas | 0.90 | 48% | 26% |
| Autoencoder + features físicas | 0.84 | 48% | 26% |
| Random Forest supervisionado (referência) | 0.98 | 82% | 87% |

**Leitura dos resultados:** neste dataset as falhas são definidas por regras físicas (potência fora de faixa,
ΔT baixo com rotação baixa, esforço excessivo, desgaste elevado). Cada variável isolada parece normal, por
isso features de engenharia ajudam muito. Quando existem rótulos, um modelo supervisionado ganha claramente;
a abordagem não supervisionada é útil quando **não há** falhas rotuladas.

## Limitações

- Dados sintéticos: o desempenho em equipamentos reais pode ser bastante diferente.
- Escolher o limiar com os rótulos do conjunto de teste é otimista; em produção, valide num conjunto separado.
- O dataset tabular não tem dimensão temporal, serve para validar o método e não a evolução no tempo.

## Créditos

- Dataset: *AI4I 2020 Predictive Maintenance Dataset*, S. Matzka, UCI Machine Learning Repository (CC BY 4.0).
- Bibliotecas: Streamlit, scikit-learn, pandas, NumPy, Plotly.
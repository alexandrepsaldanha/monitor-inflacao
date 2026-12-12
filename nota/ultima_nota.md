# Monitor de inflação: IPCA de nov/26

*Atualizado automaticamente após a divulgação do IPCA pelo IBGE.*

## Destaques

- **IPCA de nov/26: 0,36%.** A mediana do Focus coletada no meio do mês esperava 0,35%: surpresa de 0,01 p.p.
- **Acumulado em 12 meses: 4,82%**, para uma meta de 3,0% e teto de 4,5% (acima do teto).
- **Acumulado no ano: 4,47%.**
- **Inflação projetada para os próximos 12 meses (SARIMA, até nov/27): 5,26%.**

## Leitura

*Leitura referente ao IPCA de novembro de 2026.*

O IPCA subiu 0,36% em novembro e levou a inflação em 12 meses a 4,82%, o terceiro mês seguido acima do teto da meta (4,5%). No ano, o acumulado chegou a 4,47%. A alta do mês veio de Alimentação e bebidas (1,70%), que contribuiu com 0,37 p.p., mais que o índice inteiro; os outros oito grupos somaram -0,01 p.p. O resultado ficou igual à mediana do Focus da véspera (0,36%).

As expectativas apontam na mesma direção. No Focus de 7/12, a mediana para o IPCA de 2027 subiu de 5,19% para 5,32%, acima do teto, e a de 2028 foi de 4,00% para 4,02%, um ponto acima da meta de 3%. O mercado não espera a inflação perto da meta nos próximos dois anos, o que caracteriza a desancoragem das expectativas.

A projeção do monitor (SARIMA) para os próximos 12 meses, até novembro de 2027, está em 5,26%, em linha com o mercado. Os horizontes não são idênticos: o Focus se refere ao ano-calendário de 2027.

*Fontes: IBGE, divulgação do IPCA de novembro de 2026; Banco Central, Boletim Focus de 7/12/2026 (expectativas anuais).*

## Efeito base

O acumulado em 12 meses sobe quando o mês que entra na conta supera o mesmo mês do ano anterior, que sai dela: (1 + acumulado) = (1 + acumulado anterior) × (1 + mês que entra) ÷ (1 + mês que sai).

- **nov/26:** entrou 0,36% e saiu 0,18% (nov/25). O acumulado subiu, de 4,63% para 4,82%.
- **dez/26:** sai da conta 0,33% (dez/25). O acumulado sobe se o IPCA de dez/26 ficar acima desse valor. Com o Focus (0,68%), iria a 5,18%; com o SARIMA (0,49%), iria a 4,98%.

## Contribuições por grupo

| Grupo | nov/26 (p.p.) | Soma dos últimos 12 meses (p.p.) |
|---|---:|---:|
| Alimentação e bebidas | 0,37 | 1,57 |
| Habitação | 0,05 | 0,57 |
| Transportes | -0,07 | 0,53 |
| Saúde e cuidados pessoais | -0,04 | 0,68 |
| Demais grupos | 0,06 | 1,36 |

![Contribuições](../output/figuras/contribuicoes.png)

## Projeção

| Mês | SARIMA (%) | Intervalo de 80% | Focus, mediana (%) | Acumulado em 12 meses, SARIMA (%) |
|---|---:|---:|---:|---:|
| dez/26 | 0,49 | 0,14 a 0,83 | 0,68 | 4,98 |
| jan/27 | 0,40 | 0,02 a 0,78 | 0,66 | 5,05 |
| fev/27 | 0,62 | 0,22 a 1,02 | 0,85 | 4,97 |
| mar/27 | 0,55 | 0,15 a 0,95 | 0,55 | 4,62 |
| abr/27 | 0,47 | 0,06 a 0,87 | 0,50 | 4,41 |
| mai/27 | 0,42 | 0,01 a 0,82 | 0,37 | 4,24 |

![Projeção](../output/figuras/projecao.png)

### Desempenho fora da amostra

Previsões um passo à frente nos últimos 36 meses, em pontos percentuais. A mediana do Focus é a coletada na metade do mês de referência, quando o IPCA do mês anterior já é conhecido, o mesmo conjunto de informação dos modelos.

| Modelo | RMSE | MAE | Viés |
|---|---:|---:|---:|
| Mediana do Focus | 0,157 | 0,119 | -0,020 |
| Sazonal simples | 0,259 | 0,206 | -0,022 |
| SARIMA | 0,314 | 0,232 | 0,028 |

## Precisão do Focus

- **Surpresa de nov/26: 0,00 p.p.** em relação à última pesquisa disponível antes da divulgação (0,36%), e 0,01 p.p. em relação à do meio do mês.
- Em módulo, é a 34ª maior surpresa dos últimos 36 meses. O desvio-padrão das surpresas no período é de 0,09 p.p., e o viés médio, de 0,01 p.p.
- O mercado superestimou o IPCA pelo 2º mês seguido.

![Trajetória das expectativas](../output/figuras/trajetoria_focus.png)

![Surpresas em relação ao Focus](../output/figuras/surpresas_focus.png)


![IPCA em 12 meses](../output/figuras/acumulado_12m.png)

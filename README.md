# Projeto da Sprint 7 — Coleta e Armazenamento de Dados, SQL (Zuber, táxis de Chicago)

Projeto do bootcamp de Cientista de Dados da TripleTen.

## O projeto

Como analista da Zuber, empresa de compartilhamento de viagens em Chicago, encontrar padrões, preferências dos passageiros e o impacto de fatores externos nos passeios.

Banco de dados: bairros, táxis, corridas e registros de clima (novembro de 2017).

## O que foi feito

1. Coleta de dados climáticos de Chicago (novembro de 2017).
2. Análise exploratória em SQL: corridas por empresa em 15–16 de novembro de 2017, empresas com "Yellow" ou "Blue" no nome e as empresas mais populares (Flash Cab e Taxi Affiliation Services, demais agrupadas em "Other").
3. Teste de hipótese: a duração das corridas do Loop para O'Hare muda em sábados chuvosos? (bairros 50 e 63; condições climáticas classificadas como "Bad" ou "Good" com `CASE`).
4. Análise em Python dos resultados em SQL: top 10 bairros de destino e gráficos.
5. Teste de hipótese em Python com teste t (p = 1,33e-11).

## Resultado

Projeto aprovado na revisão (terceira iteração). Tecnologias: SQL, Python, pandas, SciPy, Jupyter Notebook.

# Mini-Projeto 1 — SBC para Recomendação de Estratégia de Estudo

## Domínio

Este projeto implementa um Sistema Baseado em Conhecimento (SBC) com regras IF–THEN para recomendar uma estratégia de estudo antes de uma prova.

O sistema recebe dados do aluno e, por encadeamento progressivo, gera uma recomendação final entre:

- Revisão rápida
- Estudo teórico guiado
- Lista de exercícios
- Exercícios resolvidos com revisão
- Simulado com correção

O tempo até a prova é tratado como o principal fator limitante. As demais informações — cobertura estudada, prática, nota anterior e confiança — refinam a recomendação.

## Tecnologias

- Python
- Google Colab
- `experta`
- `frozendict==1.2`

## Entrada do sistema

Cada caso usa o fato inicial `SituacaoAluno` com os campos:

| Campo | Descrição |
|---|---|
| `nome` | Identificação do aluno |
| `dias_ate_prova` | Dias restantes até a prova |
| `percentual_estudado` | Percentual do conteúdo estudado |
| `nota_anterior` | Nota anterior do aluno |
| `exercicios_feitos` | Quantidade de exercícios feitos |
| `confianca` | Confiança do aluno de 0 a 10 |

## Encadeamento

O sistema possui três níveis principais:

1. **Classificação básica:** dados brutos são classificados em categorias.
2. **Diagnóstico intermediário:** categorias são combinadas em diagnósticos.
3. **Recomendação final:** diagnósticos geram uma estratégia de estudo.

A explicação é registrada em um `trace`, mostrando quais regras dispararam e por quê.

## Regras em linguagem natural

### Nível 1 — Classificações básicas

- **R1:** Se `dias_ate_prova <= 2`, então o tempo é curto.
- **R2:** Se `3 <= dias_ate_prova <= 5`, então o tempo é moderado.
- **R3:** Se `dias_ate_prova > 5`, então o tempo é longo.
- **R4:** Se `percentual_estudado < 50`, então a cobertura é baixa.
- **R5:** Se `50 <= percentual_estudado <= 75`, então a cobertura é média.
- **R6:** Se `percentual_estudado > 75`, então a cobertura é alta.
- **R7:** Se `exercicios_feitos < 5`, então a prática é baixa.
- **R8:** Se `5 <= exercicios_feitos <= 8`, então a prática é média.
- **R9:** Se `exercicios_feitos > 8`, então a prática é alta.
- **R10:** Se `nota_anterior < 5`, então o desempenho é fraco.
- **R11:** Se `5 <= nota_anterior <= 8`, então o desempenho é médio.
- **R12:** Se `nota_anterior > 8`, então o desempenho é bom.
- **R13:** Se `confianca < 5`, então a confiança é baixa.
- **R14:** Se `5 <= confianca <= 7`, então a confiança é média.
- **R15:** Se `confianca > 7`, então a confiança é alta.

### Nível 2 — Diagnósticos intermediários

- **R16:** Se o tempo é curto e a cobertura é baixa, então há urgência de conteúdo essencial.
- **R17:** Se o tempo é curto e a cobertura é média, então há necessidade de revisão prioritária.
- **R18:** Se o tempo é curto, a cobertura é alta e a prática é baixa, então há necessidade de prática essencial de curto prazo.
- **R19:** Se o tempo é curto, a cobertura é alta e a prática é média, então há validação de curto prazo.
- **R20:** Se o tempo é curto, a cobertura é alta e a prática é alta, então há validação final de curto prazo.
- **R21:** Se o tempo é curto, o desempenho é fraco e a confiança é baixa, então há necessidade de orientação rápida.
- **R22:** Se o tempo é moderado e a cobertura é baixa, então há recuperação teórica viável.
- **R23:** Se o tempo é moderado, a cobertura é média e a prática é baixa, então a prática é insuficiente, mas recuperável.
- **R24:** Se o tempo é moderado, a cobertura é média e a prática é média, então há consolidação intermediária.
- **R25:** Se o tempo é moderado, a cobertura é alta e a prática é baixa, então há teoria sem prática recuperável.
- **R26:** Se o tempo é moderado, a cobertura é alta e o desempenho é fraco, então há dificuldade de aplicação recuperável.
- **R27:** Se o tempo é moderado, a cobertura é alta e a prática é média, então há preparação para simulado.
- **R28:** Se o tempo é moderado, a cobertura é alta e a prática é alta, então há preparação para simulado.
- **R29:** Se o tempo é longo e a cobertura é baixa, então há planejamento teórico estruturado.
- **R30:** Se o tempo é longo, a cobertura é média e o desempenho é fraco, então há reforço teórico por base instável.
- **R31:** Se o tempo é longo, a cobertura é média e a prática é baixa, então há necessidade de desenvolvimento de prática.
- **R32:** Se o tempo é longo, a cobertura é alta e a prática é baixa, então há necessidade de expansão de prática.
- **R33:** Se o tempo é longo, a cobertura é alta e o desempenho é fraco, então há dificuldade de aplicação persistente.
- **R34:** Se o tempo é longo, a cobertura é alta e a prática é média, então há simulação diagnóstica.
- **R35:** Se o tempo é longo, a cobertura é alta e a prática é alta, então há simulação de validação.

### Nível 3 — Recomendações finais

- **R36:** Se há urgência de conteúdo essencial, então recomendar revisão rápida.
- **R37:** Se há revisão prioritária, então recomendar revisão rápida.
- **R38:** Se há necessidade de orientação rápida, então recomendar exercícios resolvidos com revisão.
- **R39:** Se há dificuldade de aplicação recuperável, então recomendar exercícios resolvidos com revisão.
- **R40:** Se há dificuldade de aplicação persistente, então recomendar exercícios resolvidos com revisão.
- **R41:** Se há recuperação teórica viável, então recomendar estudo teórico guiado.
- **R42:** Se há planejamento teórico estruturado, então recomendar estudo teórico guiado.
- **R43:** Se há reforço teórico por base instável, então recomendar estudo teórico guiado.
- **R44:** Se há prática essencial de curto prazo, então recomendar lista de exercícios.
- **R45:** Se há prática insuficiente recuperável, então recomendar lista de exercícios.
- **R46:** Se há consolidação intermediária, então recomendar lista de exercícios.
- **R47:** Se há teoria sem prática recuperável, então recomendar lista de exercícios.
- **R48:** Se há desenvolvimento de prática, então recomendar lista de exercícios.
- **R49:** Se há expansão de prática, então recomendar lista de exercícios.
- **R50:** Se há validação de curto prazo, então recomendar simulado com correção.
- **R51:** Se há preparação para simulado, então recomendar simulado com correção.
- **R52:** Se há simulação diagnóstica, então recomendar simulado com correção.
- **R53:** Se há simulação de validação, então recomendar simulado com correção.

## Resolução de conflito

O sistema usa:

- **`salience`** para priorizar regras. Classificações disparam antes dos diagnósticos, e diagnósticos disparam antes das recomendações.
- **`NOT(Recomendacao(...))`** para impedir que mais de uma recomendação final seja gerada para o mesmo aluno.

Entre recomendações, a prioridade segue a lógica:

1. Revisão rápida
2. Exercícios resolvidos com revisão
3. Estudo teórico guiado
4. Lista de exercícios
5. Simulado com correção

## Casos de teste adicionais

Os casos abaixo são diferentes dos usados no notebook Colab.

### Caso 1 — Tempo curto com cobertura média

Entrada:

```python
nome = "Felipe"
dias_ate_prova = 1
percentual_estudado = 70
nota_anterior = 7
exercicios_feitos = 6
confianca = 6
```

Saída esperada:

```text
Revisão rápida
```

Justificativa: tempo curto e cobertura média geram revisão prioritária.

### Caso 2 — Tempo longo com base teórica instável

Entrada:

```python
nome = "Giulia"
dias_ate_prova = 6
percentual_estudado = 55
nota_anterior = 4
exercicios_feitos = 6
confianca = 6
```

Saída esperada:

```text
Estudo teórico guiado
```

Justificativa: tempo longo, cobertura média e desempenho fraco indicam necessidade de reforço teórico.

### Caso 3 — Tempo moderado com boa cobertura e prática média

Entrada:

```python
nome = "Hugo"
dias_ate_prova = 4
percentual_estudado = 88
nota_anterior = 8
exercicios_feitos = 7
confianca = 6
```

Saída esperada:

```text
Simulado com correção
```

Justificativa: tempo moderado, cobertura alta e prática média indicam preparação para simulado.

## Como executar

1. Abrir o arquivo `SBC_mini_projeto1.ipynb` no Google Colab.
2. Executar todas as células em ordem.
3. Conferir a recomendação final e o trace gerado para cada caso.

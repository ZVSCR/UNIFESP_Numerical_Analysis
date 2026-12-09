# UNIFESP - Analise Numerica

Repositorio didatico de Cálculo Numérico com notebooks em Python e Google Colab.
Os materiais estão organizados como um caminho de aprendizagem: cada etapa amplia os
conceitos da anterior e culmina na interpretacao de erros e no uso criterioso de metodos numericos.

## Fluxograma de aprendizagem

```mermaid
flowchart LR
    A[Ambiente Python e representacao numerica] --> B[Erros, arredondamento e aproximacao]
    B --> C[Metodos iterativos: ponto fixo]
    C --> D[Sistemas lineares]
    D --> E[Interpolacao polinomial]
    E --> F[Erro de interpolacao e splines]
    F --> G[Integracao numerica]
    G --> H[Projeto e aplicacoes]
```

### Como estudar

1. Leia a motivacao e a modelagem matematica antes de executar o codigo.
2. Execute cada celula na ordem apresentada.
3. Calcule manualmente pelo menos um passo antes da implementacao.
4. Compare o resultado com uma solucao de referencia.
5. Verifique a convergencia, o residuo e as fontes de erro.
6. Repita o experimento alterando malha, tolerancia, ponto inicial ou parametrizacao.

## Estrutura do repositorio

| Etapa | Conteudo | Objetivo |
|---|---|---|
| [`00_fundamentos/`](./00_fundamentos) | Introducao ao Cálculo Numerico, Python, erros e representacao em ponto flutuante | Construir a base computacional e o criterio de interpretacao dos resultados |
| [`01_raizes/`](./01_raizes) | Iteracao de ponto fixo e metodo babilonico | Compreender aproximacoes sucessivas, convergencia e criterios de parada |
| [`02_sistemas_lineares/`](./02_sistemas_lineares) | Eliminacao de Gauss/LU, Cholesky e SOR | Escolher metodos diretos ou iterativos conforme as propriedades da matriz |
| [`03_interpolacao/`](./03_interpolacao) | Lagrange, Newton, splines e erro de interpolacao | Construir modelos locais/globais e avaliar limites da aproximacao |
| [`04_integracao/`](./04_integracao) | Regras numericas de integracao | Aproximar integrais e relacionar erro com a malha e o metodo |
| [`05_atividades/`](./05_atividades) | Problemas aplicados e verificacoes numericas | Integrar conceitos em contexto cientifico e de engenharia |
| [`recursos/`](./recursos) | Consulta rapida de Python e bibliografia | Apoiar a implementacao e a leitura teorica |

## Sequencia recomendada

### Etapa 0 - Fundamentos

- [`Aula_02_Calculo_Numerico_Aluno.ipynb`](./00_fundamentos/Aula_02_Calculo_Numerico_Aluno.ipynb)
- [`aula_03_calculo_numerico_aluno.ipynb`](./00_fundamentos/aula_03_calculo_numerico_aluno.ipynb)

### Etapa 1 - Raizes e iteracao

- [`aula_7_introducao_ponto_fixo_babilonico.ipynb`](./01_raizes/aula_7_introducao_ponto_fixo_babilonico.ipynb)

### Etapa 2 - Sistemas lineares

- [`Sistemas_Lineares_Gauss_LU.ipynb`](./02_sistemas_lineares/Sistemas_Lineares_Gauss_LU.ipynb)
- [`aula_cholesky_calculo_numerico.ipynb`](./02_sistemas_lineares/aula_cholesky_calculo_numerico.ipynb)
- [`Aula_Metodo_SOR_Calculo_Numerico.ipynb`](./02_sistemas_lineares/Aula_Metodo_SOR_Calculo_Numerico.ipynb)

### Etapa 3 - Interpolacao

- [`aula_interpolacao_lagrange_calculo_numerico_7.ipynb`](./03_interpolacao/aula_interpolacao_lagrange_calculo_numerico_7.ipynb)
- [`atividade_explanatoria_interpolacao_polinomial.ipynb`](./03_interpolacao/atividade_explanatoria_interpolacao_polinomial.ipynb)
- [`continuacao_interpolacao_calculo_numerico_2.ipynb`](./03_interpolacao/continuacao_interpolacao_calculo_numerico_2.ipynb)
- [`tarefa_interpolacao_erros.ipynb`](./03_interpolacao/tarefa_interpolacao_erros.ipynb)

### Etapa 4 - Integracao

- [`Integracao_Numerica_Aula_Calculo_Numerico.ipynb`](./04_integracao/Integracao_Numerica_Aula_Calculo_Numerico.ipynb)

### Etapa 5 - Atividades integradoras

- [`atividade1.ipynb`](./05_atividades/atividade1.ipynb)
- [`Atividade_2.ipynb`](./05_atividades/Atividade_2.ipynb)

## Base bibliografica

A sequencia didatica combina tres linhas de leitura:

- **Analise numerica aplicada:** Burden e Faires, *Numerical Analysis*, e Chapra e Canale,
  *Numerical Methods for Engineers*, apresentam fundamentos, algoritmos e analise de erro.
- **Metodos computacionais e implementacao:** Ruggiero e Lopes, *Calculo Numerico:
  Aspectos Teoricos e Computacionais*, articulam teoria e pratica em contexto brasileiro.
- **Reflexao historico-humanista:** Hardy, *A Mathematician's Apology*, e a biografia de
  Ramanujan podem ser estudadas para contrastar intuicao, demonstracao e a comunicacao
  da matemática.

O texto [`Literatura_Matematica.txt`](./recursos/Literatura_Matematica.txt) registra a perspectiva
interdisciplinar inspirada em *O Homem que viu o Infinito*. Consulte-o como elemento de
contextualizacao historica, nao como bibliografia tecnica exclusiva.

## Recursos de apoio

- [`python_cheat_sheet.txt`](./recursos/python_cheat_sheet.txt): sintaxe essencial de Python,
  NumPy, Pandas e Matplotlib.
- Nuvem: os notebooks possuem botoes para abrir no Google Colab.

## Uso

No Google Colab, abra o notebook desejado pela interface ou pelo link do proprio arquivo.
Localmente, instale as dependencias usuais:

```bash
pip install numpy matplotlib pandas jupyter
jupyter notebook
```

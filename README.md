# Classificação de Imagens com CNNs: Comparação de Arquiteturas no CIFAR-10

Este projeto de Deep Learning implementa e compara o desempenho de duas arquiteturas de Redes Neurais Convolucionais (CNNs) no desafio de classificação de imagens **CIFAR-10**.

O objetivo é demonstrar como a complexidade do modelo (adicionando camadas e técnicas como Dropout e Batch Normalization) impacta a acurácia e a perda de validação em um dataset colorido e complexo.

## O Dataset: CIFAR-10

O CIFAR-10 é um conjunto de dados de 60.000 imagens coloridas (32x32 pixels) em 10 classes, com 6.000 imagens por classe.

| Classe | Descrição |
| :--- | :--- |
| 0 | avião |
| 1 | automóvel |
| 2 | pássaro |
| 3 | gato |
| 4 | veado |
| 5 | cachorro |
| 6 | sapo |
| 7 | cavalo |
| 8 | navio |
| 9 | caminhão |

## Arquiteturas Implementadas

As duas arquiteturas foram treinadas por **20 épocas** (com base na análise gráfica) e foram comparadas para avaliar o custo-benefício da complexidade.

### Modelo 1: CNN Simples (Baseline)

Uma arquitetura enxuta que serve como ponto de partida.

-   **Estrutura:** 2x Bloco `(Conv2D -> MaxPooling2D)` seguido por `Flatten` e a camada `Dense` de saída.
-   **Propósito:** Estabelecer uma acurácia de base para a comparação.

### Modelo 2: CNN Otimizada (Profunda e Regularizada)

Uma arquitetura mais profunda, projetada para extrair características mais ricas e evitar o sobreajuste (overfitting).

-   **Estrutura:** 3x Bloco convolucional, com maior profundidade e a inclusão das seguintes técnicas:
    -   `BatchNormalization` (Para estabilizar o treinamento em redes profundas).
    -   `Dropout` (Para evitar overfitting nas camadas convolucionais e densas).
-   **Propósito:** Alcançar a máxima acurácia possível com uma arquitetura customizada.

## Resultados e Comparação

Os resultados mostram claramente a vantagem da arquitetura otimizada para lidar com a complexidade visual do CIFAR-10.

| Modelo | Acurácia de Pico (Validação) | Perda Final (Validação) |
| :--- | :--- | :--- |
| CNN Simples | **69.78%** | **0.9336** |
| CNN Otimizada | **79.08%** | **0.6185** |

### Análise Gráfica (Conclusão)

Abaixo estão os gráficos de Acurácia e Perda de Validação obtidos no treinamento.

<img width="2380" height="982" alt="image" src="https://github.com/user-attachments/assets/6dba4f21-41dd-420e-afa9-fcd526e77912" />


O **Modelo Otimizado** demonstrou maior potencial de aprendizado e melhor generalização, atingindo um desempenho superior e mais estável.

## Tecnologias

* Python 3.x
* TensorFlow / Keras
* NumPy
* Matplotlib

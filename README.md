# Trabalho-professora-Karla
Calculadora de Matrizes em C

Cadastra duas ou mais matrizes e executa adição, subtração, multiplicação e divisão matricial (A / B = A × B⁻¹), sempre da esquerda para a direita: M1 op M2 op M3 = (M1 op M2) op M3.

Compilar e executar
bash
gcc -Wall -Wextra -pedantic -std=c99 -o calc calculadora_matrizes.c -lm
./calc
Uso

Informe a quantidade de matrizes (2 a 10), depois linhas, colunas (1 a 10) e cada elemento (use ponto decimal). No menu, escolha a operação (1 a 4), exiba as matrizes (5), recadastre (6) ou encerre (0).

Regras
Operação	Condição
Adição e subtração	Mesmas dimensões
Multiplicação	Colunas da 1ª = linhas da 2ª, em cada etapa
Divisão	Divisor quadrado, inversível e compatível

A inversa usa Gauss-Jordan com pivotamento parcial. Quando a operação é impossível, o programa informa a etapa, as dimensões e o motivo (dimensões incompatíveis, divisor não quadrado, divisor singular ou overflow).

Estrutura

Funções agrupadas em camadas: memória (criarMatriz, liberarMatriz), entrada (lerInteiroFaixa, lerReal, lerMatriz), validação (mesmasDimensoes, multiplicacaoPossivel, ehQuadrada), operações (somarSubtrair, multiplicar, inverter, dividir, calcularSequencia) e apresentação (exibirMatriz, exibirMenu, exibirErro). As operações só retornam um status; a main() apenas coordena o fluxo.

Limitações

A detecção de matriz singular é numérica (tolerância 1e-10), e a exibição usa 4 casas decimais.

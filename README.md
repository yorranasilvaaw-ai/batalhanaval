#include <stdio.h>
#include <stdbool.h>

#define TAMANHO 10

// Função para inicializar o tabuleiro com água (0)
void inicializarTabuleiro(int tabuleiro[TAMANHO][TAMANHO]) {
    for (int i = 0; i < TAMANHO; i++) {
        for (int j = 0; j < TAMANHO; j++) {
            tabuleiro[i][j] = 0; // 0 representa água
        }
    }
}

// Função para verificar se uma posição está dentro do tabuleiro
bool posicaoValida(int linha, int coluna) {
    return (linha >= 0 && linha < TAMANHO && coluna >= 0 && coluna < TAMANHO);
}

// Função para verificar se há sobreposição de navios
bool podePosicionar(int tabuleiro[TAMANHO][TAMANHO], int linha, int coluna) {
    return (posicaoValida(linha, coluna) && tabuleiro[linha][coluna] == 0);
}

// Função para posicionar navio horizontal ou vertical
bool posicionarNavioReto(int tabuleiro[TAMANHO][TAMANHO], int linha, int coluna, int tamanho, bool horizontal) {
    // Verificar se todas as posições estão disponíveis
    for (int i = 0; i < tamanho; i++) {
        int novaLinha = horizontal ? linha : linha + i;
        int novaColuna = horizontal ? coluna + i : coluna;
        
        if (!podePosicionar(tabuleiro, novaLinha, novaColuna)) {
            return false;
        }
    }
    
    // Posicionar o navio
    for (int i = 0; i < tamanho; i++) {
        int novaLinha = horizontal ? linha : linha + i;
        int novaColuna = horizontal ? coluna + i : coluna;
        
        tabuleiro[novaLinha][novaColuna] = 3; // 3 representa navio
    }
    
    return true;
}

// Função para posicionar navio na diagonal
bool posicionarNavioDiagonal(int tabuleiro[TAMANHO][TAMANHO], int linha, int coluna, int tamanho, bool diagonalDescendente) {
    // Verificar se todas as posições estão disponíveis
    for (int i = 0; i < tamanho; i++) {
        int novaLinha = diagonalDescendente ? linha + i : linha - i;
        int novaColuna = coluna + i;
        
        if (!podePosicionar(tabuleiro, novaLinha, novaColuna)) {
            return false;
        }
    }
    
    // Posicionar o navio
    for (int i = 0; i < tamanho; i++) {
        int novaLinha = diagonalDescendente ? linha + i : linha - i;
        int novaColuna = coluna + i;
        
        tabuleiro[novaLinha][novaColuna] = 3; // 3 representa navio
    }
    
    return true;
}

// Função para exibir o tabuleiro
void exibirTabuleiro(int tabuleiro[TAMANHO][TAMANHO]) {
    printf("\n   ");
    for (int j = 0; j < TAMANHO; j++) {
        printf("%2d ", j);
    }
    printf("\n");
    
    for (int i = 0; i < TAMANHO; i++) {
        printf("%2d ", i);
        for (int j = 0; j < TAMANHO; j++) {
            if (tabuleiro[i][j] == 0) {
                printf(" O "); // Água
            } else {
                printf(" 3 "); // Navio
            }
        }
        printf("\n");
    }
    printf("\n");
}

int main() {
    int tabuleiro[TAMANHO][TAMANHO];
    
    // Inicializar tabuleiro

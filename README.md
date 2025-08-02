# super_trunfo.c
#include <stdio.h>

#define TOTAL_CARTAS 2

struct Carta {
    char estado;
    char codigo[5];
    char nomeCidade[50];
    int populacao;
    float area;
    float pib; // em bilhões de reais
    int pontosTuristicos;
};

int main() {
    struct Carta cartas[TOTAL_CARTAS] = {
        {
            'A',
            "A01",
            "São Paulo",
            12325000,
            1521.11,
            699.28,
            50
        },
        {
            'B',
            "B02",
            "Rio de Janeiro",
            6748000,
            1200.25,
            300.50,
            30
        }
    };

    printf("\n=== Cartas Cadastradas ===\n");
    for (int i = 0; i < TOTAL_CARTAS; i++) {
        printf("\nCarta %d:\n", i + 1);
        printf("Estado: %c\n", cartas[i].estado);
        printf("Código: %s\n", cartas[i].codigo);
        printf("Nome da Cidade: %s\n", cartas[i].nomeCidade);
        printf("População: %d\n", cartas[i].populacao);
        printf("Área: %.2f km²\n", cartas[i].area);
        printf("PIB: %.2f bilhões de reais\n", cartas[i].pib);
        printf("Número de Pontos Turísticos: %d\n", cartas[i].pontosTuristicos);
    }

    return 0;
}

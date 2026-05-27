#include <stdio.h>
#include <stdlib.h>

/*funções auxiliares */

typedef struct No {
    int valor;
    struct No *prox;
} No;

/* ---------- Funções auxiliares da lista simples ---------- */

void exibirLista(No *head) {
    No *temp = head;

    if (head == NULL) {
        printf("Lista vazia.\n");
        return;
    }

    while (temp != NULL) {
        printf("%d -> ", temp->valor);
        temp = temp->prox;
    }

    printf("NULL\n");
}

void liberarLista(No *head) {
    No *temp;

    while (head != NULL) {
        temp = head;
        head = head->prox;
        free(temp);
    }
}
/* EX1  */

void inserirPosicao(No **head, int valor, int posicao) {
    if (posicao < 0) {
        printf("Erro: posição inválida!\n");
        return;
    }

    No *novo = malloc(sizeof(No));

    if (novo == NULL) {
        printf("Erro de memória!\n");
        return;
    }

    novo->valor = valor;
    novo->prox = NULL;

    if (posicao == 0) {
        novo->prox = *head;
        *head = novo;
        return;
    }

    No *temp = *head;
    int i = 0;

    while (temp != NULL && i < posicao - 1) {
        temp = temp->prox;
        i++;
    }

    if (temp == NULL) {
        printf("Erro: posição inválida!\n");
        free(novo);
        return;
    }

    novo->prox = temp->prox;
    temp->prox = novo;
}

/*EX2 */

int buscarValor(No *head, int valor) {
    int posicao = 0;
    No *atual = head;

    while (atual != NULL) {
        if (atual->valor == valor) {
            return posicao;
        }

        atual = atual->prox;
        posicao++;
    }

    return -1;
}

/* EX3 */

void inverterLista(No **head) {
    No *anterior = NULL;
    No *atual = *head;
    No *proximo = NULL;

    while (atual != NULL) {
        proximo = atual->prox;
        atual->prox = anterior;
        anterior = atual;
        atual = proximo;
    }

    *head = anterior;
}

/* EX4  */

void dividirLista(No *head, No **lista1, No **lista2) {
    if (head == NULL) {
        *lista1 = NULL;
        *lista2 = NULL;
        return;
    }

    No *lento = head;
    No *rapido = head->prox;

    while (rapido != NULL) {
        rapido = rapido->prox;

        if (rapido != NULL) {
            lento = lento->prox;
            rapido = rapido->prox;
        }
    }

    *lista1 = head;
    *lista2 = lento->prox;
    lento->prox = NULL;
}
/* EX5  */

typedef struct NoMusica {
    char musica[100];
    struct NoMusica *prox;
    struct NoMusica *ant;
} NoMusica;

void copiarTexto(char *destino, char *origem) {
    int i = 0;

    while (origem[i] != '\0' && i < 99) {
        destino[i] = origem[i];
        i++;
    }

    destino[i] = '\0';
}

void adicionarMusica(NoMusica **head, char *nome) {
    NoMusica *novo = malloc(sizeof(NoMusica));

    if (novo == NULL) {
        printf("Erro de memória!\n");
        return;
    }

    copiarTexto(novo->musica, nome);

    if (*head == NULL) {
        novo->prox = novo;
        novo->ant = novo;
        *head = novo;
        return;
    }

    NoMusica *ultimo = (*head)->ant;

    novo->prox = *head;
    novo->ant = ultimo;

    ultimo->prox = novo;
    (*head)->ant = novo;
}

void proximaMusica(NoMusica **atual) {
    if (*atual == NULL) {
        printf("Playlist vazia.\n");
        return;
    }

    *atual = (*atual)->prox;
    printf("Música atual: %s\n", (*atual)->musica);
}

void musicaAnterior(NoMusica **atual) {
    if (*atual == NULL) {
        printf("Playlist vazia.\n");
        return;
    }

    *atual = (*atual)->ant;
    printf("Música atual: %s\n", (*atual)->musica);
}

void exibirPlaylist(NoMusica *head) {
    if (head == NULL) {
        printf("Playlist vazia.\n");
        return;
    }

    NoMusica *temp = head;

    printf("Playlist: ");

    do {
        printf("[%s] <-> ", temp->musica);
        temp = temp->prox;
    } while (temp != head);

    printf("(volta ao início)\n");
}

int totalMusicas(NoMusica *head) {
    if (head == NULL) {
        return 0;
    }

    int total = 0;
    NoMusica *temp = head;

    do {
        total++;
        temp = temp->prox;
    } while (temp != head);

    return total;
}

void tocarTodas(NoMusica *head) {
    if (head == NULL) {
        printf("Playlist vazia.\n");
        return;
    }

    NoMusica *temp = head;

    printf("Tocando todas as músicas:\n");

    do {
        printf("Tocando: %s\n", temp->musica);
        temp = temp->prox;
    } while (temp != head);
}

void liberarPlaylist(NoMusica **head) {
    if (*head == NULL) {
        return;
    }

    NoMusica *atual = (*head)->prox;
    NoMusica *temp;

    while (atual != *head) {
        temp = atual;
        atual = atual->prox;
        free(temp);
    }

    free(*head);
    *head = NULL;
}


void menuPlaylist(NoMusica **playlist, NoMusica **atual) {
    int opcao;
    char nome[100];

    do {
        printf("\n===== MENU PLAYLIST =====\n");
        printf("1 - Adicionar música\n");
        printf("2 - Exibir playlist\n");
        printf("3 - Próxima música\n");
        printf("4 - Música anterior\n");
        printf("5 - Total de músicas\n");
        printf("6 - Tocar todas uma vez\n");
        printf("0 - Voltar\n");
        printf("Escolha: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                printf("Digite o nome da música: ");
                scanf(" %99[^\n]", nome);

                adicionarMusica(playlist, nome);

                if (*atual == NULL) {
                    *atual = *playlist;
                }

                printf("Música adicionada com sucesso.\n");
                break;

            case 2:
                exibirPlaylist(*playlist);
                break;

            case 3:
                proximaMusica(atual);
                break;

            case 4:
                musicaAnterior(atual);
                break;

            case 5:
                printf("Total de músicas: %d\n", totalMusicas(*playlist));
                break;

            case 6:
                tocarTodas(*playlist);
                break;

            case 0:
                printf("Voltando ao menu principal...\n");
                break;

            default:
                printf("Opção inválida.\n");
        }

    } while (opcao != 0);
}
/* MAIN */
int main() {
    No *lista = NULL;
    No *lista2 = NULL;

    NoMusica *playlist = NULL;
    NoMusica *atual = NULL;

    int opcao;
    int valor;
    int posicao;
    int resultado;

    do {
        printf("\n===== TRABALHO ESTRUTURA DE DADOS 2BI ADSIS3S =====\n");
        printf("1 - Exercício 1: Inserir valor em posição específica\n");
        printf("2 - Exercício 2: Buscar valor\n");
        printf("3 - Exercício 3: Inverter lista\n");
        printf("4 - Exercício 4: Dividir lista em duas\n");
        printf("5 - Exercício 5: Playlist circular duplamente encadeada\n");
        printf("6 - Exibir lista principal\n");
        printf("7 - Exibir segunda lista dividida\n");
        printf("0 - Sair\n");
        printf("Escolha: ");
        scanf("%d", &opcao);

        switch (opcao) {
            case 1:
                printf("Digite o valor: ");
                scanf("%d", &valor);

                printf("Digite a posição: ");
                scanf("%d", &posicao);

                inserirPosicao(&lista, valor, posicao);

                printf("Lista atual:\n");
                exibirLista(lista);
                break;

            case 2:
                printf("Digite o valor que deseja buscar: ");
                scanf("%d", &valor);

                resultado = buscarValor(lista, valor);

                if (resultado == -1) {
                    printf("Valor não encontrado.\n");
                } else {
                    printf("Valor encontrado na posição: %d\n", resultado);
                }
                break;

            case 3:
                inverterLista(&lista);

                printf("Lista invertida:\n");
                exibirLista(lista);
                break;

            case 4:
                if (lista2 != NULL) {
                    liberarLista(lista2);
                    lista2 = NULL;
                }

                dividirLista(lista, &lista, &lista2);

                printf("Primeira lista:\n");
                exibirLista(lista);

                printf("Segunda lista:\n");
                exibirLista(lista2);
                break;

            case 5:
                menuPlaylist(&playlist, &atual);
                break;

            case 6:
                printf("Lista principal:\n");
                exibirLista(lista);
                break;

            case 7:
                printf("Segunda lista dividida:\n");
                exibirLista(lista2);
                break;

            case 0:
                printf("Encerrando programa...\n");
                break;

            default:
                printf("Opção inválida.\n");
        }

    } while (opcao != 0);

    liberarLista(lista);
    liberarLista(lista2);
    liberarPlaylist(&playlist);

    return 0;
}

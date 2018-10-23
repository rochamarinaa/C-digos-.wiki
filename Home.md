#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <ctype.h>
#include <string.h>
#include <windows.h>

void tabuleiro(char casas[3][3]) { //Declaracao de funcao e matriz para impressao do tabuleiro
	printf("\t\t\t  %c | %c | %c\n", casas[0][0], casas[0][1], casas[0][2]); // Toda vez que a funcao for chamada já vem com a matriz carregada; mostrar os valores "X,O ou espaço"
	printf("\t\t\t --- --- ---\n");
	printf("\t\t\t  %c | %c | %c\n", casas[1][0], casas[1][1], casas[1][2]);
	printf("\t\t\t --- --- ---\n");
	printf("\t\t\t  %c | %c | %c\n", casas[2][0], casas[2][1], casas[2][2]);

}

int verificaTabuleiro(char casas[3][3]) { // funcao para verificar quem ou se alguem ganhou
	int ganhou = 0; // retornar zero ninguem ganhou

	if ((casas[0][0] == 'X' && casas[0][1] == 'X' && casas[0][2] == 'X') || // Teste de todas as maneiras possiveis de usuario x ganhar
		(casas[1][0] == 'X' && casas[1][1] == 'X' && casas[1][2] == 'X') ||
		(casas[2][0] == 'X' && casas[2][1] == 'X' && casas[2][2] == 'X') ||
		(casas[0][0] == 'X' && casas[1][0] == 'X' && casas[2][0] == 'X') ||
		(casas[0][1] == 'X' && casas[1][1] == 'X' && casas[2][1] == 'X') ||
		(casas[0][2] == 'X' && casas[1][2] == 'X' && casas[2][2] == 'X') ||
		(casas[0][0] == 'X' && casas[1][1] == 'X' && casas[2][2] == 'X') ||
		(casas[0][2] == 'X' && casas[1][1] == 'X' && casas[2][0] == 'X'))
	{
		ganhou = 1;// retornar 1 alguem ganhou
	}
	else if ((casas[0][0] == 'O' && casas[0][1] == 'O' && casas[0][2] == 'O') || //Teste de todas as maneiras possiveis de usuario O ganhar
		(casas[1][0] == 'O' && casas[1][1] == 'O' && casas[1][2] == 'O') ||
		(casas[2][0] == 'O' && casas[2][1] == 'O' && casas[2][2] == 'O') ||
		(casas[0][0] == 'O' && casas[1][0] == 'O' && casas[2][0] == 'O') ||
		(casas[0][1] == 'O' && casas[1][1] == 'O' && casas[2][1] == 'O') ||
		(casas[0][2] == 'O' && casas[1][2] == 'O' && casas[2][2] == 'O') ||
		(casas[0][0] == 'O' && casas[1][1] == 'O' && casas[2][2] == 'O') ||
		(casas[0][2] == 'O' && casas[1][1] == 'O' && casas[2][0] == 'O'))
	{
		ganhou = 1; // retornar 1 alguem ganhou
	}
	return ganhou;
}

int mudaJogador(int j) { // funcao para mudar o jogador ( ex "x" para "O")
	if (j == 1) { // j é o valor que representa o jogador
		return 2; // muda para o proximo jogador
	}
	else {
		return 1; // muda para o proximo jogador
	}
}

int entradaTeclado() { // funcao para tratamento de quebra no codigo
	int r = -1; // nao faz nada,pois nao atendeu as condicoes (main)
	char aux[25]; // Declaraçao de vetor

	scanf_s("%s", aux, 25); // usuario digita
	if (strlen(aux) == 1) { // tamanho do tanto de caractere que quero
		if (isdigit(aux[0])) { // Teste se é um numero
			r = aux[0] - '0'; // armazena o numero , converte o caractere em uma variavel inteiro
		}
		else if (isalpha(aux[0])) { // Teste se é uma letra
			if (aux[0] == 's') { // Teste do sim para  jogar novamente
				r = 1; // jogar novamente (main)
			}
			else if (aux[0] == 'n') { // Teste do sim para  jogar novament
				r = 0; // n jogar novamente (main)
			}
		}
	}

	return r; // retorna a opção ou intervalo entre 1 e 3
}

int main() // funcao principal
{

	int novoJogo = 1;
	srand(time(NULL)); // rand

	while (novoJogo != 0) { // Enquanto tiver jogando continua executando

		char casas[3][3] = //Declaracao do tabuleiro vazia
		{
			{ ' ', ' ', ' ' },
		{ ' ', ' ', ' ' },
		{ ' ', ' ', ' ' },
		};

		int i = 0, x, y, jogador = 1;

		do { // delimitar o tanto de jogadas (9)

			system("cls"); //limpa tela
			printf("\n\n\n\t\t\tJogo da Velha\n\n"); //impressao do nome jogo da velha
			tabuleiro(casas); // chamando a funcao para mostrar o  tabuleiro
			printf("\n\n\t\t\tUsuario 0%d\n\n", jogador); // mostrar na tela a vez do jogador

			if (jogador == 1) { // teste do jogador usuario
				//vez do usuario
				printf("\t\t\tDigite linha: "); // imprime na tela
				x = entradaTeclado(); // Chama a funcao e retorna valor para linha
				printf("\t\t\tDigite coluna: "); // imprime na tela
				y = entradaTeclado(); // Chama a funcao e retorna valor para coluna
			}
			else {
				//vez da máquina
				do {
					x = rand() % 3 + 1; //numero aleatório com rand() no intervalo [1,3]
					y = rand() % 3 + 1; // gera um numero no intervalo de 0 a 2 +1
					if (casas[x - 1][y - 1] == ' ') { //verifica se posição no tabuleiro está vazia (-1 referente as posicoes da  matriz)
						break; // comando de parada
					}
				} while (1); // repita até achar uma posição vazia

				printf("\t\t\tDigite linha: "); // Imprime na tela

				Sleep(1000); // espere um segundo
				printf("%d", x); // imprime o numero referente a linha
				printf("\n\t\t\tDigite coluna: ");

				Sleep(1000); // espere um segundo
				printf("%d", y); // imprime o numero referente a coluna

				Sleep(1000); // espere um segundo
			}
			printf("\n\n");

			if ((x > 0 && x < 4) && (y > 0 && y < 4)) { // intervalo de 1 a 3
				if (casas[x - 1][y - 1] != ' ') // testa na real posicao da matriz
				{
					//caso posicao já oculpada, continua mesmo jogador
					continue; // palavra chave e voltando para o inicio do laço
				}

				if (jogador == 1) { // teste para armazenar o X
					casas[x - 1][y - 1] = 'X'; // coloca no tabuleiro o valor X
				}
				else if (jogador == 2) { // teste para armazenar a O
					casas[x - 1][y - 1] = 'O';   // coloca no tabuleiro o valor O
				}

				if (verificaTabuleiro(casas) == 1) { // verificar se alguem ganhou
					system("cls");
					printf("\n\n\n\t\t\tJogo da Velha\n\n");
					tabuleiro(casas);
					printf("\n\n\t\t\tJogador 0%d Venceu!\n", jogador); // imprimi quem venceu
					break; // comando de parada
				}

				jogador = mudaJogador(jogador); //troca os jogadores
				i++; // Incrementa o numero de jogadas
			}

			if (i == 9) { // Teste do total de jogadas
				printf("\n\t\t\tJogo Ficou Empatado\n"); // imprime
			}
		} while (i < 9); // Enquanto o contador menor que 9 jogadas

		do {
			printf("\n\n\t\t\tJogar Novamente [s/n]: ");
			novoJogo = entradaTeclado(); // Pede o usuario para digitar
			if (novoJogo == 1 || novoJogo == 0) //finaliza o laço porque atendeu aos casos
				break; // comando de parada
		} while (1); //pedindo entrada até digitar o caractere certo
		system("cls"); // limpa tela
	}

	system("pause");

	return 0;
}

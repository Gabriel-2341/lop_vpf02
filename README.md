# VPF02
##  ATENÇÃO!
Quando executar o programa, abra em full screen.
## Explicação do Código
Primeiro, defini a estrutura que utilizarei, com o objetivo de facilitar e diminuir o tamanho do código:
```c
struct inventario{
	char nome[50], loc[50];
	int quant;
	float prec;
};
```
Depois, fiz o código abrir o arquivo .csv e fiz o código ler o que tinha dentro e fiz o código fechar o arquivo:
```c
FILE *arquivo = fopen("inventario.csv", "r");
	if (arquivo == NULL){
		printf("Pô, cara, paiou o arquivo ae");
	}
	char cabecalho[200];
    fgets(cabecalho, sizeof(cabecalho), arquivo);
    for (int i = 0; i < 5; i++){
		fscanf(arquivo, "%[^\t]\t", prod[i].nome);
		fscanf(arquivo, "%d\t", &prod[i].quant);
		fscanf(arquivo, "%[^\t]\t", prod[i].loc);
		fscanf(arquivo, "%f\n", &prod[i].prec);
	}
	fclose(arquivo);
```
Então, mostrei na tela a tabela com as informações:
```c
printf("|%-50s|%s|%-50s|%s|\n", n, q, l, p);
	printf("---------------------------------------------------------------------------------------------------------------------------------\n");
	for (int i = 0; i < 5; i++){
		total[i] = prod[i].quant * prod[i].prec;
		som = som + total[i];
		printf("|%-50s|%-10d|%-48s|R$%-14.2f|\n", prod[i].nome, prod[i].quant, prod[i].loc, total[i]);
	printf("---------------------------------------------------------------------------------------------------------------------------------\n");
	}
	printf("|%110s|R$%-14.2f|", t, som);
```
FIM!

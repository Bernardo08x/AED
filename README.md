#include <stdio.h>
#include <string.h>
#define MAX 50

    


    
struct participante{
    float busto;
    float cintura;
    float quadril;
    float altura;
    float braco;
    float pescoco;
    char nome[50];
};
    struct participante pessoas[MAX];
    int total_pessoas = 0;
    
    void cadastrar_com_medidas(){
    if (total_pessoas < MAX){
    
    printf("\n --- CADASTRO DA PESSOA E MEDIDAS ---\n");
    
 printf("Digite o nome: ");
scanf("%s", pessoas[total_pessoas].nome);
    
    printf("\nDigite o tamanho do busto / peitoral (cm): ");
    scanf("%f", &pessoas[total_pessoas].busto);
    
    printf("\nDigite o tamanho da cintura  (cm): ");
    scanf("%f", &pessoas[total_pessoas].cintura);
    
    printf("\nDigite o tamanho do quadril (cm): ");
    scanf("%f", &pessoas[total_pessoas].quadril);
    
    printf("\nDigite sua Altura total (cm):  ");
    scanf("%f", &pessoas[total_pessoas].altura);

    printf("\nDigite o tamanho do braco (cm): ");
    scanf("%f", &pessoas[total_pessoas].braco);

    printf("\nDigite o tamanho do pescoco (cm): ");
    scanf("%f", &pessoas[total_pessoas].pescoco);

    total_pessoas++;
    printf("\nDados e medidas salvo com sucesso!\n");
    
        
    }else{
        printf("Limite de pessoas atingidas!\n");
    }
}

 void listar_medidas(){
     printf("\n --- TABELA DE MEDIDAS CADASTRADAS. ---\n");
     if (total_pessoas == 0){
         printf("Nenhum dado encontrado\n");
     } else{
         for(int i = 0; i < total_pessoas; i++){
             printf("\nAluno: %s", pessoas[i].nome);
             printf("\n > Busto: %.2f | Cintura: %.2f | Quadril: %.2f | Altura: %.2f\n",
                pessoas[i].busto, pessoas[i].cintura, pessoas[i].quadril, pessoas[i].altura); 
            printf("------------------------------------");
         }
     }
 }
 void guia_primeiro_passos(){
     int passo;
     printf("\n --- GUIA PARA INICIANTES NA COSTURA ---\n");
     printf("1. Materias basicos\n");
     printf("2. Como passar a linha na agulha\n");
     printf("3. Dicas sobre tecidos\n");
     printf("4. Dicas para testes\n");
     scanf("%d", &passo);
     
     switch(passo){
         case 1: 
         printf("\n [DICA] Voce vai precisar de: Fita metrica, tesoura de tecido, tesoura de arremate, alfinetes, agulhas, linhas de costura, \n");
         break;
         
         case 2: 
         printf("\n [DICA] Corte a ponta da linha em diagonal, molhe as pontas para nao criar fiapos, ambiente bem iluminado e se sentir dificuldade use um passador de algulha. \n");
         break;
         
         case 3:
         printf("\n[DICA] Comece com tecidos de algodao (tricoline), eles nao escorregam tanto, chambray ele e parecido com o jeans sendo mais leve e mecio para costurar\n");
         break;

         case 4:
         printf("\n[DICA] Antes de fazer a costura final, teste antes em alguns retalhos ou ate mesmo em folhas de papel mas sem linha, so tentando costurar reto e fazer as curvas para evitar danos na costura original. \n");
         break;
         
         default:
         printf("\nOpcao invalida no guia.\n");
     }
 }
   int main(){
       int opcao = -1;
       while (opcao!= 0){
           printf("\n --- SITEMA DE APOIO A COSTURA ---\n");
           printf("1 - Cadastrar Pessoas e medidas\n");
           printf("2 - Listar as medidas das pessoas\n ");
           printf("3 - Guia de primieros passos\n"); 
           printf("0 - SAIR\n");
           printf("Escolha uma opcao: ");
           scanf("%d", &opcao);
           
           switch (opcao){
               case 1: 
                    cadastrar_com_medidas();
                    break;
                    
               case 2:
                    listar_medidas();
                    break;
                    
                case 3:
                guia_primeiro_passos();
                break;
                
                case 0: 
                printf("Encerrando o programa...\n");
                break;
                default: 
                printf("Opcao inexistente!\n");
                    
           
       
        
         
         
         
         
         
         
         
         
         
         
     }
 }
 
   
    
    return 0;
}

‎

Exercícios Propostos - revisão 01



01) CALCULO DE IMC 



int main(){

   double peso, altura, imc;



   cout << "Digite o peso: ";
   cin >> peso;
   cout << "Digite a altura: ";

  cin >> altura;



   imc = peso / (altura, 2);



  if (imc < 20)

      cout << "Abaixo do peso";

   else if (imc >= 20 \&\& imc < 25)

      cout << "Peso ideal";

   else

      cout << "Acima do peso";



   return 0;

}





02) CATEGORIA DE NADADOR 





{

  int idade;

  cout << "Digite a idade: ";

   cin >> idade;



 if (idade >= 5 \&\& idade <= 7)

       cout << "Infantil A";

 else if (idade <= 10)

      cout << "Infantil B";
   else if (idade <= 13)

       cout << "Juvenil A";
  else if (idade <= 17)

       cout << "Juvenil B";

   else

       cout << "Senior";



   return 0;

}





03) SALARIO A RECEBER 





\#include <iostream>



using namespace std;



int main(){

   double horas, salarioMin, valorHora, bruto, imposto, liquido;


   cout << "Horas trabalhadas: ";

  cin >> horas;

  cout << "Salario minimo: ";

   cin >> salarioMin;



 valorHora = salarioMin / 2;

   bruto = horas \* valorHora;
   imposto = bruto \* 0.03;
   liquido = bruto - imposto;



 cout << "Salario a receber: " << liquido;



   return 0;

}





04)REAJUSTE SALARIAL 



{

  double salario, novo;


  cout << "Digite o salario: ";

   cin >> salario;



  if (salario < 1000)

     novo = salario \* 1.15;

  else if (salario <= 1500)

     novo = salario \* 1.10;

  else

      novo = salario \* 1.05;



 cout << "Novo salario: " << novo;



   return 0;

}





05\) CONDIÇÕES DE PAGAMENTO 



{

  double preco;

   int codigo;



   cout << "Preco etiqueta: ";

   cin >> preco;

   cout << "Codigo pagamento: ";
   cin >> codigo;



   switch(codigo) {

       case 1: cout << "Total: " << preco \* 0.9; break;

       case 2: cout << "Total: " << preco \* 0.95; break;
       case 3: cout << "Total: " << preco; break;
       case 4: cout << "Total: " << preco \* 1.10; break;
       default: cout << "Codigo invalido";

   }



   return 0;

}



06) QUADRADO DE 1 A 20



\#include <iostream>



using namespace std;



   int main()  {

  for(int i=1; i<=20; i++)

       cout << i << " = " << i\*i << endl;



   return 0;

}





07) MÚLTIPLOS DE 5 ATÉ 500



\#include <iostream>



using namespace std;



   int main()  {

   for(int i=5; i<=500; i+=5)

       cout << i << endl;



   return 0;

}





08) ELEIÇÕES 



{

   int voto, c1=0, c2=0, nulo=0, branco=0, total=0;


   do {

       cout << "Digite voto (1,2,3,4 ou 0 para sair): ";

      cin >> voto;



      if(voto == 1){ c1++; total++; }

       else if(voto == 2){ c2++; total++; }

       else if(voto == 3){ nulo++; total++; }

      else if(voto == 4){ branco++; total++; }



   } while(voto != 0);



   cout << "Candidato 1: " << (c1\*100.0/total) << "%\\n";
   cout << "Candidato 2: " << (c2\*100.0/total) << "%\\n";
  cout << "Nulos: " << (nulo\*100.0/total) << "%\\n";

   cout << "Brancos: " << (branco\*100.0/total) << "%\\n";



   return 0;

}



09) ALUNO MAIS ALTO E MAIS BAIXO 



{

   int num, numMaior, numMenor;

   double alt, maior=0, menor=999;



   for(int i=0; i<10; i++){

      cin >> num >> alt;



      if(alt > maior){

           maior = alt;

           numMaior = num;

       }



       if(alt < menor){

          menor = alt;

          numMenor = num;

      }
   }





10) PESQUISA DE CINEMA 



{

   int idade, op;

   int total=0;

   int soma=0, otimo=0, bom=0, regular=0;



   do {

       cout << "Digite a idade (negativa para sair): ";

       cin >> idade;



       if(idade >= 0){

          cout << "Opiniao (1=Otimo, 2=Bom, 3=Regular): ";

           cin >> op;



         total++;

           soma += idade;



          if(op == 1) otimo++;

           else if(op == 2) bom++;

           else if(op == 3) regular++;

       }



&nbsp;   } while(idade >= 0);



   if(total > 0){

      cout << "\\nTotal de pessoas: " << total << endl;

      cout << "Media de idade: " << (double)soma/total << endl;

      cout << "Otimo: " << (otimo\*100.0/total) << "%\\n";

      cout << "Bom: " << (bom\*100.0/total) << "%\\n";

      cout << "Regular: " << (regular\*100.0/total) << "%\\n";

   }



   return 0;

}



11) PAR OU ÍMPAR 



\#include <iostream>



using namespace std;



   int main()  {

   int num;

   cout << "Digite um numero: ";

   cin >> num;



   if(num % 2 == 0)

       cout << "Par";

   else

      cout << "Impar";



   return 0;

}







12) MAIOR ENTRE TRÊS NUMEROS 



\#include <iostream>



using namespace std;



   int main() {

   int n1, n2, n3, maior;



   cout << "Digite tres numeros distintos: ";

   cin >> n1 >> n2 >> n3;



   maior = n1;  // assume que o primeiro é o maior




   if(n2 > maior)


       maior = n2;




   if(n3 > maior)


      maior = n3;




  cout << "O maior numero e: " << maior;




   return 0;

}



13) SITUAÇÃO DO ALUNO 



\#include <iostream>



using namespace std;




   int main(){


   double nota;


   cout << "Digite a nota: ";


   cin >> nota;




   if(nota >= 6)


       cout << "Aprovado";


  else if(nota >= 5)


       cout << "Recuperacao";


   else if (nota >= 4  )


       cout << "Reprovado";




   return 0;

}



14) MENU COM SWITCH 



\#include <iostream>



using namespace std;




   int main(){


   int op;




   do {


       cout << "\\n1 - Ola\\n"

       cout << "3 - Sair\n";   

       cout << "2 - Seu nome\\n";



       cout << "Escolha: ";

       cin >> op;



      switch(op) {

           case 1: cout << "Ola!\\n"; break;

           case 2: cout << "Lucas\\n"; break;

           case 3: cout << "Saindo...\\n"; break;

           default: cout << "Opcao invalida\\n";

       }



   } while(op != 3);



   return 0;

}





15) NÚMEROS DE 1 A 100 


{

   for(int i=1; i<=100; i++)

       cout << i << endl;



   return 0;

}



16) SOMA ENQUANTO POSITIVO 



{

   int num;

   int soma = 0;



   cout << "Digite numeros positivos (negativo para sair): ";

   cin >> num;


   while(num >= 0) {

     soma += num;

       cin >> num;

   }



   cout << "Soma: " << soma;



   return 0;

}



17) NÚMEROS ENTRE 1 E 10



{

   int num;



  do {

           cout << "Digite um numero entre 1 e 10: "
       cin >> num;

   } while(num < 1 || num > 10);



   cout << "Numero valido!";



   return 0;

}



18) TABUADA 



      {

   int num;

   cout << "Digite um numero: ";

   cin >> num;



   for(int i=1; i<=10; i++)

       cout << num << " x " << i << " = " << num\*i << endl;



   return 0;

}





19) MEDIA DA TURMA 



{

   double nota, soma = 0;

   int total = 0;



   cout << "Digite notas (negativa para sair): ";

   cin >> nota;



   while(nota >= 0) {

       soma += nota;

       total++;
       cin >> nota;
   }



     if(total > 0)
      cout << "Media: " << soma/total;



   return 0;

}



20) CONTAGEM REGRESSIVA



{

   int num;

   cout << "Digite um numero positivo: ";
   cin >> num;



   while(num >= 0) {

       cout << num << endl;

       num--;

   }


   return 0;

}


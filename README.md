# Atividade-4-imposto-de-10-


import java.util.Scanner;

public class Main
{
    public static void main(String[] args) {
        Scanner governo = new Scanner(System.in);

        System.out.print("Digite o valor do produto ");
        double valor = governo.nextDouble();

        double imposto = valor * 0.10;
        double total = valor + imposto;

        System.out.println("imosto (10%): R$" + imposto);
        System.out.println("valor total com o imposto: R$: " + total);
    }
}

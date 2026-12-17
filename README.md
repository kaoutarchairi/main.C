# main.C
A simple C program that calculates the Total Price Including Tax (TTC) based on the net price and the VAT (TVA) percentage entered by the user , It uses a mathematical formula to calculate and display the final price with two decimal places.


#include <stdio.h>

int main()
{
    int prix_net,TVA;
    double prix_TTC;
    printf("Enter le prix net: ");
    scanf("%d", &prix_net);
    printf("Entrer la TVA en : ");
    scanf("%d", &TVA); 
    prix_TTC = prix_net * (1 + TVA / 100.0) ;
    printf("Prix_TTC = %.2f\n", prix_TTC);
    return 0;
}

#include <stdio.h>

int main() {
    char customerName[30];
    float litres, rate, Total;

    printf("Enter the Customer Name: ");
    scanf("%s", customerName);

    printf("Enter the quantity of Milk (in litres): ");
    scanf("%f", &litres);

    printf("Enter the Rate per litre: ");
    scanf("%f", &rate);

    Total = litres * rate;

    printf("------------------------\n");
    printf("------ Milk Bill -------\n");
    printf("Customer Name : %s\n", customerName);
    printf("Quantity      : %.2f\n", litres);
    printf("Rate          : %.2f\n", rate);
    printf("------------------------\n");
    printf("Total Amount  : %.2f\n", Total);

    return 0;
}

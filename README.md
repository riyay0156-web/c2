#include <stdio.h>

int main() {
    int year;

    printf("Enter a year: ");
    scanf("%d", &year);

    if ((year % 400 == 0) || (year % 4 == 0 && year % 100 != 0))
        printf("%d is a Leap Year", year);
    else
        printf("%d is not a Leap Year", year);

    return 0;
}# c2
#include <stdio.h>

int main() {
    float income, tax = 0;

    printf("Enter annual income: ");
    scanf("%f", &income);

    if (income <= 250000) {
        tax = 0;
    }
    else if (income <= 500000) {
        tax = (income - 250000) * 0.05;
    }
    else if (income <= 1000000) {
        tax = (250000 * 0.05) +
              (income - 500000) * 0.20;
    }
    else {
        tax = (250000 * 0.05) +
              (500000 * 0.20) +
              (income - 1000000) * 0.30;
    }

    printf("Income Tax = %.2f\n", tax);

    return 0;
}

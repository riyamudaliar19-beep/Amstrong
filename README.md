# Amstrong
#include <stdio.h>

int main() {
    int num, originalNum, digit, sum = 0;

    printf("Enter a 3-digit number: ");
    scanf("%d", &num);

    originalNum = num;

    while (num != 0) {
        digit = num % 10;          // extract last digit
        sum += digit * digit * digit;
        num = num / 10;            // remove last digit
    }

    if (sum == originalNum)
        printf("%d is an Armstrong number.\n", originalNum);
    else
        printf("%d is not an Armstrong number.\n", originalNum);

    return 0;
}
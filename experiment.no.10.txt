#include <stdio.h>

struct Product {
    int id;
    char name[30];
    int quantity;
    float price;
};

int main() {
    struct Product p[50];
    int choice, n = 0, i, search, found;

    while (1) {
        printf("\n--- INVENTORY MANAGEMENT SYSTEM ---\n");
        printf("1. Add Product\n");
        printf("2. Display Products\n");
        printf("3. Search Product\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {

        case 1:
            printf("Enter Product ID: ");
            scanf("%d", &p[n].id);

            printf("Enter Product Name: ");
            scanf("%29s", p[n].name);

            printf("Enter Quantity: ");
            scanf("%d", &p[n].quantity);

            printf("Enter Price: ");
            scanf("%f", &p[n].price);

            n++;
            printf("Product added successfully!\n");
            break;

        case 2:
            printf("\nID\tName\tQuantity\tPrice\n");

            for (i = 0; i < n; i++) {
                printf("%d\t%s\t%d\t\t%.2f\n",
                p[i].id, p[i].name,
                p[i].quantity, p[i].price);
            }
            break;

        case 3:
            printf("Enter Product ID to search: ");
            scanf("%d", &search);

            found = 0;

            for (i = 0; i < n; i++) {
                if (p[i].id == search) {
                    printf("Product Found!\n");
                    printf("Name: %s\n", p[i].name);
                    printf("Quantity: %d\n", p[i].quantity);
                    printf("Price: %.2f\n", p[i].price);
                    found = 1;
                    break;
                }
            }

            if (found == 0)
                printf("Product not found!\n");

            break;

        case 4:
            printf("Exiting the program...\n");
            return 0;

        default:
            printf("Invalid choice!\n");
        }
    }

    return 0;
}


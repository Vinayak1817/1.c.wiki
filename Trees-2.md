#include <stdio.h>
#include <stdlib.h>

struct Node {
    char data;
    struct Node* left;
    struct Node* right;
};

struct Node* createNode(char data) {
    struct Node* newNode = (struct Node*)malloc(sizeof(struct Node));
    newNode->data = data;
    newNode->left = newNode->right = NULL;
    return newNode;
}

int isOperator(char c) {
    if (c == '+' || c == '-' || c == '*' || c == '/')
        return 1;
    return 0;
}

int evaluateExpression(struct Node* root) {
    if (root == NULL)
        return 0;
    if (root->left == NULL && root->right == NULL)
        return root->data - '0';

    int leftValue = evaluateExpression(root->left);
    int rightValue = evaluateExpression(root->right);

    switch (root->data) {
        case '+':
            return leftValue + rightValue;
        case '-':
            return leftValue - rightValue;
        case '*':
            return leftValue * rightValue;
        case '/':
            return leftValue / rightValue;
    }
    return 0;
}

int main() {
    struct Node* root = createNode('+');
    root->left = createNode('*');
    root->left->left = createNode('5');
    root->left->right = createNode('4');
    root->right = createNode('-');
    root->right->left = createNode('2');
    root->right->right = createNode('3');

    printf("Expression: 5 * 4 + 2 - 3\n");
    printf("Evaluation result: %d\n", evaluateExpression(root));

    return 0;
}
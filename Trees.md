#include <stdio.h>
#include <stdlib.h>

// Structure for a binary tree node
struct Node {
    char data;
    struct Node* left;
    struct Node* right;
};

// Function to create a new node
struct Node* createNode(char data) {
    struct Node* node = (struct Node*)malloc(sizeof(struct Node));
    node->data = data;
    node->left = node->right = NULL;
    return node;
}

// Function to perform pre-order traversal and evaluate the expression tree
int evaluateExpressionTree(struct Node* root) {
    if (root == NULL)
        return 0;

    // If the node is a leaf, return its value
    if (root->left == NULL && root->right == NULL)
        return root->data - '0';

    // Evaluate the left and right subtrees recursively
    int leftVal = evaluateExpressionTree(root->left);
    int rightVal = evaluateExpressionTree(root->right);

    // Perform the corresponding operation based on the node's data
    switch (root->data) {
        case '+':
            return leftVal + rightVal;
        case '-':
            return leftVal - rightVal;
        case '*':
            return leftVal * rightVal;
        case '/':
            return leftVal / rightVal;
        default:
            return 0;
    }
}

int main() {
    // Create the expression tree
    struct Node* root = createNode('+');
    root->left = createNode('*');
    root->left->left = createNode('5');
    root->left->right = createNode('4');
    root->right = createNode('-');
    root->right->left = createNode('3');
    root->right->right = createNode('2');

    // Evaluate the expression tree
    int result = evaluateExpressionTree(root);

    // Print the result
    printf("Expression result: %d\n", result);

    return 0;
}

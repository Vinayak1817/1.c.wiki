#include <stdio.h>
#include <stdbool.h>

#define MAX_NODES 100

// Data structure to represent a node in the tree
typedef struct {
    int value;
    bool visited;
    int parent;
} Node;

// Function to perform depth-first search
void dfs(Node graph[], int current, int target) {
    if (current == target) {
        // Print the path from target to source
        printf("%d ", current);
        int node = current;
        while (graph[node].parent != -1) {
            printf("<- %d ", graph[node].parent);
            node = graph[node].parent;
        }
        printf("\n");
        return;
    }

    graph[current].visited = true;

    // Iterate over the adjacent nodes
    for (int i = 0; i < MAX_NODES; i++) {
        if (!graph[i].visited && graph[current].value != 0) {
            graph[i].parent = current;
            dfs(graph, i, target);
        }
    }
}

int main() {
    Node graph[MAX_NODES];

    // Initialize the graph
    for (int i = 0; i < MAX_NODES; i++) {
        graph[i].value = 0;
        graph[i].visited = false;
        graph[i].parent = -1;
    }

    // Add edges to the graph (tree)
    graph[0].value = 1;
    graph[1].value = 2;
    graph[2].value = 3;
    graph[3].value = 4;
    graph[4].value = 5;
    graph[5].value = 6;
    graph[0].parent = -1;

    int source = 0;
    int target = 5;

    // Perform DFS from the source node to find the path to the target node
    dfs(graph, source, target);

    return 0;
}



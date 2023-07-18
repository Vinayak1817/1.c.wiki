#include <stdio.h>
#include <stdbool.h>

#define MAX_NODES 100

// Queue implementation for BFS
struct Queue {
    int items[MAX_NODES];
    int front;
    int rear;
};

void enqueue(struct Queue* q, int value) {
    q->rear++;
    q->items[q->rear] = value;
}

int dequeue(struct Queue* q) {
    int item = q->items[q->front];
    q->front++;
    return item;
}

bool isQueueEmpty(struct Queue* q) {
    return q->rear < q->front;
}

// BFS algorithm to find shortest path
void bfsShortestPath(int graph[][MAX_NODES], int start, int end, int numNodes) {
    bool visited[MAX_NODES] = {false};
    int parent[MAX_NODES];
    struct Queue queue;
    queue.front = 0;
    queue.rear = -1;

    visited[start] = true;
    parent[start] = -1;
    enqueue(&queue, start);

    while (!isQueueEmpty(&queue)) {
        int current = dequeue(&queue);

        if (current == end) {
            // Path found, print the shortest path
            printf("Shortest path from %d to %d: ", start, end);
            int node = end;
            while (node != -1) {
                printf("%d ", node);
                node = parent[node];
            }
            return;
        }

        for (int i = 0; i < numNodes; i++) {
            if (graph[current][i] == 1 && !visited[i]) {
                visited[i] = true;
                parent[i] = current;
                enqueue(&queue, i);
            }
        }
    }

    // No path found
    printf("No path found from %d to %d.", start, end);
}

int main() {
    int graph[MAX_NODES][MAX_NODES] = {
        {0, 1, 1, 0, 0, 0},
        {1, 0, 0, 1, 0, 0},
        {1, 0, 0, 1, 1, 0},
        {0, 1, 1, 0, 0, 1},
        {0, 0, 1, 0, 0, 1},
        {0, 0, 0, 1, 1, 0}
    };

    int numNodes = 6;
    int start = 0;
    int end = 5;

    bfsShortestPath(graph, start, end, numNodes);

    return 0;
}

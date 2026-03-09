#include <stdio.h>
#include <string.h>

struct process {
    char pid[10];
    int at, bt;
    int wt, tat;
    int completed;
};

int main() {
    int n, i, time = 0, completed = 0;
    float total_wt = 0, total_tat = 0;

    printf("Enter number of processes:\n");
    scanf("%d", &n);

    struct process p[n];

    printf("Enter PID AT BT:\n");
    for(i = 0; i < n; i++) {
        scanf("%s %d %d", p[i].pid, &p[i].at, &p[i].bt);
        p[i].completed = 0;
    }

    while(completed < n) {
        int min_bt = 9999;
        int index = -1;

        for(i = 0; i < n; i++) {
            if(p[i].at <= time && p[i].completed == 0) {
                if(p[i].bt < min_bt) {
                    min_bt = p[i].bt;
                    index = i;
                }
            }
        }

        if(index != -1) {
            time += p[index].bt;
            p[index].tat = time - p[index].at;
            p[index].wt = p[index].tat - p[index].bt;
            p[index].completed = 1;

            total_wt += p[index].wt;
            total_tat += p[index].tat;

            completed++;
        } else {
            time++;
        }
    }

    printf("\nWaiting Time:\n");
    for(i = 0; i < n; i++) {
        printf("%s %d\n", p[i].pid, p[i].wt);
    }

    printf("\nTurnaround Time:\n");
    for(i = 0; i < n; i++) {
        printf("%s %d\n", p[i].pid, p[i].tat);
    }

    printf("\nAverage Waiting Time: %.2f\n", total_wt / n);
    printf("Average Turnaround Time: %.2f\n", total_tat / n);

    return 0;
}

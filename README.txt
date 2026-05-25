#include <stdio.h>
#include <string.h>
#include <math.h>
#include <stdlib.h>

int main() {

    /* Enter your code here. Read input from STDIN. Print output to STDOUT */  
    
    int S, R;
    scanf("%d %d", &S, &R);

    long *samples = malloc(S * sizeof(long));
    for (int i = 0; i < S; i++) scanf("%ld", &samples[i]);

    long counts[R];
    for (int i = 0; i < R; i++) counts[i] = 0;

    for (int i = 0; i < R; i++) {
        long min, max;
        scanf("%ld %ld", &min, &max);
        for (int j = 0; j < S; j++) {
            if (samples[j] >= min && samples[j] <= max) counts[i]++;
        }
    }

    for (int i = 0; i < R; i++) printf("%ld ", counts[i]);
    printf("\n");

    free(samples);

    return 0;
}

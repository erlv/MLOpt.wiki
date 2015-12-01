Kernel:

    int i,j,k;
     for (i = 0; i < M; i++) {
       for (j = 0; j < N; j++) {
         TYPE_T res = 0;
         for (k=0; k < K; k++) {
           res += matA[i*K + k] * matB[k*N + j];
         }
         matC[i*N + j] = res;
       }
     }
    }
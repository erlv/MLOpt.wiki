# Kernel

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

# Optimization
1. blocking/Tiling: size根据CPU的cache决定
2. SIMD:根据SIMD指令宽度，SSE(128b), AVX(256b), Neon(128b)实现blocking中的SIMD向量化
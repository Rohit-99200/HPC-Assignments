// 1)
// #include <stdio.h>
// #include <omp.h>

// int main(void)
// {
//     #pragma omp parallel
//     printf("Hello, world.\n");
//     return 0;
// }


// 2)
// #include <stdio.h>
// #include <omp.h>

// int main() {
//     int n_threads;


//     printf("Enter number of threads: ");
//     scanf("%d", &n_threads);

    
//     omp_set_num_threads(n_threads);

    
//     printf("\nSequential Execution:\n");
//     for (int i = 0; i < n_threads; i++) {
//         printf("Hello, World - from sequential execution [%d]\n", i);
//     }

  
//     printf("\nParallel Execution:\n");
//     #pragma omp parallel
//     {
//         int tid = omp_get_thread_num();
//         printf("Hello, World - from parallel thread [%d]\n", tid);
//     }

//     return 0;
// }



// 3)
#include <stdio.h>
#include <omp.h>

int main() {
    
    int cpu_cores = 6;                         
    double cpu_clock_speed = 4.7e9;            
    int cpu_flops_per_cycle = 16;              

    
    int cuda_cores = 2560;
    double gpu_clock_speed = 1.695e9;         
    int gpu_flops_per_cycle = 2;

    double cpu_flops = 0.0;
    double gpu_flops = 0.0;

   
    #pragma omp parallel sections
    {
        #pragma omp section
        {
            cpu_flops = cpu_cores * cpu_clock_speed * cpu_flops_per_cycle;
        }

        #pragma omp section
        {
            gpu_flops = cuda_cores * gpu_clock_speed * gpu_flops_per_cycle;
        }
    }

    
    printf("=============================================\n");
    printf(" ASUS TUF Gaming - FLOPS Estimation (OpenMP) \n");
    printf("=============================================\n");
    printf("Theoretical CPU FLOPS: %.2f GFLOPS\n", cpu_flops / 1e9);
    printf("Theoretical GPU FLOPS: %.2f TFLOPS\n", gpu_flops / 1e12);
    printf("=============================================\n");

    return 0;
}




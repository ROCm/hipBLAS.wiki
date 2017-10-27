## Building hipBLAS

1. For instructions to build rocblas library and clients, see [Build hipBLAS libraries and verification code](Build).
2. For instructions on how to run/use the client code, see [Build hipBLAS libraries, verification-code, tests and benchmarks](Running).

## Functionality
hipBLAS exports the following [BLAS-like functions](Exported-functions) at this time.

## Platform: rocBLAS or cuBLAS
hipBLAS is a marshalling library, so it runs with either [rocBLAS](https://github.com/ROCmSoftwarePlatform/rocBLAS) or [cuBLAS](https://developer.nvidia.com/cublas) configured as the backend BLAS library, chosen at cmake configure time.

#### CUDA unit test failures
There are a few library unit tests failing with cuBLAS; we believe these failures are benign and can be ignored.  Our unit tests are testing with negative strides and edge cases which are handled differently between the two libraries, and our unit tests don't account for these differences yet.  These errors will be resolved in an upcoming release.

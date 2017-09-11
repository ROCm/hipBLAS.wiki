## Exported BLAS functions

## hipBLAS includes the following auxiliary functions
| Function name |
| --- |
| hipblasCreate |
| hipblasDestroy |
| hipblasSetStream |
| hipblasGetStream |
| hipblasSetPointerMode |
| hipblasGetPointerMode |
| hipblasSetVector |
| hipblasGetVector |
| hipblasSetMatrix |
| hipblasGetMatrix |

## hipBLAS includes the following Level 1, 2, and 3 functions

#### Level 1
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| hipblasXscal | x | x | | | |
| hipblasXscalBatched | x | x | | | |
| hipblasXcopy | x | x | | | |
| hipblasXcopyBatched | x | x | | | |
| hipblasXdot |  x | x | | | |
| hipblasXdotBatched |  x | x | | | |
| hipblasXaxpy | x | x | | | |
| hipblasXaxpyBatched | x | | | | |
| hipblasXasum | x | x | | | |
| hipblasXasumBatched | x | x | | | |

#### Level 2
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| hipblasXgemv | x | x | | | |
| hipblasXgemvBatched | x | | | | |
| hipblasXger | x | x | | | |
| hipblasXgerBatched | x | | | | |

#### Level 3
| Function | single | double | single complex | double complex | half |
| --- | --- | --- | --- | --- | --- |
| hipblasXgemm | x | x | | | |
| hipblasXgemmStridedBatched | x | x | | | |

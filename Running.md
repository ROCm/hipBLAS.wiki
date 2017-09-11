# Notice
Before reading this Wiki, it is assumed hipBLAS with the client applications has been successfully built as described in [Build hipBLAS libraries and verification code](Build)

### Samples
```
cd [BUILD_DIR]/clients/staging
./example-sscal
```
Example code that calls hipBLAS you can also see the following blog on the right side [Example C code calling hipBLAS routine](https://github.com/RadeonOpenCompute/hipBLAS/wiki/Example-C-code-calling-hipBLAS-routine).

### Unit tests
Run tests with the following:
```
cd [BUILD_DIR]/clients/staging
./hipblas-test
```

To run specific tests, use --gtest_filter=match where match is a ':'-separated list of wildcard patterns (called the positive patterns) optionally followed by a '-' and another ':'-separated pattern list (called the negative patterns). For example, run gemv tests with the following:
```
cd [BUILD_DIR]/clients/staging
./hipblas-test --gtest_filter=*gemv*
```

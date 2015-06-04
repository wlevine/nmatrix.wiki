What is it?
Internal impl?
External impl?
Tests?
Uses?

### BLAS level 1 (scalar, vector and vector-vector operations)
  * cblas_rotg: For Cartesian point (a,b): compute parameters of [Givens rotation](https://en.wikipedia.org/wiki/Givens_rotation) (though BLAS uses different sign convention: https://software.intel.com/en-us/node/520740). Internal implementation doesn't work for complex types (at least partially because it has a sqrt). CBLAS implementation (including complex) called if available. Need better spec for complex types. Exposed in NMatrix::BLAS#rotg.
  * cblas_rot: Given cos and sin of rotation angle, apply plane rotation to two vectors of length n representing n Cartesian points. Internal and external implementations. Spec. NMatrix::BLAS#rot
  * cblas_asum: sum of absolute values of entries of a vector. Internal and external. Spec only for float64?!. NMatrix::BLAS#asum, NMatrix#asum.
  * cblas_nrm2: calculates 2-norm (not norm squared!) of a vector. Internal and external. Spec only for float64. No spec for NMatrix#nrm2. NMatrix::BLAS#nrm2, NMatrix#nrm2. NMatrix#nrm2 doesn't work for single element vectors.
  * cblas_imax: BLAS IxAMAX. Should be called cblas_amax. Documentation is wrong. Finds the index of the element with maximum absolute value. Internal and external. Spec doesn't test negative values. Used by other C functions. Not used by any ruby code?
  * cblas_scal: Scale vector by scalar in place. Internal and external. Spec. Used in C code, not in Ruby.

### Level 2 (matrix-vector operations)
  * cblas_gemv: Matrix-vector multiplication. a*A*x + b*y, where a and b are scalars, A is a matrix, x and y are vectors. Internal and external. NMatrix::BLAS.gemv. Used for nmatrix matrix multiplication if application. Spec for NMatrix::BLAS.gemv float64 only, but it doesn't actually check anything!? Is it covered by multiplication specs?

### Level 3 (matrix-matrix operations)
  * cblas_gemm: Matrix-matrix multiplication. Internal and external. NMatrix::BLAS.gemm. Used for implementing matrix multiplication. Spec for NMatrix::BLAS.gemm.
  * xTRSM
  * xTRMM
  * xHERK
  * xSYRK
* LAPACK ATLAS access:
  * xGETRF, xGETRI, xGETRS, (xGESV) (Gaussian elimination)
  * xPOTRF, xPOTRI, xPOTRS, (xPOSV) (Cholesky factorization)
  * xLASWP, xLAUUM
* LAPACK-less internal implementations (no LAPACK needed and working on non-BLAS dtypes):
  * xGETRF
  * xLASWP
  * xLAUUM (no LAPACK needed, but BLAS dtypes only)
* LAPACK (non-ATLAS) access:
  * xGESVD, xGESDD (singular value decomposition)
  * xGEEV (eigenvalue decomposition of a asymmetric square matrices)
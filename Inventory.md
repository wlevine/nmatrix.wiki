What is it?
Internal impl?
External impl?
Tests?
Uses?

### BLAS level 1 (scalar, vector and vector-vector operations)
  * xROT: 
  * cblas_rotg: For Cartesian point (a,b): compute parameters of [Givens rotation](https://en.wikipedia.org/wiki/Givens_rotation) (though BLAS uses different sign convention: https://software.intel.com/en-us/node/520740). Internal implementation doesn't work for complex types (at least partially because it has a sqrt). CBLAS implementation (including complex) called if available. Need better spec for complex types. Exposed in NMatrix::BLAS#rotg.
* , xASUM, xNRM2, IxAMAX, xSCAL
  * Level 2 (matrix-vector operations): xGEMV
  * Level 3 (matrix-matrix): xGEMM, xTRSM, xTRMM, xHERK, xSYRK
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
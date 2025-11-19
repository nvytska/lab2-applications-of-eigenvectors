# Lab 2: APPLICATIONS OF EIGENVECTORS
by Nataliia Vytska

---

**1. What are eigenvalues and eigenvectors of a matrix? How are they computed?**

Eigenvectors are non-zero vectors that, when a matrix transformation is applied to them, do not change their direction—they are only scaled by a single factor

1) Solve chracteristic equation to get eigenvalues.
2) For each eigenvalue λ plug it back and solve, (A-λI)v = 0 to get its eigenvectors (the nullspace).


**2. What properties do eigenvectors of symmetric matrices have?**

1) Orthogonal eigenvectors: Eigenvectors corresponding to distinct eigenvalues are orthogonal (perpendicular) to each other. This means their dot product is zero.
2) Orthonormal basis: It is always possible to find a complete set of \(n\) orthogonal eigenvectors for an \(n\times n\) symmetric matrix. These eigenvectors can be normalized (made to have a length of 1) to form an orthonormal basis for the vector space.

**3. What can be the disadvantages of using PCA, and what strategies can be used to overcome these disadvantages?**

1) PCA is linear, while real data is not always. 
Fix:
a) Kernel PCA (adds nonlinearity through kernel trick),
b) t-SNE / UMAP (nonlinear dimension reduction),
c) Autoencoders (nonlinear neural-network-based PCA).

2) PCA is sensitive to outliers
Fix:
a) Robust PCA (RPCA),
b) Remove or cap outliers before PCA,
c) Use median-based covariance estimators.

3) PCA keeps components with high variance, even if they’re noise. High variance does not always mean “important”.
Fix:
a) Cross-validation to choose optimal number of components,
b) Use domain knowledge.

**4. What advantages does matrix diagonalization have in cryptography? How is it applied for encryption and decryption of messages?**

***Advantages in cryptography***
1. Fast exponentiation of matrices
2. Encryption becomes “rotate -> scale -> rotate back”
3. Decryption is simply applying A<sup>-1</sup>, which is also diagonalizable.

***How it works***

Encryption: change basis -> scale -> change basis back.

Decryption: change basis -> inverse scale -> change basis back.

---

Sources:

[1] https://textbooks.math.gatech.edu/ila/eigenvectors.html#:~:text=An%20eigenvector%20of%20A%20is,do%20this%20in%20Section%205.2.

[2] https://medium.com/@clyyuanzi/eigendecomposition-of-symmetric-matrices-a5dce3fbe4c7

[3] https://blog.dailydoseofds.com/p/the-advantages-and-disadvantages

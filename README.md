# Kernel machines labs

Lab notebooks from the **Kernel Machines** course of the 2026 Data Science and AI master's track at Institut Polytechnique de Paris.
The notebooks start from the teachers' templates; the code, the runs and the written answers (in English or French) are mine.

| Folder | What it does | Main result |
|---|---|---|
| [01-kernel-pca](01-kernel-pca) | Kernel PCA derived and implemented from scratch, then tested on moons and circles with several kernels and bandwidths. | Matches scikit-learn up to 4e-13. |
| [02-kernel-regression](02-kernel-regression) | Kernel ridge regression, support vector regression and quantile regression with the pinball loss. | Test MSE 0.69 for kernel ridge against 2.49 for SVR; SVR gets worse as the ε-tube widens. |
| [03-random-features-double-descent](03-random-features-double-descent) | A Gaussian kernel approximated with random Fourier features, then double descent on MNIST. | Approximation error 0.84 with 10 features, 0.03 with 10,000. The test error peaks when features and training points are equally many; ridge regularization removes the peak. |
| [04-mmd-domain-adaptation](04-mmd-domain-adaptation) | Domain adaptation from MNIST to USPS with a maximum mean discrepancy (MMD) penalty, biased and unbiased estimators. | USPS accuracy 77.4% without adaptation, 82.8% with unbiased MMD and 83.5% with biased MMD, without any USPS label. |
| [05-non-crossing-quantile-regression](05-non-crossing-quantile-regression) | Joint quantile regression with operator-valued kernels and a non-crossing penalty. | Crossing quantile pairs fall from 13.4% to 3.3%. |

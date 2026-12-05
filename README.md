<div align="center">

# Empirical Analysis and Probability Modeling of Retail Spending Distributions
---

<table style="border: none; border-collapse: collapse; text-align: center; margin-top: 10px;">
  <tr style="border: none;">
    <td style="border: none; padding: 8px 18px;">
      <b>Ahmed Fouad Hassan<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401258235</code>
    </td>
    <td style="border: none; padding: 8px 18px;">
      <b>Osman Abass Ata<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401251029</code>
    </td>
    <td style="border: none; padding: 8px 18px;">
      <b>Yaseen Mohamed Taha<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401254411</code>
    </td>
    <td style="border: none; padding: 8px 18px;">
      <b>Ayham Talal Alhag<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401255821</code>
    </td>
  </tr>
</table>

<table style="border: none; border-collapse: collapse; text-align: center; margin-top: 10px;">
  <tr style="border: none;">
    <td style="border: none; padding: 8px 18px;">
      <b>Abdalla Gaily Hashim<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401258659</code>
    </td>
    <td style="border: none; padding: 8px 18px;">
      <b>Alftih Ameer Ahmed<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401258698</code>
    </td>
    <td style="border: none; padding: 8px 18px;">
      <b>Moayad Nasser Alden Omer<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 23012283</code>
    </td>
        <td style="border: none; padding: 8px 18px;">
      <b>Waleed Hamdan Widatall<sup>*</sup></b><br>
      FCDS, Dept. of Computing & Data Sciences<br>
      <code>ID: 2401252411</code>
    </td>
  </tr>
</table>

<p style="font-size: 0.9em; color: #555;">
  <sup>*</sup>Equal contribution. Course: Probability and Statistics II — Section [Shomoa Elkotb Mosaad], Period [16:30-18:30].
</p>

</div>

---

> **Abstract**  
> Understanding the stochastic behavior of retail spending is fundamental to market segmentation, revenue management, and anomaly detection. In this study, we investigate the empirical distribution of transaction spending (`Total Spent`) within the **Patisserie** market using a publicly available retail dataset of $12,575$ records. After removing missing spending entries ($11,971$ clean records remaining) and filtering for the **Patisserie** category, we model the resulting $n = 1441$ observations as a continuous random variable $X > 0$ and estimate the parameters of candidate right-skewed probability distributions—specifically the **Lognormal** and **Gamma** distributions—via Method of Moments (MOM) and Maximum Likelihood Estimation (MLE). Graphical and goodness-of-fit evaluation indicates that **Gamma** captures the right-skewed behavior of transaction spending. Finally, we construct a 95% confidence interval for the true population mean spending, establishing that the expected transaction value lies within **$[\$121.71, \$131.13]$**.

---

## 1. Introduction & Problem Formulation

### 1.1 Research Motivation
Transaction spending in retail markets rarely follows symmetric Gaussian patterns; instead, it exhibits positive skewness driven by frequent smaller purchases clustered at lower spending levels and larger multi-item orders extending into a right tail. Modeling this distribution helps quantify expected spending and identify unusual transaction amounts.

### 1.2 Target Population and Random Variable
* **Research Question:** Which continuous probability distribution best models transaction spending (`Total Spent`) in the **Patisserie** category, and what is the estimated true mean spending in this segment?
* **Target Population:** All valid retail transactions in the **Patisserie** category from the **Retail Store Sales Dataset** on **Kaggle**.
* **Random Variable ($X$):** Let $X$ denote the total spending (`Total Spent`) of a single transaction in the **Patisserie** category, measured in **USD (\$)**. Because spending takes positive real values ($X \in (0, \infty)$), $X$ is modeled as a **continuous numerical random variable**.

---

## 2. Data Collection and Preparation

### 2.1 Dataset Source and Observation Unit
The empirical data was obtained from **Retail Store Sales** via **Kaggle** ([Dataset URL](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)). Each observation corresponds to a transaction record uniquely identified by its Transaction ID, with `Total Spent` representing the recorded spending amount in USD.

### 2.2 Sampling Strategy and Independence
Starting from the raw dataset of $12,575$ rows, removing missing values in `Total Spent` (and `Quantity`) left $11,971$ valid records with no duplicate rows. Filtering for the **Patisserie** category yielded a final sample of **$n = 1441$** observations ($n \ge 30$). Observations are treated as independent transaction records across customers and dates.

---

## 3. Descriptive Statistical Analysis

Table 1 summarizes the empirical measures of central tendency, dispersion, and shape for the observed **Patisserie** spending values ($n = 1441$).

<div align="center">

| Statistic | Symbol | Computed Value | Interpretation |
| :--- | :---: | :---: | :--- |
| Sample Size | $n$ | `1441` | Valid Patisserie transactions analyzed |
| Sample Mean | $\bar{x}$ | `$126.4160` | Average transaction spending |
| Sample Median | $\tilde{x}$ | `$104.0` | 50th percentile spending (Q2) |
| Sample Variance | $s^2$ | `8311.2697` | Unbiased sample variance |
| Sample Std. Deviation | $s$ | `$91.1662` | Typical deviation from the mean |
| Interquartile Range | $\text{IQR}$ | `$133` | Spread of the middle 50% ($Q_3 - Q_1$, with $Q_1 = \$51$, $Q_3 = \$184$) |
| Sample Skewness | $\gamma_1$ | `0.8576` | Positive value confirms right-skewness |

</div>

### 3.1 Distribution Shape and Outlier Analysis
As shown in **Figure 1**, the sample mean ($\bar{x} = \$126.4160$) exceeds the median ($\tilde{x} = \$104.0$), and the sample skewness is positive ($\gamma_1 = 0.8576$), confirming a right-skewed distribution. Using Tukey's upper fence ($Q_3 + 1.5 \times \text{IQR} = 184 + 1.5 \times 133 = \$383.50$), high-end transactions above $\$383.50$ are flagged as upper-tail outliers and retained during modeling as genuine large-order transactions.

<div align="center">
  <img src="figures/descriptive_plots.png" alt="Histogram and Boxplot of Total Spent" width="85%">
  <p><b>Figure 1:</b> Empirical distribution (left) and boxplot (right) illustrating the right-skewed spending pattern and upper-tail values.</p>
</div>

---

## 4. Probability Distribution Modeling & Parameter Estimation

### 4.1 Model Selection Justification
Because transaction spending is strictly positive ($X > 0$) and right-skewed, we model $X$ using the **Lognormal distribution**, $X \sim \text{Lognormal}(\mu, \sigma^2)$, with probability density function:

$$f(x; \mu, \sigma) = \frac{1}{x\sigma\sqrt{2\pi}} \exp\left( -\frac{(\ln x - \mu)^2}{2\sigma^2} \right), \quad x > 0$$

We also fit a **Gamma distribution**, $X \sim \text{Gamma}
(\alpha, \beta)$, for comparison.

$$f(x; k, \theta) = \frac{1}{\Gamma(k)\theta^k} x^{k - 1} e^{-x / \theta}, \quad \text{for } x > 0$$

### 4.2 Parameter Estimation (MOM vs. MLE)
We estimated the Lognormal parameters using both **Maximum Likelihood Estimation (MLE)** and the **Method of Moments (MOM)**:

1. **Maximum Likelihood Estimation (MLE):**
   $$\hat{\mu}_{\text{MLE}} = \frac{1}{n}\sum_{i=1}^{n} \ln(x_i) = 4.5226, \qquad \hat{\sigma}^2_{\text{MLE}} = \frac{1}{n}\sum_{i=1}^{n} (\ln(x_i) - \hat{\mu}_{\text{MLE}})^2 = 0.5918$$

2. **Method of Moments (MOM):** Equating sample moments to theoretical Lognormal moments $E[X] = e^{\mu + \sigma^2/2}$ and $\text{Var}(X) = (e^{\sigma^2}-1)e^{2\mu+\sigma^2}$:
   $$\hat{\sigma}^2_{\text{MOM}} = \ln\left(1 + \frac{s^2}{\bar{x}^2}\right) = 0.4185, \qquad \hat{\mu}_{\text{MOM}} = \ln(\bar{x}) - \frac{\hat{\sigma}^2_{\text{MOM}}}{2} = 4.6303$$

<div align="center">

| Estimation Method | $\hat{\mu}$ | $\hat{\sigma}$ | Notes |
| :--- | :---: | :---: | :--- |
| **MLE** | `4.5226` | `0.7693` | Fitted via `lognorm` MLE (`floc=0`); $\hat{\sigma}^2 = 0.5918$ |
| **MOM** | `4.6303` | `0.6469` | Standard deviation $\sqrt{\hat{\sigma}^2_{\text{MOM}}} = \sqrt{0.4185}$ |

</div>

### 4.3 Graphical Goodness-of-Fit
**Figure 2** overlays the fitted theoretical PDF curves onto the empirical density histogram of **Patisserie** spending (`Total Spent`).

<div align="center">
  <img src="figures/goodness_of_fit.png" alt="Fitted PDF vs Empirical Histogram" width="80%">
  <p><b>Figure 2:</b> Empirical density histogram of Patisserie spending overlaid with fitted theoretical PDFs.
</div>

---

## 5. Statistical Inference

### 5.1 Confidence Interval for the Population Mean ($\mu_X$)
To estimate the true unknown population mean transaction spending $\mu_X$ for all **Patisserie** purchases, we construct a two-sided **95% confidence interval** corresponding to a significance level of $\alpha = 0.05$.

**Methodological Justification:**
1. **Use of the Student's $t$-Distribution:** Because the true population standard deviation $\sigma_X$ is unknown and is estimated from the sample via $s = \$91.1662$, the standardized sample mean follows a Student's $t$-distribution with $df = n - 1 = 1440$ degrees of freedom:
   $$T = \frac{\bar{X} - \mu_X}{s / \sqrt{n}} \sim t_{n-1}$$
2. **Validity under Skewness (Central Limit Theorem):** Although the underlying transaction spending distribution is right-skewed ($\gamma_1 = 0.8576$), the large sample size ($n = 1441 \ge 30$) ensures via the **Central Limit Theorem (CLT)** that the sampling distribution of $\bar{X}$ is approximately normal, making the $t$-interval valid and robust.
3. **Choice of Significance Level ($\alpha = 0.05$):** Selecting $\alpha = 0.05$ provides the standard $1 - \alpha = 95\%$ confidence level, balancing estimation precision with reliability by allocating $\alpha/2 = 0.025$ probability to each tail of the distribution.

<div align="center">
  <img src="figures/t_distribution_ci.png" alt="Student's t-distribution for 95% CI" width="85%">
</div>

>Figure 3: Student's t-distribution (df = 1440) illustrating the 95% >confidence interval [\$121.71, \$131.13] around $\bar{x} = \$126.4160$ >with $\alpha/2 = 0.025$ in each tail.


### 5.2 Computation & Margin of Error
Given the sample statistics from $n = 1441$ transactions ($\bar{x} = \$126.4160$, $s = \$91.1662$), the standard error ($\text{SE}$), critical value ($t_{0.025,\, 1440}$), and margin of error ($\text{ME}$) are computed as follows:

$$\text{SE} = \frac{s}{\sqrt{n}} = \frac{91.1662}{\sqrt{1441}} = \frac{91.1662}{37.9605} \approx \$2.4016$$

$$t_{0.025,\, 1440} \approx 1.9616$$

$$\text{ME} = t_{0.025,\, 1440} \times \text{SE} = 1.9616 \times 2.4016 \approx \$4.7110$$

Thus, the 95% confidence interval for $\mu_X$ is:

$$\bar{x} \pm \text{ME} = 126.4160 \pm 4.7110 = \Big[\$121.71,\; \$131.13\Big]$$

### 5.3 Contextual Interpretation
We are **95% confident** that the true average spending per transaction across the entire population of **Patisserie** retail purchases lies between **$\$121.71$** and **$\$131.13$**. In repeated sampling under identical conditions, 95% of intervals constructed in this manner would capture the true population mean $\mu_X$.

---

## References & Tools Acknowledgement
1. **Dataset:** *Retail Store Sales* dataset via Kaggle ([Dataset Link](https://www.kaggle.com/datasets/ahmedmohamed2003/retail-store-sales-dirty-for-data-cleaning)).
2. **Software & AI Tools:** Data cleaning, statistical calculations, parameter estimation, and visualizations were implemented in **Python 3** (`pandas`, `numpy`, `scipy.stats`, `matplotlib`, `seaborn`). AI assistance was used for Markedown formatting and drafting support.

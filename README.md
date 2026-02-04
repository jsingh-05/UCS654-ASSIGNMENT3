Assignment-1

Title: Learn Probability Density Functions using Roll-Number-Parameterized Non-Linear Model

Objective
The objective of this assignment is to learn the probability density function (PDF) of a transformed air-pollution feature using a roll-number–parameterized non-linear transformation. The task involves:
Transforming the NO2 feature using a sinusoidal function.
Learning parameters of a Gaussian-shaped probability density function.
Visualizing and analyzing the learned distribution.

Dataset
Source: India Air Quality Dataset (Kaggle)
Link: https://www.kaggle.com/datasets/shrutibhargava94/india-air-quality-data
Feature used: NO2 (Nitrogen Dioxide concentration)
Only the NO2 column is used in this assignment.

Step 1: Data Transformation
Each value of NO2 (x) is transformed into a new variable z using:
            z=Tr​(x)=x+ar​sin(br​x)
Where:
            ar​=0.05×(rmod7)
            br​=0.3×((rmod5)+1)
Here,
r is the university roll number and mod returns remainder.
This transformation introduces non-linearity into the feature.

Step 2: Probability Density Function
The transformed variable z is modeled using:
            p^​(z)=c⋅e−λ(z−μ)2
Where:
μ → Mean
λ → Controls width of distribution
c → Normalization constant
This equation resembles the Gaussian (Normal) distribution.

Parameter Estimation Method
Maximum Likelihood Estimation (MLE) is used.
Mean:

μ = (1 / N) Σ zᵢ

Variance:

σ² = (1 / N) Σ (zᵢ − μ)²

Lambda parameter:

λ = 1 / (2σ²)

Normalization constant:

c = √(λ / π)

| Parameter | Symbol | Description            | Value           |
| --------- | ------ | ---------------------- | --------------- |
| Mean      | μ      | Center of distribution | 25.80409126793  |
| Lambda    | λ      | Spread control         | 0.001459381281  |
| Constant  | c      | Scaling factor         | 0.021553085382  |


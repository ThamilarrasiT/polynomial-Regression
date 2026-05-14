Polynomial Regression From Scratch using Python

This project demonstrates how to implement Polynomial Regression without using machine learning libraries such as NumPy, Scikit-learn, or TensorFlow.

The model is trained using Gradient Descent to predict values based on two independent variables.

Features
Polynomial Regression implementation from scratch
No external ML libraries used
Uses Gradient Descent optimization
Manual calculation of:
=>Mean
=>Slope
=>Intercept
=>Loss Function
=>Gradients

Dataset
x1 = [1,2,3,4,5]
x2 = [1,3,2,5,4]
y  = [1,3,2,4,5]

Where:

x1 → First feature
x2 → Second feature (polynomial term used)
y → Target variable


Model Equation

The polynomial regression equation used is:
                     y=c+m1​x1​+m2​x2^2
Where:

m1 = coefficient for x1
m2 = coefficient for x2²
c = intercept
​
Algorithm Used
Step 1: Initialize Parameters

The initial slopes are calculated using the linear regression formula.

Step 2: Gradient Descent

The parameters are updated using:
     m=m−α*∂m/∂L
Where:

α = learning rate
L = loss function

Loss Function

Mean Squared Error (MSE) is used:
              L=1/2n​∑(ypred​−y)^2​
Hyperparameters
Parameter	Value
Learning Rate	0.01
Epochs	500

Output

The program prints:

Slope 1 (m1)
Slope 2 (m2)
Intercept (c)
Final Predictions

How to Run
Clone the repository
git clone https://github.com/your-username/polynomial-regression.git
Open the project folder
cd polynomial-regression
Run the Python file
python polynomial_regression.py
Project Structure
polynomial-regression/
│
├── polynomial_regression.py
├── README.md
└── LICENSE
Future Improvements
Add support for multiple polynomial features
Improve convergence
Add graph visualization
Add matrix-based implementation
Compare with Scikit-learn implementation
Author

Created by Your Name

GitHub: https://github.com/your-username

License

This project is open-source and available under the MIT License.

# Physics-Informed Neural Network (PINN) using TensorFlow

## About the Project

In this project, I explored how neural networks can learn not only from data but also from the laws of physics.

I built a simple Physics-Informed Neural Network (PINN) using TensorFlow to predict the vertical motion of a ball under gravity. The model takes time as input and predicts the height of the ball at that particular moment.

To make the problem more realistic, I generated synthetic experimental data and added some random noise. The interesting part is that the model learns from both the noisy data and the actual physics equations.

## Physics Behind the Project

The project is based on the basic equation of motion:

**Height:**

`h(t) = h0 + v0*t - 0.5*g*t²`

**Velocity:**

`v(t) = v0 - g*t`

Where:
- `h0` = Initial height
- `v0` = Initial velocity
- `g` = Acceleration due to gravity (9.8 m/s²)
- `t` = Time

## How Does It Work?

The neural network is trained using three different loss components:

1. **Data Loss:** Measures how closely the predicted heights match the generated experimental data.
2. **Physics Loss:** Ensures that the model's predictions follow the equation of motion.
3. **Initial Condition Loss:** Ensures that the ball starts from the correct initial height.

All three losses are combined to train the network using the Adam optimizer.

## Technologies Used

- Python
- TensorFlow and Keras
- NumPy
- Matplotlib

## What I Learned

While working on this project, I got practical experience with:

- Building neural networks using TensorFlow.
- Understanding automatic differentiation with `tf.GradientTape()`.
- Working with differential equations.
- Combining physical knowledge with deep learning.
- Training models using multiple loss functions.
- Visualizing model predictions against analytical solutions.

## Project Visualization

The project compares three things:
- Noisy experimental data.
- The actual analytical solution.
- The PINN's predicted trajectory.

This helps visualize how well the neural network learns the physical behaviour of the ball.

## Future Improvements

I would like to explore more complex physics-based problems, such as heat transfer, fluid dynamics, and other engineering applications using PINNs.

---

**Project Focus:** Physics-Informed Machine Learning | Deep Learning | Scientific Computing

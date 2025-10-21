# Quantum Superposition Calculator

A simple, interactive web-based calculator for quantum state superpositions with real-time visualization.

## Features

- **Interactive Input**: Enter complex amplitudes for quantum states |0⟩ and |1⟩
- **Automatic Calculation**: Computes probabilities and normalizes states
- **Visual Representations**:
  - Probability bar chart showing measurement outcomes
  - Complex plane visualization showing amplitude vectors
- **Real-time Updates**: Instant calculation and visualization as you input values

## How to Use

1. **Open the Calculator**
   - Simply open `index.html` in any modern web browser
   - No installation or dependencies required!

2. **Enter Quantum State Amplitudes**
   - For state |0⟩ (Alpha α): Enter real and imaginary parts
   - For state |1⟩ (Beta β): Enter real and imaginary parts

3. **Calculate**
   - Click "Calculate Superposition" button
   - View results and visualizations below

## Understanding Quantum Superposition

A quantum state in superposition is represented as:

```
|ψ⟩ = α|0⟩ + β|1⟩
```

Where:
- α (alpha) and β (beta) are complex probability amplitudes
- |α|² represents the probability of measuring state |0⟩
- |β|² represents the probability of measuring state |1⟩
- The state must be normalized: |α|² + |β|² = 1

## Example States

### Equal Superposition (Hadamard State)
- α = 0.707 + 0i
- β = 0.707 + 0i
- Result: 50% chance of |0⟩, 50% chance of |1⟩

### Pure State |0⟩
- α = 1 + 0i
- β = 0 + 0i
- Result: 100% chance of |0⟩

### Pure State |1⟩
- α = 0 + 0i
- β = 1 + 0i
- Result: 100% chance of |1⟩

### Complex Superposition
- α = 0.6 + 0.8i
- β = 0 + 0i
- Result: Will be automatically normalized

## Visualizations

1. **Probability Bar Chart**: Shows the measurement probabilities for each basis state
2. **Complex Plane**: Displays amplitude vectors α and β in the complex plane

## Technical Details

- Pure HTML/CSS/JavaScript implementation
- No external dependencies
- Works offline
- Responsive design for mobile and desktop

## License

Open source - feel free to use and modify!

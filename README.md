# Gradient Trails — Muhammad Kashif

A dependency-free MATH 461 interactive Learning Dynamics Lab, independently designed around optimization, generalization, and classifier decisions. Open index.html in a modern browser or publish the root directory through GitHub Pages.

## Experiments
- **3D loss landscape:** actual regularized squared-error surface for a synthetic linear regression dataset. Drag with mouse or touch, zoom, or rotate with arrow keys. Train in steps with batch gradient descent, momentum, or Adam, and inspect the trajectory and objective.
- **Generalization gap:** variable-degree polynomial ridge regression with deterministic holdout testing. View the fitted curve and training/test RMSE.
- **Classification decisions:** adjust a threshold and positive-class proportion on synthetic simulated scores and inspect confusion counts, accuracy, precision, and recall.
- **Assessment and export:** six conceptual questions and downloadable current measurements and optimization history.

All examples use synthetic data. This is an educational simulator, not empirical research or a validated real-world model. The 3D objective grid has a finite displayed parameter range; paths beyond its bounds are clipped.

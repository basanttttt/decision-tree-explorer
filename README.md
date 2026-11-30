# Decision Tree Hyperparameters Explorer

**Live Demo:** https://basanttttt.github.io/decision-tree-visualizer/

An interactive, math-free visualization built to teach how Decision Tree stopping rules shape tree growth, accuracy, and overfitting.

## What You Can Explore

- **`max_depth`** — Maximum number of yes/no question levels from the root down.
- **`min_samples_split`** — Minimum samples a group must have before splitting.
- **`min_samples_leaf`** — Minimum samples every final leaf node must keep.
- **`max_leaf_nodes`** — Total budget of final leaf nodes across the tree.

## Features

- **Teaching Presets**: One-click switches for *Underfit (Stump)*, *Balanced*, *Overfit (No Limits)*, and *Leaf-Constrained*.
- **Live Accuracy & Fit Diagnosis**: Real-time Train vs. Test accuracy on a 3-feature Student Exam dataset (`Study Hours`, `Sleep Hours`, `Attendance %`).
- **Interactive Tree & Node Inspector**: Hover or click any node to highlight its path from the root and see why each leaf stopped growing.
- **White & Dark Mode**: Built-in theme switcher in the header.

## Run Locally

Open `index.html` directly in any modern browser.

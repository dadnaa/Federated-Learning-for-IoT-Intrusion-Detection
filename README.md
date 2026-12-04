# Federated Learning for IoT Intrusion Detection

## What are Federated Learning and IoT security?

**Federated Learning (FL)** is a way to train a shared machine-learning model across multiple devices or organizations without collecting their raw data in one central location. Each participant trains the model on its own local data and sends model updates to a coordinator, which combines those updates and sends the improved global model back. FL can reduce the need to transfer sensitive or high-volume data, although it does not by itself guarantee privacy or protect against malicious participants.

**Internet of Things (IoT) security** is the protection of connected devices, gateways, and the networks they use. IoT devices can be exposed to threats such as denial-of-service traffic, botnets, unauthorized scanning, and data theft. Intrusion detection systems (IDS) analyze network activity to identify traffic that may be malicious. This is challenging because IoT environments are diverse, devices may have limited computing resources, and network data can be sensitive.

## Why is this project important?

This project explores whether organizations can collaboratively improve IoT intrusion detection while keeping traffic data distributed across gateways. It also examines challenges that appear in practice: gateways may see different traffic patterns (**non-IID data**), and compromised participants may send poisoned model updates. Comparing standard and robust training approaches helps illustrate both the potential benefits and the security limitations of federated intrusion detection.

## Project overview

The Jupyter notebook [`fl_iot_intrusion_detection_flower(1).ipynb`](./fl_iot_intrusion_detection_flower%281%29.ipynb) contains an end-to-end **simulation** built with Flower (`flwr`) and PyTorch. It generates synthetic network-flow data for 10 heterogeneous IoT gateways, trains a compact binary classifier, and evaluates the results on held-out synthetic traffic.

The notebook compares:

- A centralized training baseline with federated averaging (**FedAvg**) on clean, non-IID gateway data.
- **FedProx**, which adds a proximal term to local training to address differences between clients.
- FedAvg when two of the ten simulated gateways perform model poisoning.
- **Krum** robust aggregation under the same simulated poisoning scenario.

It reports F1-score, false-positive rate (FPR), and estimated communication overhead, and plots model performance over communication rounds. These are experimental results from the notebook's generated data and setup, not measurements from deployed IoT devices.

## Getting started

1. Open the notebook in Jupyter or Google Colab. The first code cell installs the required packages:
   `flwr[simulation]`, `torch`, `scikit-learn`, `matplotlib`, `pandas`, and `numpy`.
2. Run the notebook cells from top to bottom. The notebook generates the synthetic data, runs the centralized baseline and Flower simulations, then displays the results table and plots.

A Python environment that supports the notebook's Flower simulation dependencies is required. Training time depends on the available hardware; the notebook uses CUDA when available and otherwise runs on CPU.

## Important limitations

- The dataset is **synthetic** and inspired by IoT traffic scenarios; the notebook does not load ToN-IoT, N-BaIoT, or live network captures. Results should not be treated as evidence of real-world detection accuracy.
- The experiment simulates ten gateways and a limited set of training and poisoning conditions. It is not a comprehensive security evaluation.
- Federated learning does not automatically provide formal privacy guarantees, and robust aggregation does not defend against every attack.
- Do not use the generated metrics as a substitute for testing on representative, appropriately governed data before any real deployment.

## Technologies

- Python and Jupyter Notebook
- Flower (`flwr`) for federated-learning simulation
- PyTorch for the intrusion-detection model
- NumPy, pandas, scikit-learn, and Matplotlib for data handling, metrics, and plots

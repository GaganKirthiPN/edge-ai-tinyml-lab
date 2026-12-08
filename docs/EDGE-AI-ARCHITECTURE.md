# Edge AI System Architecture

A typical edge inference pipeline:

1. Sensor and analogue front end.
2. Sampling and timestamping.
3. Signal conditioning and data-quality checks.
4. Windowing and feature extraction.
5. Model inference.
6. Confidence / threshold and decision logic.
7. Event logging and communications.
8. Health monitoring, fallback and safe-state behaviour.

For each project document which blocks run on the MCU, gateway or cloud. Record data types, buffer sizes, sampling rates, timing budgets and failure behaviour. Avoid cloud dependency for safety-critical local protection unless the system architecture and applicable safety process explicitly allow it.

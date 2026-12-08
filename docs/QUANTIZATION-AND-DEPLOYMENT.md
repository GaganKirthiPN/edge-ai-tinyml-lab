# Quantisation and Deployment Notes

Investigate:
- Floating-point versus integer inference.
- Representative calibration data for post-training quantisation.
- Quantisation-aware training when justified.
- Operator/kernel support on the selected runtime.
- Tensor arena / activation memory requirements.
- Flash and RAM budgets.
- Input scaling, zero-points and quantisation parameters.
- Numerical difference between desktop and target inference.
- Worst-case inference latency and failure handling.

Record the exact model converter, runtime, compiler, SDK and firmware versions. Do not assume a model will fit or run efficiently until measured on the target.

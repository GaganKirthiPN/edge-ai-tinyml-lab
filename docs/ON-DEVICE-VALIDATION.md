# On-Device Validation Plan

For each target-board experiment record:
- Board name/revision and MCU part number.
- Firmware commit and SDK/runtime versions.
- Model file hash and input tensor details.
- Clock, power and memory configuration.
- Sensor source and sampling configuration.
- Test vectors shared between host and target.
- Inference output comparison and accepted tolerance.
- Measured latency and method.
- RAM/flash use from build reports or runtime instrumentation.
- Reset, corrupted input, missing sensor and communication-loss behaviour.
- Test limitations and unresolved defects.

A host-side unit test does not prove the complete device pipeline works.

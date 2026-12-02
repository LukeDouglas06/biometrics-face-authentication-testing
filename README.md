# Face Authentication Testing: Enrolment, Identification and Circumvention

Biometrics and Forensics Applications (CA1), TU Dublin, Year 4. I tested a commercial face-recognition system (**Neurotechnology VeriLook SDK**) for enrolment failures, false rejections and susceptibility to photo-based circumvention.

**[Read the report (PDF, face images redacted)](Biometrics-CA1-Face-Authentication-Report-redacted.pdf)**

## Results

| Metric | Result |
|---|---|
| Failure to enrol (FTE) | **0.0%** (104 / 104 subjects enrolled) |
| False rejection rate (FRR) | **1.67%**: 6 failures in 360 identification attempts |
| FRR by threshold | 0.83% at 35 and 50, **3.33% at 65** |
| False acceptance rate (FAR) | **0%** across 40 unenrolled subjects |
| Photo circumvention | **4 of 5** photos of an enrolled subject accepted, including an AI-enhanced image |

## Takeaways

- Enrolment and identification are reliable under good conditions, but a stricter threshold increases false rejections.
- Photos taken from public social media were enough to fool the system, so photo-based attacks are a real weakness without liveness detection or extra factors.
- Limitations: one webcam and environment, FAR tested at a single threshold, only four live participants and five attack photos.

Dataset: [FEI Face Database](https://fei.edu.br/~cet/facedatabase.html). Facial images of participants are redacted from the published report.

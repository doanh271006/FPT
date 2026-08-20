# FPT
# CAREBOT — Judge Q&A Prep
## 24 Questions · Team DMT · IoT Challenge 2026

Customize every answer with your actual measured numbers before presenting — placeholders below are marked `[...]`.

---

## Technical Architecture

**1. Why 5 IMUs instead of 1 or 2?**
A single IMU can only capture posture at one point. Five sensors along the spine (cervical, upper/lower thoracic, lumbar, sacral) let the model reconstruct the overall spinal curve, which is what actually correlates with risk — not just the angle of one segment.

**2. Why edge AI instead of running inference in the cloud?**
Three reasons: privacy (raw sensor data never leaves the device), latency (posture correction needs to happen in real time, not after a network round trip), and reliability (works with no or intermittent connectivity, which is common in eldercare and hospital settings).

**3. What's the accuracy of your posture classification model?**
State your actual current numbers here, and be upfront about the gap between random-split and leave-one-person-out (LOPO) cross-validation if asked — it's a sign of rigor, not a weakness, to flag it yourself. `[Insert current LOPO accuracy]`

**4. What's a leave-one-person-out (LOPO) validation, and why does it matter?**
Random train/test splits let the model see the same person's data on both sides, which inflates accuracy. LOPO holds out one person's data entirely for testing, which is a realistic estimate of how the model performs on someone it has never seen — the metric that actually matters for a product used by new patients.

**5. Why INT8 quantization instead of running the full float32 model?**
INT8 cuts model size and inference time significantly on microcontroller-class hardware, which is required for real-time, always-on operation on the EFR32MG26. There's a small accuracy trade-off versus float32, which we measure explicitly rather than assume away.

**6. How does the robot avoid obstacles and navigate safely?**
`[Describe your actual navigation stack — e.g., ultrasonic/IR sensors, PID-based obstacle avoidance, any SLAM/mapping if used]`. Speed is capped near patients and a manual override/emergency stop is always available.

**7. What happens if the ESP32 or the EFR32 loses power mid-session?**
`[Describe your actual failure handling — does it fail safe, log locally, alert on reconnect?]`

**8. How do you handle sensor noise or a loose/misplaced IMU?**
`[Describe calibration/validation steps — e.g., ESP32-side sanity checks before data is even sent, as per your architecture decision to offload validation to the ESP32]`

---

## Clinical & Regulatory

**9. Is CAREBOT a medical device? Does it need FDA/regulatory clearance?**
CAREBOT is positioned as a wellness and assistance device, not a diagnostic one — it doesn't make clinical decisions. Every meaningful escalation ends with a human caregiver confirming and acting. If we move toward diagnostic-adjacent claims later, that would require a formal regulatory pathway, which is on the longer-term roadmap, not a current claim.

**10. Have you validated this with real patients or a clinical partner?**
`[Answer honestly based on your actual current stage — lab prototype vs. pilot vs. none yet. Judges respect honesty here far more than overclaiming.]`

**11. What about false positives — the robot showing up when it's not needed?**
We use threshold tuning and a sustained-duration requirement (a brief posture change doesn't trigger an alert) rather than reacting to single-frame readings, which reduces false triggers substantially.

**12. How do you handle patient privacy and data security?**
Edge inference means raw sensor data is processed on-device and doesn't need to leave it for the core posture/medication logic to work. `[Add specifics on storage, encryption, or data retention if you have them.]`

**13. What about liability if the robot fails to catch a real medical event?**
The system is explicitly framed as a support tool that augments, not replaces, human caregivers — it doesn't remove the existing care pathway, it adds an additional layer of monitoring and assistance on top of it.

---

## Competition & Market Positioning

**14. How is this different from existing posture wearables or fall-detection devices on the market?**
Most existing products stop at detection — an alert on a phone or dashboard. CAREBOT closes the loop with physical action: the robot itself responds, rather than relying on a human to see a notification and act on it in time.

**15. What's your total addressable market?**
Eldercare and assisted living, hospital patient monitoring, and workplace wellness are the three segments we're targeting — frame this as directional market sizing, not a validated forecast, unless you have real sourced numbers.

**16. Who is your actual first customer / pilot target?**
`[Name a realistic first segment — e.g., a specific eldercare facility type or hospital ward — even if no formal partnership exists yet.]`

**17. What's your business model?**
`[Hardware sale, subscription/SaaS for the AI + monitoring layer, per-facility licensing — describe your actual intended model.]`

**18. How do you compete against large medtech or robotics companies entering this space?**
Our advantage is the integration itself — wearable, environmental sensing, and a mobile actuator working as one closed-loop system, purpose-built for edge operation. Larger players tend to specialize in one layer (wearables or robotics) rather than the full loop.

---

## Business Model & Scaling

**19. How does this scale from one prototype robot to a full facility deployment?**
The architecture is designed so per-patient calibration and thresholds generalize across a fleet rather than being hand-tuned per unit — the roadmap moves from single-robot pilots to multi-robot coordination for facility-wide coverage.

**20. What's the cost per unit, and is it realistic for healthcare budgets?**
`[Insert your actual/estimated BOM cost if you have one. If not, be honest that formal costing is a next step, and reference the hardware — MPU6050s, ESP32, EFR32MG26, RPi4 — as relatively low-cost, widely available components.]`

**21. What's your manufacturing or production plan beyond prototype stage?**
`[Answer based on your actual stage — this is a fair question to answer honestly as "next stage of the roadmap" if you're pre-manufacturing.]`

---

## Team Expertise & Timeline

**22. How long have you been working on this, and what's already built vs. planned?**
Be precise: the 5-IMU posture-monitoring subsystem is the most mature, working component. Medication assistance and respiratory risk prediction are earlier-stage / roadmap items — say this directly rather than blurring the line.

**23. What does each team member own, and why is this team equipped to build it?**
Nguyễn Đức Hùng (AI/Vision), Tâm (Embedded/IoT), Anh Quân (Simulation & Web), Trần Bình Minh (Hardware), Nguyễn Đăng Doanh (Mechanical Design) — the team covers the full sensing-to-actuation stack, which is exactly what a physical AI system requires across disciplines.

**24. What would you do with the next 3–6 months if you advanced further in this competition?**
`[Give 2–3 concrete next steps — e.g., closing the LOPO generalization gap with more subjects and data augmentation, a structured pilot conversation, expanding the respiratory-risk use case from concept to working demo.]`

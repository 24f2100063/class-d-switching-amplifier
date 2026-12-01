# Class D Switching Amplifier — Design & Simulation Notes

Design and LTspice simulation study of a **Class D switching power amplifier** completed as part of undergraduate electronics coursework at IIT Madras.

---

## Architecture Overview

```text
Audio Input Signal ──▶ [ Comparator / PWM Stage ] ──▶ [ Switching Output Stage ] ──▶ [ LC Low-Pass Filter ] ──▶ Load
                             ▲
                 Triangle Wave Carrier
```

### Key Stages
1. **Carrier & PWM Generation:**
   - A high-frequency triangle carrier wave ($f_{sw} \gg f_{audio,max}$) is compared against the input signal using an analog comparator.
   - Instantaneous duty cycle $D(t)$ varies linearly with the input amplitude:
     $$D(t) = \frac{1}{2} + \frac{v_{in}(t)}{2 V_{tri,peak}}$$
2. **Switching Output Stage:**
   - Power switches alternate between supply rails rather than operating in the linear/active region, reducing static $I \cdot V$ dissipation compared to Class A/AB topologies.
3. **LC Low-Pass Reconstruction Filter:**
   - Demodulates the high-frequency PWM train back into an amplified analog output with cutoff placed above the audio band and well below $f_{sw}$:
     $$f_c = \frac{1}{2\pi\sqrt{LC}}$$

---

## Simulation Methodology (LTspice)
- **Transient Analysis (`.tran`):** Verified comparator switching thresholds, PWM duty-cycle modulation across input amplitudes, and output ripple attenuation after filtering.
- **Key Trade-offs Analyzed:**
  - Higher switching frequency reduces LC filter size and output ripple, at the cost of increased switching losses.
  - Dead-time / transition behavior is critical to prevent shoot-through in complementary switching stages.

---

## Tools Used
- **LTspice** (SPICE Transient Analysis)

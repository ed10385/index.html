# EMT 5203: 2D Stress & Strain Rosette Analyzer

**Institution:** Dedan Kimathi University of Technology  
**Program:** BSc Mechatronic Engineering  
**Course:** EMT 5203 — Experimental Stress Analysis (2026/2027)  

> **Live Interactive Application:** [Launch the Interactive Web App](./index.html) *(replace with your full `https://<username>.github.io/<repo-name>/` URL after enabling GitHub Pages)*

---

## 1. Project Overview

This repository contains an interactive, zero-dependency web application for:
1. **Two-Dimensional (2D) Stress Analysis** — Computes principal stresses, principal directions, maximum in-plane shear stress, and transformed normal/shear stresses on an arbitrary plane $\theta$, visualized with an interactive **Mohr's circle** and **rotated stress element**.
2. **Strain Rosette Analysis** — Supports **Rectangular ($0^\circ, 45^\circ, 90^\circ$)** and **Delta ($0^\circ, 60^\circ, 120^\circ$)** strain rosettes, converting measured microstrains ($\mu\varepsilon$) into Cartesian strains, principal strains/directions, and principal stresses under plane stress.

---

## 2. Sign Conventions & Assumptions

### Sign Conventions
* **Normal stress ($\sigma_x, \sigma_y$) & strain ($\varepsilon_x, \varepsilon_y$):** Positive ($+$) in tension, negative ($-$) in compression.
* **Shear stress ($\tau_{xy}$):** Positive ($+$) when acting upward on the $+x$ face (counterclockwise couple on the right face).
* **Plane rotation angle ($\theta$):** Positive ($+$) counterclockwise (CCW) from the $+x$ axis.
* **Mohr's circle:** Normal stress $\sigma$ is plotted horizontally (positive right), and shear stress $\tau$ is plotted vertically (**positive downward**) so that a CCW element rotation $\theta$ corresponds to a CCW rotation $2\theta$ on Mohr's circle.

### Core Assumptions
* The material is **homogeneous, isotropic, and linearly elastic**.
* The body is in a state of **plane stress** ($\sigma_z = \tau_{xz} = \tau_{yz} = 0$).
* Deformations are small (infinitesimal strain theory).
* Measured strains are entered in microstrain ($1\ \mu\varepsilon = 10^{-6}$), Young's modulus $E$ in GPa, and stresses are reported in MPa.

---

## 3. Governing Equations

### A. 2D Stress Transformation
$$\sigma_{x'} = \frac{\sigma_x + \sigma_y}{2} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)$$

$$\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)$$

$$\sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}, \qquad R = \tau_{\max} = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$

$$\sigma_1 = \sigma_{\text{avg}} + R, \qquad \sigma_2 = \sigma_{\text{avg}} - R, \qquad \theta_p = \frac{1}{2}\operatorname{atan2}(2\tau_{xy},\ \sigma_x - \sigma_y)$$

### B. Strain Rosettes
* **Rectangular ($0^\circ, 45^\circ, 90^\circ$):**
  $$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)$$
* **Delta ($0^\circ, 60^\circ, 120^\circ$):**
  $$\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2(\varepsilon_b + \varepsilon_c) - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)$$

### C. Principal Strains & Stresses (Plane Stress)
$$\varepsilon_{1,2} = \frac{\varepsilon_x + \varepsilon_y}{2} \pm \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}, \qquad \theta_p = \frac{1}{2}\operatorname{atan2}(\gamma_{xy},\ \varepsilon_x - \varepsilon_y)$$

$$\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1)$$

---

## 4. Validation Scenarios (Hand Calculation vs. App)

| Scenario | Inputs | Expected (Hand Calc) | App Output | Status |
| :--- | :--- | :--- | :--- | :--- |
| **2D Stress 1** *(General)* | $\sigma_x=80$, $\sigma_y=-40$, $\tau_{xy}=25$ MPa, $\theta=30^\circ$ | $\sigma_1=85.00$, $\sigma_2=-45.00$ MPa, $\tau_{\max}=65.00$ MPa, $\theta_p=11.31^\circ$, $\sigma_{x'}=71.65$, $\tau_{x'y'}=-39.46$ MPa | Exact match | Pass |
| **2D Stress 2** *(Pure Shear)* | $\sigma_x=0$, $\sigma_y=0$, $\tau_{xy}=50$ MPa, $\theta=45^\circ$ | $\sigma_1=50.00$, $\sigma_2=-50.00$ MPa, $\tau_{\max}=50.00$ MPa, $\theta_p=45.00^\circ$, $\sigma_{x'}=50.00$, $\tau_{x'y'}=0.00$ MPa | Exact match | Pass |
| **Rectangular Rosette** | $\varepsilon_a=400$, $\varepsilon_b=100$, $\varepsilon_c=-200\ \mu\varepsilon$; $E=200$ GPa, $\nu=0.3$ | $\varepsilon_x=400$, $\varepsilon_y=-200$, $\gamma_{xy}=0\ \mu\varepsilon$; $\sigma_1=74.73$ MPa, $\sigma_2=-17.58$ MPa | Exact match | Pass |
| **Delta Rosette** | $\varepsilon_a=300$, $\varepsilon_b=300$, $\varepsilon_c=300\ \mu\varepsilon$; $E=70$ GPa, $\nu=0.33$ | $\varepsilon_x=300$, $\varepsilon_y=300$, $\gamma_{xy}=0\ \mu\varepsilon$; $\sigma_1=\sigma_2=31.34$ MPa | Exact match | Pass |

---

## 5. How to Run Locally or Deploy on GitHub Pages

1. **Local:** Download or clone this repository and double-click `index.html` to open it in any modern browser.
2. **GitHub Pages:**
   * Place `index.html` and `README.md` at the **root** of your public repository.
   * Go to **Settings → Pages → Build and deployment**.
   * Set **Source** to `Deploy from a branch`, **Branch** to `main`, and folder to `/ (root)`, then click **Save**.
   * Your live site will be available at `https://<username>.github.io/<repo-name>/`.

---

## 6. Repository Structure

```text
├── index.html   # Interactive 2D stress & strain rosette web application
└── README.md    # Documentation, equations, sign conventions, and validation

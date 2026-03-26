# Design System Strategy: EV Pulse India

## 1. Overview & Creative North Star: "The Kinetic Cockpit"
The Creative North Star for this system is **The Kinetic Cockpit**. We are not building a standard utility app; we are designing a high-performance heads-up display (HUD) for the next generation of Indian EV drivers. 

To break the "template" look, this system rejects the flat, static grid. Instead, we utilize **Intentional Asymmetry**—where data visualizations might bleed off the edge of a container—and **Layered Depth**, treating the screen as a three-dimensional space of stacked glass and light. The interface should feel like it is powered by the vehicle’s own battery: humming, glowing, and precision-engineered.

---

## 2. Color Architecture & Luminous Theory
Our palette moves away from "flat UI" into a realm of "tonal atmosphere."

### Core Palette (Material Design Mapping)
- **Primary (EV Green):** `#3fe56c` (Active state/Charging)
- **Secondary (Deep Indigo):** `#bdc2ff` (Accent/Navigation)
- **Surface (Deep Navy/Black):** `#131313`
- **Error (Danger Red):** `#ffb4ab`
- **Tertiary (Warning Amber):** `#ffb996`

### The "No-Line" Rule
Sectioning must never be achieved with 1px solid borders. Boundaries are defined by:
1.  **Tonal Transitions:** Moving from `surface-container-lowest` (#0e0e0e) to `surface-container-low` (#1c1b1b).
2.  **Luminous Shadows:** Using a 12px blur backdrop on elements to "lift" them from the background.

### Glassmorphism & Surface Hierarchy
We utilize a "Stacking Principle." A card is not just a box; it is a lens.
- **Base:** `background` (#131313)
- **Nested Card:** `surface-container` (#201f1f) at 80% opacity with a **12px backdrop-blur**.
- **Signature Texture:** Apply a 15% opacity radial gradient of `primary` (#3fe56c) in the top-right corner of the dashboard to simulate an "electric glow" from the hardware.

---

## 3. Typography: The Editorial Tech-Stack
We contrast the geometric precision of Space Grotesk with the utilitarian clarity of Inter.

- **Display (Space Grotesk):** Large, tracking-compressed headlines (`display-lg`: 3.5rem). Used for "Range Remaining" or "Battery %." It conveys high-tech authority.
- **Body (Inter):** Used for all functional reading (`body-md`: 0.875rem). It provides a neutral, highly readable counterpoint to the aggressive headings.
- **Monospace (JetBrains Mono):** Reserved strictly for technical data—lat/long coordinates, VIN numbers, and charging speeds (kW). This reinforces the "automotive diagnostic" feel.

---

## 4. Elevation & Depth: Tonal Layering
In the "Kinetic Cockpit," depth replaces structure.

- **The Layering Principle:** Instead of shadows, use the Surface scale. Place a `surface-container-highest` (#353534) button on a `surface-container-low` (#1c1b1b) card. The shift in value creates a natural tactile lift.
- **The "Ghost Border" Fallback:** If a container requires a boundary (e.g., a map overlay), use the `outline-variant` (#3c4a3c) at **15% opacity**. It should feel like a faint reflection on glass, not a drawn line.
- **Ambient Shadows:** For floating action buttons, use a shadow color derived from `secondary-container` (#343d96) at 8% opacity with a 32px blur. This creates a "glow" rather than a "drop shadow."

---

## 5. Component Logic

### Buttons: High-Voltage Interaction
- **Primary:** Gradient fill from `primary` (#3fe56c) to `primary-container` (#00c853). Roundedness: `xl` (1.5rem).
- **Secondary:** Transparent background with a `Ghost Border`. Text in `primary-fixed`.
- **States:** On press, apply a 2px inner-glow of `primary-fixed` to simulate a physical mechanical "click."

### Cards: The HUD Module
- **Rule:** No dividers. Separate content using `spacing-6` (1.5rem) or by nesting a `surface-container-high` module inside a `surface-container` base.
- **Corner Radius:** Fixed at `lg` (1rem/16px) for all primary cards to maintain a sleek, modern automotive silhouette.

### Inputs & Search
- **Styling:** `surface-container-lowest` background with a bottom-only `Ghost Border`.
- **Focus State:** The border transitions to a 2px `primary` glow, and the text uses `JetBrains Mono` to emphasize data entry precision.

### Charging Progress (Unique Component)
- **Visual:** Use a non-linear, thick stroke (8px) using a gradient of `primary` to `secondary`. Add a `primary-fixed` glow filter (blur: 4px) to the progress head to make it look like "moving energy."

---

## 6. Do’s and Don’ts

### Do
- **Do** use `secondary-fixed-dim` for "inactive" dashboard icons to keep them visible but recessed.
- **Do** lean into asymmetry. If a graph of power consumption is shown, let it bleed to the very edge of the screen.
- **Do** use automotive silhouettes in `on-surface-variant` (#bbcbb8) at 30% opacity as background watermarks for vehicle-specific screens.

### Don’t
- **Don’t** use pure white (#FFFFFF). Use `text-primary` (#E0E0E0) to prevent "retina burn" in dark environments.
- **Don’t** use standard Material shadows. All elevation must be tonal or glow-based.
- **Don’t** use traditional "List Dividers." If you need to separate two items, use a background shift (e.g., alternating between `surface-container-low` and `surface-container-lowest`).

### Accessibility Note
Ensure all `primary` on `surface` combinations maintain a 4.5:1 contrast ratio. While the "Kinetic Cockpit" is atmospheric, the range data must be legible in direct sunlight when the user is outside their vehicle.
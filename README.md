# Fire Evacuation Simulation (NetLogo)

## 📌 Introduction
This project is an agent-based model built in **NetLogo** that simulates the evacuation process of people from a building during a fire emergency. It incorporates realistic human behaviors, including panic mechanics, risk of falling/injury, and family-based rescue operations.

## ⚙️ Features & Mechanics
* **Fire Spread Simulation:** Fire (red patches) spreads dynamically across the floor (white patches) based on a configurable spread rate.
* **Panic & Evacuation:** Passengers (blue) wander normally until they detect fire within a specific radius. Once detected, they enter a panic state (yellow) and pathfind toward the nearest exit (green patches).
* **Injury Mechanics:** During evacuation, passengers have a probability of tripping and falling (violet). Fallen passengers cannot move and rely on rescue.
* **Family Rescue System:** Passengers are grouped into families. If `enable-rescue?` is activated, family members will attempt to locate and rescue their fallen relatives (cyan) and guide them to safety.
* **Mortality:** If the fire reaches a passenger before they escape, they will unfortunately perish (black).

## 🎨 Color Legend
* 🔵 **Blue:** Normal passenger wandering.
* 🟡 **Yellow:** Evacuating / Panicking passenger.
* 🟣 **Violet:** Fallen / Injured passenger.
* 🩵 **Cyan:** Family member actively rescuing someone.
* ⚫ **Black (Turtle):** Deceased passenger.
* 🟩 **Green (Patch):** Safe Exits.
* 🟥 **Red (Patch):** Fire.
* ⬛ **Black (Patch):** Walls / Boundaries.

## 🚀 How to Run
1. Download and install [NetLogo](https://ccl.northwestern.edu/netlogo/).
2. Open the `.nlogo` file in the NetLogo environment.
3. Adjust the UI parameters:
   * `initial-number-of-passengers` (Slider)
   * `fire-spread-rate` (Slider)
   * `enable-rescue?` (Switch)
4. Click **Setup** to initialize the building, exits, and passengers.
5. Click **Go** to run the simulation.

# Calibration Procedure Before a 3D Print (Klipper)

> 🇩🇪 [Deutsche Version (README.de.md)](README.de.md)

Developed for the Klipper environment, but in principle extendable to many other 3D printing systems.

## Benefits at a Glance
- **Practically 100% part bed adhesion** (assuming normal technical condition of the printer)
- **Significant time and filament savings** due to fewer failed prints
- **No forceful scraping of filament** off the build plate — properly tuned first layers and purge lines release cleanly without damaging PEI or glass surfaces
- **Protection of the build plate** against nozzle scratches resulting from an overly low Z zero point
- **No mechanical modifications required** — implemented entirely through Klipper configuration and macros

## Prerequisites & Safety Notes
- Klipper base setup with `PAUSE` and `RESUME` properly configured in `printer.cfg`
- Dedicated Z-adjust macros accessible through your user interface (e.g., Mainsail or Fluidd)
- Material-specific bed and nozzle printing temperatures configured and reached prior to final calibration
- **Safety Note:** Exercise extreme caution when probing, inspecting, or reaching near a heated nozzle or heated build plate. Use tweezers or appropriate protective equipment to clear purge material and allow components to cool if direct manual intervention is required.

## Conventional Preparation vs. Optimized Workflow
The standard pre-print preparation workflow typically executes in a rigid, non-adaptive sequence:
1. A full-surface bed mesh is probed regardless of part size.
2. A generic purge line is laid down.
3. The print starts immediately without intermediate validation.

| Issue Area | Conventional Approach Impact | Optimized Workflow Improvement |
| :--- | :--- | :--- |
| **Probing Overhead** | Unnecessary time spent probing coordinates outside the actual part footprint. | Adaptive bed meshing probes only the bounding box plus a minimal buffer. |
| **Defect Detection** | First-layer adhesion and flow issues are identified too late, often after several layers. | Early manual verification at the purge step allows immediate correction. |
| **Scrap & Damage** | Print failures, detached prints, or nozzle bed strikes result in surface wear and lost filament. | Live micro-adjustments protect the print surface and ensure consistent adhesion. |

## Step-by-Step Procedure
1. **Generate an Adaptive Bed Mesh**  
   Create an adaptive mesh confined to the part footprint (for example, utilizing a 1 × 1 cm grid density or parameters adapted to current print demands), extended by a +5 mm safety bounding margin around the part shadow.  
   ![Adaptive calibration scan](assets/en/fig1-adaptive-scan.png)

2. **Extrude Test / Purge Line**  
   Print a dedicated test or purge line adjacent to the print zone to verify positive extrusion and establish uniform initial filament flow.

3. **Pause & Position Printhead**  
   Automatically trigger a pause sequence. Park the printhead at coordinates `X2 Y2 Z20` to allow safe, unobstructed manual cleaning of the nozzle tip. Remove the detached purge line cleanly during this pause window.

4. **Initiate Z-Adjust Routine**  
   Open the control interface and trigger the **Z-Adjust Test** routine.  
   ![Z-Adjust Test](assets/en/fig2-z-adjust-test.png)

5. **Inspect First-Layer Height**  
   Carefully measure or visually verify the clearance and first-layer contact geometry.

6. **Confirm Height (If Accurate)**  
   If the measured clearance meets specifications, save and finalize the offset using **Z adjust accept**.  
   ![Z adjust accept](assets/en/fig3-z-adjust-accept.png)

7. **Tune Offset (If Adjustment is Required)**  
   - If clearance is excessive, select **Z adjust down** to lower the nozzle closer to the build plate.
   - If clearance is restricted, select **Z adjust up** to elevate the nozzle away from the build plate.
   - Increments can be selected using the interface drop-down ranging from `0.05 mm` to `0.20 mm`.  
   ![Z adjust down / up](assets/en/fig4-z-adjust-down-up.png)

   **Note on "Z ADJUST SKIP":** If you are confident that your printer is already well-calibrated and you want to skip the calibration procedure for this print, simply press the **"Z ADJUST SKIP"** button.

8. **Resume Print Execution**  
   Resume the print job via the web interface button or assigned keyboard shortcut (e.g., Enter, depending on client configuration).

## Acknowledgements
Many thanks to **Alphabet** and **Microsoft** for the support in developing, structuring, and writing this article with the help of their AI assistants **Gemini** and **Copilot**.

## Licensing & Rights Notice
Copyright remains with the original author. Sharing, adaptation, and reuse are permitted under appropriate attribution:
- Documentation is shared under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license.
- Accompanying Klipper macros and configuration scripts are provided under the **MIT License**.

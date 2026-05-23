# Scaffold-Integrated Stimulator Module (SISM)
## Stent and Valve-Integrated Cardiac Support

### 1. Scope
This specification defines the architecture and integration protocols for a miniature, leadless pacing module (SISM) designed for attachment to **expandable medical scaffolds**, including but not limited to:
*   Transcatheter Aortic Valve Replacement (TAVR/TAVI) frames.
*   Vascular and endovascular stents.
*   Annuloplasty rings and structural heart scaffolds.

### 2. Architectural Architecture: Rigid-Flex Hybrid Design
To enable the module to undergo high-ratio diameter compression (crimping) and subsequent expansion alongside the host scaffold, the SISM utilizes a multi-segment hybrid body:

*   **The Command Core (Rigid):** A hermetic, biocompatible housing (Titanium Grade 5 or Alumina Ceramic). This section contains the standalone energy source (primary battery) and the micro-electronic logic (ASIC/Microcontroller).
*   **The Conformal Array (Flexible):** An integrated extension fabricated from thin-film flexible substrates (Polyimide, Liquid Crystal Polymer, or Reinforced Silicone). This extension carries the sensing and stimulation electrodes.
*   **Strain-Isolating Transition:** The rigid core and flexible array are joined via a transition zone engineered to decouple mechanical stress. This allows the flexible array to follow the host strut's deformation without compromising the hermetic seal of the rigid core.

### 3. Mounting & Integration Protocols (Stent/Valve Struts)
The SISM is designed for modular integration with the host scaffold’s structural members (struts). To ensure structural integrity and legal freedom to operate, the following mounting protocols are defined:

#### Protocol A: Single-Strut Linear Mounting
The SISM rigid core features a longitudinal mounting channel (e.g., a C-clip or snap-fit groove). The module is attached exclusively to a **single linear strut member**. 
*   **Strategic Detail:** The attachment intentionally avoids the scaffold’s vertices, peaks, or nodes. This ensures that the pacer logic is not subjected to the concentrated bending forces that occur at strut junctions during expansion.

#### Protocol B: Intra-Scaffold Cell Suspension (The Bridge)
The module is suspended within the open volume of a single scaffold cell (e.g., a diamond-shaped cell). 
*   **Mechanical Logic:** The rigid core is mounted horizontally or diagonally between two parallel or adjacent struts. The flexible "tail" or array can then wrap around secondary struts for redundant stability. This "floating" position utilizes the "dead space" within the scaffold to minimize the total device profile during catheter delivery.

#### Protocol C: Soft-Tissue/Skirt Interface
In valvular applications, the module is integrated into the scaffold’s non-metallic components. This includes tucking the rigid core into a pocket in the valve skirt (Pericardium or PET fabric) or weaving the flexible conformal array through the textile mesh.

### 4. Logic & Power
*   **Modality:** Standalone closed-loop VVI.
*   **Sensing:** Real-time R-wave detection via volume conduction or direct tissue interface.
*   **Power Source:** Onboard high-energy primary battery chemistry (e.g., Lithium Carbon Monofluoride), optimized for a duty cycle of 14 to 60 days of continuous monitoring and demand pacing.

### 5. Technical Foundations (Prior Art)
This specification builds upon and combines established, public-domain concepts in leadless stimulation and scaffold-integrated electronics, including:
*   **ATS Medical (US5487760):** Electronic circuitry integrated with heart valve prostheses.
*   **Rasor Associates (US3835864):** Self-contained intra-cardiac stimulators.
*   **Medtronic (US5814089):** Stent-mounted leadless multisite stimulation.
*   **Solem (US9155479):** Kinetic and scaffold-based power/fixation.


### Drawings: 
#### The Hybrid Pacer Architecture
*Establish the relationship between the rigid core and the flexible electrode tail.*

```text
[ FIGURE 1: HYBRID CORE-TAIL ARCHITECTURE ]

       __________________________          ___________________
      |                          |        /                  /
      |      RIGID SECTION       |       /   FLEX SECTION   /
      | (Battery, ASIC, Shield)  |      /   (Polyimide/Si) /
      |__________________________|_____/__________________/
      (A)                        (B)   (C)                (D)

 KEY:
 (A) Hermetic Titanium/Ceramic Housing.
 (B) Transition Zone: Stress-decoupled hinge/pivot point.
 (C) Flexible substrate containing OVC (conductance) traces.
 (D) Integrated sensing/pacing electrodes (Pt-Ir).
```


#### The "Hitchhiker" Clip
*Strategy: Avoid the high-strain stent peaks (nodes) by attaching to a single vertical strut.*

```text
[ FIGURE 2: LONGITUDINAL SINGLE-STRUT MOUNT ]

         / \                / \            <-- Stent Peak (VOID/NO ATTACHMENT)
        /   \              /   \
       |     |            |     |
       |  |  |            |     |
       | [X] | <----------|-----|--------- RIGID PACER
       | [X] |            |     |          Attached to middle of strut
       | [X] | <----------|-----|--------- C-CHANNEL CLIP (Snap-fit)
       |  |  |            |     |
        \   /              \   /
         \ /                \ /            <-- Stent Peak (VOID/NO ATTACHMENT)

 STRATEGIC CLAIM: Attachment occurs exclusively on the non-vertex linear 
 portion of the frame to decouple pacing electronics from node-expansion strain.
```

#### The "Diamond Bridge"
*Strategy: Suspend the pacer in the "dead space" of a diamond cell to allow for maximum crimping flexibility.*

```text
[ FIGURE 3: CELL-CENTERED HORIZONTAL BRIDGE ]

             Peak
             / \
            /   \
    Node --*-----*-- Node
 (Lateral) | [R] |   (Lateral)
           | [I] |
           | [G] | <--- Pacer sits in the middle of the cell volume
           | [I] |
           | [D] |
    Node --*--|--*-- Node
            \ | /
             \|/ <----- FLEX TAIL wraps around lower lateral nodes
             Peak       for secondary stability.

 STRATEGIC CLAIM: The rigid body is suspended within the interior volume of 
 a single stent cell, bridging the lateral nodes rather than the vertical peaks.
```

#### The "Skirt Pocket"
*Strategy: Utilize the fabric/pericardium layer of the TAVR valve as the mechanical holster.*

```text
[ FIGURE 4: INTRA-SKIRT SEWING CUFF INTEGRATION ]

       | \     / |
       |  \   /  |
   ____|___\_/___|____  <-- Top of Valve Skirt (Pericardium/PET)
  |    |         |    |
  | POCKET [###] |    | <-- Pacer is inserted into a laser-cut or 
  |________[###]_|____|     stitched pocket in the valve skirt.
       |   [###] |
       |  /     \| <------- Rigid Core is protected by skirt tissue.
       | /       \
```

#### The Hybrid Advantage (Crimping State)
*Strategy: Show how the flex section allows the pacer to "curve" while inside the delivery catheter.*

```text
[ FIGURE 5: DEFORMATION PROFILE DURING DELIVERY ]

   [ EXPANDED STATE ]             [ CRIMPED STATE ]
   (Fixed to Valve)               (Inside 14Fr Catheter)

         |  |                           | |
         | RIGID                        | | <-- Rigid Core (Titanium)
         |  |                           | |
          \ \                           | | <-- Flex Section curves to
           \ FLEX tail                   | |     follow catheter wall.
            \ \                         | |
```


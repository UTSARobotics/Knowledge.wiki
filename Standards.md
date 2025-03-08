# Unit Standards

![Flinn Scientific table of SI units](https://www.flinnsci.com/globalassets/flinn-scientific/all-product-images-rgb-jpegs/ap6899_basicsiunitsandprefixeschart_48x32.jpg)

## 🚧 Under Construction 🚧  

This section is currently **under development**. We are actively working on updating this content, so check back soon!  

For more information or to reach out to the team, **join our Discord**:  
[![Join Us on Discord](https://img.shields.io/badge/Join_Us_on_Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/mS8N3CVfz3)  

**Stay tuned! 🚀**  


---

# 3D Printing Standards

## For PLA prints:
PLA is a great material for experimentation and prototypes, all parts should be printed in PLA first to check their dimensions and manufacturability. **NEVER PRINT IN AN EXOTIC FILAMENT FOR THE FIRST PRINT!!**

Below is the standard slicer settings for all PLA prints. Follow these unless you specifically need to change them.
| Parameter                      | Value       | Unit  |
|--------------------------------|-------------|-------|
| **Nozzle Diameter**            | 0.4         | mm    |
| **Layer Height/Quality**       |0.2/Draft quality| mm|
| **Extruder Temperature**       | 200-210     | °C    |
| **Bed Temperature**            | 60-65       | °C    |
| **Infill Type**                | Rectilinear | —     |
| **Infill Density**             | 15          | %     |
| **Wall Count**                 | 2           | layers |
| **Top & Bottom Surface Layers**| 3           | layers |

**Support Material** ------------------------------------------------------------------

For parts with steep overhangs over 45° Use support material by enabling it in the slicer
![Support Material Example](https://sybridge.com/wp-content/uploads/2023/05/FR_Illustrations_45degrees-1024x576.png)

### **Additional Considerations**:
- If using a cool plate use PVA glue
- If filament is brittle or old consider drying it before printing
- If printer is enclosed leave it closed while printing to minimize deformation
- PLA breaks down quickly in UV, keep the filament and prints away from direct sunlight

---

## For Carbon Fiber Nylon Prints:
Carbon fiber nylon is a strong, durable material ideal for high-performance applications. However, it requires special handling due to its cost, abrasive nature, and moisture sensitivity. **NEVER PRINT IN CARBON FIBER NYLON WITHOUT PROPER SETUP, AND VALIDATE YOUR PRINT WITH A CHEAPER FILAMENT BEFORE USING CF!!**  
Ensure your printer has a **hardened steel or ruby nozzle** and that the filament is **completely dry** before printing.

Below are the standard slicer settings for **carbon fiber nylon prints**. Follow these unless a specific adjustment is necessary.

| Parameter                      | Value          | Unit  |
|--------------------------------|----------------|-------|
| **Nozzle Diameter**            | 0.4            | mm    |
| **Layer Height/Quality**       | 0.2/draft      | mm    |
| **Extruder Temperature**       | 260-280        | °C    |
| **Bed Temperature**            | 60-80          | °C    |
| **Enclosure**                  | Required       | —     |
| **Dry Filament Required**      | Yes (Use Drybox) | —   |
| **Infill Type**                | Gyroid         | —     |
| **Infill Density**             | 20-30          | %     |
| **Wall Count**                 | 3-4            | layers |
| **Top & Bottom Surface Layers**| 4-5            | layers |

### **Support Material**  
For parts with steep overhangs over **45°**, enable support material in the slicer.  
Carbon fiber nylon requires **breakaway or dissolvable supports** (e.g., **PVA or HIPS**) for clean removability. Or if a multi material printer is available use another filament as support  

### **Additional Considerations**:
- **Hardened Nozzle Required**: Carbon fiber is highly abrasive; use a **hardened steel, ruby, or tungsten carbide nozzle**.
- **Filament Drying**: Store in a **sealed drybox with desiccant**. Dry at **80°C for 6+ hours** before printing.
- **Cooling Fan**: **Off or low (10-20%)** to prevent layer delamination.

# Hardware · Design Files

Todos los archivos de diseño y manufactura generados en **Altium Designer** se encuentran en la carpeta `HW_Package/` del repositorio.

| Archivo | Contenido |
| :--- | :--- |
| **[Esquemático (PDF)](https://github.com/victoriavbon/SwimCore/blob/main/HW_Package/Schematic/EsquematicoProyectoSMD_ESP.pdf)** | Esquemático completo Rev 1.0 (`EsquematicoProyectoSMD_ESP.pdf`) + Board Stack Report |
| **[BOM de Altium](https://github.com/victoriavbon/SwimCore/blob/main/HW_Package/BOM/Proyecto_Final_RegA_SMD.BomDoc)** | Lista de materiales exportada desde Altium (`Proyecto_Final_RegA_SMD.BomDoc`) |
| **[Paquete Gerber y DRC (ZIP)](https://github.com/victoriavbon/SwimCore/blob/main/HW_Package/Gerber/Project_Outputs_for_Proyecto_Final_RegA_SMD.zip)** | Archivos de fabricación (Gerbers, taladros NC Drill y reporte DRC) |

---

## Especificaciones de Manufactura de la PCB

| Parámetro | Valor |
| :--- | :--- |
| **Dimensiones** | $46\text{ mm} \times 29\text{ mm}$ |
| **Número de capas** | 2 capas (Top Layer `.GTL` / Bottom Layer `.GBL`) |
| **Archivos de máscara y serigrafía** | `.GTS`, `.GBS`, `.GTO`, `.GBO`, `.GTP`, `.GBP` |
| **Contorno de placa** | `.GKO` (Keep-Out Layer) |
| **Taladros (NC Drill)** | `PCB_Rev_SMD_Proy.TXT` |
| **Verificación de reglas** | `Design Rule Check - PCB_Rev_SMD_Proy.html` |

---

> **Aviso:** Este diseño de hardware se proporciona con fines académicos y de prototipado. Verifica siempre la polaridad de la pantalla OLED física antes de soldarla en `U5`.
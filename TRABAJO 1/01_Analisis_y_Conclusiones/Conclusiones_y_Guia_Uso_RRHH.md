# Dashboard de Recursos Humanos — Análisis, Conclusiones y Guía Rápida (Luz · ITLA)

## Cómo generar el archivo `.pbix` para subir a la plataforma (30 segundos)
1. Abre `Dashboard_RRHH_Luz.pbip` en **Microsoft Power BI Desktop**.
2. Pulsa **Actualizar** en la pestaña Inicio (carga `BD_Empleados.csv` y `BD_Sueldo.csv` automáticamente mediante el parámetro `pRutaDatos`).
3. Revisa las 3 páginas (`1. Resumen Ejecutivo`, `2. Análisis Salarial`, `3. Conclusiones Gerenciales`) y prueba los 4 filtros (`Departamento`, `Sexo`, `Estado`, `Posición`).
4. Ve a **Archivo → Guardar como → Archivo de Power BI (`.pbix`)** (por ejemplo: `Dashboard_RRHH_Luz.pbix`).
5. Sube ese `.pbix` a la plataforma del ITLA.

## Transformaciones clave en Power Query (Parte I)
- **Parámetro `pRutaDatos`:** evita rutas fijas en cada consulta.
- **Limpieza de `BD_Empleados`:**
  - Promover encabezados y filtrar IDs vacíos.
  - Quitar duplicados por `Employee Number`.
  - Recortar espacios (`Text.Trim` + `Text.Clean`): corrige `"Production       "` y `"Software Engineering     "` (de 7 valores sucios pasan a **6 departamentos reales**).
  - Corregir error ortográfico: `"Information Technlogy"` → `"Information Technology"`.
  - Corregir doble espacio en nombres (`"  "` → `" "`) y estandarizar sexo (`Female` → `Femenino`, `Male` → `Masculino`).
  - Renombrar columnas al español y cambiar tipos al final con configuración regional `"es-ES"` para `DOB` (`dd/MM/yyyy`).
- **Limpieza de `BD_Sueldo`:** promover encabezados, filtrar vacíos, quitar duplicados, renombrar `ID Empleado`, convertir `Sueldo` a entero (`Int64.Type`).

## 5 Conclusiones Gerenciales Fundamentadas (Parte 5)
1. **Concentración por departamento:** `Production` concentra la mayor plantilla con **73 empleados (37.6 %)** y **$4,506,838** en nómina, seguido por `Information Technology` (**40; 20.6 %**) y `Admin Offices` (**35; 18.0 %**).
2. **Posiciones con salarios más altos:** `Director` lidera tanto el salario máximo (**$144,000**) como el promedio (**$125,138**), seguido en promedio por `Engineer II` (**$102,960**) y `Manager` (**$100,209**). Los 8 empleados mejor pagados son Directores.
3. **Diferencia salarial por sexo:** Las mujeres son mayoría (**108; 55.7 %** vs. **86 hombres; 44.3 %**), pero su sueldo promedio (**$71,160**) es **10.1 % menor ($8,034/año)** que el masculino (**$79,194**).
4. **Distribución por estado:** El **93.3 % del personal (181/194)** trabaja en solo 3 estados: **TX (77; 39.7 %)**, **CA (53; 27.3 %)** y **MA (51; 26.3 %)**; los otros 13 estados tienen 1 empleado cada uno.
5. **Decisiones recomendadas para la gerencia:** Realizar auditoría de equidad salarial por puesto y sexo, reforzar retención en roles críticos (`Director`, `Engineer II`, `Sales`), y crear rutas de crecimiento para `Technician I` ($36,818 promedio) y `Administrative I` ($43,413).

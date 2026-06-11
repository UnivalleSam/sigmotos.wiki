# Control de Gestión del Valor Ganado (EVM) - Sprint 1

Este informe presenta el estado del proyecto al cierre del **Sprint 1** utilizando la metodología **EVM** (*Earned Value Management*). El análisis consolida el avance físico, el cumplimiento del cronograma y la eficiencia de los costos con base en los entregables registrados en la WBS, aplicando la regla estricta de ganancia **0/100** para mitigar riesgos de sobreestimación.

---

## 1. Tabla de Control de la WBS (EDT)

A continuación se presenta el desglose de los entregables desarrollados durante el Sprint 1, detallando el presupuesto planificado (**BAC**), el valor planificado al corte (**PV**), el valor ganado real (**EV**) y el costo real incurrido (**AC**):

| ID | Entregable / Historia de Usuario | Responsable | Estado | BAC ($) | PV ($) | EV ($) | AC ($) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.0** | Definir la estructura base del proyecto | Joseph David Herrera Libreros | H | 520.00 | 520.00 | 520.00 | 468.00 |
| **2.0** | Diseñar la estructura inicial de la base de datos | Joseph David Herrera Libreros | H | 600.00 | 600.00 | 600.00 | 450.00 |
| **3.0** | Crear el script SQL inicial con datos base | Jhonatan Andrés Diosa Garzón | H | 300.00 | 300.00 | 300.00 | 240.00 |
| **4.0** | Configurar el entorno de desarrollo del proyecto | Juan David Cuellar López | H | 400.00 | 400.00 | 400.00 | 360.00 |
| **5.0** | Documentar los contratos y lineamientos técnicos iniciales | César David Peñaranda Melo | H | 420.00 | 420.00 | 420.00 | 245.00 |
| **6.0** | Preparar los datos maestros iniciales del sistema | César David Peñaranda Melo | H | 300.00 | 300.00 | 0.00 | 225.00 |
| **7.0** | Implementar autenticación básica de usuarios internos | Samuel Escobar Rivera | EP | 640.00 | 640.00 | 0.00 | 240.00 |
| **8.0** | Implementar gestión inicial de usuarios, roles y permisos | Jhonatan Andrés Diosa Garzón | EP | 540.00 | 0.00 | 0.00 | 450.00 |
| **9.0** | Registrar clientes con validaciones de negocio | Jhonatan Andrés Diosa Garzón | EP | 420.00 | 0.00 | 0.00 | 330.00 |
| **10.0** | Registrar el ingreso de una motocicleta al taller | Samuel Escobar Rivera | EP | 640.00 | 0.00 | 0.00 | 320.00 |
| **11.0** | Crear una orden de trabajo básica a partir del ingreso | Samuel Escobar Rivera | EP | 720.00 | 0.00 | 0.00 | 440.00 |
| **12.0** | Registrar motocicletas asociadas a clientes | Juan David Cuellar López | EP | 420.00 | 0.00 | 0.00 | 240.00 |

*Nota sobre estados: H = Hecho (100% completado e ítems del DoD validados) \| EP = En Progreso (Avance parcial, EV = $0 bajo regla de crédito 0/100).*

---

## 2. Cuadro Maestro de Métricas e Indicadores Globales

Los siguientes indicadores clave resumen el rendimiento consolidado del equipo al cierre del Sprint 1:

| Indicador | Descripción / Fórmula | Valor | Interpretación del Estado |
| :--- | :--- | :---: | :--- |
| **BAC Total** | Presupuesto Total Planificado (*Budget At Completion*) | **$5,920.00** | Presupuesto base total asignado para la totalidad del Sprint 1. |
| **PV Total** | Valor Planeado acumulado (*Planned Value*) al corte | **$3,180.00** | Meta de trabajo que debió haberse completado según los plazos vigentes. |
| **EV Total** | Valor Ganado total acumulado (*Earned Value*) | **$2,240.00** | Valor real de las historias entregadas y validadas al 100%. |
| **AC Total** | Costo Real total incurrido (*Actual Cost*) | **$4,008.00** | Inversión financiera real en esfuerzo/horas del equipo. |
| **SV** | Varianza de Cronograma ($) $\rightarrow$ `EV - PV` | **-$940.00** | **Atraso en Cronograma:** El trabajo completado está por debajo de la meta planificada al corte. |
| **CV** | Varianza de Costo ($) $\rightarrow$ `EV - AC` | **-$1,768.00** | **Sobre costo:** Se ha gastado más presupuesto que el valor del software entregado. |
| **SPI** | Índice de Rendimiento del Cronograma $\rightarrow$ `EV / PV` | **0.70** | **Atraso (< 1.0):** El equipo avanzó a un ritmo del 70% de lo programado para este corte. |
| **CPI** | Índice de Rendimiento del Costo $\rightarrow$ `EV / AC` | **0.56** | **Eficiencia Crítica (< 1.0):** Por cada dólar invertido se generaron $0.56 de valor real. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$10,604.29** | Proyección del costo total del sprint si se mantiene la tendencia actual de rendimiento. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **$6,596.29** | Presupuesto restante proyectado para completar el alcance pendiente del Sprint 1. |

---

## 3. Gráficas de Control y Tendencia del Sprint 1

A continuación, se presentan los diagramas visuales de seguimiento continuo generados a partir de los datos de control consolidados del proyecto:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)
Muestra la trayectoria acumulada de los costos planificados, el valor real ganado por el software completado y los recursos devengados. La brecha creciente entre el AC y el EV visibiliza el sobrecosto del equipo, mientras que la distancia respecto al PV evidencia el desfase temporal en las entregas.

<p align="center">
  <img src= "https://github.com/user-attachments/assets/54a124ff-fec2-4fb5-8645-44417d211e92" alt="Gráfica Curva S - Sprint 1" width="85%" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)
Ilustra la velocidad de entrega del equipo aproximándose hacia el techo del alcance técnico determinado por la meta fija del BAC ($5,920.00). La separación de las líneas muestra las historias que se mantuvieron en estado de progreso ("EP") bajo el criterio estricto de ganancia.

<p align="center">
  <img src="https://github.com/user-attachments/assets/bf61b10a-6cb4-4951-8164-ba523eea8f52" alt="Gráfica Burnup Chart - Sprint 1" width="85%" />
</p>

---
---

# Control de Gestión del Valor Ganado (EVM) - Sprint 2

Este informe presenta el estado del proyecto al cierre del **Sprint 2** utilizando la metodología **EVM** (*Earned Value Management*). El análisis consolida el avance físico, el cumplimiento del cronograma y la eficiencia de los costos con base en los entregables registrados en la WBS, aplicando la regla estricta de ganancia **0/100** para mitigar riesgos de sobreestimación.

---

## 1. Tabla de Control de la WBS (EDT)

A continuación se presenta el desglose de los entregables desarrollados durante el Sprint 2, detallando el presupuesto planificado (**BAC**), el valor planificado al corte (**PV**), el valor ganado real (**EV**) y el costo real incurrido (**AC**):

| ID | Entregable / Historia de Usuario | Responsable | Estado | BAC ($) | PV ($) | EV ($) | AC ($) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.0** | Creacion Login - SignUp | Joseph David Herrera Libreros | H | 640.00 | 640.00 | 640.00 | 600.00 |
| **2.0** | Consultar estado de mantenimiento de la motocicleta | Joseph David Herrera Libreros | H | 320.00 | 320.00 | 320.00 | 288.00 |
| **3.0** | Registrar el ingreso de una motocicleta al taller | Juan David Cuellar López | H | 810.00 | 810.00 | 810.00 | 720.00 |
| **4.0** | Registrar motocicletas asociadas a clientes | Samuel Escobar Rivera | H | 544.00 | 544.00 | 544.00 | 476.00 |
| **5.0** | Creacion pagina principal | César David Peñaranda Melo | H | 368.00 | 368.00 | 368.00 | 299.00 |
| **6.0** | Dashboard de gestion para administradores | Joseph David Herrera Libreros | H | 1,080.00 | 1,080.00 | 1,080.00 | 990.00 |
| **7.0** | Implementación de Entidad, Repositorio y CRUD de Vehículos | Jhonatan Andrés Diosa Garzón | H | 936.00 | 936.00 | 936.00 | 884.00 |
| **8.0** | Servicio de consulta por placa para flujo de ingreso automatizado(OCR) | Jhonatan Andrés Diosa Garzón | H | 1,080.00 | 1,080.00 | 1,080.00 | 990.00 |
| **9.0** | Gestión de empleados (Solo admin) | César David Peñaranda Melo | H | 700.00 | 700.00 | 700.00 | 600.00 |
| **10.0** | Creacion de usuario (Solo admin) | Joseph David Herrera Libreros | H | 408.00 | 408.00 | 408.00 | 374.00 |
| **11.0** | Creacion de dashboard para gestionar todas las motocicletas registradas para cita | César David Peñaranda Melo | H | 600.00 | 600.00 | 600.00 | 570.00 |
| **12.0** | Crear una orden de trabajo básica a partir del ingreso | Juan David Cuellar López | EP | 360.00 | 360.00 | 0.00 | 180.00 |
| **14.0** | Pulir sistema de agendar/reservar mantenimiento o citas | Joseph David Herrera Libreros | EP | 552.00 | 552.00 | 0.00 | 230.00 |
| **15.0** | Asignación de Responsables | Juan David Perez Valencia | EP | 340.00 | 340.00 | 0.00 | 170.00 |
| **16.0** | Gestión de Estados de la Orden | Samuel Escobar Rivera | EP | 516.00 | 516.00 | 0.00 | 215.00 |

*Nota sobre estados: H = Hecho (100% completado e ítems del DoD validados) \| EP = En Progreso (Avance parcial, EV = $0 bajo regla de crédito 0/100).*

---

## 2. Cuadro Maestro de Métricas e Indicadores Globales

Los siguientes indicadores clave resumen el rendimiento consolidado del equipo al cierre de la fecha de corte (**22 de Mayo de 2026**):

| Indicator | Descripción / Fórmula | Valor | Interpretación del Estado |
| :--- | :--- | :---: | :--- |
| **BAC Total** | Presupuesto Total Planificado (*Budget At Completion*) | **$9,254.00** | Presupuesto base total asignado para la totalidad del Sprint 2. |
| **PV Total** | Valor Planeado acumulado (*Planned Value*) al corte | **$9,254.00** | Meta de trabajo que debió haberse completado según el cronograma. |
| **EV Total** | Valor Ganado total acumulado (*Earned Value*) | **$7,486.00** | Valor real de las historias de usuario entregadas y terminadas al 100%. |
| **AC Total** | Costo Real total incurrido (*Actual Cost*) | **$7,586.00** | Inversión financiera real en horas/esfuerzo del equipo de desarrollo. |
| **SV** | Varianza de Cronograma ($) $\rightarrow$ `EV - PV` | **-$1,768.00** | **Atraso temporal:** Equivalente al valor presupuestado de las historias no concluidas al cierre del Sprint 2. |
| **CV** | Varianza de Costo ($) $\rightarrow$ `EV - AC` | **-$100.00** | **Desviación menor:** Sobrecosto mínimo controlado en la ejecución del sprint. |
| **SPI** | Índice de Rendimiento del Cronograma $\rightarrow$ `EV / PV` | **0.81** | **Atraso (< 1.0):** El equipo avanzó a un ritmo del 81% de lo planeado originalmente en este sprint. |
| **CPI** | Índice de Rendimiento del Costo $\rightarrow$ `EV / AC` | **0.99** | **Excelente Eficiencia (~ 1.0):** Por cada dólar invertido, se obtuvo $0.99 de valor de software. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$11,439.56** | Proyección del costo final estimado si se mantiene la tendencia actual de rendimiento. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **$3,853.56** | Presupuesto restante estimado para completar el alcance pendiente del Sprint 2. |

---

## 3. Gráficas de Control y Tendencia del Sprint 2

A continuación, se presentan los diagramas visuales de seguimiento continuo generados a partir de los datos de control consolidados del proyecto:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)
Muestra la trayectoria acumulada de los costos planificados, el valor real ganado por el software completado y los recursos devengados. Nota la cercanía entre la curva del AC y la del EV, reflejando la alta eficiencia en costo (CPI=0.99), mientras la brecha con el PV expone el atraso técnico.

<p align="center">
  <img src="https://github.com/user-attachments/assets/32a5fb8b-1d7a-4ff7-b462-2845d945ec43" alt="Gráfica Curva S - Sprint 2" width="85%" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)
Ilustra la velocidad de entrega del equipo aproximándose hacia el techo del alcance técnico determinado por la meta fija del BAC ($9,254.00). La meseta final en el EV visibiliza las Historias 12, 14, 15 y 16 que quedaron en progreso.

<p align="center">
  <img src="https://github.com/user-attachments/assets/9bd2cd91-deed-45a3-b371-c1144b605e86" alt="Gráfica Burnup Chart - Sprint 2" width="85%" />
</p>

# Control de Gestión del Valor Ganado (EVM) - Sprint 3

Este informe presenta el estado del proyecto al cierre del **Sprint 3** utilizando la metodología **EVM** (*Earned Value Management*). El análisis consolida el avance físico, el cumplimiento del cronograma y la eficiencia de los costos con base en los entregables registrados en la WBS, aplicando la regla estricta de ganancia **0/100** para mitigar riesgos de sobreestimación.

---

## 1. Tabla de Control de la WBS (EDT)

A continuación se presenta el desglose de los entregables desarrollados durante el Sprint 3, detallando el presupuesto planificado (**BAC**), el valor planificado al corte (**PV**), el valor ganado real (**EV**) y el costo real incurrido (**AC**):

| ID | Entregable / Historia de Usuario | Responsable | Estado | BAC ($) | PV ($) | EV ($) | AC ($) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.0** | Pulir sistema de agendar/reservar mantenimiento o citas | Joseph David Herrera Libreros | H | 210.00 | 210.00 | 210.00 | 336.00 |
| **2.0** | Asignación de Responsables | Juan David Perez Valencia | H | 320.00 | 320.00 | 320.00 | 480.00 |
| **3.0** | Gestión de Estados de la Orden | Samuel Escobar Rivera | H | 220.00 | 220.00 | 0.00 | 352.00 |
| **4.0** | Gestión y Control del Calendario de Citas | Jhonatan Andres Diosa Garzon | H | 250.00 | 250.00 | 250.00 | 450.00 |
| **5.0** | Sincronización del estado de la Raspberry con el Sistema Central | César David Peñaranda Melo | H | 520.00 | 520.00 | 520.00 | 900.00 |
| **6.0** | Gestión de Stock y Repuestos en Tiempo Real | Juan David Cuellar López | H | 340.00 | 340.00 | 0.00 | 748.00 |
| **7.0** | Reserva Digital de Citas para Mantenimiento | Joseph David Herrera Libreros | H | 225.00 | 225.00 | 0.00 | 352.00 |

*Nota sobre estados: H = Hecho (Avance operativo completado) \| Aunque las historias 3, 6 y 7 muestran un avance físico del 90%, bajo la regla estricta de ganancia **0/100** cualquier ítem del DoD pendiente penaliza el Valor Ganado a $0.*

---

## 2. Cuadro Maestro de Métricas e Indicadores Globales

Los siguientes indicadores clave resumen el rendimiento consolidado del equipo al cierre de la fecha de corte (**10 de Junio de 2026**):

| Indicador | Descripción / Fórmula | Valor | Interpretación del Estado |
| :--- | :--- | :---: | :--- |
| **BAC Total** | Presupuesto Total Planificado (*Budget At Completion*) | **$2,085.00** | Presupuesto base total asignado para la totalidad del Sprint 3. |
| **PV Total** | Valor Planeado acumulado (*Planned Value*) al corte | **$2,085.00** | Meta de trabajo que debió haberse completado según los plazos vigentes. |
| **EV Total** | Valor Ganado total acumulado (*Earned Value*) | **$1,300.00** | Valor real de las historias entregadas y validadas al 100%. |
| **AC Total** | Costo Real total incurrido (*Actual Cost*) | **$3,618.00** | Inversión financiera real en esfuerzo/horas del equipo de desarrollo. |
| **SV** | Varianza de Cronograma ($) $\rightarrow$ `EV - PV` | **-$785.00** | **Atraso en Cronograma:** El trabajo completado y validado está por debajo de la meta planificada. |
| **CV** | Varianza de Costo ($) $\rightarrow$ `EV - AC` | **-$2,318.00** | **Sobre costo crítico:** Se ha gastado significativamente más presupuesto que el valor real del software entregado. |
| **SPI** | Índice de Rendimiento del Cronograma $\rightarrow$ `EV / PV` | **0.62** | **Atraso (< 1.0):** El equipo avanzó a un ritmo del 62% de lo programado para este corte. |
| **CPI** | Índice de Rendimiento del Costo $\rightarrow$ `EV / AC` | **0.36** | **Eficiencia Crítica (< 1.0):** Por cada dólar invertido se generaron únicamente $0.36 de valor real. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$5,802.71** | Proyección del costo total del sprint si se mantiene la tendencia actual de rendimiento. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **$2,184.71** | Presupuesto restante estimado para completar el alcance pendiente del Sprint 3. |

---

## 3. Gráficas de Control y Tendencia del Sprint 3

A continuación, se presentan los diagramas visuales de seguimiento continuo generados a partir de los datos de control consolidados del proyecto:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)
Muestra la trayectoria acumulada de los costos planificados, el valor real ganado por el software completado y los recursos devengados. Al cierre se observa una clara tendencia desfavorable con la relación $PV > AC > EV$, exponiendo un retraso técnico en el valor ganado frente a la drástica elevación de los costos reales.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0955b798-5420-4dbf-8f5f-1a1f4ce38a08" alt="Gráfica Curva S - Sprint 3" width="85%" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)
Ilustra la velocidad de entrega del equipo aproximándose hacia el techo del alcance técnico determinado por la meta fija del BAC ($2,085.00). La brecha plana en la curva del EV expone el impacto del criterio de calidad, donde los entregables con ítems del DoD pendientes mantuvieron contenida la acumulación de valor.

<p align="center">
  <img src="https://github.com/user-attachments/assets/c0119879-7e52-4728-8df8-5d934f677f40" alt="Gráfica Burnup Chart - Sprint 3" width="85%" />
</p>
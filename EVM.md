# Control de Gestión del Valor Ganado (EVM) - Sprint 1

Este informe presenta el estado del proyecto al cierre del **Sprint 1** utilizando la metodología **EVM** (*Earned Value Management*). El análisis consolida el avance físico, el cumplimiento del cronograma y la eficiencia de los costos con base en los entregables registrados en la WBS, aplicando la regla estricta de ganancia **0/100** para mitigar riesgos de sobreestimación.

---

## 1. Tabla de Control de la WBS (EDT)

A continuación se presenta el desglose de los entregables desarrollados durante el Sprint 1, detallando el presupuesto planificado (**BAC**), el valor planificado al corte (**PV**), el valor ganado real (**EV**) y el costo real incurrido (**AC**):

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

| Indicador | Descripción / Fórmula | Valor | Interpretación del Estado |
| :--- | :--- | :---: | :--- |
| **BAC Total** | Presupuesto Total Planificado (*Budget At Completion*) | **$9,254.00** | Presupuesto base total asignado para la totalidad del Sprint 1. |
| **PV Total** | Valor Planeado acumulado (*Planned Value*) al corte | **$9,254.00** | Meta de trabajo que debió haberse completado según el cronograma. |
| **EV Total** | Valor Ganado total acumulado (*Earned Value*) | **$7,486.00** | Valor real de las historias de usuario entregadas y terminadas al 100%. |
| **AC Total** | Costo Real total incurrido (*Actual Cost*) | **$7,586.00** | Inversión financiera real en horas/esfuerzo del equipo de desarrollo. |
| **SV** | Varianza de Cronograma ($) $\rightarrow$ `EV - PV` | **-$1,768.00** | **Atraso temporal:** Equivalente al valor presupuestado de las historias no concluidas. |
| **CV** | Varianza de Costo ($) $\rightarrow$ `EV - AC` | **-$100.00** | **Desviación menor:** Sobrecosto mínimo controlado en la ejecución del sprint. |
| **SPI** | Índice de Rendimiento del Cronograma $\rightarrow$ `EV / PV` | **0.81** | **Atraso (< 1.0):** El equipo avanzó a un ritmo del 81% de lo planeado originalmente. |
| **CPI** | Índice de Rendimiento del Costo $\rightarrow$ `EV / AC` | **0.99** | **Excelente Eficiencia (~ 1.0):** Por cada dólar invertido, se obtuvo $0.99 de valor de software. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$11,439.56** | Proyección del costo final estimado si se mantiene la tendencia actual. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **$3,853.56** | Presupuesto restante estimado para completar el alcance del Sprint. |

---

## 3. Gráficas de Control dressed y Tendencia del Sprint 1

A continuación, se presentan los diagramas visuales de seguimiento continuo generados a partir de los datos de control consolidados del proyecto:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)
Muestra la trayectoria acumulada de los costos planificados, el valor real ganado por el software completado y los recursos devengados. Nota la cercanía entre la curva del AC y la del EV, reflejando la alta eficiencia en costo (CPI=0.99), mientras la brecha con el PV expone el atraso técnico.

<p align="center">
  <img width="1222" height="628" alt="Gráfica Curva S - Sprint 1" src="https://github.com/user-attachments/assets/32a5fb8b-1d7a-4ff7-b462-2845d945ec43" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)
Ilustra la velocidad de entrega del equipo aproximándose hacia el techo del alcance técnico determinado por la meta fija del BAC ($9,254.00). La meseta final en el EV visibiliza las Historias 12, 14, 15 y 16 que quedaron en progreso.

<p align="center">
  <img width="1222" height="1054" alt="Gráfica Burnup Chart - Sprint 1" src="https://github.com/user-attachments/assets/9bd2cd91-deed-45a3-b371-c1144b605e86" />
</p>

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
| **4.0** | Definir la estructura base del proyecto | Joseph David Herrera Libreros | H | 520.00 | 520.00 | 520.00 | 468.00 |
| **5.0** | Diseñar la estructura inicial de la base de datos | Joseph David Herrera Libreros | H | 600.00 | 600.00 | 600.00 | 540.00 |
| **6.0** | Crear el script SQL inicial con datos base | Jhonatan Andrés Diosa Garzón | H | 300.00 | 300.00 | 300.00 | 240.00 |

---

## 2. Resumen de Indicadores de Rendimiento (Métricas)

Al cierre del análisis del Sprint 2, los indicadores globales de desempeño reflejan el siguiente estado financiero y operativo:

| Indicador | Definición / Fórmula | Valor | Interpretación |
| :---: | :--- | :---: | :--- |
| **BAC** | Presupuesto Total al Completar | **$4,920.00** | Presupuesto base total asignado para el alcance del sprint. |
| **PV** | Valor Planificado al Corte | **$4,920.00** | El valor del trabajo que se tenía programado completar a la fecha. |
| **EV** | Valor Ganado Real | **$4,920.00** | Valor del trabajo real efectivamente completado (100% de la meta física). |
| **AC** | Costo Real Incurrido | **$4,192.00** | Costo monetario real devengado por las horas reportadas por el equipo. |
| **SV** | Varianza de Cronograma $\rightarrow$ `EV - PV` | **$0.00** | **En Cronograma:** No existe retraso en los entregables comprometidos. |
| **CV** | Varianza de Costo $\rightarrow$ `EV - AC` | **+$728.00** | **Bajo Presupuesto:** Se logró un ahorro neto debido a la eficiencia en horas. |
| **SPI** | Índice de Desempeño del Cronograma $\rightarrow$ `EV / PV` | **1.00** | **A tiempo (On-Track):** Progreso de ejecución al 100% según lo planeado. |
| **CPI** | Índice de Desempeño de Costos $\rightarrow$ `EV / AC` | **1.17** | **Eficiencia de Costos:** Por cada dólar invertido se entregan $1.17 en valor de software. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$4,192.00** | Proyección del costo total final del sprint considerando el ritmo actual. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **$0.00** | Saldo restante proyectado para la culminación; todas las metas del Sprint 2 están cerradas. |

---

## 3. Gráficas de Control y Tendencia del Sprint 2

A continuación se anexan los diagramas visuales generados para el seguimiento continuo de las métricas del Sprint:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)

Representa la relación acumulada en el tiempo entre el valor planificado, el valor que el equipo ha ganado realmente y los costos monetarios devengados en el sprint.

<p align="center">
  <img src="https://github.com/user-attachments/assets/283bafc5-d4c1-4fa7-b75d-0b9717d07faa" alt="Gráfica Curva S - Sprint 2" width="85%" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)

Muestra la tendencia de los entregables completados acumulando valor con respecto a la línea de alcance del proyecto y la meta final definida por el BAC.

<p align="center">
  <img src="https://github.com/user-attachments/assets/111528d9-bf7d-4786-90e9-ff9e3b123456" alt="Gráfica Burnup Chart - Sprint 2" width="85%" />
</p>
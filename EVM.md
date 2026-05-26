# Control de Gestión del Valor Ganado (EVM) - Sprint 1

Este informe presenta el estado del proyecto al cierre del **Sprint 1** utilizando la metodología **EVM** (*Earned Value Management*). El análisis consolida el avance físico, el cumplimiento del cronograma y la eficiencia de los costos con base en los entregables registrados en la WBS.

---

## 1. Tabla de Control de la WBS (EDT)

A continuación se presenta el desglose de los entregables desarrollados durante el Sprint 1, detallando el presupuesto planificado (**BAC**), el valor planificado al corte (**PV**), el valor ganado real (**EV**) y el costo real incurrido (**AC**):

| ID | Entregable / Historia de Usuario | Responsable | Estado | BAC ($) | PV ($) | EV ($) | AC ($) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.0** | Definir la estructura base del proyecto | Joseph David Herrera Libreros | H | 520.00 | 520.00 | 520.00 | 468.00 |
| **2.0** | Diseñar la estructura inicial de la base de datos | Joseph David Herrera Libreros | H | 600.00 | 600.00 | 1,400.00 | 540.00 |
| **3.0** | Crear el script SQL inicial con datos base | Jhonatan Andrés Diosa Garzón | H | 300.00 | 300.00 | 300.00 | 240.00 |
| **4.0** | Configurar el entorno de desarrollo del proyecto | Juan David Cuellar López | H | 400.00 | 400.00 | 1,200.00 | 360.00 |
| **5.0** | Documentar los contratos y lineamientos técnicos iniciales | César David Peñaranda Melo | H | 420.00 | 420.00 | 420.00 | 294.00 |
| **6.0** | Preparar los datos maestros iniciales del sistema | César David Peñaranda Melo | H | 300.00 | 300.00 | 1,500.00 | 270.00 |
| **7.0** | Implementar autenticación básica de usuarios internos | Samuel Escobar Rivera | H | 320.00 | 320.00 | 1,706.67 | 240.00 |
| **8.0** | Implementar gestión inicial de usuarios, roles y permisos | Jhonatan Andrés Diosa Garzón | H | 480.00 | 480.00 | 10,560.00 | 450.00 |
| **9.0** | Registrar clientes con validaciones de negocio | Jhonatan Andrés Diosa Garzón | H | 360.00 | 360.00 | 3.60 | 330.00 |
| **10.0** | Registrar el ingreso de una motocicleta al taller | Samuel Escobar Rivera | H | 400.00 | 400.00 | 4.00 | 320.00 |
| **11.0** | Crear una orden de trabajo básica a partir del ingreso | Samuel Escobar Rivera | H | 520.00 | 520.00 | 5.20 | 440.00 |
| **12.0** | Registrar motocicletas asociadas a clientes | Juan David Cuellar López | H | 300.00 | 300.00 | 3.00 | 240.00 |

*Nota sobre estados: H = Hecho \| EP = En Progreso \| NI = No Iniciado.*

---

## 2. Cuadro Maestro de Métricas e Indicadores Globales

Los siguientes indicadores clave resumen el rendimiento del equipo, calculados de manera consolidada para la evaluación del docente:

| Indicador | Descripción / Fórmula | Valor | Interpretación del Estado |
| :--- | :--- | :---: | :--- |
| **BAC Total** | Presupuesto Total Planificado (*Budget At Completion*) | **$4,920.00** | Presupuesto base total asignado para el Sprint 1. |
| **PV Total** | Valor Planeado acumulado (*Planned Value*) al corte | **$4,920.00** | Costo presupuestado del trabajo programado para completarse. |
| **EV Total** | Valor Ganado total acumulado (*Earned Value*) | **$17,622.47** | Valor del trabajo real ejecutado según las reglas de crédito. |
| **AC Total** | Costo Real total incurrido (*Actual Cost*) | **$4,192.00** | Costo total real invertido en las horas trabajadas. |
| **SV** | Varianza de Cronograma ($) $\rightarrow$ `EV - PV` | **+$12,702.47** | **Adelanto:** Progreso por encima de la planificación base. |
| **CV** | Varianza de Costo ($) $\rightarrow$ `EV - AC` | **+$13,430.47** | **Ahorro:** El valor devengado es superior al gasto incurrido. |
| **SPI** | Índice de Rendimiento del Cronograma $\rightarrow$ `EV / PV` | **3.58** | **Eficiente ($\ge$ 1.0):** Avance acelerado respecto al plan. |
| **CPI** | Índice de Rendimiento del Costo $\rightarrow$ `EV / AC` | **4.20** | **Eficiente ($\ge$ 1.0):** Alto rendimiento por cada unidad de costo. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$1,373.61** | Costo total proyectado al final bajo el ritmo actual. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **-$4,187.80** | Proyección de saldo restante requerido para culminar. |

---
## 3. Gráficas de Control y Tendencia del Sprint 1

A continuación se anexan los diagramas visuales generados para el seguimiento continuo de las métricas del Sprint:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)
Representa la relación acumulada en el tiempo entre el valor planificado, el valor que el equipo ha ganado realmente y los costos monetarios devengados en el sprint.

<p align="center">
  <img src="https://github.com/user-attachments/assets/40dd93ce-4129-4aa1-8d15-cbebe933c12d" alt="Gráfica Curva S" width="85%" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)
Muestra la tendencia de los entregables completados acumulando valor con respecto a la línea de alcance del proyecto y la meta final definida por el BAC.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9f3fa3d-db62-4e1c-af26-db80af170b95" alt="Gráfica Burnup" width="85%" />
</p>



# Control de Gestión del Valor Ganado (EVM) - Sprint 2

Este informe presenta el estado del proyecto al cierre del **Sprint 2** utilizando la metodología **EVM** (*Earned Value Management*). El análisis consolida el avance físico, el cumplimiento del cronograma y la eficiencia de los costos con base en los entregables registrados en la WBS.

---

## 1. Tabla de Control de la WBS (EDT)

A continuación se presenta el desglose de los entregables desarrollados o planificados durante el Sprint 2, detallando el presupuesto planificado (**BAC**), el valor planificado al corte (**PV**), el valor ganado real (**EV**) y el costo real incurrido (**AC**):

| ID | Entregable / Historia de Usuario | Responsable | Estado | BAC ($) | PV ($) | EV ($) | AC ($) |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **1.0** | Creacion Login - SignUp | Joseph David Herrera Libreros | H | 400.00 | 400.00 | 400.00 | 0.00 |
| **2.0** | Consultar estado de mantenimiento de la motocicleta | Joseph David Herrera Libreros | H | 320.00 | 320.00 | 320.00 | 0.00 |
| **3.0** | Registrar el ingreso de una motocicleta al taller | Juan David Cuellar López | H | 450.00 | 450.00 | 450.00 | 0.00 |
| **4.0** | Registrar motocicletas asociadas a clientes | Samuel Escobar Rivera | H | 340.00 | 340.00 | 340.00 | 0.00 |
| **5.0** | Creacion pagina principal | César David Peñaranda Melo | H | 230.00 | 230.00 | 230.00 | 0.00 |
| **6.0** | Dashboard de gestion para administradores | Joseph David Herrera Libreros | H | 450.00 | 450.00 | 450.00 | 0.00 |
| **7.0** | Implementación de Entidad, Repositorio y CRUD de Vehículos | Jhonatan Andrés Diosa Garzón | H | 520.00 | 520.00 | 520.00 | 0.00 |
| **8.0** | Servicio de consulta por placa para flujo de ingreso automatizado(OCR) | Jhonatan Andrés Diosa Garzón | H | 450.00 | 450.00 | 450.00 | 0.00 |
| **9.0** | Gestión de empleados (Solo admin) | César David Peñaranda Melo | H | 500.00 | 500.00 | 500.00 | 0.00 |
| **10.0** | Creacion de usuario (Solo admin) | Joseph David Herrera Libreros | H | 340.00 | 340.00 | 340.00 | 0.00 |
| **11.0** | Creacion de dashboard para gestionar todas las motocicletas registradas para cita | César David Peñaranda Melo | H | 300.00 | 300.00 | 300.00 | 0.00 |
| **12.0** | Crear una orden de trabajo básica a partir del ingreso | Juan David Cuellar López | H | 200.00 | 200.00 | 333.33 | 0.00 |
| **14.0** | Pulir sistema de agendar/reservar mantenimiento o citas | Joseph David Herrera Libreros | NI | 230.00 | 230.00 | 575.00 | 0.00 |
| **15.0** | Asignación de Responsables | Juan David Perez Valencia | NI | 340.00 | 340.00 | 850.00 | 0.00 |
| **16.0** | Gestión de Estados de la Orden | Samuel Escobar Rivera | NI | 430.00 | 430.00 | 1,075.00 | 0.00 |

*Nota sobre estados: H = Hecho \| EP = En Progreso \| NI = No Iniciado.*

---

## 2. Cuadro Maestro de Métricas e Indicadores Globales

Los siguientes indicadores clave resumen el rendimiento del equipo durante este periodo, calculados de manera consolidada para la evaluación del docente:

| Indicador | Descripción / Fórmula | Valor | Interpretación del Estado |
| :--- | :--- | :---: | :--- |
| **BAC Total** | Presupuesto Total Planificado (*Budget At Completion*) | **$5,500.00** | Presupuesto base total asignado para el Sprint 2. |
| **PV Total** | Valor Planeado acumulado (*Planned Value*) al corte | **$5,500.00** | Costo presupuestado del trabajo programado para la fecha. |
| **EV Total** | Valor Ganado total acumulado (*Earned Value*) | **$7,133.33** | Avance real ponderado en función del cumplimiento y reglas de crédito. |
| **AC Total** | Costo Real total incurrido (*Actual Cost*) | **$0.00** | Horas de costo real registradas/consolidadas al corte de la métrica. |
| **SV** | Varianza de Cronograma ($) $\rightarrow$ `EV - PV` | **+$1,633.33** | **Adelanto:** Progreso por encima de la planificación base del cronograma. |
| **CV** | Varianza de Costo ($) $\rightarrow$ `EV - AC` | **+$7,133.33** | **Ahorro:** Avance físico y valor ganado superiores al gasto registrado. |
| **SPI** | Índice de Rendimiento del Cronograma $\rightarrow$ `EV / PV` | **1.30** | **Eficiente ($\ge$ 1.0):** El proyecto avanza a buen ritmo respecto al plan. |
| **CPI** | Índice de Rendimiento del Costo $\rightarrow$ `EV / AC` | **0.00\*** | Indicador condicionado por la ausencia temporal de registros de costos en AC. |
| **EAC** | Estimación al Completar $\rightarrow$ `BAC / CPI` | **$4,240.65** | Proyección matemática del costo total estimada por las fórmulas base. |
| **ETC** | Costo Estimado para Terminar $\rightarrow$ `EAC - AC` | **$0.00** | Saldo restante proyectado para culminación según el modelo de rendimiento. |

---

## 3. Gráficas de Control y Tendencia del Sprint 2

A continuación se anexan los diagramas visuales generados para el seguimiento continuo de las métricas del Sprint:

### Gráfica 1: Curva S (Evolución de PV vs. EV vs. AC acumulados)
Representa la relación acumulada en el tiempo entre el valor planificado, el valor que el equipo ha ganado realmente y los costos monetarios devengados en el sprint.

<p align="center">
  <img src="https://github.com/user-attachments/assets/f9bb9cb5-f180-40e2-b616-470f021f008f" alt="Gráfica Curva S - Sprint 2" width="85%" />
</p>

### Gráfica 2: Burnup Chart (EV Acumulado vs. PV Acumulado + BAC)
Muestra la tendencia de los entregables completados acumulando valor con respecto a la línea de alcance del proyecto y la meta final definida por el BAC.

<p align="center">
  <img src="https://github.com/user-attachments/assets/111528d9-7eef-44e5-9ef4-e2b8a1504269" alt="Gráfica Burnup - Sprint 2" width="85%" />
</p>

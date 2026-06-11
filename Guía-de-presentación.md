---

# GUÍA DE PRESENTACIÓN Y GUIÓN EJECUTIVO: SIGMOTOS

**Contexto General:** Mantener un tono profesional, de consultoría técnica y rendición de cuentas.
**Duración Recomendada:** ~15 a 20 minutos (distribuir el tiempo equitativamente, priorizando la demo en vivo).

---

### Diapo 1: Presentación de SIGMOTOS e Integrantes

* **Responsable:** Juan David Pérez Valencia
* **Objetivo:** Captar la atención del jurado, presentar la marca y el equipo dividiéndolo por sus roles clave (Gestión, Arquitectura y Análisis).
* **Guión:**
> "Buenos días a todos los miembros del jurado. Bienvenidos a la sustentación final de **SIGMOTOS**, un ecosistema digital diseñado para la transformación operativa y el control de valor en talleres de mantenimiento de motocicletas. Este proyecto fue desarrollado bajo una estructura de roles especializada: en el frente de *Gestión y Control*, Samuel Escobar y Jhonatan Andrés Diosa; en *Producto y Arquitectura*, Joseph Herrera, César Peñaranda y Juan David Cuellar; y en el *Análisis Crítico*, mi persona, Juan David Pérez. A continuación, les mostraremos cómo transformamos un problema operativo real en un activo digital medible y de alto valor técnico."



---

### Diapo 2: Problema, Solución y Valor

* **Responsable:** Juan David Pérez Valencia
* **Objetivo:** Exponer la necesidad del mercado, el producto que la resuelve y el impacto de negocio.
* **Guión:**
> "El desafío en la industria de servicios para motocicletas es crítico: la gestión empírica y la desorganización en el seguimiento de reparaciones y repuestos provocan fugas financieras invisibles y una pérdida progresiva de la confianza del cliente.
> Nuestra propuesta, **SIGMOTOS**, rompe este paradigma mediante un ecosistema digital centralizado que automatiza los inventarios, los servicios técnicos y la facturación, asegurando trazabilidad total. El valor real de negocio que entregamos no es solo automatizar, es **proteger la inversión**: transformar la operación informal en una gestión basada en datos que maximiza la rentabilidad del taller."



---

### Diapo 3: Marco de Gestión y Control

* **Responsable:** Juan David Pérez Valencia
* **Objetivo:** Explicar el enfoque metodológico híbrido (Scrum para el flujo operativo + EVM para el rigor financiero).
* **Guión:**
> "Para asegurar el éxito del activo, equilibramos la agilidad con el rigor financiero a través de un marco doble. Por un lado, utilizamos **Scrum** como framework operativo para la entrega incremental mediante historias de usuario priorizadas en Jira y ceremonias periódicas.
> Por el otro, implementamos **EVM (Earned Value Management)**, una metodología de ingeniería de proyectos que nos permitió auditar de forma matemática el avance físico real versus el costo financiero incurrido en cada sprint mediante indicadores clave como el CPI y el SPI, aplicando una regla estricta de crédito de avance para blindar la veracidad del reporte."



---

### Diapo 4: Evolución del Proyecto

* **Responsable:** Samuel Escobar Rivera
* **Objetivo:** Resumir la trayectoria de los Sprints 1 y 2, mostrando cómo se estabilizó el proyecto antes de llegar al ciclo final.
* **Guión:**
> "Haciendo un recorrido por la historia del proyecto: el **Sprint 1** inició con una fase de cimentación técnica donde se definieron la base de datos y la arquitectura inicial. Operamos con una eficiencia de costo baja (CPI de 0.56) debido al esfuerzo inicial de configuración, generando un sobrecosto de $1,768.
> Sin embargo, para el **Sprint 2**, el equipo estabilizó drásticamente la ejecución. Logramos una **excelente eficiencia en costos con un CPI de 0.99**, lo que significa que por cada dólar invertido obtuvimos $0.99 de valor en software. El ritmo de cronograma subió al 81% (SPI 0.81), cerrando entregables complejos como el Login, las consultas automatizadas por placa (OCR) y los dashboards de administración, dejando una base sólida para el cierre del proyecto."



---

### Diapo 5: Análisis EVM Final (Sprint 3)

* **Responsable:** Jhonatan Andrés Diosa Garzón *(Este análisis se documenta detalladamente en la Wiki de soporte)*
* **Objetivo:** Presentar las métricas de cierre del Sprint 3 utilizando los datos reales de control y explicar el impacto de la regla 0/100.
* **Guión:**
> "Al cierre del **Sprint 3**, registramos un presupuesto planificado (BAC) y un valor planeado (PV) de **$2,085.00**. Al corte del 10 de junio de 2026, consolidamos un Valor Ganado (EV) de **$1,300.00** frente a un Costo Real (AC) incurrido de **$3,618.00**. Esto nos sitúa matemáticamente en un escenario de desviación, con una varianza de cronograma (SV) de -$785.00 y una varianza de costo (CV) de -$2,318.00, reflejado en un SPI de 0.62 y un CPI de 0.36.
> **¿Cómo se interpreta esto técnicamente?** El equipo aplicó con rigurosidad la regla estricta de ganancia **0/100**. Entregables clave como la *Gestión de Estados de la Orden (ID 3)*, *Gestión de Stock en Tiempo Real (ID 6)* y *Reserva Digital (ID 7)* alcanzaron un avance físico real del 90%; sin embargo, al quedar ítems pendientes por validar en el Definition of Done (DoD), su valor ganado se computó estrictamente como **$0**. Esto protegió la integridad del proyecto evitando sobreestimaciones, reflejando que la calidad del activo digital primó sobre la velocidad."



---

### Diapo 6: Activo Digital: UX y Arquitectura

* **Responsable:** Joseph D. Herrera Libreros
* **Objetivo:** Validar la estructura del producto, justificando las decisiones de diseño de interfaz (UX) y el orden de la arquitectura limpia de software elegida.
* **Guión:**
> "Para soportar este modelo de negocio, diseñamos un activo digital basado en una **arquitectura desacoplada y escalable**. En el frontend, priorizamos una experiencia de usuario (UX) fluida y limpia, enfocada en la rapidez que exige un operario de taller en el día a día.
> En cuanto a la arquitectura del sistema, estructuramos el backend bajo principios de **Inyección de Dependencias y separación de responsabilidades clara (Entidades, Repositorios y Servicios)**. Esto garantiza que procesos críticos como la persistencia de datos, el flujo de órdenes de trabajo y la comunicación con periféricos de hardware externos operen de forma independiente, minimizando el acoplamiento y permitiendo un mantenimiento ágil a futuro."



---

### Diapo 7: Demostración de Valor (Paso al En Vivo)

* **Responsables:** César D. Peñaranda Melo, Joseph D. Herrera Libreros, Juan D. Cuellar López
* **Estructura Interna de la Demo:**
1. **César Peñaranda:** Introduce la demo, plantea el escenario de negocio (ej. "Llega un cliente al taller") y da paso a las pantallas.
2. **Joseph & César (Frontend):** Muestran el flujo en vivo del aplicativo web, la interfaz gráfica del usuario, el login, agendamiento de citas y la visualización de los dashboards administrativos.
3. **Juan David Cuellar (Backend & OCR):** Explica y demuestra en vivo el procesamiento en el backend, la lógica de las API REST, el CRUD de vehículos y cómo funciona técnicamente el servicio automatizado de captura y lectura de placas mediante el hardware/OCR.


* **Guión de Introducción (César):**
> "Como la teoría debe respaldarse con hechos, pasamos a nuestra **Demostración de Valor en Vivo**. Simularemos el flujo real en el taller: desde el ingreso de una motocicleta hasta la gestión administrativa..." *(Inicia la interacción en pantalla)*.



---

### Diapo 8: Análisis Crítico de Gestión

* **Responsable:** Samuel Escobar Rivera
* **Objetivo:** Rendición de cuentas transparente ante los jurados sobre los problemas internos de gestión detectados en las herramientas de control (Jira vs. EVM).
* **Guión:**
> "Una ingeniería responsable exige autocrítica. Durante el ciclo de desarrollo detectamos desviaciones metodológicas importantes en nuestras herramientas de gestión. Encontramos una **falta de correspondencia directa entre los Story Points configurados en Jira y el presupuesto (BAC)** asignado en las hojas de control EVM.
> Esto generó distorsiones en las métricas de velocidad iniciales en Jira, nublando temporalmente la visibilidad del progreso real y creando cuellos de botella informativos debido a la dependencia operativa de las herramientas en un único integrante. Identificar este desfase nos obligó a reajustar los canales de comunicación y entender que la agilidad sin un rigor métrico simétrico es solo velocidad sin dirección."



---

### Diapo 9: Deuda Técnica (SonarQube en Vivo)

* **Responsable:** Samuel Escobar Rivera
* **Objetivo:** Demostrar el estado de salud del código fuente abriendo SonarQube brevemente en vivo para validar la calidad del activo digital.
* **Guión:**
> "Para garantizar que SIGMOTOS no solo funcione externamente sino que sea un activo de software de alta calidad, sometimos el código fuente a auditorías con **SonarQube**. Como pueden observar en este acceso rápido a nuestra plataforma en vivo, el proyecto cuenta con una excelente mantenibilidad calificada en **A**, acumulando un total de 114 *issues* controlados y bajo impacto de *Code Smells*.
> Sin embargo, detectamos una calificación de **E** en seguridad debido a 8 vulnerabilidades específicas en el manejo de dependencias básicas y autenticación. Esto ha sido catalogado formalmente como nuestra **Deuda Técnica (equivalente a un esfuerzo estimado de 7h 48m de refactorización)**, mapeada en nuestro backlog listo para ser mitigado en el siguiente ciclo de despliegue."



---

### Diapo 10: Lecciones Aprendidas y Conclusión

* **Responsable:** Juan David Pérez Valencia
* **Objetivo:** Cerrar la presentación con las conclusiones estratégicas de madurez organizacional y la propuesta de valor final.
* **Guión:**
> "Para concluir, el desarrollo de SIGMOTOS nos deja tres grandes lecciones como ingenieros. Primero, **Gestión sobre Código**: el éxito a largo plazo de un activo digital depende mucho más de la disciplina y el control de su gestión que de la complejidad de sus líneas de código. Segundo, **La Comunicación como Riesgo**: las brechas de sincronización son el principal detonante de desviaciones en cronogramas ágiles. Y tercero, el **Rigor en el Seguimiento**: la veracidad de las métricas cruzadas es vital para tomar decisiones basadas en evidencia técnica y no en suposiciones.
> En última instancia, nuestro principal aprendizaje no fue únicamente desarrollar software, sino **aprender a gestionar valor**. Quedamos abiertos a sus preguntas y comentarios. Muchas gracias."
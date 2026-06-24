# Documento de Especificación: Proyecto Analytics & Machine Learning B2B
## Optimización de Cuentas por Cobrar y Riesgo de Mora – Sales del Istmo (CYDSA)

---

## 1. Contexto del Negocio
Sales del Istmo (CYDSA) es el líder en México en la producción de sal evaporada al vacío, operando bajo un modelo predominantemente **B2B (Business to Business)**. Aunque marcas icónicas como *La Fina* son consumidas masivamente en los hogares, la empresa comercializa y distribuye sus productos (sal de mesa, sal industrial en sacos, súper sacos y granel) en grandes volúmenes a cadenas de supermercados (Retail), centrales de abastos (Canal Tradicional) e industrias de alimentos, químicas y de tratamiento de agua.

Este modelo implica contratos comerciales de suministro a largo plazo y la extensión de líneas de crédito directas a los clientes. El flujo operativo depende críticamente de la salud de las cuentas por cobrar para mantener el capital de trabajo de las plantas de producción.

## 2. El Problema
Actualmente, la liberación de pedidos y la gestión de cobranza se realizan bajo criterios operativos estándar y análisis históricos reactivos. El equipo comercial aprueba pedidos buscando cumplir con las cuotas de volumen, lo que en ocasiones satura las líneas de crédito autorizadas o ignora el comportamiento financiero reciente del cliente. 

Esto genera fricciones financieras importantes:
*   Retrasos prolongados en la recuperación de cartera (mora), afectando el flujo de caja.
*   Cuentas detenidas en el departamento de créditos que retrasan las entregas logísticas, generando quejas de clientes que sí tenían intención de pago.
*   Falta de visibilidad proactiva para identificar qué facturas o perfiles de clientes presentan un riesgo inminente de impago *antes* de que expire el plazo pactado.

## 3. Objetivo del Proyecto
Implementar un modelo predictivo transaccional (basado en analítica transversal) que determine la probabilidad de riesgo de mora y estime los días de retraso en el pago de facturas B2B a nivel de transacción. Con esto se busca optimizar las decisiones de la mesa de control de crédito, reducir el índice de cartera vencida en pesos mexicanos (MXN), eficientar el flujo de caja operativo y disminuir las fricciones entre el área comercial y financiera.

---

## 4. Arquitectura de Datos y Diccionario de Tablas

El sistema adoptará un diseño multidimensional en **Modelo Estrella**. La tabla de hechos registrará transacciones a nivel de **Factura Emitida**, proyectando una simulación base de **mínimo 20,000 registros** con **15 features clave** directamente explotables en el modelado.

### Tabla de Hechos: `Fact_Cuentas_Por_Cobrar`
*   **Grano:** Una fila por cada factura emitida a un cliente.
*   **Registros Esperados:** 20,000+ filas.

| # | Campo / Feature | Tipo de Dato | Unidades / Formato | Descripción y Reglas de Negocio |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `ID_Factura` (PK) | VARCHAR(50) | `FAC-YYYY-00000` | Identificador único de la factura comercial. |
| **2** | `SK_Cliente` (FK) | INT | Entero | Clave foránea que conecta con la dimensión de Negocios (`Dim_Cliente`). |
| **3** | `SK_Producto_Principal` (FK) | INT | Entero | Producto con el mayor peso en la facturación (`Dim_Producto`). |
| **4** | `SK_Vendedor` (FK) | INT | Entero | Asesor comercial responsable de la cuenta (`Dim_Vendedor_Equipo`). |
| **5** | `SK_Fecha_Emision` (FK) | INT | `YYYYMMDD` | Fecha en que se timbró y emitió la factura. |
| **6** | `Monto_Neto_MXN` | DECIMAL(15,2) | Pesos Mexicanos | Valor comercial de la sal antes de impuestos y fletes. |
| **7** | `Monto_Impuestos_MXN` | DECIMAL(15,2) | Pesos Mexicanos | IVA aplicado a la transacción (16% o 0% según el tipo de producto/exportación). |
| **8** | `Costo_Flete_MXN` | DECIMAL(15,2) | Pesos Mexicanos | Costo logístico del envío cobrado o absorbido según el contrato. |
| **9** | `Plazo_Pago_Pactado_Dias` | INT | Días | Días acordados de crédito (`0` = Contado, `30`, `60`, `90`). |
| **10** | `Facturas_Vencidas_Historicas` | INT | Conteo | Cantidad de facturas previas que el cliente tenía en mora al momento de esta emisión. |
| **11** | `Saldo_Insoluto_Actual_MXN` | DECIMAL(15,2) | Pesos Mexicanos | Deuda total acumulada y viva del cliente con CYDSA al momento de emitir la factura. |
| **12** | `Porcentaje_Uso_Credito` | DECIMAL(5,2) | Porcentaje (0.00 - 1.50) | `Saldo_Insoluto_Actual_MXN` dividido entre el límite de crédito del cliente. |
| **13** | `Dias_De_Retraso_Entrega` | INT | Días | Días de desfase entre la fecha prometida de entrega logística y la real. |
| **14** | `Reclamaciones_Calidad_Activas` | INT | Conteo | Reportes abiertos por el cliente (ej. empaque dañado, humedad en la sal). |
| **15** | `Metodo_Pago_Solicitado` | VARCHAR(30) | Texto | Medio acordado para la liquidación (`Transferencia SPEI`, `Cheque`, `Efectivo`). |
| **Target** | `Dias_Mora_Real` | INT | Días | **Variable Objetivo:** Días reales transcurridos desde la fecha de vencimiento hasta el pago pago definitivo (valores negativos indican pago anticipado). |

---

### Tablas de Dimensiones

#### 1. Dimensión de Negocios: `Dim_Cliente`
| Campo | Tipo de Dato | Formato / Catálogo | Descripción |
| :--- | :--- | :--- | :--- |
| `SK_Cliente` (PK) | INT | Serie correlativa | Clave subrogada de la dimensión. |
| `ID_Cliente_Origen` | VARCHAR(20) | `CLI-00000` | ID del cliente en el ERP de origen. |
| `Razon_Social` | VARCHAR(100) | Nombres reales/simulados | Nombre legal de la empresa o cadena de distribución. |
| `Giro_Industrial` | VARCHAR(50) | `Retail`, `Mayorista`, `Alimentos`, `Químico`, `Tratamiento de Agua` | Sector industrial al que pertenece el cliente B2B. |
| `Segmento_Cliente` | VARCHAR(20) | `Tier 1`, `Tier 2`, `Tier 3` | Clasificación por tamaño de cuenta (Nacional, Regional, Local). |
| `Limite_Credito_MXN` | DECIMAL(15,2) | Pesos Mexicanos | Crédito financiero máximo asignado por el comité de riesgos. |
| `Antiguedad_Cliente_Meses` | INT | Meses | Tiempo transcurrido desde la primera relación comercial con CYDSA. |
| `Estado_Republica` | VARCHAR(50) | Estados de México | Ubicación fiscal y operativa principal del cliente. |
| `Zona_Venta` | VARCHAR(20) | `Norte`, `Centro`, `Pacífico`, `Sur`, `Exportación` | Región asignada por la dirección comercial. |
| `Distancia_Planta_KM` | INT | Kilómetros | Distancia estimada por carretera desde la planta en Coatzacoalcos, Veracruz. |

#### 2. Dimensión de Productos: `Dim_Producto`
| Campo | Tipo de Dato | Formato / Catálogo | Descripción |
| :--- | :--- | :--- | :--- |
| `SK_Producto` (PK) | INT | Serie correlativa | Clave subrogada de la dimensión. |
| `Codigo_SKU` | VARCHAR(20) | `PROD-SAL-000` | Código único de stock de Sales del Istmo. |
| `Nombre_Comercial` | VARCHAR(100) | Catálogo La Fina / CYDSA | Nombre del producto (ej. *Sal La Fina Bote 500g*, *Saco Sal Industrial 25kg*). |
| `Categoria_Uso` | VARCHAR(50) | `Consumo Humano`, `Grado Alimentario`, `Grado Químico`, `Tratamiento Agua` | Destino final del insumo. |
| `Tipo_Empaque` | VARCHAR(30) | `Bote Plástico`, `Bolsa Papel`, `Saco Polipropileno`, `Súper Saco`, `Granel` | Presentación física del producto vendido. |

#### 3. Dimensión de Estructura Comercial: `Dim_Vendedor_Equipo`
| Campo | Tipo de Dato | Formato / Catálogo | Descripción |
| :--- | :--- | :--- | :--- |
| `SK_Vendedor` (PK) | INT | Serie correlativa | Clave subrogada de la dimensión. |
| `Nombre_Asesor` | VARCHAR(100) | Nombres simulados | Ejecutivo comercial que atiende la cuenta. |
| `Equipo_Ventas` | VARCHAR(50) | `Canal Moderno`, `Canal Tradicional`, `Cuentas Industriales` | Estructura interna de ventas a la que pertenece. |
| `Gerente_Regional` | VARCHAR(100) | Nombres de líderes | Líder directo del equipo de ventas regional. |
| `Comision_Base_Pct` | DECIMAL(4,2) | Porcentaje (e.g., 1.50%) | Porcentaje de comisión asignado sobre venta cobrada. |

#### 4. Dimensión de Contacto Operativo: `Dim_Usuarios_Contacto`
| Campo | Tipo de Dato | Formato / Catálogo | Descripción |
| :--- | :--- | :--- | :--- |
| `SK_Usuario` (PK) | INT | Serie correlativa | Clave subrogada de la dimensión. |
| `Rol_Contacto` | VARCHAR(50) | `Gerente Compras`, `Tesorero`, `Encargado Almacén` | Puesto del contacto principal en la empresa del cliente. |
| `Nivel_Automatizacion_Portal`| VARCHAR(20) | `Alto`, `Medio`, `Manual` | Grado de uso de plataformas web auto-servicio de CYDSA para sus pedidos. |

#### 5. Dimensión de Tiempo: `Dim_Tiempo`
| Campo | Tipo de Dato | Formato / Catálogo | Descripción |
| :--- | :--- | :--- | :--- |
| `SK_Fecha` (PK) | INT | `YYYYMMDD` | Clave numérica de la fecha. |
| `Fecha` | DATE | `YYYY-MM-DD` | Formato estándar de fecha de emisión. |
| `Mes_Nombre` | VARCHAR(15) | Enero - Diciembre | Nombre del mes correspondiente. |
| `Trimestre` | VARCHAR(2) | `Q1`, `Q2`, `Q3`, `Q4` | Trimestre del año fiscal. |
| `Es_Fin_De_Año` | INT | `0` = No, `1` = Sí | Flag para identificar si la fecha cae en Noviembre-Diciembre. |

---

## 5. Explicación Detallada del Problema
A diferencia del análisis clásico de series temporales, donde estimamos el volumen general que la planta va a vender a ciegas en el futuro, este enfoque plantea un **análisis transversal correlacionado**. Cada fila de datos representa un evento de facturación cerrado. El modelo debe evaluar de forma integral características comerciales intrínsecas (qué se vende, quién lo vende y en qué condiciones logísticas) y comportamientos financieros actuales (qué tan endeudado está el cliente hoy) para estimar la probabilidad de que una cuenta se vuelva morosa.

Para la planeación comercial, esto permite clasificar las transacciones futuras o pedidos en cola de manera automatizada bajo semáforos de riesgo: **Verde** (Liberación automática), **Amarillo** (Requiere pronto pago de facturas anteriores) o **Rojo** (Retener pedido/Exigir pago de contado).

## 6. Lógica de Negocio Inyectada (Efectos Ocultos para el EDA)
Para asegurar que la simulación refleje fielmente los patrones complejos que un equipo de Data Science debe descubrir en la vida real, se implementará la siguiente lógica matemática de interdependencia:

1.  **El Efecto de Fricción Logística:** Si `Dias_De_Retraso_Entrega` > 3 días, el cliente suele retener administrativamente el pago de la factura como medida de presión. La probabilidad de mora crítica aumenta un 45% en estos escenarios de forma lineal.
2.  **La Paradoja del Canal Comercial:** 
    *   Los supermercados (*Retail*) fuerzan `Plazo_Pago_Pactado_Dias` muy altos (60 a 90 días), pero su dispersión en `Dias_Mora_Real` es mínima (pagan casi de forma exacta al vencimiento).
    *   Las Centrales de Abasto (*Mayoristas*) tienen plazos nominales cortos (30 días), pero presentan una alta variabilidad y retrasos constantes debido a su flujo de efectivo informal.
3.  **La Presión del Cierre de Año:** En los meses de Noviembre y Diciembre (`Es_Fin_De_Año` = 1), muchas empresas B2B congelan temporalmente tesorería para mejorar sus balances de cierre, detonando un repunte artificial en la mora de pagos en general.
4.  **Alerta de Saturación de Crédito:** Un `Porcentaje_Uso_Credito` superior a 0.95 (95% de la línea consumida) combinado con un historial de `Facturas_Vencidas_Historicas` > 2 actúa como el predictor de mayor peso para definir una mora de gravedad (> 30 días).

---

## 7. Propuesta de Simulación de Datos en Python
Para construir este dataset de forma masiva (20,000+ filas), utilizaremos librerías estándar de Python como `Pandas` y `NumPy` aplicando distribuciones probabilísticas controladas:

### Paso 1: Generación de Dimensiones Fijas
Se inicializan catálogos maestros controlados (e.g., 100 clientes, 20 productos, 15 vendedores).
*   **Clientes:** Se asignan proporciones coherentes: 10% de clientes son corporativos masivos (Tier 1, límites de crédito de hasta $15,000,000 MXN), 30% medianos (Tier 2) y 60% locales (Tier 3, límites de crédito de hasta $500,000 MXN). Los kilómetros se determinan mediante una distribución normal en base a la distancia real aproximada de Coatzacoalcos a las regiones asignadas.

### Paso 2: Generación Transaccional (`Fact_Cuentas_Por_Cobrar`)
Mediante un ciclo iterativo o selección aleatoria ponderada (`np.random.choice`), creamos las 20,000 transacciones:
1.  **Montos Base:** Se simula `Monto_Neto_MXN` usando una distribución log-normal para emular que existen muchas facturas pequeñas/medianas y pocas facturas de millones de pesos. El flete se calcula sumando un costo base fijo más una tasa multiplicada por la `Distancia_Planta_KM` de la dimensión del cliente seleccionado.
2.  **Variables Operativas:** `Dias_De_Retraso_Entrega` se simula con una distribución de Poisson ($\lambda = 1.5$), forzando a que la gran mayoría de las entregas sean estables pero existan casos atípicos extremos de hasta 7 u 8 días de retraso.
3.  **Cálculo Condicional de la Variable Objetivo (`Dias_Mora_Real`):**
    En lugar de generar un número puramente aleatorio, los días de retraso se modelarán usando una ecuación lineal con ruido Gaussiano ($\epsilon$):
    
$$\text{Dias\_Mora\_Base} = \beta_0 + \beta_1(\text{Giro}) + \beta_2(\text{Porcentaje\_Uso\_Credito}) + \beta_3(\text{Dias\_De\_Retraso\_Entrega}) + \epsilon$$

    Luego, se aplicarán redondeos numéricos para consolidar los días de mora definitivos.

---

## 8. Propuesta para Machine Learning (Fases del Equipo)

Una vez estructurados los archivos CSV finales, el equipo de analistas y científicos de datos puede abordar el problema bajo dos metodologías complementarias:

### Fase 1: Ingeniería de Características (Feature Engineering)
Antes de entrenar, se guiará al equipo a generar nuevas variables combinadas basadas en el negocio:
*   `Monto_Total_Factura_MXN` = `Monto_Neto_MXN` + `Monto_Impuestos_MXN` + `Costo_Flete_MXN`
*   `Mora_Critica_Target` (Binaria) = `1` si `Dias_Mora_Real` > 15, `0` de lo contrario (Clasificación).

### Fase 2: Enfoque de Modelado de Machine Learning

#### **Opción A: Modelo de Clasificación (Prioridad Comercial)**
*   **Algoritmos Sugeridos:** *XGBoost*, *LightGBM* o *Random Forest Classifier*.
*   **Métricas de Evaluación:** **F1-Score** (para balancear precisión y recall) y **AUC-ROC**. Es crítico optimizar el umbral de decisión para evitar falsos positivos (detener injustificadamente el pedido de un buen cliente).

#### **Opción B: Modelo de Regresión (Prioridad de Tesorería)**
*   **Algoritmos Sugeridos:** *Ridge Regression* o *Gradient Boosting Regressor*.
*   **Métricas de Evaluación:** **MAE** (Error Absoluto Medio) y **RMSE** para cuantificar en cuántos días promedio se equivoca el algoritmo al predecir el día exacto del cobro efectivo.
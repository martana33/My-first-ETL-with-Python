# 🛒 Mi Primer ETL con Python: Pipeline de Ventas E-commerce

Este proyecto es un pipeline **ETL (Extract, Transform, Load)** que automatiza la limpieza y el procesamiento de datos de una tienda online. El objetivo es transformar datos crudos en información accionable para la toma de decisiones.

## 📋 Descripción del Proyecto
El script extrae información de archivos CSV, realiza una limpieza profunda y responde a preguntas clave sobre el rendimiento del negocio mediante agregaciones y cruces de datos.

## 📊 Preguntas de Negocio Resueltas
El pipeline analiza el dataset para responder automáticamente a:

1.  **Top 5 Clientes por Gasto Total**: Identifica a los clientes más valiosos sumando su `total_amount` y contando su frecuencia de compra.
2.  **Producto más Vendido**: Determina qué artículo tiene mayor rotación sumando las cantidades (`quantity`) vendidas a través de los ítems de los pedidos.
3.  **Evolución Mensual de Ventas**: Calcula la tendencia de ingresos agrupando los pedidos por mes (`order_date`), permitiendo identificar estacionalidades.

## 🛠️ Stack Tecnológico
* **Lenguaje:** Python 3.x
* **Librería Principal:** Pandas
* **Almacenamiento:** CSV y Parquet

## 🔧 Proceso de Limpieza y Transformación
- **Mapeo de Columnas**: Corrección de nombres de atributos (ej: `total_amount`, `discount_percent`).
- **Tratamiento de Nulos**: Eliminación de registros sin `customer_id` y gestión de nulos en notas y promociones.
- **Normalización**: Conversión de fechas a objetos `datetime` y aseguramiento de tipos numéricos para cálculos matemáticos.
- **Integridad**: Eliminación de duplicados por `order_id`.

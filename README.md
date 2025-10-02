# 📝 Prueba Técnica – Proceso de Selección

**Cargo:** Líder de Gobierno de Datos  
**Duración estimada:** 5 horas  
**Modalidad:** Entregable remoto en un repositorio **GitHub** o comprimido en formato `.zip`.

---

## 🔹 Instrucciones Generales

1. Clonar el repositorio o descargar el archivo `.zip` proporcionado con los datasets de prueba.
2. Resolver cada sección de la prueba en el orden que prefieras.
3. Documentar claramente el proceso y las decisiones tomadas.
4. Entregar los resultados en un **repositorio Git** con ramas organizadas o en un archivo comprimido.
5. Tiempo máximo de entrega: **48 horas** desde la recepción de la prueba.

---

## 🔹 Datasets Ficticios

1. **ventas_excel.xlsx** – Registros de ventas con errores en fechas, duplicados y nulos.
2. **clientes_sql.csv** – Tabla de clientes exportada desde CRM.
3. **productos.csv** – Catálogo de productos con categorías y precios.
4. **transacciones_cloud.json** – Datos en la nube con formatos inconsistentes.

---

## 🔹 Ejercicios

### **1. Excel (30 minutos)**

- Limpia el dataset `ventas_excel.xlsx`.
  - Corrige errores de formato en fechas.
  - Elimina duplicados.
  - Completa valores faltantes usando reglas lógicas.
- Crea una **tabla dinámica** con las ventas totales por región y mes.

✅ **Entregable:** Archivo Excel limpio con pestaña adicional de tabla dinámica.

---

### **2. SQL (45 minutos)**

- Cargar `clientes_sql.csv` y `productos.csv` en una base de datos.
- Consultas a realizar:
  1. Obtener clientes con más de 3 compras.
  2. Calcular el top 5 de productos más vendidos.
  3. Ventas totales por categoría de producto.

✅ **Entregable:** Script `.sql` con todas las consultas.

---

### **3. Python + Jupyter (1 hora)**

- Usando `ventas_excel.xlsx` y `clientes_sql.csv`:
  - Limpia e integra ambos datasets.
  - Genera estadísticas descriptivas (ventas promedio, máximo, mínimo).
  - Crea un gráfico de barras mostrando ventas por región.
  - Documenta el proceso en celdas Markdown.

✅ **Entregable:** Notebook `.ipynb` ejecutable y documentado.

---

### **4. Power BI (1 hora)**

- Conectar los datos integrados (Excel limpio + clientes + productos).
- Construir un dashboard con al menos:
  - Ventas por región.
  - Top 5 productos.
  - Evolución mensual de ventas.
- Usar medidas DAX para KPIs adicionales.

✅ **Entregable:** Archivo `.pbix` con dashboard.

---

### **5. Azure (1 hora)**

- Crear una **Azure Function** (o simular en Python) que:
  - Reciba datos en JSON (`transacciones_cloud.json`).
  - Estándarice el formato de fecha.
- Escribir consulta en **KQL** para calcular transacciones por canal.

✅ **Entregable:** Código de Function y script de consultas `.kql`.

---

### **6. Git (30 minutos)**

- Crear un repositorio Git para toda la prueba.
- Subir cada entregable en su carpeta correspondiente.
- Crear rama `feature/powerbi` y agregar el archivo `.pbix`.
- Hacer merge hacia `main`.

✅ **Entregable:** Capturas de pantalla o link al repositorio mostrando ramas y commits.

---

### **7. Caso Integrador Final (45 minutos)**

- Unificar los datos de **ventas (Excel), clientes (SQL), productos (CSV) y transacciones (JSON)**.
- Preparar dataset consolidado listo para análisis.
- Crear un mini-dashboard en Power BI con:
  - Total de ventas.
  - Ventas por canal (Excel, SQL, JSON).
  - Segmentación por producto y cliente.

✅ **Entregable:** Dataset consolidado y dashboard `.pbix`.

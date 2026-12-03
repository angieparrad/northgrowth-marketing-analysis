# [North Growth] · [Las plataformas están reclamando una misma compra, por eso no cuadran los valores de ventas]
 
**Rol:** Marketing Data Analyst Junior en northgrowth. Le reporto al CMO del cliente.
**Datos:** sintéticos, creados para un caso de estudio.
 
## 1. El problema
- **Situación:**  la agencia maneja Search, Meta, Display y Email para una marca DTC.
- **Complicación:**  las plataformas reportan ROAS alto, Finanzas no cuadra las ventas y el cliente pide recortar 20%.
- **Pregunta:** ¿dónde recortar o experimentar para proteger el margen, no las conversiones que dicen las plataformas?
 
## 2. Hipótesis
| # | Hipótesis | Consulta que la prueba |
|---|---|---|
| H1 |Dos plataformas se cobran la misma venta | sql/01_donde.sql | 
| H2 |Un canal tiene un costo por cliente nuevo (CAC) muy superior | sql/02_cuanto.sql | 
| H3 |Los clientes de un canal compran una vez y no vuelven | sql/03_cuanto_vale.sql | 


## 3. Los datos
| # | Archivo | Filas |
|---|---|---|
| 1 |platform_conversions.csv| una venta que una plataforma dice que es suya| 
| 2 |campaing_spend.csv| presupuesto gastado|
| 3 |orders.csv| pedidos reales de la tienda|
| 4 |geo_experiment.csv| experimento por ciudades|
| 5 |customers.csv| clientes|
| 6 |campaigns.csv| campañas,  canales y plataformas|
 
## 4. Hallazgos
### [1.946 pedidos que reclaman dos plataformas a la vez, 145 pedidos que reclaman las tres plataformas ]
### [El costo promedio del CAC de los canales es US$80,38, Display cuesta US$124,84, por lo que tiene un CAC muy superior]
### [Display tiene recompra baja: de 891 pedidos, 40 recompraron]
 
## 5. Recomendación
Recomiendo ___ porque ___, y lo mediría con ___.
 
## 6. Límites
Qué dato falta y qué no puedo afirmar con estos datos.


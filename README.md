# 🛒 Análisis Integral del Marketplace Olist

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?style=for-the-badge&logo=python"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Focus-Ecommerce%20Analytics-orange?style=for-the-badge"/>
</p>

---

## 🧠 Objetivo

Este proyecto analiza el funcionamiento integral del marketplace Olist, identificando los principales factores que influyen en:

- 📦 La eficiencia operativa
- 😊 La satisfacción del cliente
- 💰 La generación de ingresos
- 🌎 El comportamiento geográfico
- 🛍️ El rendimiento de categorías y vendedores

El objetivo no es únicamente describir el negocio, sino identificar oportunidades de mejora operativa, crecimiento comercial y creación de valor.

---

## 🎯 Enfoque del análisis

- 🧹 Preparación y construcción del dataset
- 📊 Exploración y calidad de datos
- 👤 Comportamiento del cliente
- ⭐ Satisfacción y reviews
- 🌎 Análisis geográfico
- 🚚 Operaciones y logística
- 💳 Métodos de pago
- 🛍️ Categorías de producto
- 🤝 Performance de vendedores
- 💡 Recomendaciones de negocio

---

## 🗂️ Estructura del proyecto

```text
PROYECTO_FINAL/
├── dashboard/          # Dashboard final en Power BI
├── data/
│   ├── raw/            # Datos originales
│   ├── visualization/  # Tablas intermedias para visualización en PBI
│   └── processed/      # Dataset final preparado para EDA
├── figures/            # Gráficos y visualizaciones exportadas
├── notebooks/          # Notebook principal de análisis
└── README.md
```

---

## 📊 Dashboard Power BI

Como complemento al análisis exploratorio realizado en Python, se ha desarrollado un dashboard interactivo en Power BI orientado a la exploración de KPIs y al análisis de negocio del marketplace.

El dashboard se estructura en las siguientes páginas:

- 📌 Resumen ejecutivo
- 🛍️ Ventas y productos
- 🚚 Envíos y logística
- 🏪 Vendedores
- 👥 Clientes y satisfacción
- 💳 Pagos
- 📋 Reporting
- 🔍 Calidad del dato

Las visualizaciones permiten analizar de forma interactiva el comportamiento comercial, operativo y financiero del marketplace mediante filtros y segmentaciones dinámicas.

---

# 🔍 Principales insights

## 📈 El marketplace mantiene una trayectoria de crecimiento sostenida

<p align="center">
  <img src="figures/evolucion_mensual_pedidos_facturacion.png" width="750"/>
</p>

✔ Crecimiento progresivo de pedidos y facturación durante el periodo analizado.

✔ Fuerte impulso comercial durante la campaña de Black Friday.

✔ Estabilización de la actividad en niveles superiores durante 2018.

👉 El marketplace multiplica su actividad a lo largo del periodo analizado y consolida durante 2018 niveles de facturación significativamente superiores a los observados al inicio de la serie.

---

## 🛒 La demanda sigue patrones temporales muy definidos

<p align="center">
  <img src="figures/pedidos_facturacion_dia_semana.png" width="700"/>
</p>

<p align="center">
  <img src="figures/pedidos_facturacion_franja_horaria.png" width="700"/>
</p>

✔ La actividad se concentra principalmente durante los días laborables.

✔ El volumen de pedidos alcanza sus máximos durante las horas centrales del día.

✔ Pedidos y facturación presentan patrones temporales muy similares.

✔ El ticket medio permanece relativamente estable a lo largo de la semana y entre franjas horarias.

👉 Las diferencias de facturación están impulsadas principalmente por el volumen de pedidos. Los patrones observados ofrecen además oportunidades para optimizar campañas comerciales, acciones promocionales y planificación operativa.

---

## 🚚 Coste logístico y potencial de crecimiento

<p align="center">
  <img src="figures/coste_logistico_vs_rendimiento.png" width="750"/>
</p>

✔ Se observa una asociación entre menores costes de envío y mayores niveles de actividad del marketplace.

✔ São Paulo combina el menor coste medio de envío con el mayor volumen de pedidos, mientras que varios estados con costes logísticos más elevados presentan niveles de actividad significativamente inferiores.

✔ Los mercados con mayores costes de envío suelen coincidir además con mayores tiempos de espera y peor desempeño logístico.

✔ Algunos estados combinan costes elevados con tickets medios altos, lo que sugiere una oportunidad relevante de crecimiento si se mejora la eficiencia logística.

👉 La mejora simultánea de costes de envío, tiempos de entrega y desempeño operativo emerge como una de las principales oportunidades de crecimiento identificadas en el análisis. 

---

## 🛍️ El negocio está concentrado en un número reducido de categorías

<p align="center">
  <img src="figures/concentracion_ingresos_categorias.png" width="750"/>
</p>

✔ Las 10 principales categorías concentran aproximadamente el 74% de los ingresos.

✔ Un reducido grupo de categorías actúa como principal motor de facturación.

✔ Existe una larga cola de categorías con contribuciones individuales muy limitadas.

👉 La elevada concentración sugiere la conveniencia de reforzar las categorías estratégicas y revisar periódicamente las categorías de menor aportación.

---

## 🤝 Los vendedores más relevantes combinan rendimiento e impacto económico

<p align="center">
  <img src="figures/performance_vendedores_scatter.png" width="750"/>
</p>

✔ La antigüedad no garantiza un mejor desempeño.

✔ Existen vendedores jóvenes con resultados sobresalientes.

✔ No se observa dependencia crítica de sellers individuales.

👉 La red de vendedores presenta una estructura diversificada que reduce los riesgos de dependencia y aporta resiliencia al marketplace.

---

## 🌍 Exploración geográfica interactiva

📍 Disponible en:

`figures/mapa_calor_pedidos.html`

---

# 💡 Insight clave

> La logística emerge como el principal factor explicativo de las diferencias observadas tanto en la experiencia del cliente como en el desempeño de los distintos mercados. Los retrasos afectan directamente a la satisfacción, mientras que la mayor parte de la variabilidad del proceso se origina en la fase de transporte.
>
> Asimismo, los mercados con mayores costes de envío para el cliente tienden a registrar menores niveles de actividad, mayores tiempos de espera y un peor desempeño operativo. La evidencia sugiere que el principal reto no reside en la gestión interna del pedido ni en la complejidad física de los productos, sino en la capacidad de reducir la variabilidad logística, mejorar el cumplimiento de las fechas prometidas y aumentar la competitividad de las condiciones de entrega ofrecidas al cliente.
>
> La mejora coordinada de costes de envío, plazos y calidad del servicio emerge así como una de las principales palancas para incrementar simultáneamente la satisfacción del cliente, la competitividad del marketplace y su potencial de crecimiento.

---

# 🚀 Recomendaciones de negocio

## 🟢 Optimizar la red logística

- Reducir retrasos severos y variabilidad en transporte.
- Ajustar las promesas de entrega a la capacidad logística real de cada mercado.
- Monitorizar pedidos con riesgo de incumplimiento.
- Priorizar mercados donde coinciden elevados costes de envío, largos tiempos de espera y alto potencial económico.

## 🔵 Optimizar el catálogo

- Potenciar las categorías que generan la mayor parte de los ingresos.
- Revisar periódicamente las categorías de baja contribución.
- Identificar oportunidades de diversificación que reduzcan la dependencia de las categorías líderes.

## 🟠 Gestionar vendedores mediante performance

- Identificar sellers con alto rendimiento y potencial de crecimiento.
- Complementar métricas de facturación con indicadores de satisfacción y eficiencia operativa.
- Utilizar métricas multidimensionales para priorizar acciones de desarrollo comercial.

## 🟣 Aprovechar los patrones de compra

- Adaptar campañas y promociones a los horarios y días de mayor actividad.
- Concentrar inversiones publicitarias en los momentos con mayor probabilidad de conversión.
- Diseñar acciones específicas para estimular la demanda en periodos de menor actividad.

---


## 🛠️ Tecnologías utilizadas

- 🐍 Python 3.13
- 🐼 Pandas
- 🔢 NumPy
- 📈 Matplotlib
- 🎨 Seaborn
- 🗺️ Folium
- 📊 Power BI
- ⚡ DAX

---

# 📌 Conclusión

El marketplace presenta una trayectoria de crecimiento sólida, elevados niveles de satisfacción y una estructura comercial diversificada.

El análisis muestra que la logística constituye una de las principales palancas de crecimiento del negocio. Los mercados con mayores costes de envío suelen presentar menores niveles de actividad, mayores tiempos de espera y un peor desempeño operativo, mientras que el cumplimiento de la fecha prometida emerge como uno de los factores que más condicionan la experiencia del cliente.

La elevada concentración de ingresos en un número reducido de categorías evidencia la importancia de las líneas de producto estratégicas, pero también pone de manifiesto una cierta dependencia del negocio respecto a ellas. Esto sugiere la conveniencia de revisar periódicamente el catálogo, racionalizar categorías de baja contribución e identificar oportunidades de crecimiento que permitan diversificar las fuentes de ingresos.

Por el contrario, la estructura de vendedores muestra un nivel de diversificación mucho mayor. La contribución económica se distribuye entre múltiples sellers y no se observa una dependencia crítica de actores individuales, lo que aporta resiliencia y reduce el riesgo operativo del marketplace.

👉 La mejora coordinada de costes de envío, tiempos de entrega y eficiencia operativa constituye la principal oportunidad identificada para acelerar el crecimiento, reforzar la competitividad del marketplace y mejorar la experiencia del cliente.

---


## 👩‍💻 Autor

**Sara García Carretero**

🔗 LinkedIn: www.linkedin.com/in/saragarciac

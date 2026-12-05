# Starlight Solar · Ingeniería solar

**V1.0 — Final · Atlas & Photovoltaic Science**

Plataforma web interactiva para aprender, analizar, dimensionar y cotizar soluciones fotovoltaicas. Desarrollada para la situación problema **De estudiante de ingeniería a consultor en energía solar**, TE1020 — Análisis de Circuitos Eléctricos.

**Autora:** María Daniela Niebla Ramos · A01742217 · Grupo 302.

**Sitio previsto:** https://danielaniebla.github.io/SolarPro/ · **Repositorio:** https://github.com/danielaniebla/SolarPro

## Objetivo

Relacionar los fundamentos eléctricos con decisiones de ingeniería solar mediante una experiencia visual que permita modificar datos, analizar escenarios y producir una propuesta técnica y comercial. El caso Education toma como referencia un aula en Culiacán, Sinaloa; Mobility presenta una solución independiente de movilidad eléctrica. Es una propuesta académica conceptual, no un proyecto ejecutivo ni una autorización de instalación.

## Funcionalidades

| Módulo | Alcance |
| --- | --- |
| Energy Lab | Inventario editable, potencia, consumo y demanda; consulta del Atlas Energético de México. |
| Solar Dynamics Lab | Efecto fotovoltaico interactivo (irradiancia, circuito abierto/cerrado, corriente y potencia relativas), trayectoria solar, generación horaria, sombras y escenarios. |
| Spatial Lab | Visualización tridimensional y distribución conceptual del aula y módulos. |
| Circuit Lab | Conexiones serie/paralelo, voltajes, corrientes y verificaciones de referencia de componentes. |
| Resilience Lab | Almacenamiento, autonomía, cargas esenciales y escenarios energéticos. |
| Solar Value Lab | Presupuesto, ahorro, recuperación simple estimada, escenarios financieros y referencias comerciales. |
| Education / Mobility | Soluciones independientes, cotización y carrito; integración de ambas soluciones. |
| Proposal Studio | Generación de informes PDF desde el navegador, con datos académicos y técnicos. |
| Fuentes y bibliografía | Referencias técnicas, comerciales, supuestos y enlaces a recursos educativos. |

## Proceso de realización

1. Definición del problema académico, alcance, caso de referencia y restricciones.
2. Identificación de cargas del aula, potencias y patrones de uso; documentación de hipótesis y equipos equivalentes.
3. Selección y dimensionamiento conceptual de módulos, inversor y batería con referencias comerciales de SYSCOM; revisión de compatibilidad eléctrica, distribución, sombras y autonomía.
4. Modelado de generación, consumo, almacenamiento, presupuestos y evaluación económica estimada.
5. Desarrollo de la identidad Starlight Solar: marfil, azul marino, cobre y dorado, con recursos visuales, simulaciones y diseño adaptable.
6. Integración de cotización, carrito, informes PDF, bibliografía y recursos didácticos del Atlas y efecto fotovoltaico.
7. Iteraciones de revisión local y preparación de archivos estáticos para publicación. La validación pública, en navegadores y dispositivos físicos, se realiza después del despliegue.

## Tecnología y estructura

HTML, CSS y JavaScript del lado del cliente, con recursos multimedia y bibliotecas incorporadas. No requiere backend, base de datos externa ni claves de API para los cálculos principales. Las referencias externas requieren conexión. Los datos locales del navegador no se sincronizan entre dispositivos.

```text
SolarPro/
├── index.html
├── .nojekyll
├── README.md
├── style-*.css
├── js/
└── assets/
```

El HTML independiente se distribuye como respaldo fuera del paquete de publicación. El ZIP contiene el sitio modular; no es necesario subir también el HTML independiente.

## Ejecución local

Descomprimir el paquete. Para reproducir el entorno de un sitio estático, ejecutar desde esa carpeta (si se tiene Python 3):

```bash
python3 -m http.server 8000
```

Abrir `http://localhost:8000/`. También se puede abrir el HTML independiente directamente. No se necesita un proceso de compilación.

## Publicación en GitHub Pages

1. Descomprimir el ZIP y conservar la estructura de carpetas. Copiar el contenido a la raíz de la rama de publicación, incluyendo `.nojekyll`.
2. Confirmar los cambios en el repositorio. En **Settings → Pages**, elegir **Deploy from a branch**, rama `main` y carpeta `/(root)` si esa es la configuración deseada.
3. Comprobar que el despliegue finalice correctamente y abrir la URL pública sin iniciar sesión.
4. Probar Chrome, Safari y Firefox, al menos un teléfono físico, navegación, controles, Atlas, cotizador, carrito y descarga del PDF completo. Verificar legibilidad, referencias y enlaces. No confundir la validación local con la publicación efectiva.

## Caso de referencia Education

- Consumo: 91.825 kWh/día; demanda simultánea: 11.2185 kW.
- 12 módulos LONGi LR772HVH645M (645 W); 7.74 kWp, configuración 6S + 6S en MPPT independientes.
- Inversor Sol-Ark 15K2P y batería EPCOM RES39220K de 20.0704 kWh nominales.
- Presupuesto parcial de equipos con IVA: $280,227.51 MXN; no incluye costos BOS no capturados.
- La autonomía y la economía dependen de las hipótesis editables. Las cifras no constituyen una oferta comercial vigente ni garantizan producción o ahorro.

## Supuestos y límites

La generación y los escenarios meteorológicos son sintéticos, no mediciones del sitio. La tarifa, horarios, cargas, dimensiones y ciertos precios son referencias editables. El respaldo se limita a cargas críticas. La compatibilidad con la red, BMS, protecciones, estructura, sombreado real, permisos y precios deben confirmarse antes de una instalación. Los indicadores financieros completos requieren todos los costos. El laboratorio del efecto fotovoltaico usa un modelo relativo idealizado; no altera el motor de dimensionamiento ni estima la curva I–V de un módulo real.

## Referencias

- [Atlas Energético de México · Starlight Solar](https://danielaniebla.github.io/Atlas-Electrico-de-Mexico-Starlight-Solar/#fuentes)
- [SYSCOM · LONGi](https://betaweb.syscom.mx/products/237575), [Sol-Ark](https://betaweb.syscom.mx/products/232281), [EPCOM](https://betaweb.syscom.mx/products/254481).
- [U.S. Department of Energy · How Does Solar Energy Work?](https://www.energy.gov/cmei/systems/how-does-solar-energy-work)
- [U.S. Department of Energy · Solar Photovoltaic Performance and Efficiency Basics](https://www.energy.gov/cmei/systems/solar-photovoltaic-performance-and-efficiency-basics)
- [GitHub Pages · Documentación de publicación](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site)

La bibliografía ampliada de componentes, amenidades y supuestos se encuentra dentro del sitio. Los informes completos conservan las referencias técnicas y comerciales anteriores.

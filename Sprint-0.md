# Sección 1. Generalidades del Proyecto
## Descripción del Problema y Solución Software

### Análisis del Problema Detectado

# Análisis de la plataforma de comercio electrónico: Oportunidades de mejora


Tras una revisión del funcionamiento actual de la plataforma de comercio electrónico, se identificaron diversas oportunidades de mejora en áreas críticas como la **experiencia del usuario (UX)**, la **recolección y análisis de datos**, y la **gestión financiera**. A continuación, se detallan los hallazgos y el impacto potencial de no abordar estas deficiencias.


## 1. Experiencia de usuario y personalización

Actualmente, el sistema no registra automáticamente las interacciones de los usuarios con los productos (clics, tiempo en página, adiciones al carrito). Esta limitación impide entender el comportamiento real de los clientes. Como resultado, la **tasa de conversión (CR)** de la plataforma se sitúa en un **1.5%**, por debajo del promedio de la industria que oscila entre el **2% y 3%**.

Además, la ausencia de un historial de navegación y búsqueda personalizado impide ofrecer recomendaciones ajustadas a los intereses del usuario. Esto afecta negativamente las ventas cruzadas y las ventas adicionales. Un estudio de McKinsey & Company reveló que las **recomendaciones personalizadas pueden aumentar los ingresos hasta en un 20%**. La falta de esta funcionalidad nos hace perder una oportunidad significativa de crecimiento.


## 2. Recolección y análisis de datos

Se evidenció la ausencia de mecanismos para visualizar gráficamente el rendimiento de los productos y las tendencias de compra. Esto dificulta la toma de decisiones estratégicas. Por ejemplo, el equipo administrativo no puede identificar fácilmente los productos con mayor demanda, lo que provoca que **el 30% del inventario no se mueva en un trimestre**, generando costos de almacenamiento innecesarios.

La incapacidad para analizar el **comportamiento del cliente** también impacta directamente en las campañas de marketing. Sin datos claros, el **costo de adquisición de cliente (CAC)** se eleva en un **15%** respecto al promedio de la industria, ya que las campañas no están optimizadas para los segmentos de audiencia más rentables.


## 3. Gestión de reseñas y reputación

El sistema actual no permite una gestión eficiente de las reseñas de productos, ni presenta información clave como calificaciones promedio o filtros útiles. Esta deficiencia es crítica, ya que **el 93% de los consumidores leen reseñas online antes de tomar una decisión de compra**, según un informe de BrightLocal.

La falta de visibilidad y organización de las reseñas de clientes, que en la plataforma son **menos del 5% del total de las transacciones**, genera una pérdida de confianza y credibilidad. Una gestión adecuada de las reseñas podría aumentar las ventas en un **18%**, ya que los clientes potenciales se sentirían más seguros al tomar su decisión.

### Solución Software Propuesta

Como respuesta a los hallazgos anteriores, se propone el desarrollo e implementación de una solución software integral enfocada en tres pilares: analítica de usuario, visualización de datos y experiencia social de compra. Esta solución estará integrada directamente a la plataforma de comercio electrónico de la empresa.

El sistema propuesto contará con las siguientes funcionalidades:

* Registro automático de todas las interacciones de los usuarios (vistas, clics, compras) con los productos.
* Almacenamiento del historial de navegación y búsqueda para mejorar la personalización de la experiencia.
* Visualización del historial de compras por parte del usuario, ordenado cronológicamente.
* Generación de informes automáticos sobre los productos más populares y el comportamiento de los usuarios.
* Herramientas de filtrado para que los administradores puedan analizar los datos según fechas, categorías y perfiles demográficos.
* Visualizaciones gráficas que faciliten la interpretación de tendencias de venta y comportamiento del consumidor.
* Módulo de reseñas que permita a los clientes calificar los productos (de 1 a 5 estrellas) y dejar comentarios escritos.
* Visualización de la calificación promedio y número total de reseñas en cada producto.
* Opciones para que los usuarios ordenen las reseñas por fecha, calificación o utilidad.

Esta solución busca transformar la plataforma actual en un sistema más inteligente, orientado a los datos y centrado en el usuario, con el fin de aumentar la eficiencia operativa, mejorar la toma de decisiones estratégicas y fortalecer la fidelidad del cliente.


## Personas y roles del proyecto 
| Integrante | Correo Institucional | Rol |
|---|---|---|
| Jennifer Andrea López Gómez |jalopezg4@eafit.edu.co|Analista-Desarrollador|
| Juan Manuel Zapata Olaya | jmzapatao@eafit.edu.co |  Scrum Master-Desarrollador |
| Andru Yohanes Quiroz Ochoa | ayquirozo@eafit.edu.co | Tester-Desarrollador |

## Público objetivo y contexto 

### Contexto

En la actualidad, el comercio electrónico ha tomado un papel protagónico en el comportamiento de consumo de las personas. Las plataformas digitales ya no solo deben permitir la compra de productos, sino también ofrecer experiencias personalizadas, confiables y basadas en datos. La recolección de información sobre el comportamiento del usuario y la posibilidad de analizarla de manera visual y en tiempo real son ahora elementos clave para tomar decisiones comerciales acertadas.

Este proyecto surge como respuesta a la necesidad de contar con una plataforma de comercio electrónico que no solo facilite la venta de productos, sino que también incorpore herramientas avanzadas de analítica, visualización de datos y sistemas sociales como reseñas y calificaciones. Todo esto con el objetivo de mejorar la experiencia del usuario y optimizar la toma de decisiones por parte de los administradores del sistema.

### Público Objetivo

El sistema está diseñado para atender las necesidades de dos grandes grupos de usuarios:

#### 1. Usuarios finales (clientes)
- Personas que compran productos a través de la plataforma.
- Buscan una experiencia de navegación fluida, recomendaciones personalizadas y opiniones confiables de otros usuarios.
- Necesitan acceder fácilmente a su historial de compras y consultar reseñas para tomar decisiones informadas.

#### 2. Administradores del sistema
- Encargados de gestionar el catálogo de productos, revisar métricas y optimizar estrategias comerciales.
- Requieren herramientas que les permitan visualizar comportamientos de los usuarios, filtrar datos por criterios específicos y generar reportes de rendimiento de productos.
- Necesitan un entorno seguro, con interfaces de fácil uso, para tomar decisiones basadas en datos actualizados.

Este enfoque dual permite que tanto los usuarios como los administradores se beneficien de una plataforma robusta, dinámica y centrada en los datos.

## Descripción del proceso de interacción 
### Usuario visitante (no autenticado)
* Entra a la plataforma desde la página principal.
* Puede buscar productos electrónicos.
* Puede ver detalles de productos.
* Puede registrarse o iniciar sesión para comprar.

###  Usuario registrado (cliente)
* Inicia sesión en su cuenta.
* Navega productos, los agrega al carrito.
* Realiza compras.
* Consulta el historial de pedidos.
* Deja reseñas o valoraciones de productos.
* Puede cerrar sesión.

###  Administrador del sistema
* Inicia sesión en el panel de administración.
* Agrega, edita o elimina productos electrónicos.
* Revisa reportes generales.



# Glosario de términos

A continuación se definen los términos más relevantes utilizados en la documentación del sistema:

### Analítica
Proceso de recopilación, procesamiento e interpretación de datos para obtener información útil sobre el comportamiento de los usuarios y el rendimiento de los productos dentro de la plataforma.

### Calificación
Valoración numérica (generalmente de 1 a 5 estrellas) que un usuario asigna a un producto luego de haberlo adquirido, como forma de compartir su nivel de satisfacción.

### Carrito de compras
Funcionalidad que permite a los usuarios agregar productos que desean adquirir antes de proceder con el pago. Es una representación temporal del pedido del usuario.

### Click
Interacción registrada cuando un usuario hace clic en un elemento específico de la plataforma, como un botón, imagen o enlace de producto.

### Dashboard
Panel visual donde se presentan métricas, gráficos e indicadores clave del sistema, normalmente destinado a los administradores.

### Demografía
Información estadística sobre los usuarios, como edad, género o ubicación geográfica, usada para segmentar y analizar comportamientos.

### Historial de compras
Registro cronológico de todas las compras realizadas por un usuario dentro de la plataforma.

### Historial de navegación
Conjunto de productos o categorías que un usuario ha visualizado o buscado durante su interacción con el sistema.

### Interacción
Cualquier acción que un usuario realiza dentro de la plataforma (clics, vistas, búsquedas, compras, reseñas).

### Producto
Elemento disponible en la plataforma para ser visualizado, reseñado o adquirido por los usuarios. Contiene información como nombre, precio, categoría, imagen, entre otros.

### Recomendaciones personalizadas
Sugerencias generadas por el sistema con base en el historial de navegación y comportamiento del usuario, con el fin de mejorar la experiencia de compra.

### Reseña
Opinión escrita por un usuario sobre un producto adquirido, normalmente acompañada de una calificación. Permite compartir experiencias con otros compradores.

### Usuario registrado
Persona que ha creado una cuenta en la plataforma, lo que le permite acceder a funcionalidades adicionales como historial, carrito, reseñas y personalización.

### Visualización de datos
Representación gráfica o tabular de la información recolectada por el sistema, útil para la toma de decisiones.

### Vista
Interacción registrada cuando un usuario accede a la página de un producto o sección del sistema.



# Sección 2. Determinación de necesidades 
## Requisitos Funcionales
**RF 1:** El sistema debe registrar automáticamente cada interacción del usuario con los productos (vistas, clics, compras).

**RF 2:** El sistema debe almacenar el historial de búsqueda y navegación de cada usuario.

**RF 3:** El sistema debe permitir al usuario visualizar su historial de compras, ordenado por fecha.

**RF 4:** El sistema debe generar informes de analíticas sobre los productos más vistos, comprados y añadidos al carrito.

**RF 5:**  El sistema debe permitir a los administradores filtrar los datos de analítica por rango de fechas, categoría de producto y demografía del usuario.

**RF 6:**  El sistema debe mostrar gráficos y visualizaciones para representar las tendencias de ventas y el comportamiento del usuario.

**RF 7:** El sistema debe permitir a los usuarios registrados dejar una reseña escrita y una calificación (de 1 a 5 estrellas) para cada producto.

**RF 8:** El sistema debe mostrar la calificación promedio y el número total de reseñas en la página de cada producto.

**RF 9:** El sistema debe permitir a los usuarios ordenar las reseñas por fecha (más recientes), calificación (más alta/baja) y utilidad.

**RF 10:** La plataforma debe generar reportes detallados y personalizables sobre el rendimiento financiero.

**RF 11:**  El sistema debe identificar y mostrar de forma clara qué productos son los más vendidos en un período determinado.

**RF 12:**  Para mantener la trazabilidad, el sistema debe registrar cada movimiento de inventario, incluyendo entradas (nuevos productos) y salidas (ventas o devoluciones).

**RF 13:**  El sistema debe permitir la organización de los productos en categorías y subcategorías (por ejemplo, "Smartphones", "Accesorios", "iPhone", "Samsung")

## Exploración de antecedentes 

### 1. Amazon
url: https://www.amazon.com 
<img width="1921" height="927" alt="image" src="https://github.com/user-attachments/assets/f297b64a-37f9-48b1-b3e5-aab62dc3cb8c" />
<img width="1874" height="898" alt="image" src="https://github.com/user-attachments/assets/75249c2d-452a-45ed-b741-729b94eecf29" />

### 2. Mercado Libre
url: https://www.mercadolibre.com.co/
<img width="1265" height="852" alt="image" src="https://github.com/user-attachments/assets/d4aa72d7-7774-4dac-a1ec-d30f1888b01f" />

### 3. Falabella
url: https://www.falabella.com.co/falabella-co
<img width="1898" height="861" alt="image" src="https://github.com/user-attachments/assets/0db6b776-fc7b-4c04-a3de-f2e44c44f9aa" />

Estas tres aplicaciones, si bien son gigantes del comercio electrónico con un amplio alcance, no se especializan únicamente en dispositivos móviles. Nuestra aplicación busca diferenciarse precisamente en ese nicho, ofreciendo una experiencia de compra y venta más enfocada. Nuestro objetivo es ser una plataforma ideal para los pequeños vendedores de dispositivos móviles, brindándoles herramientas específicas y un entorno más adecuado para hacer crecer sus negocios, algo que los grandes mercados generalistas no pueden ofrecer de manera tan personalizada.

# Sección 3. User Story Mapping y Backlog del Producto
## Story Mapping 
![Imagen de WhatsApp 2025-08-03 a las 23 42 43_9d72ddb7](https://github.com/user-attachments/assets/11a93e96-2605-4d7c-8c73-7dab50ba9b66)
## Backlog 
[Enlace Backlog](https://github.com/users/jennlope/projects/1/views/1)
## Sprint 1 Planning
Las historias de usuario asignadas al **Sprint 1** se encuentran organizadas en la columna "To Do" del tablero de GitHub Projects.
 
<img width="354" height="519" alt="image" src="https://github.com/user-attachments/assets/d982659b-6c24-4bd7-b4ba-a53e60348f9f" />
<img width="359" height="471" alt="image" src="https://github.com/user-attachments/assets/109457cb-fe27-4762-b541-cd7598c20ad9" />
<img width="356" height="274" alt="image" src="https://github.com/user-attachments/assets/97d541dc-9e85-44e7-8d49-d663e0d0250e" />



# Diseño de la Arquitectura 
## Alcance 
El sistema está diseñado para cubrir integralmente las necesidades de una plataforma de comercio electrónico moderna, con un fuerte enfoque en la analítica del comportamiento del usuario, visualización de datos, personalización de la experiencia de compra y administración de reseñas. Se busca brindar tanto a los usuarios finales como a los administradores una experiencia completa, intuitiva y basada en datos reales.

El alcance del sistema abarca:

- Seguimiento de interacciones del usuario con los productos (vistas, clics, compras).
- Historial de navegación y compras personalizado para cada usuario.
- Sistema de reseñas y calificaciones.
- Generación de reportes y visualizaciones interactivas.
- Herramientas de análisis para administradores con filtros avanzados.
- Visualización de métricas relevantes en tiempo real.
- Seguridad en el acceso y protección de datos.

## Dimensiones del sistema y Requisitos no funcionales

Las principales dimensiones que definen el sistema son:

- **Interacción Usuario-Producto:** Captura automática de actividades del usuario en la plataforma.
- **Persistencia de Datos de Usuario:** Historiales de navegación, búsquedas y compras almacenados para uso interno y personalización.
- **Gestión de Opiniones:** Reseñas con calificación, ordenamiento por utilidad, fecha o puntuación.
- **Análisis y Reportes:** Visualización de métricas clave sobre comportamiento y ventas.
- **Panel Administrativo:** Interfaz de gestión con herramientas analíticas y filtros personalizados.
- **Seguridad:** Autenticación de usuarios y protección de la información sensible.
- **Modularidad y Escalabilidad:** Diseño orientado a módulos que permite expansión futura.

### Requisitos No Funcionales

Para garantizar la calidad del sistema, se definen los siguientes requisitos no funcionales:

- **Rendimiento:**  
  El sistema debe responder de forma ágil, incluso cuando múltiples usuarios estén interactuando de forma simultánea.

- **Escalabilidad:**  
  La arquitectura debe permitir el crecimiento en cantidad de usuarios, productos y volumen de datos, sin afectar la estabilidad del sistema.

- **Seguridad:**  
  Toda la información personal y de navegación debe almacenarse de manera segura. Se debe implementar autenticación de usuarios y protección contra accesos no autorizados.

- **Disponibilidad:**  
  El sistema debe estar disponible el 99.9% del tiempo, permitiendo el acceso desde diferentes dispositivos y navegadores.

- **Mantenibilidad:**  
  El código y la estructura del sistema deben permitir modificaciones, actualizaciones o incorporación de nuevas funcionalidades sin afectar el núcleo operativo.

- **Compatibilidad:**  
  El sistema debe funcionar correctamente en los principales navegadores web y adaptarse a diferentes tamaños de pantalla (responsive design).

- **Usabilidad:**  
  Las interfaces deben ser intuitivas y orientadas a una experiencia de usuario fluida, con navegación clara y accesible.

## Modelado del dominio

<img width="729" height="807" alt="image" src="https://github.com/user-attachments/assets/7d4a2157-e27e-4edb-b2f0-014d68d03f1f" />
![Imagen de WhatsApp 2025-08-06 a las 16 12 03_5c0b27d3](https://github.com/user-attachments/assets/722fc3ae-018f-4bcc-8fb4-8a121f9a1453)


## Descripción de los componentes

A continuación se describen los principales componentes del sistema propuesto, sus funciones y cómo se relacionan entre sí:

### 1. Componente de Registro de Interacciones
Este módulo se encarga de capturar automáticamente las acciones que realiza el usuario dentro de la plataforma (clics, vistas, compras). Cada interacción se guarda con su respectivo timestamp, ID del usuario y del producto asociado. Esta información alimenta los módulos de analítica y recomendaciones.

### 2. Componente de Historial de Navegación y Compras
Encargado de almacenar y gestionar el historial individual de cada usuario, incluyendo búsquedas, productos vistos y compras realizadas. Este historial puede ser consultado desde el perfil del usuario y sirve como base para recomendaciones personalizadas.

### 3. Componente de Reseñas y Calificaciones
Permite a los usuarios dejar opiniones escritas y calificaciones sobre los productos adquiridos. También gestiona la visualización de calificaciones promedio y permite ordenar las reseñas por fecha, utilidad o puntuación.

### 4. Componente de Analítica
Genera reportes automáticos sobre el comportamiento de los usuarios y el rendimiento de los productos (más vistos, más comprados, más agregados al carrito). Este componente ofrece datos valiosos tanto para el área comercial como para marketing.

### 5. Componente de Visualización de Datos
Integra gráficos y dashboards interactivos que muestran las tendencias de ventas, actividad de los usuarios, productos más relevantes, entre otros. Este componente facilita la interpretación de los datos generados por el módulo de analítica.

### 6. Componente de Filtros Administrativos
Brinda a los administradores herramientas para filtrar los datos recolectados por fecha, categoría de producto o demografía del usuario. Esto permite realizar análisis más específicos y tomar decisiones informadas.

### 7. Componente de Seguridad y Autenticación
Módulo encargado de gestionar los accesos, permisos de usuarios (cliente, administrador) y protección de datos sensibles. Incluye el login, registro y control de sesiones activas.

### 8. Componente de Gestión de Productos
Se encarga de almacenar, actualizar y mostrar la información de los productos disponibles en la plataforma. Cada producto contiene atributos como nombre, descripción, precio, imágenes, categoría, disponibilidad, etc.

### 9. Componente de Carrito de Compras
Permite a los usuarios registrados agregar productos al carrito, modificar cantidades y proceder al proceso de compra. Este componente está vinculado al historial de compras y a las estadísticas de producto.

---

Estos componentes trabajan en conjunto para brindar una plataforma robusta, adaptable y centrada tanto en la experiencia del usuario como en la toma de decisiones basadas en datos.

## Diagrama de componentes del sistema 
![WhatsApp Image 2025-08-05 at 12 28 34 AM](https://github.com/user-attachments/assets/7d2d2f2e-d7ea-47fb-ab5e-8b12594ec84e)

## Tecnologías a emplear
| Herramienta/Plataformas | Descripción |
|---|---|
|Python|Lenguaje de programación principal utilizado en el backend del sistema.|
|Django|Framework web de alto nivel basado en Python. Facilita el desarrollo rápido y seguro de aplicaciones web.|
|HTML5|Lenguaje de marcado usado para estructurar el contenido en el frontend.|
|SQLite3|Base de datos relacional liviana, utilizada en fase de desarrollo por defecto en Django.|
|Visual Studio Code|Editor de código fuente utilizado para escribir, organizar y depurar el código del proyecto. Soporta múltiples extensiones útiles para desarrollo con Django y Python.|
|GitHub|Plataforma de control de versiones basada en Git, utilizada para alojar el repositorio del proyecto, colaborar en equipo y hacer seguimiento del desarrollo.|
|Docker|Herramienta de virtualización ligera que permite contenerizar la aplicación, asegurando que funcione igual en cualquier entorno. Útil para pruebas y despliegue.|
# Diseño de Interfaces
## Prototipo
https://app.uizard.io/p/f5576bfa/preview
## Prueba de prototipo
<img width="989" height="617" alt="image" src="https://github.com/user-attachments/assets/21fda153-2633-48b6-aa02-c54641943226" />
<img width="992" height="624" alt="image" src="https://github.com/user-attachments/assets/e194389a-4955-41a0-8fe8-7a1d1c6efcf3" />
<img width="1001" height="635" alt="image" src="https://github.com/user-attachments/assets/b21c05c4-9718-4579-a65d-e4b36580e958" />
<img width="991" height="630" alt="image" src="https://github.com/user-attachments/assets/a3425f43-981d-4ef8-85fe-aea0187b5dca" />
<img width="998" height="629" alt="image" src="https://github.com/user-attachments/assets/abb80ff0-a0ca-4b45-9987-bf5cfd81aea1" />





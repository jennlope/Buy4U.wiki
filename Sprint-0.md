# Sección 1. Generalidades del Proyecto
## Descripción del problema y su solución software

## Personas y roles del proyecto 
| Integrante | Correo Institucional | Rol |
|---|---|---|
| Jennifer Andrea López Gómez |jalopezg4@eafit.edu.co|Analista-Desarrollador|
| Juan Manuel Zapata Olaya | jmzapatao@eafit.edu.co | Stakeholder-Desarrollador |
| Andru Yohanes Quiroz Ochoa | ayquirozo@eafit.edu.co | Tester-Desarrollador |

## Público objetivo y contexto 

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



## Glosario de términos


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
## Dimensiones del sistema y Requisitos no funcionales
## Modelado del dominio

<img width="729" height="807" alt="image" src="https://github.com/user-attachments/assets/7d4a2157-e27e-4edb-b2f0-014d68d03f1f" />

## Descripción de los componentes
## Diagrama de componentes del sistema 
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
## Prueba de prototipo
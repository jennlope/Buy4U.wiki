# Pruebas Funcionales Manuales

# Pruebas Automáticas de Software

## Estrategia de Automatización

Durante el desarrollo del proyecto Buy4U, se implementó una estrategia de pruebas automáticas enfocada en garantizar la correcta funcionalidad de las principales aplicaciones del sistema:

* accounts (autenticación de usuarios)

* shop (gestión de productos, carrito de compras y vista de administrador)

Las pruebas fueron desarrolladas utilizando el módulo de testing integrado en Django (django.test.TestCase), el cual permite simular peticiones HTTP, crear datos temporales en una base de datos de prueba y verificar comportamientos de vistas, modelos y formularios sin afectar la base de datos real.

* pytest accounts/ -v -s
* python manage.py test shop

## Cobertura de las Pruebas
### App accounts

Las pruebas verificaron:

* Registro de nuevos usuarios mediante UserCreationForm.

* Inicio y cierre de sesión con AuthenticationForm.

* Mensajes de éxito o error al autenticarse.

* Redirecciones correctas después de cada acción.

<img width="1001" height="392" alt="image" src="https://github.com/user-attachments/assets/34cea33f-5238-435f-9835-7cbf17f3cfc2" />


### App shop

Las pruebas incluyeron:

* Visualización de productos en la tienda (ShopView).

* Filtrado por categoría y búsqueda de productos.

* Agregar, actualizar y eliminar productos del carrito (CartView).

* Creación y edición de productos en el panel de administración (admin_product_view).

* Generación de reportes (GenerarReporteView).

* Validación de servicios externos (IA y clima) usando datos dummy.

Durante las pruebas, se generaron objetos de ejemplo (Product, User, Category, etc.) en una base de datos temporal, lo que permitió comprobar el correcto funcionamiento del flujo sin depender de datos reales.

<img width="1142" height="774" alt="image" src="https://github.com/user-attachments/assets/65ac43c7-fd11-432b-9371-8e98af683722" />


## Opinión y Experiencia

La experiencia de implementar pruebas automáticas en Django fue muy positiva.
El framework ofrece herramientas robustas y fáciles de integrar, lo que permite simular comportamientos reales del usuario y detectar posibles errores antes de desplegar el sistema en producción.

Entre los principales beneficios observados:

* Aumento de la confiabilidad del código y la seguridad en los cambios.

* Reducción del tiempo invertido en pruebas manuales.

Posibilidad de automatizar la validación de funcionalidades críticas como el login, carrito y gestión de productos.

A futuro, se planea extender la cobertura con herramientas como pytest, coverage y pytest-html para generar reportes visuales y medir el porcentaje de código probado.
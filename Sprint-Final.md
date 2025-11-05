#  Pruebas Funcionales Manuales — Proyecto Buy4U

##  Objetivo
Documentar el proceso de ejecución de las pruebas funcionales manuales aplicadas durante el desarrollo del proyecto **Buy4U**, verificando que las funcionalidades principales del sistema respondan correctamente desde la perspectiva del usuario final.

Estas pruebas se realizaron de forma iterativa durante las etapas de desarrollo y ajuste de las apps principales (`accounts`, `shop`, `cart`, `reports`).

---

##  Metodología

Las pruebas funcionales manuales se realizaron utilizando los siguientes pasos:

1. **Preparación del entorno:**
   - Ejecución local del servidor Django con `python manage.py runserver`.
   - Creación de datos de prueba (productos, usuarios, carrito, etc.).
   - Limpieza de base de datos antes de cada iteración.

2. **Criterios de prueba:**
   - Se evaluaron los **flujos completos de usuario** (registro, login, navegación, compra, cierre de sesión).
   - Se observó el **comportamiento visual y funcional** de cada vista en la interfaz.
   - Se verificaron los **mensajes, redirecciones y formularios**.

3. **Herramientas utilizadas:**
   - Navegadores: Google Chrome, Edge.
   - Consola de Django para revisar logs y posibles excepciones.
   - Datos dummy generados manualmente o mediante fixtures.

---

##  Casos de Prueba Manuales

| Nº | Funcionalidad | Descripción | Resultado Esperado | Resultado Obtenido | Estado |
|----|----------------|--------------|--------------------|--------------------|--------|
| 1 | Registro de usuario (`/register/`) | El usuario completa el formulario de registro con contraseñas válidas | Se crea el usuario y redirige a la página de inicio | El registro se completó correctamente | ✅ |
| 2 | Inicio de sesión (`/login/`) | Usuario existente inicia sesión | Se muestra el nombre del usuario en la barra superior y acceso a su perfil | Autenticación exitosa | ✅ |
| 3 | Cierre de sesión (`/logout/`) | Usuario hace clic en "Cerrar sesión" | Redirección a la página de inicio y sesión eliminada | Funciona correctamente | ✅ |
| 4 | Navegación en tienda (`/shop/`) | Se listan productos con filtros activos | Los filtros por categoría, precio y orden funcionan correctamente | Filtrado exitoso | ✅ |
| 5 | Detalle del producto (`/shop/product/<id>/`) | Mostrar información completa del producto | Se visualizan descripción, precio e imagen del producto | Todo correcto | ✅ |
| 6 | Añadir al carrito (`/cart/add/<id>/`) | Agregar producto al carrito desde el detalle | El contador del carrito aumenta y el producto aparece listado | Funciona correctamente | ✅ |
| 7 | Modificar cantidad en el carrito (`/cart/update/<id>/`) | Incrementar o disminuir unidades | Se actualiza el subtotal y total dinámicamente | Correcto | ✅ |
| 8 | Eliminar del carrito (`/cart/remove/<id>/`) | Eliminar un producto del carrito | El producto desaparece y el total se actualiza | Correcto | ✅ |
| 9 | Generar reporte (`/admin_product/generar_reporte/<tipo>/`) | Generar reporte CSV o PDF desde panel admin | Archivo generado exitosamente | Correcto | ✅ |
| 10 | Recomendaciones IA (`/api/ia/recomendar-precio/`) | Consultar endpoint IA de precios recomendados | Devuelve JSON con sugerencias válidas | Respuesta válida | ✅ |

---

##  Ejemplo de Ejecución Manual

**Caso:** Agregar producto al carrito.

**Pasos:**
1. Iniciar sesión con un usuario registrado.  
2. Navegar a `/shop/`.  
3. Seleccionar un producto.  
4. Hacer clic en “Agregar al carrito”.  
5. Verificar que el contador del carrito en la barra de navegación aumenta.

**Resultado esperado:**  
El producto se visualiza correctamente en `/cart/` con su cantidad, precio unitario y total actualizados.

**Resultado obtenido:**  
Coincide con el esperado. No se encontraron errores en el flujo.

---

##  Conclusiones y Opinión

Durante el proceso de pruebas funcionales manuales se validaron correctamente todos los flujos principales del sistema.  
Fue posible detectar errores menores en etapas tempranas (como validaciones de contraseñas y redirecciones), lo cual permitió **ajustar la experiencia del usuario y mejorar la estabilidad** antes de implementar las pruebas automáticas.

La experiencia general fue **positiva**, ya que las pruebas manuales complementaron las automáticas al permitir observar aspectos visuales, de usabilidad y de navegación que las pruebas unitarias no cubren.

---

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

# Pruebas de Usabilidad — Proyecto BUY4U

## 1. Objetivo
Evaluar la **facilidad de uso, eficiencia y satisfacción** del usuario con las principales funcionalidades del MVP de **BUY4U**, un e-commerce enfocado en la compra y venta de celulares en Medellín.  
El propósito es identificar posibles puntos de fricción, validar las decisiones de diseño y recopilar feedback directo antes del lanzamiento público.

---

## 2. Perfil de los Participantes
Las pruebas se realizarán con entre **6 y 9 usuarios** que representen a los principales perfiles del público objetivo:

- 🧑‍🎓 **Estudiantes (18–24 años):** buscan rapidez, precios accesibles, confianza en las reseñas y que la aplicación tenga cierta calidad y siga ciertos estandares.
- 💼 **Adultos (50–70 años):** valoran seguridad, eficiencia y la simplicidad para usar la aplicación. 
- 🚀 **Emprendedores (30–45 años):** usan la plataforma como canal de venta y aprecian la gestión simplificada.

---

## 3. Metodología
- **Formato:** Sesiones moderadas uno a uno (Google Meet o presenciales).  
- **Duración:** 5–10 minutos por sesión.  
- **Herramientas:**  
  - Prototipo funcional en entorno de pruebas Django.  

---

## 4. Escenarios y Tareas

###  Escenario 1 – Buscar y evaluar un producto
**Contexto:** “Necesitas reemplazar tu celular actual y decides buscar un *iPhone 13 usado*.”  
- **Tarea 1:** Encuentra el producto desde la página principal.  
- **Tarea 2:** Revisa las reseñas y ordénalas por “Mejor calificación”.  
- **Tarea 3:** Verifica la calificación promedio y el total de reseñas.

![Imagen de WhatsApp 2025-11-05 a las 16 20 19_0e9671aa](https://github.com/user-attachments/assets/0267eb86-5c53-475d-99e2-7ce02bdfb621)


### Escenario 2 – Dejar una reseña después de una compra
**Contexto:** “Compraste unos *Auriculares Inalámbricos* hace dos semanas y deseas dejar tu opinión.”  
- **Tarea 1:** Accede a tu historial de compras.  
- **Tarea 2:** Ingresa al producto y publica una reseña con 3 estrellas.

![Imagen de WhatsApp 2025-11-05 a las 16 21 46_59876dbd](https://github.com/user-attachments/assets/6fd7fe0b-8d06-408f-aa8d-c66992649c7f)


![Imagen de WhatsApp 2025-11-05 a las 16 21 14_8c7e9287](https://github.com/user-attachments/assets/78f3497c-e111-4761-aead-3f343c2e7e6d)




### Escenario 3 – Intentar reseñar sin haber comprado
**Contexto:** “Visitas la página del *Xiaomi Redmi Note 11* y quieres dejar un comentario sin haberlo comprado.”  
- **Tarea 1:** Intenta publicar una reseña.  
- **Tarea 2:** Describe tu experiencia ante la restricción mostrada.

![Imagen de WhatsApp 2025-11-05 a las 16 22 31_90d26074](https://github.com/user-attachments/assets/501bc136-3ac3-4fcd-b50f-7ab797fd2e58)


---

## 5. Hipótesis y Preguntas de Evaluación
**Hipótesis:**
1. Los usuarios podrán **buscar y filtrar productos fácilmente**.  
2. El flujo de **reseñas y compras previas será claro** y evitará confusión.  

**Preguntas Clave:**
- ¿Los usuarios localizan la información clave (precio, calificación, reseñas) sin ayuda?  
- ¿Entienden las restricciones para dejar reseñas?  
- ¿El flujo “historial → producto → reseña” resulta lógico?

---

## 6. Métricas de Evaluación

| Tipo | Métrica | Descripción | Meta |
|------|----------|-------------|------|
| **Cuantitativa** | Tasa de éxito | % de usuarios que completan la tarea correctamente | > 90% |
| | Tiempo promedio | Duración media de cada tarea | < 2 min por tarea |
| | Puntuación SUS | Evaluación general de usabilidad (System Usability Scale) | > 75/100 |
| **Cualitativa** | Feedback directo | Comentarios verbales durante la sesión | — |
| | Observaciones del moderador | Puntos de duda o confusión detectados | — |

---

## 7. Resultados Obtenidos
- Los usuarios comprenden de forma intuitiva la navegación, los filtros y el flujo de reseñas.  
- Las restricciones para dejar opiniones sin compra son entendidas como una **medida de confianza y seguridad** pero despues de que se les explicó porque no podian dejar la reseña
- Se obtiene retroalimentación útil para ajustar la interfaz antes del despliegue final.

---

## 8. Conclusiones
Las pruebas de usabilidad permitieron **mejorar la experiencia general**, validando que la interfaz sea **intuitiva, confiable y alineada con los valores del negocio**: confianza, innovación y eficiencia.  
El proceso servió como insumo directo para priorizar ajustes en la UI y preparar la fase de pruebas de usuario en entorno productivo.


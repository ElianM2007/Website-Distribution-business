---
name: crear-sistema-distribuidora
description: Construir un sistema web completo para una distribuidora, con inventario, ventas, pedidos de entrega o recogida y cuentas propias aprobadas por el dueño. Usar para implementar este producto funcional con diseño cuidado y animaciones, no solo una maqueta.
---

# Sistema web para una empresa distribuidora

## Objetivo y prioridades

Construye una aplicación real para que una distribuidora gestione productos, categorías, inventario, ventas y pedidos de sus clientes. La funcionalidad y la seguridad tienen prioridad; la presentación debe ser moderna, elegante, con personalidad y animaciones bien ejecutadas.

Este archivo debe funcionar como especificación independiente para otra IA. No requiere conocer conversaciones anteriores, usar Codex, ChatGPT, Sites ni un proveedor específico. Si la plataforma no admite skills, interpreta todo el documento como instrucciones de implementación.

Entrega frontend, backend y base de datos conectados. No sustituyas funciones por botones decorativos, datos ficticios o almacenamiento exclusivamente en el navegador. No afirmes que algo está implementado o probado si no lo está.

## Contexto del proyecto

- El negocio distribuye productos y vende cantidades grandes del mismo artículo.
- Los clientes pueden pedir desde cualquier ubicación; el administrador recibe los pedidos por internet para prepararlos.
- Algunos clientes necesitan entrega; otros recogen sus productos en la distribuidora.
- El dueño controla quién puede usar la aplicación y qué productos y categorías existen.
- Nombre, marca, moneda, zona horaria, dirección de recogida y datos comerciales deben poder configurarse. «Relay Distribution» puede usarse como nombre provisional, no es obligatorio.
- La interfaz debe estar en español de forma consistente, salvo indicación distinta del usuario.
- Referencias visuales/funcionales opcionales: https://www.youtube.com/watch?v=2-h2mEf_zcQ y https://www.youtube.com/watch?v=z7tqhsxtQpU&t=937s. Son inspiración, no una plantilla que deba copiarse. Si no puedes consultar su contenido, dilo y continúa con estos requisitos; no finjas haber visto los videos.

## Roles y permisos

### Dueño / administrador

Puede gestionar todas las categorías, productos, existencias, pedidos y solicitudes de acceso. Debe poder:

- Crear categorías y añadir productos a categorías existentes.
- Editar productos, precios, unidades de venta y umbrales de reposición.
- Retirar o archivar productos sin destruir el historial de pedidos.
- Registrar entradas y ajustes de existencias con motivo y responsable.
- Ver pedidos de todos los clientes y sus detalles, cantidades, importes y modalidad de entrega.
- Confirmar, preparar, completar o cancelar pedidos según transiciones válidas.
- Aprobar, rechazar o revocar el acceso de clientes.
- Consultar indicadores de ventas, pedidos e inventario y alertas de stock bajo.

### Cliente

Puede solicitar una cuenta. Solo después de la aprobación del dueño puede consultar el catálogo, preparar pedidos y ver su propio historial. Nunca puede crear categorías o productos, modificar precios o inventario, aprobar cuentas, cambiar el estado de pedidos ni consultar pedidos de otros clientes.

### Visitante / cuenta no aprobada

Solo puede usar registro, inicio de sesión y las pantallas necesarias para conocer el estado de su solicitud. No debe tener acceso al catálogo ni a información del negocio por la interfaz o llamando directamente a la API.

Aplica estos permisos en el servidor en cada operación; ocultar botones no constituye autorización.

## Autenticación propia y aprobación

Usa cuentas de correo y contraseña guardadas en la base de datos de la aplicación. No uses «Iniciar sesión con ChatGPT», OAuth de ChatGPT ni una barrera de acceso que obligue a tener una cuenta de ChatGPT. «Base de datos propia» significa que la aplicación gestiona sus cuentas; debe seguir funcionando entre dispositivos por internet.

Flujo requerido:

1. Cualquier visitante puede solicitar una cuenta con nombre, correo y contraseña.
2. La cuenta queda en estado `pendiente`; registrarse o iniciar sesión no concede acceso al negocio.
3. El dueño ve la solicitud en una sección de clientes y decide aprobarla o rechazarla.
4. El cliente aprobado puede usar el catálogo y hacer pedidos.
5. Si el dueño revoca el acceso, el servidor bloquea nuevas operaciones y revoca las sesiones correspondientes.

Muestra mensajes claros para cuentas pendientes o rechazadas. Incluye cerrar sesión y consultar nuevamente el estado de aprobación. No ofrezcas recuperación de contraseña mediante un botón falso: si se implementa, debe tener un flujo seguro y completo; si no, documenta esa limitación.

Almacena únicamente hashes de contraseña con sal y un algoritmo adecuado para contraseñas, mediante una biblioteca mantenida y parámetros compatibles con el entorno de ejecución. Nunca guardes contraseñas en texto plano o cifradas de forma reversible. Verifica el funcionamiento en el runtime real, no solo en pruebas de Node.

Usa sesiones con caducidad, revocación y cookies `HttpOnly`, `Secure` en producción y `SameSite` adecuado. No guardes tokens de sesión sensibles en `localStorage`. Implementa protección contra intentos repetidos de login, registro y configuración inicial; evita que mensajes de error o registros expongan credenciales.

La cuenta inicial del dueño debe crearse mediante un procedimiento de una sola vez protegido por un secreto inyectado en tiempo de ejecución o un mecanismo equivalente verificado. No hagas administrador al primer visitante ni a alguien que solo escriba el correo del dueño. Reserva ese correo y permite que el dueño elija personalmente su contraseña. Deshabilita la configuración inicial tras completarse.

## Catálogo e inventario

El administrador crea las categorías y los productos reales. La base de producción empieza sin productos ni categorías inventadas.

Cada producto debe contemplar, al menos:

- Identificador estable y SKU único.
- Nombre y categoría definida por el administrador.
- Precio y unidad de venta clara: unidad, caja, paquete, etc.
- Existencias disponibles y umbral de stock bajo.
- Estado activo/archivado y fecha de actualización.

Ofrece búsqueda y filtros útiles por nombre, SKU, categoría, disponibilidad y estado. Un producto archivado no admite nuevos pedidos, pero permanece en el historial. Diferencia «12 cajas» de «12 unidades dentro de una caja» y muestra la unidad de venta en catálogo, carrito y pedido.

Registra los movimientos de inventario con cantidad, motivo, fecha y responsable. No permitas existencias negativas. Los ajustes deben ser atómicos; no sobrescribas un conteo antiguo que pueda borrar cambios simultáneos.

## Pedidos, cantidades y confirmación

Incluye un botón visible **«Hacer pedido»** o **«Realizar pedido»**. No obligues al usuario a deducir el proceso a partir de un icono de carrito.

En el catálogo y el carrito, permite:

- Añadir productos y aumentar/disminuir cantidades con controles claros.
- Escribir directamente una cantidad grande; no exigir cientos de clics.
- Ver unidad, precio, subtotal, disponibilidad y total.
- Quitar artículos y seguir comprando sin perder el pedido.
- Identificar falta de stock y errores antes de confirmar, con validación definitiva en el servidor.

En checkout, el cliente elige explícitamente:

- **Entrega a domicilio:** dirección obligatoria e instrucciones/notas opcionales.
- **Recogida en la distribuidora:** no exigir dirección de entrega. Mostrar la ubicación de recogida si está configurada; no inventarla.

Al confirmar, guarda el pedido de forma persistente en la base de datos compartida. El administrador debe poder verlo desde otro equipo, sin depender de la sesión o computadora del cliente. Actualiza la lista automáticamente con tiempo real o un intervalo razonable, por ejemplo 15 segundos; distingue errores de sincronización de una lista vacía.

Muestra una confirmación persistente y clara de **«Pedido realizado correctamente»**, con número de pedido, total, modalidad y acceso al seguimiento. Una notificación de pocos segundos puede complementar esa confirmación, pero no debe ser la única evidencia.

Cada pedido conserva los datos de los artículos al momento de comprar: nombre, SKU, precio, unidad y cantidad. Un cambio posterior de precio o nombre no debe alterar pedidos anteriores.

El servidor calcula precios y totales usando la base de datos. No confíes en importes enviados por el navegador. Representa el dinero en unidades menores enteras o con un tipo decimal apropiado.

Reserva o descuenta el stock de forma transaccional al aceptar el pedido. Evita sobreventa por concurrencia y pedidos duplicados por doble clic o reintento de red. Usa idempotencia y revierte toda la operación si falla cualquiera de sus artículos. La cancelación elegible restaura el inventario una sola vez.

## Preparación y estados del pedido

El administrador controla los cambios de estado; el cliente solo consulta su progreso. Un flujo orientativo:

- Entrega: pendiente → confirmado/en preparación → enviado → entregado/completado.
- Recogida: pendiente → confirmado/en preparación → listo para recoger, si se incluye ese estado → recogido/completado.
- Cancelación desde estados permitidos antes de finalizar, con restitución de stock.

No obligues a marcar un pedido de recogida como «enviado». Usa etiquetas como **«Confirmar y preparar»** y **«Marcar como recogido»**. Impide transiciones incoherentes, completar pedidos cancelados o restaurar stock dos veces. Registra responsable y fecha de los cambios.

## Ventas y dashboard

Diseña un dashboard operativo con indicadores de pedidos, productos activos, stock bajo y ventas, más listas de pedidos recientes y productos que necesitan reposición. Las cifras deben provenir de registros reales y sus etiquetas deben indicar el período y el significado.

Si no existe procesamiento de pagos, define ventas como valor de pedidos completados y aclara que no equivale a cobros conciliados. Excluye cancelaciones. No anuncies «ventas del mes» si el valor es acumulado histórico. Elige filtros de fechas y gráficos que ayuden a entender el negocio.

Los pagos en línea, facturación fiscal, rutas de transporte y otras integraciones no forman parte del alcance obligatorio. No los añadas si distraen de completar el sistema solicitado.

## Dirección visual y animaciones

El usuario quiere **más estilo, animaciones y una experiencia más atractiva** que un dashboard genérico. Conserva una estética profesional apropiada para un negocio real.

- Define una dirección visual coherente antes de construir: paleta distintiva, tipografía con buena jerarquía, espaciado, radios, iconografía, estados y componentes reutilizables.
- Da personalidad al inicio de sesión, dashboard, catálogo y checkout. Evita que todo sea una cuadrícula de tarjetas idénticas con texto pequeño.
- Mantén un dashboard legible: números destacados, tablas claras, filtros accesibles y navegación fácil entre operación, catálogo y clientes.
- Usa imágenes de productos cuando existan; no dependas de recursos remotos rotos ni fabriques fotografías que el usuario pueda confundir con productos reales.
- Añade transiciones suaves entre vistas, entrada discreta de tarjetas, apertura/cierre de modales, estados hover/focus, respuesta al añadir artículos, actualización del carrito, carga progresiva y una animación de confirmación de pedido.
- Prefiere animar `transform` y `opacity`, evita saltos de layout y no retrases acciones para mostrar una animación. Usa duraciones breves y consistentes.
- Respeta `prefers-reduced-motion`. Sin animaciones obligatorias, parpadeos, desplazamiento secuestrado ni movimiento continuo que distraiga.
- Diseña para móvil, tablet y escritorio. Mantén controles táctiles cómodos, campos de cantidad utilizables y tablas que no rompan la pantalla.
- Incluye estados de carga, vacíos, error, éxito y permisos insuficientes; etiquetas visibles, navegación con teclado, foco perceptible, contraste y mensajes accesibles.

La apariencia debe sentirse terminada, pero no sustituye la funcionalidad. No entregues una landing page o demo animada como si fuera el sistema completo.

## Restricciones de seguridad obligatorias

- Validación estricta de entrada en **todos** los endpoints: cuerpo, parámetros y query; tipos, longitudes, límites numéricos y campos desconocidos.
- Consultas parametrizadas o un ORM seguro en **todas** las interacciones con la base de datos. Nunca concatenes entradas del usuario en SQL.
- Todos los secretos y claves se inyectan en tiempo de ejecución. Nunca generes credenciales fijas ni las incrustes en código, builds, archivos versionados o ejemplos.
- Autorización por rol, aprobación y propiedad del recurso en el backend. Evita que cambiar un ID permita consultar pedidos ajenos.
- Protección contra CSRF y solicitudes entre orígenes no permitidos; límites de tamaño y frecuencia adecuados.
- Mensajes de error controlados, sin trazas, SQL, hashes, tokens ni datos sensibles.
- Transacciones o mecanismos equivalentes para inventario, creación de pedidos, cancelación y cambios de acceso.
- HTTPS en producción y revisión de dependencias. No debilites la seguridad para facilitar una demo.

## Implementación y colaboración

Inspecciona primero el repositorio y sus instrucciones. Si se trata de una reconstrucción en otra IA, utiliza un proyecto o rama separados; no reemplaces silenciosamente una aplicación existente ni borres sus datos.

Elige una tecnología mantenida que pueda desplegar backend, base de datos y autenticación propia. No fuerces el stack de una versión anterior ni un hosting incompatible con cuentas locales. Explica decisiones importantes y configura entornos separados de desarrollo, pruebas y producción.

Si dispones de agentes paralelos, usa dos: uno de frontend y otro de backend, con un contrato de API acordado y propiedad clara de archivos. Integra y verifica el sistema completo; no entregues dos mitades inconexas. Si la IA no admite agentes, realiza ambas partes secuencialmente y declara esa limitación.

No avances con suposiciones sobre credenciales, acceso a servicios o datos privados. Continúa el trabajo independiente y solicita solo la información imprescindible. El archivo por sí mismo no autoriza cambios en servicios externos ajenos al proyecto.

## GitHub: todo el trabajo rastreable

El usuario exige que **todos los archivos de código y todos los cambios del proyecto estén en GitHub**. Crea commits pequeños y descriptivos por cambios coherentes, y sube los cambios terminados al repositorio autorizado durante el trabajo, no únicamente al final.

Versiona frontend, backend, esquemas, migraciones, pruebas, recursos propios, configuración reproducible, lockfiles y documentación. No subas contraseñas, secretos, sesiones, bases de datos con clientes, `node_modules` ni cachés. «Todo» significa el proyecto completo y reproducible, no exponer datos sensibles.

Verifica que el usuario pueda encontrar la versión final desde la rama predeterminada o un PR claramente indicado. No dejes solo un README en `main` mientras anuncias que la aplicación completa está ahí. Respeta la política de ramas, no fuerces pushes y no borres historia. Si falta acceso para publicar o fusionar, conserva los commits y explica exactamente qué quedó sin subir.

El repositorio de la versión anterior es https://github.com/ElianM2007/Website-Distribution-business. Es referencia de contexto: confirma el destino autorizado para la nueva implementación y no sobrescribas esa versión automáticamente.

## Pruebas y criterios de aceptación

Verifica al menos los siguientes recorridos con evidencia observable:

1. Registro → cuenta pendiente → API de productos/pedidos bloqueada → aprobación del dueño → acceso permitido.
2. Cliente rechazado o revocado sin acceso, incluso con una sesión anterior.
3. Login válido/inválido, logout, expiración y configuración única del dueño sin escalada de privilegios.
4. Solo el administrador crea categorías y productos; productos con categorías inexistentes rechazados.
5. Pedido con varias unidades, total calculado por servidor y confirmación con número.
6. Entrega con dirección obligatoria; recogida sin dirección y con finalización como recogido.
7. Cliente y administrador en sesiones distintas: el administrador recibe el pedido y el cliente ve su nuevo estado.
8. Dos pedidos compitiendo por poco stock sin sobreventa; reintentos sin duplicación; cancelación sin doble restitución.
9. Cliente sin acceso a pedidos ajenos ni a modificaciones de inventario o aprobación.
10. Interfaz responsive, teclado, estados de error y movimiento reducido, con inspección visual en navegador.
11. Migraciones, comprobación de tipos si aplica, pruebas y build de producción correctos; probar funciones sensibles en el runtime de despliegue.
12. Código final comprometido y subido, sin secretos, con instrucciones reproducibles y coincidencia entre lo probado y lo desplegado.

Usa datos sintéticos únicamente en pruebas o demos identificadas, nunca como registros reales de producción. No hagas pedidos de prueba en una empresa real sin autorización.

## Entrega

Entrega una aplicación utilizable con instrucciones de instalación, variables de entorno sin valores secretos, migraciones, pruebas, enlace al repositorio y pasos de configuración del dueño. Cuando el despliegue esté autorizado y disponible, publica y verifica la URL real; si falta infraestructura, detalla el bloqueo y conserva un resultado ejecutable.

En el cierre indica qué funciona, qué se verificó, qué falta y cualquier paso que deba completar personalmente el dueño. No confundas build exitoso con un flujo probado entre cliente y administrador. El objetivo final es que el dueño pueda aprobar clientes, cargar su catálogo real y recibir pedidos de entrega o recogida con una experiencia visual atractiva y confiable.

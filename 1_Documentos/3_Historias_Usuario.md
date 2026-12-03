# Historias de usuario

## HU-01: Iniciar sesión y gestionar credenciales
**Como** usuario (Cliente, Personal o Administrador)
**Quiero** iniciar sesión de forma segura y administrar mis credenciales de acceso según mi rol
**Para** ingresar al sistema y acceder únicamente a los módulos que me corresponden

**Criterios de aceptación:**
- [ ] Permite autenticar usuarios con credenciales válidas y mostrar errores ante datos incorrectos o cuentas inactivas.
- [ ] Restringe el acceso y las acciones según el rol (Cliente, Personal o Administrador).
- [ ] Permite al Administrador crear, modificar, eliminar y activar/inactivar credenciales o sesiones de usuario.

**Prioridad:** Alta

## HU-02: Gestionar usuarios y perfiles
**Como** administrador
**Quiero** crear, consultar, actualizar, eliminar y activar/inactivar cuentas de clientes y personal
**Para** mantener el control de los usuarios, sus roles y sus datos dentro de la plataforma

**Criterios de aceptación:**
- [ ] Permite gestionar cuentas de clientes y personal y asignar permisos según el rol.
- [ ] Permite a los clientes registrarse y actualizar sus datos personales y de perfil.
- [ ] Permite al personal consultar cuentas de nuevos clientes de forma presencial.

**Prioridad:** Alta

## HU-03: Gestionar categorías y subcategorías del catálogo
**Como** administrador
**Quiero** administrar categorías principales y subcategorías de servicios y productos
**Para** organizar el catálogo de forma jerárquica y facilitar la búsqueda en la web

**Criterios de aceptación:**
- [ ] Permite crear, consultar, modificar, eliminar y activar/inactivar categorías y subcategorías vinculadas.
- [ ] Permite a clientes y personal consultar, navegar o filtrar elementos por categoría y subcategoría.

**Prioridad:** Media

## HU-04: Gestionar especialidades del personal
**Como** administrador
**Quiero** crear, consultar, actualizar, eliminar y asignar especialidades técnicas a los barberos o especialistas
**Para** vincular cada profesional con las áreas de atención que domina

**Criterios de aceptación:**
- [ ] Permite administrar especialidades (como corte, barba o tratamientos) y asignarlas al personal.
- [ ] Permite a los clientes filtrar o seleccionar profesionales según la especialidad requerida.
- [ ] Permite al personal consultar las especialidades asignadas en su perfil.

**Prioridad:** Media

## HU-05: Gestionar catálogo de servicios
**Como** administrador
**Quiero** crear, consultar, modificar, eliminar y activar/inactivar servicios con precio, duración y especialidad requerida
**Para** mantener actualizada la oferta de atención de la barbería

**Criterios de aceptación:**
- [ ] Permite registrar y editar servicios indicando nombre, tarifa, duración, descripción y especialidad.
- [ ] Permite a clientes y personal consultar la oferta de servicios disponible.

**Prioridad:** Alta

## HU-06: Gestionar productos e inventario
**Como** administrador
**Quiero** administrar el catálogo de productos, precios, imágenes y existencias en inventario
**Para** controlar las entradas, salidas y disponibilidad real de artículos de cuidado personal y barbería

**Criterios de aceptación:**
- [ ] Permite crear, consultar, modificar, eliminar y activar/inactivar productos con control de stock.
- [ ] Permite a clientes y personal consultar la disponibilidad de productos para compra en línea o presencial.

**Prioridad:** Alta

## HU-07: Gestionar zonas de entretenimiento
**Como** administrador
**Quiero** configurar y administrar las áreas de entretenimiento (mesas de billar, consolas, área VIP), sus tarifas y horarios
**Para** controlar la disponibilidad de los espacios de ocio del establecimiento

**Criterios de aceptación:**
- [ ] Permite crear, consultar, modificar, eliminar y activar/inactivar zonas de entretenimiento con tarifas y horarios.
- [ ] Permite a clientes y personal consultar en tiempo real la disponibilidad de las áreas.

**Prioridad:** Media

## HU-08: Gestionar membresías VIP
**Como** administrador
**Quiero** crear, configurar, asignar y actualizar planes de membresía VIP y sus beneficios
**Para** fidelizar clientes frecuentes y controlar el estado de sus suscripciones

**Criterios de aceptación:**
- [ ] Permite administrar planes VIP (tarifas, vigencias y beneficios) y monitorear suscriptores.
- [ ] Permite a los clientes adquirir, renovar y consultar el estado y beneficios de su membresía VIP.
- [ ] Permite al personal verificar la membresía VIP del cliente durante la atención.

**Prioridad:** Media

## HU-09: Gestionar turnos y agendamiento del personal
**Como** administrador
**Quiero** configurar jornadas laborales, turnos, descansos y disponibilidad horaria del personal
**Para** organizar la operación diaria y evitar cruces de horarios

**Criterios de aceptación:**
- [ ] Permite crear, consultar, modificar, eliminar y activar/inactivar turnos y horarios del personal.
- [ ] Permite al personal consultar y registrar novedades en sus turnos asignados y a los clientes ver horarios libres.

**Prioridad:** Alta

## HU-10: Gestionar citas de servicios
**Como** cliente
**Quiero** agendar, consultar, reprogramar o cancelar mis citas eligiendo servicio, barbero y horario disponible
**Para** reservar mi atención de forma ágil y sin cruces de agenda

**Criterios de aceptación:**
- [ ] Permite a clientes crear, consultar, modificar y cancelar sus propias citas en horarios disponibles.
- [ ] Permite al personal asignar citas presenciales/telefónicas y marcar el estado de atención (atendida, cancelada o no asistió).
- [ ] Permite al administrador supervisar la agenda global y realizar reasignaciones o cancelaciones extraordinarias.

**Prioridad:** Alta

## HU-11: Gestionar reserva de actividades en zonas de entretenimiento
**Como** cliente
**Quiero** solicitar, consultar y cancelar turnos en las zonas de entretenimiento según disponibilidad o beneficios VIP
**Para** disfrutar de las áreas recreativas del local con orden y sin cruces

**Criterios de aceptación:**
- [ ] Permite a clientes reservar y cancelar turnos en zonas de entretenimiento según disponibilidad.
- [ ] Permite al personal asignar turnos en mostrador o confirmar reservas y al administrador gestionar o cancelar ante fallas.

**Prioridad:** Media

## HU-12: Gestionar compras en línea
**Como** cliente
**Quiero** agregar productos al carrito, generar órdenes de compra o apartado en línea y cancelarlas si aplica
**Para** adquirir productos de la barbería de manera digital

**Criterios de aceptación:**
- [ ] Permite al cliente agregar productos al carrito, generar órdenes/apartados y consultarlos o cancelarlos.
- [ ] Permite al personal alistar pedidos e informar estados y al administrador gestionar órdenes, expiraciones y apartados vencidos.

**Prioridad:** Alta

## HU-13: Gestionar pagos presenciales y en línea
**Como** cliente
**Quiero** consultar tarifas y realizar pagos en línea o presenciales por mis servicios, productos o membresías
**Para** completar mis transacciones de forma segura y recibir comprobante

**Criterios de aceptación:**
- [ ] Permite al cliente pagar en línea mediante la pasarela integrada o realizar pagos presenciales.
- [ ] Permite al personal registrar cobros presenciales (efectivo/transferencia), verificar pagos en línea y emitir comprobantes.
- [ ] Permite al administrador auditar el flujo de caja unificado, realizar arqueos y gestionar anulaciones o devoluciones.

**Prioridad:** Alta

## HU-14: Gestionar reportes operativos y financieros
**Como** administrador
**Quiero** generar, filtrar y exportar reportes globales financieros, de inventario, rendimiento del personal, ventas y zonas VIP
**Para** analizar el desempeño del negocio y tomar decisiones informadas

**Criterios de aceptación:**
- [ ] Permite al administrador configurar parámetros, consultar, filtrar y exportar reportes globales del negocio.
- [ ] Limita al personal a reportes individuales de su producción/atenciones y al cliente a su historial personal.

**Prioridad:** Alta

---

## Requisitos no funcionales
Las historias de arriba cubren funcionalidad; los no funcionales no se expresan bien como
historia, así que van aparte:

| Requisito | Descripción | Criterio medible |
|---|---|---|
| RNF001 - Rendimiento | Tiempo de respuesta eficiente del servidor y carga rápida de la página | La página carga en < 3 s (95 % de transacciones críticas en < 2 s, ≥ 50 usuarios concurrentes y ≥ 10 pet/s) |
| RNF002 - Seguridad | Autenticación robusta, cifrado SSL/TLS y control de acceso por rol con logs de auditoría | Cifrado SSL/TLS en transacciones, contraseñas hasheadas, roles restringidos y registro de eventos críticos |
| RNF003 - Escalabilidad | Facilidad para aumentar recursos y manejar altos volúmenes de usuarios | Soporta hasta 10.000 usuarios recurrentes/concurrentes sin degradación del rendimiento |
| RNF004 - Compatibilidad | Adaptabilidad a dispositivos móviles y funcionamiento en distintos navegadores web | Compatible con Chrome, Firefox, Edge y Safari; Windows 11, macOS, Linux, Android 9.0+ e iOS 12+ |
| RNF005 - Usabilidad | Navegación sencilla e interfaz intuitiva para clientes, personal y administradores | Interfaz intuitiva con flujo de compra completado en máximo 5 pasos |
| RNF006 - Disponibilidad | Operación continua de la plataforma web para consultas y reservas | Disponibilidad del 99,9 % (24/7) con máximo 1 hora de inactividad mensual (MTBF > 720 h y recuperación ≤ 2 h) |
| RNF007 - Privacidad | Cumplimiento de normativas de protección de datos y resguardo de información del cliente | Cumplimiento de normativas de protección de datos (como GDPR) y confidencialidad de datos del cliente |
| RNF 008 - Optimización para móviles | Diseño responsive y navegación fluida en smartphones y tablets | Interfaz adaptable a distintos tamaños de pantalla con experiencia fluida en móviles y tablets |
| RNF 009 - Base de datos | Identificación y diferenciación clara de usuarios registrados para evitar confusiones | Identificación inequívoca de usuarios registrados en pedidos, reservas y entregas |
| RNF 010 - Optimización de archivos | Optimización del peso y tamaño de archivos visuales para mejorar la velocidad de carga | Archivos visuales optimizados para reducir tiempos de espera y mejorar la velocidad de carga |
| RNF 011 - Protección contra amenazas | Mecanismos de defensa frente a vulnerabilidades web comunes | Protección activa contra inyecciones SQL (SQL injection) y ataques CSRF |
| RNF 012 - Capacidad de servidores | Infraestructura de servidor capaz de sostener consultas recurrentes y alto tráfico | Servidores capaces de atender consultas recurrentes sin afectar el rendimiento |
| RNF 013 - Interfaz gráfica | Interfaz sencilla, clara y fácil de usar independientemente de la tecnología base | Interfaz simple e intuitiva que facilita la navegación y uso del sistema en cualquier entorno |
```[cite: 2, 13, 14, 15, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 44, 45, 46, 47, 48, 49]
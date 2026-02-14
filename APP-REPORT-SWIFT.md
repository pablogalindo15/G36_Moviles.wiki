## 1) App: Bitwarden Password Manager (iOS)

Bitwarden es un gestor de contraseñas que permite guardar y organizar credenciales, passkeys y otra información sensible en una bóveda cifrada. En iOS, su uso principal es consultar la bóveda, generar contraseñas y autocompletar credenciales en apps y navegadores mediante AutoFill, además de sincronizar todo entre dispositivos.

Su modelo de ingresos es freemium: ofrece un plan gratuito funcional y planes de pago (Premium, Families, Teams y Enterprise) que añaden funciones avanzadas y capacidades para organizaciones.

Apple no publica un número oficial de “descargas” en App Store, así que ese valor no es verificable directamente desde la tienda. Como proxy público, la app muestra un volumen alto de calificaciones, lo que indica una base amplia de usuarios.

Lo más interesante de Bitwarden es que es de código abierto y está diseñado alrededor de seguridad y transparencia: una bóveda cifrada, sincronización multi plataforma y una integración nativa con iOS para el flujo de inicio de sesión.

---

## 2) Repo: bitwarden/ios

El repositorio principal es `bitwarden/ios`. El lenguaje dominante es Swift y el historial del repositorio muestra miles de commits (más de 2.000). En GitHub también se observan forks, releases y actividad reciente, lo que sugiere un proyecto mantenido y con comunidad.

GitHub no entrega un conteo único de líneas de código como métrica estándar visible en la portada del repositorio. Para reportar LoC se debe calcular con una herramienta de conteo sobre una copia del repo.

En cuanto a componentes importantes del repositorio, se observa una separación por targets y módulos: app(s) móviles (Password Manager y Authenticator), módulos compartidos para reutilizar lógica, extensiones de iOS para AutoFill y acciones/compartir, soporte para Apple Watch, una capa de networking, configuración y scripts, automatización de builds/releases (por ejemplo con fastlane) y carpetas dedicadas a testing y helpers. Esta estructura apunta a una arquitectura modular pensada para reutilizar lógica crítica entre la app principal y sus extensiones.

---

## 3) Business Questions (2 tipo 2, 1 tipo 4/5)

**BQ (Tipo 2) 1: ¿Cuáles ítems son los más importantes para acceso rápido (Favoritos)?**  
a) Posible fuente de datos: metadata de cada ítem de la bóveda (bandera de “favorite”), almacenada localmente y sincronizada con el backend.  
b) Cómo se muestra en la app: los ítems marcados como favoritos aparecen agrupados como sección/atajo de “Favorites” en la interfaz de la bóveda.

**BQ (Tipo 2) 2: ¿Qué credenciales requieren atención inmediata por riesgo de seguridad (por ejemplo, contraseña en riesgo)?**  
a) Posible fuente de datos: señales internas de seguridad asociadas a cada ítem (flags de riesgo calculados por el cliente o provistos por el servicio), además de eventos de edición/actualización del ítem.  
b) Cómo se muestra en la app: al abrir un ítem, la app puede mostrar un aviso contextual indicando que esa credencial requiere acción (por ejemplo, sugerencia de cambiar la contraseña).

**BQ (Tipo 4/5) 3: ¿Qué cambio de producto aumenta más la adopción de AutoFill en iOS sin afectar la retención (por ejemplo, mejoras en onboarding)?**  
a) Posible fuente de datos: telemetría de producto (eventos de activación de AutoFill, intentos y éxito/fallo, tiempo a primer autofill), tickets de soporte categorizados y métricas de retención/conversión por cohorte.  
c) Beneficio para el negocio/app: más uso de AutoFill reduce fricción diaria, mejora la experiencia, baja incidencias de soporte y aumenta la probabilidad de retención y conversión a planes pagos.

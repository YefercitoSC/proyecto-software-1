README - EcoCusco
🌱 EcoCusco - Sistema Inteligente de Gestión de Residuos

EcoCusco es una interfaz web moderna diseñada para la administración y monitoreo inteligente de residuos sólidos urbanos en la ciudad del Cusco. El sistema proporciona un panel de control interactivo para supervisar rutas de recolección, camiones activos, incidencias ciudadanas y métricas operativas en tiempo real.

📌 Descripción del Proyecto

El proyecto consiste en una maqueta funcional (dashboard frontend) desarrollada con HTML y Tailwind CSS, enfocada en ofrecer una experiencia visual moderna y responsive para entidades municipales encargadas de la gestión de residuos.

La aplicación permite visualizar:

Estado de recolección diaria.
Camiones operativos.
Cobertura de rutas.
Alertas ciudadanas.
Incidencias recientes.
Simulación de monitoreo GPS en tiempo real.
🖥️ Vista General del Sistema
Módulos principales
Dashboard General
Estadísticas operativas.
Indicadores visuales.
Monitoreo de Rutas
Visualización de rutas de camiones.
Simulación GPS.
Ciudadanos & Zonas
Gestión de sectores urbanos.
Reportes ciudadanos.
Gestión de Camiones
Estado operativo de unidades.
Control de mantenimiento.
Alertas e Incidencias
Acumulación de residuos.
Retrasos de rutas.
Eventos críticos.
Reportes Analíticos
Métricas de rendimiento.
Datos estadísticos.
🚀 Tecnologías Utilizadas
Tecnología	Descripción
HTML5	Estructura principal del sistema
Tailwind CSS	Framework CSS para diseño responsive
Font Awesome	Librería de íconos
JavaScript	Configuración visual de Tailwind
📂 Estructura del Proyecto
EcoCusco/
│
├── index.html        # Archivo principal del dashboard
└── README.md         # Documentación del proyecto
⚙️ Instalación y Ejecución
1. Clonar el repositorio
git clone https://github.com/usuario/ecocusco.git
2. Ingresar al proyecto
cd ecocusco
3. Ejecutar el sistema

Abrir el archivo index.html en cualquier navegador moderno:

firefox index.html

o simplemente doble clic sobre el archivo.

🎨 Características de la Interfaz
✅ Diseño Responsive

La interfaz se adapta automáticamente a:

Computadoras
Tablets
Dispositivos móviles
✅ Sidebar de Navegación

Incluye acceso rápido a:

Dashboard
Monitoreo GPS
Gestión de usuarios
Gestión de camiones
Reportes
Alertas
✅ Dashboard Estadístico

Visualización de métricas como:

Toneladas recolectadas
Camiones activos
Cobertura de rutas
Incidencias registradas
✅ Sistema de Alertas

Permite visualizar eventos recientes mediante tarjetas dinámicas:

Acumulación de residuos
Retrasos logísticos
Rutas completadas
✅ Simulación de Monitoreo GPS

Se incluye un área preparada para integrar:

Google Maps API
Mapbox
Leaflet.js
🧠 Arquitectura del Frontend

El sistema utiliza una arquitectura basada en componentes visuales:

Body
│
├── Sidebar
│   ├── Navegación
│   └── Perfil Administrador
│
└── Main Content
    ├── Header
    ├── Cards Estadísticas
    ├── Mapa GPS
    └── Incidencias
📱 Responsive Design

Se emplean clases de Tailwind como:

md:grid-cols-2
lg:grid-cols-4
hidden md:flex

Esto permite adaptar automáticamente el diseño según el tamaño de pantalla.

🔒 Posibles Mejoras Futuras
Backend

Integrar:

Node.js
Express
Django
Laravel
Base de Datos

Implementar:

PostgreSQL
MySQL
MongoDB
Funcionalidades Avanzadas
Autenticación de usuarios.
API REST.
WebSockets para tiempo real.
Integración con GPS real.
Reportes PDF.
Machine Learning para optimización de rutas.
🌎 Casos de Uso

Este sistema puede ser utilizado por:

Municipalidades.
Empresas de limpieza urbana.
Gobiernos regionales.
Smart Cities.
Sistemas de reciclaje inteligente.
📊 Objetivo del Proyecto

Optimizar la gestión de residuos sólidos mediante herramientas digitales modernas que permitan:

Reducir tiempos de recolección.
Mejorar cobertura urbana.
Detectar incidencias rápidamente.
Supervisar rutas en tiempo real.
👨‍💻 Autor

Proyecto desarrollado como prototipo de sistema inteligente de gestión urbana.

📄 Licencia

Este proyecto puede utilizarse con fines:

Académicos
Educativos
Demostrativos
📌 Capturas Esperadas

El dashboard incluye:

Panel lateral verde corporativo.
Tarjetas estadísticas.
Área de mapa interactivo.
Panel de incidencias recientes.
✅ Estado del Proyecto

🟢 Frontend funcional (maqueta UI/UX)

🔜 Próximamente:

Backend
Persistencia de datos
API de mapas
Dashboard dinámico en tiempo real
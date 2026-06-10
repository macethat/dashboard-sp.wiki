# Estructura del Proyecto

## Árbol de directorios

\\\
dashboard-sp/
+-- index.html              # Redirige a dashboard/
+-- dashboard/
¦   +-- index.html          # Dashboard principal
+-- admin/
¦   +-- index.html          # Panel de carga de datos
+-- shared/
¦   +-- config.js           # Configuración centralizada
¦   +-- database.js         # Capa de base de datos
¦   +-- utils.js            # Utilidades compartidas
+-- supabase-schema.sql     # Esquema SQL para Supabase
\\\

## Frontend

- HTML + CSS + JavaScript vanilla (sin frameworks)
- Tailwind CSS via CDN para estilos utilitarios
- Chart.js via CDN para gráficos
- Diseño responsive adaptable a dispositivos

## Persistencia

- **localStorage** por defecto (funciona inmediato)
- **Supabase** como backend opcional (PostgreSQL)
- Exportación/importación de datos como JSON
- Fácil migración entre sistemas

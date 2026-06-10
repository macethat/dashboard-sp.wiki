# Configuración de Supabase

Supabase es un backend como servicio (BaaS) gratuito que proporciona base de datos PostgreSQL, autenticación y API REST.

## Activación

1. Crea una cuenta en https://supabase.com (gratis)
2. Crea un nuevo proyecto
3. Ve a **SQL Editor** y ejecuta el contenido de \supabase-schema.sql\
4. Ve a **Project Settings > API**
5. Copia la \URL\ y \non key\

## Configuración en el proyecto

Edita \shared/config.js\:

\\\js
const APP_CONFIG = {
  supabase: {
    enabled: true,
    url: 'https://tu-proyecto.supabase.co',
    anonKey: 'tu-anon-key'
  },
  appName: 'Suplementos Panamá',
  version: '2.0.0'
};
\\\

## Sincronización

Cuando Supabase está activado:
- Cada guardado en localStorage se replica automáticamente a Supabase
- Al cargar la página, los datos se sincronizan desde Supabase
- Si Supabase no está disponible, el sistema funciona con localStorage

## Tablas

| Tabla | Descripción |
|-------|-------------|
| \	asks\ | Tareas con estado, prioridad, asignación |
| \projects\ | Proyectos con responsable y color |
| \	ags\ | Etiquetas personalizables |
| \connections\ | Relaciones entre tareas |
| \eports\ | Informes guardados |

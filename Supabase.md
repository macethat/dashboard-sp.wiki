# Configuración de Supabase

Supabase proporciona la base de datos PostgreSQL para el Dashboard de Gestión.

## Estado Actual

? **Conectado y funcionando**

- **URL:** https://pjgkooanykruagxbkcgp.supabase.co
- **Tablas:** tasks, projects, tags, connections, reports
- **Sincronización:** Automática (cada guardado local se replica en la nube)

## Cómo funciona

El dashboard se conecta directamente desde el navegador a Supabase usando la API REST:

1. Cuando los datos cambian (crear/editar/eliminar tareas), se guardan en **localStorage**
2. Automáticamente se **sincronizan** con Supabase en segundo plano
3. Al recargar la página, se **restauran** desde Supabase si hay datos

## ¿Qué pasa si no hay internet?

El dashboard funciona con localStorage como respaldo. Cuando vuelva la conexión, los datos se sincronizan automáticamente.

## Tablas

| Tabla | Descripción | Columnas principales |
|-------|-------------|---------------------|
| \	asks\ | Tareas del dashboard | id, name, desc, status, priority, assignee, due_date, project_id, tags, stage, progress, incidents |
| \projects\ | Proyectos | id, name, desc, start, end, owner, color |
| \	ags\ | Etiquetas personalizables | id, name, color, desc |
| \connections\ | Relaciones entre tareas | id, source, target, type, notes |
| \eports\ | Informes guardados | id, type, date, data |

## Despliegue en GitHub Pages

El dashboard se despliega como sitio estático en GitHub Pages. GitHub Pages + Supabase es una combinación común y gratuita para aplicaciones web.

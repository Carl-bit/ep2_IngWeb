# Cuidado de Gatitos (Ingeniería Web, EP 3)

Sitio web informativo sobre el cuidado de gatos, con registro de usuarios y perfiles. Incluye secciones de cuidados, alimentación, medidas preventivas y patologías comunes.

> **Proyecto académico de aprendizaje (2022).** Desarrollado en equipo para el ramo de Ingeniería Web de la carrera de Ingeniería en Ejecución Informática (PUCV).

## Integrantes

- Carlos Jimenez
- German Cantillano
- Rodrigo Avedaño

## Funcionalidades

- Página principal e información sobre cuidados, medidas y patologías felinas.
- Registro e inicio de sesión de usuarios.
- Perfil de usuario y modificación de datos.
- Sección de contacto y servicios.
- Navegación entre páginas con Angular Router.

## Tecnologías

| Área | Tecnología |
|---|---|
| Framework | Angular 14 |
| Lenguaje | TypeScript |
| Estilos | SCSS |
| Comunicación | Proxy de desarrollo hacia una API REST (`/user`, `/gato`, `/login`) |
| Pruebas | Karma + Jasmine (configuración base de Angular) |

## Estructura

```
src/app/
  principal, inicio            Páginas de entrada
  cuidados, medidas,
  patologias, gatitos          Contenido informativo
  registro, usuario,
  perfil, modificar            Usuarios y perfiles
  contacto, servicios          Contacto
  header, footer               Componentes compartidos
```

## Cómo ejecutarlo

```bash
npm install
ng serve --proxy-config proxy.conf.json
```

El sitio queda en `http://localhost:4200`. Las funciones de usuarios necesitan la API del proyecto corriendo en `http://localhost:3000` (no incluida en este repositorio).

## Qué aprendí

- Construir una aplicación de una sola página con componentes y rutas en Angular.
- Consumir una API REST desde el frontend usando un proxy de desarrollo.
- Trabajar en equipo con Git sobre un mismo proyecto.

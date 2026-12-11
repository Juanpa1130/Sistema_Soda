# Sistema de Pedidos para Soda

## Universidad Florencio del Castillo
### Ingeniería Informática
### Documentación del Software

**Profesor:** Dayron Alonso Luna Gamboa

## Integrantes

- Jonathan Arce Jiménez
- Juan Pablo Monge Guzman
- Derek Rodriguez Picado
- Ismael Estrada Espinoza
- Mauricio Fernandez Ramirez

---

# Descripción del Proyecto

El Sistema de Pedidos para Soda tiene como objetivo digitalizar la gestión de órdenes de alimentos y bebidas mediante una plataforma web accesible para clientes y colaboradores.

La solución permitirá agilizar el proceso de atención, reducir errores en la toma de pedidos, mejorar la comunicación entre las áreas operativas y optimizar el control administrativo del negocio.

---

# Objetivos

## Objetivo General

Diseñar y documentar una solución informática que permita gestionar digitalmente los pedidos realizados en una soda, optimizando los procesos de atención y operación.

## Objetivos Específicos

- Digitalizar el proceso de toma de pedidos.
- Reducir errores asociados a pedidos manuales.
- Facilitar el seguimiento de pedidos en tiempo real.
- Mejorar la comunicación entre caja, cocina y administración.
- Gestionar información para la generación de reportes.
- Implementar mecanismos de seguridad y control de acceso.

---

# Alcance del Sistema

El sistema contempla las siguientes funcionalidades:

- Gestión de usuarios y roles.
- Consulta de menú digital.
- Personalización de productos.
- Registro y seguimiento de pedidos.
- Actualización del estado de preparación.
- Gestión de pagos.
- Administración de productos.
- Visualización de reportes administrativos.

---

# Estructura del Repositorio

```text
ProyectoSoda/
│
├── Requerimientos/
│   └── Requerimientos.md
│
├── arquitectura/
│   ├── arquitectura-software.md
│   ├── c4-componentes.md
│   ├── c4-contenedores.md
│   └── c4-contexto.md
│
├── decisiones/
│   ├── ADR-001-arquitectura-web.md
│   ├── ADR-002-base-datos-relacional.md
│   └── ADR-003-autenticacion.md
│
├── docs/
│   ├── api/
│   │   ├── API.md
│   │   ├── OpenAPI.yaml
│   │   └── ModeloDatos.md
│   │
│   ├── Diagrama E-R.md
│   ├── Diagrama casos de uso.md
│   ├── Diagrama secuencia.md
│   └── DiagramaClases.md
│
└── README.md
```

---

# Documentación del Proyecto

La documentación se encuentra organizada en diferentes secciones para facilitar la comprensión de los requerimientos, arquitectura y diseño del sistema.

---

# Requerimientos

Documentación que define las necesidades funcionales y no funcionales del sistema.

**Ubicación**

```text
/Requerimientos/Requerimientos.md
```

Incluye:

- Requerimientos funcionales.
- Requerimientos no funcionales.
- Restricciones.
- Alcance del proyecto.

---

# Arquitectura

Describe la estructura técnica y arquitectónica de la solución utilizando el modelo C4.

**Ubicación**

```text
/arquitectura
```

## Documentos

| Documento | Descripción |
|------------|-------------|
| c4-contexto.md | Vista de contexto del sistema |
| c4-contenedores.md | Vista de contenedores |
| c4-componentes.md | Vista de componentes |
| arquitectura-software.md | Arquitectura general de la solución |

## Aspectos Documentados

- Arquitectura general.
- Frontend.
- Backend.
- Base de datos.
- Integraciones.
- Escalabilidad.
- Seguridad.
- Modelo C4.

---

# Decisiones Arquitectónicas (ADR)

Registro formal de las decisiones técnicas tomadas durante el diseño de la solución.

**Ubicación**

```text
/decisiones
```

## ADR Incluidos

| ADR | Descripción |
|------|-------------|
| ADR-001 | Selección de Arquitectura Web |
| ADR-002 | Uso de Base de Datos Relacional |
| ADR-003 | Estrategia de Autenticación y Autorización |

---

# Diseño del Sistema

Documentación UML y modelos que describen el comportamiento y estructura del sistema.

**Ubicación**

```text
/docs
```

## Diagramas Incluidos

| Documento | Descripción |
|------------|-------------|
| Diagrama casos de uso.md | Interacción entre usuarios y sistema |
| Diagrama E-R.md | Modelo entidad-relación |
| Diagrama secuencia.md | Flujo de comunicación entre componentes |
| DiagramaClases.md | Estructura lógica de clases |

---

# API del Sistema

La solución propone una arquitectura basada en servicios REST para permitir la comunicación entre la interfaz web, la lógica de negocio y la base de datos.

El API será responsable de procesar las operaciones relacionadas con usuarios, productos, pedidos, pagos y reportes.

**Ubicación**

```text
/docs/api
```

## Documentos

| Documento | Descripción |
|------------|-------------|
| API.md | Especificación funcional de los endpoints |
| OpenAPI.yaml | Definición OpenAPI 3.0 (Swagger) |
| ModeloDatos.md | Modelos y estructuras JSON utilizadas por el sistema |

## Características del API

- Arquitectura REST.
- Comunicación mediante HTTPS.
- Formato de intercambio JSON.
- Versionamiento de servicios.
- Control de acceso basado en roles (RBAC).
- Autenticación mediante tokens JWT.

## Recursos Principales

| Recurso | Funcionalidad |
|----------|-------------|
| Autenticación | Inicio y validación de sesión |
| Usuarios | Gestión de usuarios y permisos |
| Productos | Consulta y administración del menú |
| Pedidos | Registro y seguimiento de pedidos |
| Pagos | Registro y confirmación de pagos |
| Reportes | Consulta de ventas y estadísticas |

## Arquitectura de Integración

```text
Cliente Web
     │
     ▼
 API REST
     │
 ┌───┼───┐
 ▼       ▼
Base de  Servicios
Datos    de Negocio
```

---

# Tecnologías Propuestas

| Componente | Tecnología |
|------------|------------|
| Frontend | Aplicación Web Responsive |
| Backend | API REST |
| Formato de Datos | JSON |
| Base de Datos | MySQL / PostgreSQL |
| Comunicación | HTTPS |
| Seguridad | JWT + RBAC |
| Versionamiento | Git y GitHub |
| Documentación | Markdown + OpenAPI |

---

# Modelo Arquitectónico

La documentación arquitectónica se apoya en los siguientes enfoques:

- Modelo C4.
- Diagramas UML.
- Architecture Decision Records (ADR).
- Diseño de Base de Datos Relacional.
- Arquitectura API REST.
- Principios de Seguridad.
- Buenas Prácticas de Desarrollo Web.

---

# Estado del Proyecto

**Fase actual:** Análisis, diseño y documentación arquitectónica.

Este repositorio corresponde al proyecto académico desarrollado para el curso **Documentación del Software** de la carrera **Ingeniería Informática** en la **Universidad Florencio del Castillo**.

---

# Licencia

Proyecto desarrollado con fines académicos para la Universidad Florencio del Castillo.

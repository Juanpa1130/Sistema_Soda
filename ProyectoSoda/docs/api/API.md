# API REST - Sistema de Pedidos para Soda

## Información General

| Campo | Valor |
|---------|---------|
| Nombre | Soda API |
| Versión | v1 |
| Arquitectura | REST |
| Formato | JSON |
| Protocolo | HTTPS |
| Autenticación | JWT |

---

# Objetivo

La API permite la comunicación entre el frontend web y los servicios del sistema para la gestión de pedidos, usuarios, productos, pagos y reportes.

---

# Autenticación

## Iniciar Sesión

### Endpoint

```http
POST /api/auth/login
```

### Request

```json
{
    "correo": "usuario@soda.com",
    "password": "password123"
}
```

### Response

```json
{
    "token": "jwt_token",
    "rol": "ADMIN"
}
```

---

# Usuarios

## Obtener Usuarios

```http
GET /api/usuarios
```

## Obtener Usuario

```http
GET /api/usuarios/{id}
```

## Crear Usuario

```http
POST /api/usuarios
```

### Request

```json
{
    "nombre": "Juan Pérez",
    "correo": "juan@soda.com",
    "rol": "CAJERO"
}
```

---

# Productos

## Obtener Menú

```http
GET /api/productos
```

### Response

```json
[
  {
    "id": 1,
    "nombre": "Casado",
    "precio": 3500
  }
]
```

---

## Crear Producto

```http
POST /api/productos
```

---

## Actualizar Producto

```http
PUT /api/productos/{id}
```

---

## Eliminar Producto

```http
DELETE /api/productos/{id}
```

---

# Pedidos

## Crear Pedido

```http
POST /api/pedidos
```

### Request

```json
{
    "clienteId": 12,
    "items": [
        {
            "productoId": 1,
            "cantidad": 2,
            "observaciones": "Sin cebolla"
        }
    ]
}
```

### Response

```json
{
    "pedidoId": 101,
    "estado": "RECIBIDO"
}
```

---

## Consultar Pedido

```http
GET /api/pedidos/{id}
```

---

## Actualizar Estado

```http
PUT /api/pedidos/{id}/estado
```

### Request

```json
{
    "estado": "LISTO"
}
```

### Estados Disponibles

- RECIBIDO
- EN_PREPARACION
- LISTO
- ENTREGADO
- CANCELADO

---

# Pagos

## Registrar Pago

```http
POST /api/pagos
```

### Request

```json
{
    "pedidoId": 101,
    "metodoPago": "SINPE",
    "monto": 7000
}
```

---

# Reportes

## Ventas del Día

```http
GET /api/reportes/ventas-dia
```

## Productos Más Vendidos

```http
GET /api/reportes/productos-top
```

---

# Códigos de Respuesta

| Código | Descripción |
|---------|-------------|
| 200 | Operación Exitosa |
| 201 | Recurso Creado |
| 400 | Solicitud Inválida |
| 401 | No Autorizado |
| 403 | Acceso Denegado |
| 404 | Recurso No Encontrado |
| 500 | Error Interno |

---

# Versionamiento

La API utiliza versionamiento mediante URL:

```http
/api/v1/
```

Ejemplo:

```http
/api/v1/pedidos
```

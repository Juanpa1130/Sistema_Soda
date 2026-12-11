# Modelo de Datos

## Usuario

Representa los usuarios que interactúan con el sistema.

```json
{
    "id": 1,
    "nombre": "Juan Pérez",
    "correo": "juan@soda.com",
    "rol": "ADMIN"
}
```

### Atributos

| Campo | Tipo |
|---------|---------|
| id | Integer |
| nombre | String |
| correo | String |
| rol | String |

---

## Producto

Representa los productos disponibles en el menú.

```json
{
    "id": 1,
    "nombre": "Casado",
    "descripcion": "Plato típico",
    "precio": 3500,
    "activo": true
}
```

### Atributos

| Campo | Tipo |
|---------|---------|
| id | Integer |
| nombre | String |
| descripcion | String |
| precio | Decimal |
| activo | Boolean |

---

## Pedido

Representa una orden realizada por un cliente.

```json
{
    "id": 101,
    "fecha": "2026-12-01",
    "estado": "RECIBIDO",
    "total": 7000
}
```

### Atributos

| Campo | Tipo |
|---------|---------|
| id | Integer |
| fecha | Date |
| estado | String |
| total | Decimal |

---

## DetallePedido

Representa los productos asociados a un pedido.

```json
{
    "pedidoId": 101,
    "productoId": 1,
    "cantidad": 2,
    "precioUnitario": 3500
}
```

---

## Pago

Representa el registro de pago de un pedido.

```json
{
    "id": 1,
    "pedidoId": 101,
    "metodoPago": "SINPE",
    "monto": 7000
}
```

### Métodos de Pago

- Efectivo
- Tarjeta
- SINPE

---

# Relaciones

Usuario
│
└── Pedido
│
└── DetallePedido
│
└── Producto

Pedido
│
└── Pago
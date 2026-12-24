# Diseño de Esquema de Base de Datos — Hielos Carvan

## 1. Elección del dominio
Plataforma de gestión de pedidos y reparto de bolsas de hielo (3 kg a 10 kg) en Zona Sur, Buenos Aires, utilizada por clientes (para realizar pedidos y consultar zonas) y administradores (para gestionar pedidos, estados y zonas de cobertura)[cite: 6, 7, 8, 9].

## 2. Diagrama del modelo
![Diagrama ER](./diagrama-db.png)

### Equivalencia con tipos nativos de MongoDB / Mongoose
En el diagrama exportado desde `dbdiagram.io` se usaron tipos equivalentes (`varchar`, `timestamp`, `json`, `number`) para compilar el DBML, pero en el modelo real de Mongoose los campos se definen así:

* **`users`**: `_id` (`ObjectId`), `name` (`String`), `email` (`String`), `phone` (`String`), `role` (`String`), `active` (`Boolean`), `createdAt` (`Date`).
* **`delivery_zones`**: `_id` (`ObjectId`), `name` (`String`), `code` (`String`), `shippingFee` (`Number`), `minBags` (`Number`), `active` (`Boolean`).
* **`orders`**: `_id` (`ObjectId`), `userId` (`ObjectId`, ref: `users`), `zoneId` (`ObjectId`, ref: `delivery_zones`), `status` (`String`), `deliveryDate` (`Date`), `items` (`Array` de `Object`), `deliveryAddress` (`Object`), `totalAmount` (`Number`), `createdAt` (`Date`).

Relaciones:
* `users` → `orders` (**1:N**): un usuario puede realizar muchos pedidos.
* `delivery_zones` → `orders` (**1:N**): una zona de reparto cubre muchos pedidos.

## 3. Justificación de embeber vs. referenciar
* **Por qué `delivery_zones` y `users` se referencian (`ObjectId`)**: los datos de usuarios y zonas se reutilizan en múltiples pedidos y cambian de forma independiente (por ejemplo, actualizar `shippingFee` o `minBags` de una zona no debería reescribir pedidos históricos, y evitar duplicar datos del cliente reduce inconsistencias)[cite: 6, 7, 8, 9].
* **Por qué `items` y `deliveryAddress` se embeben**: representan el detalle puntual del pedido en el momento de la compra y se leen siempre junto con la orden, sin necesitar una colección propia ni consultas cruzadas extra[cite: 6, 7].

## 4. Índices propuestos
* `users.email` (**único**): evita registrar dos cuentas con el mismo correo y acelera el login.
* `delivery_zones.code` (**único**): garantiza códigos de zona sin duplicados.
* `orders.userId` (índice simple): acelera el historial de pedidos por cliente.
* `orders.zoneId` (índice simple): acelera filtros y reportes de reparto por zona.
* `orders.status` + `orders.deliveryDate` (índice compuesto): facilita listar pedidos pendientes o en camino por fecha.

## 5. Documentos de ejemplo

### `users`
```json
[
  {
    "_id": "65f1a0000000000000000001",
    "name": "Bautista Marchese",
    "email": "bautista@ejemplo.com",
    "phone": "+5491100000001",
    "role": "admin",
    "active": true,
    "createdAt": "2026-12-01T10:00:00.000Z"
  },
  {
    "_id": "65f1a0000000000000000002",
    "name": "Camila Gómez",
    "email": "camila@ejemplo.com",
    "phone": "+5491100000002",
    "role": "cliente",
    "active": true,
    "createdAt": "2026-12-05T14:30:00.000Z"
  },
  {
    "_id": "65f1a0000000000000000003",
    "name": "Lucas Pérez",
    "email": "lucas@ejemplo.com",
    "phone": "+5491100000003",
    "role": "cliente",
    "active": true,
    "createdAt": "2026-12-10T18:15:00.000Z"
  }
]
```

### `delivery_zones`
```json
[
  {
    "_id": "65f1b0000000000000000001",
    "name": "Burzaco",
    "code": "BUR",
    "shippingFee": 1500,
    "minBags": 2,
    "active": true
  },
  {
    "_id": "65f1b0000000000000000002",
    "name": "Adrogué",
    "code": "ADR",
    "shippingFee": 2000,
    "minBags": 3,
    "active": true
  },
  {
    "_id": "65f1b0000000000000000003",
    "name": "Ministro Rivadavia",
    "code": "MRI",
    "shippingFee": 2500,
    "minBags": 3,
    "active": true
  }
]
```

### `orders`
```json
[
  {
    "_id": "65f1c0000000000000000001",
    "userId": "65f1a0000000000000000002",
    "zoneId": "65f1b0000000000000000001",
    "status": "entregado",
    "deliveryDate": "2026-12-20T16:00:00.000Z",
    "items": [
      { "productName": "Bolsa de hielo", "bagKg": 5, "quantity": 4, "unitPrice": 2500 }
    ],
    "deliveryAddress": {
      "street": "Av. Espora 1200",
      "locality": "Burzaco",
      "notes": "Timbre 2"
    },
    "totalAmount": 11500,
    "createdAt": "2026-12-20T11:20:00.000Z"
  },
  {
    "_id": "65f1c0000000000000000002",
    "userId": "65f1a0000000000000000003",
    "zoneId": "65f1b0000000000000000002",
    "status": "en_camino",
    "deliveryDate": "2026-12-23T19:30:00.000Z",
    "items": [
      { "productName": "Bolsa de hielo", "bagKg": 10, "quantity": 3, "unitPrice": 4500 }
    ],
    "deliveryAddress": {
      "street": "Mitre 850",
      "locality": "Adrogué",
      "notes": "Llamar al llegar"
    },
    "totalAmount": 15500,
    "createdAt": "2026-12-23T15:00:00.000Z"
  },
  {
    "_id": "65f1c0000000000000000003",
    "userId": "65f1a0000000000000000002",
    "zoneId": "65f1b0000000000000000003",
    "status": "pendiente",
    "deliveryDate": "2026-12-24T12:00:00.000Z",
    "items": [
      { "productName": "Bolsa de hielo", "bagKg": 3, "quantity": 5, "unitPrice": 1800 }
    ],
    "deliveryAddress": {
      "street": "25 de Mayo 410",
      "locality": "Ministro Rivadavia",
      "notes": ""
    },
    "totalAmount": 11500,
    "createdAt": "2026-12-23T18:40:00.000Z"
  }
]
```
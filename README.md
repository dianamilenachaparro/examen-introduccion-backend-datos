# Base de datos · Tienda de libros

**Autora:** Diana Milena Chaparro Macias
**Fecha:** 16/12/2026

Diseño de una base de datos relacional para una tienda de libros que gestiona **inventario, ventas y clientes**. A partir de una tabla inicial con información de libros, autores, clientes, pedidos y pagos, se aplica la normalización hasta la Tercera Forma Normal (3FN) y se modela la base de datos con un diagrama conceptual E-R y un diagrama UML E-R.

---

## Contenido del repositorio

```
├── README.md
├── Examen - Diana Milena Chaparro Macias.xlsx
└── diagramas/
    ├── conceptual_er.png
    └── diagrama_UML_ER.png
```

| Archivo | Contenido |
|---|---|
| `Examen - Diana Milena Chaparro Macias.xlsx` | Desarrollo completo del examen, organizado en hojas (ver abajo). |
| `diagramas/conceptual_er.png` | Parte 2: diagrama conceptual E-R en notación de Chen. |
| `diagramas/diagrama_UML_ER.png` | Parte 3: diagrama UML E-R con claves primarias y foráneas. |

### Hojas del Excel

| Hoja | Contenido |
|---|---|
| **Tabla inicial** | Tabla entregada y problemas que presenta: redundancia y anomalías de inserción, actualización y borrado. |
| **1FN** | Primera Forma Normal: atributos atómicos y clave primaria compuesta `(id_pedido, isbn)`. |
| **2FN** | Segunda Forma Normal: se eliminan las dependencias parciales y se separan LIBRO, PEDIDO y DETALLE_PEDIDO. |
| **3FN** | Tercera Forma Normal: se eliminan las dependencias transitivas. Incluye las 10 tablas finales con los datos de la tabla inicial. |
| **Diagrama ER** | Parte 2: diagrama conceptual, entidades, relaciones, cardinalidades (mín, máx) y restricciones. |
| **Diagrama UML - ER** | Parte 3: diagrama UML E-R, claves foráneas y decisiones de diseño. |

---

## Parte 1 · Normalización

| Paso | Qué se hizo |
|---|---|
| **1FN** | Se separan los nombres y apellidos de clientes y autores. Se agrega `id_pedido` y se define la clave primaria compuesta `(id_pedido, isbn)`. |
| **2FN** | Los datos del libro dependen solo de `isbn` y los del cliente y el método de pago solo de `id_pedido`. Por eso se separan en LIBRO, PEDIDO y DETALLE_PEDIDO. |
| **3FN** | Se eliminan las dependencias transitivas: CLIENTE, AUTOR, EDITORIAL, CATEGORIA y METODO_PAGO pasan a ser tablas propias. LIBRO_AUTOR resuelve la relación N:M entre libro y autor, y el pago se separa en TRANSACCION. Se agrega `fecha_pedido`. |

### Modelo final en 3FN

```
CLIENTE(id_cliente PK, nombres, apellidos, correo, direccion, telefono)
AUTOR(id_autor PK, nombres, apellidos)
EDITORIAL(id_editorial PK, nombre UNIQUE)
CATEGORIA(id_categoria PK, nombre UNIQUE)
LIBRO(isbn PK, titulo, fecha_publicacion, precio, stock, id_editorial FK, id_categoria FK)
LIBRO_AUTOR(isbn PK/FK, id_autor PK/FK)
METODO_PAGO(id_metodo_pago PK, nombre UNIQUE)
PEDIDO(id_pedido PK, fecha_pedido, id_cliente FK)
DETALLE_PEDIDO(id_pedido PK/FK, isbn PK/FK, cantidad, precio_unitario)
TRANSACCION(id_transaccion PK, fecha_transaccion, monto, id_pedido FK, id_metodo_pago FK)
```

---

## Parte 2 · Diagrama conceptual E-R

Notación de Chen: los rectángulos son entidades, los rombos son relaciones y las elipses son atributos (la clave va subrayada). El par **(mín, máx)** junto a cada entidad indica cuántas veces participa esa entidad en la relación.

![Diagrama conceptual E-R](diagramas/conceptual_er.png)

| Relación | Entidades | Tipo |
|---|---|---|
| realiza | CLIENTE – PEDIDO | 1:N |
| contiene (cantidad, precio_unitario) | PEDIDO – LIBRO | N:M |
| escrito por | LIBRO – AUTOR | N:M |
| publica | EDITORIAL – LIBRO | 1:N |
| clasifica | CATEGORIA – LIBRO | 1:N |
| se paga con | PEDIDO – TRANSACCION | 1:N |
| se usa en | METODO_PAGO – TRANSACCION | 1:N |

---

## Parte 3 · Diagrama UML E-R

Estructura final de la base de datos, con tipos de dato, claves primarias (**PK**), claves foráneas (**FK**), valores únicos (**UK**) y cardinalidades en notación pata de gallo.

![Diagrama UML E-R](diagramas/diagrama_UML_ER.png)

| Símbolo | Significado |
|---|---|
| `‖` | Exactamente uno |
| `○<` | Cero o muchos |
| `\|<` | Uno o muchos |

---

## Decisiones de diseño

1. **La clave de la venta es `(id_pedido, isbn)` y no el correo**, porque varias personas pueden compartir un correo (por ejemplo, adultos mayores que usan el de un hijo). El nombre tampoco sirve, porque dos personas pueden llamarse igual.
2. **Se usan claves sustitutas** (`id_cliente`, `id_autor`, etc.), porque ni el correo ni el nombre identifican a una persona y además pueden cambiar. Por eso el correo no es único.
3. **ISBN es la clave de LIBRO**, porque es un identificador internacional, único y que no cambia.
4. **La relación libro–autor es N:M**: en los datos cada libro tiene un solo autor, pero un libro puede tener varios.
5. **Editorial, categoría y método de pago son tablas aparte**, para no repetir nombres ni escribirlos de formas distintas.
6. **El pago va en TRANSACCION**, separado del pedido, porque un pago puede fallar y reintentarse.
7. **`precio_unitario` se guarda en DETALLE_PEDIDO** para conservar el precio del momento de la venta.
8. **El total del pedido no se guarda**: se calcula como cantidad × precio_unitario.
9. **`fecha_pedido` se agrega en 3FN**, porque sin ella no se sabe cuándo se vendió cada libro. La tabla inicial no la tenía, así que los valores son de ejemplo.

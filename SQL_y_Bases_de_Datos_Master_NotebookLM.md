# Guía Maestra de SQL y Bases de Datos Relacionales (Nivel Examen y Entrevista)
> **Nota para los presentadores (NotebookLM Deep Dive):** Este documento está diseñado para que quien lo escuche domine por completo SQL y Bases de Datos Relacionales usando el hilo conductor de un **Restaurante** (`clientes`, `ordenes`, `platos`). Enfóquense en explicar **el porqué** detrás de cada regla, contrastar los errores clásicos de examen (como `WHERE` vs `HAVING`, `INNER JOIN` vs `LEFT JOIN`, `= NULL` vs `IS NULL`, `DELETE` vs `TRUNCATE` vs `DROP`, `DECIMAL` vs `FLOAT`, y ACID) y cerrar con preguntas rápidas de verificación mental.

---

## 1. ¿Qué es una Base de Datos Relacional y por qué existe?
Imagina que manejas un restaurante. Si anotas los pedidos en cuadernos sueltos o archivos de texto:
- Se repiten datos del mismo cliente una y otra vez.
- Si un cliente cambia su correo o teléfono, tendrías que buscarlo en 50 páginas.
- Dos meseros escribiendo al mismo tiempo pueden sobrescribir el mismo pedido.

Una **Base de Datos Relacional (RDBMS)** —como PostgreSQL, MySQL o SQLite— resuelve esto organizando la información en **tablas** (como hojas estructuradas) conectadas entre sí mediante claves, garantizando **integridad, velocidad y seguridad ante fallos**.

### Vocabulario esencial
- **Tabla (Relación):** representa una entidad real (`clientes`, `ordenes`, `platos`).
- **Fila (Registro / Tupla):** una instancia concreta (ej. la orden #1 de Ana).
- **Columna (Atributo / Campo):** una propiedad con **tipo de dato fijo** (ej. `propina` siempre es número decimal).
- **Esquema (Schema):** el plano estructural de todas las tablas, columnas y reglas.
- **SQL (Structured Query Language):** el lenguaje declarativo para hablar con la base de datos. En SQL dices **qué** quieres, no **cómo** recorrer el disco.

---

## 2. Etapa 01 — Tablas, Tipos de Datos y Restricciones (DDL)
El **DDL (Data Definition Language)** define la estructura (`CREATE`, `ALTER`, `DROP`).

```sql
CREATE TABLE clientes (
    id INT PRIMARY KEY,
    nombre VARCHAR(80) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE ordenes (
    id INT PRIMARY KEY,
    cliente_id INT NOT NULL REFERENCES clientes(id),
    plato VARCHAR(60) NOT NULL,
    porciones INT NOT NULL CHECK (porciones > 0),
    propina DECIMAL(6,2) DEFAULT 0.00,
    para_llevar BOOLEAN NOT NULL DEFAULT FALSE
);
```

### Tipos de datos que siempre preguntan en examen
- **`INT` / `BIGINT`:** enteros exactos (IDs, cantidades, edades).
- **`VARCHAR(n)`:** texto de longitud variable hasta `n` caracteres (nombres, platos, correos). Mejor que `CHAR(n)` que rellena con espacios.
- **`DECIMAL(p, s)` / `NUMERIC(p, s)`:** decimales **exactos** (`p` dígitos totales, `s` decimales). **Regla de oro:** para **dinero** (`precio`, `propina`, `saldo`) SIEMPRE usa `DECIMAL`, nunca `FLOAT`/`DOUBLE` (que tienen errores de redondeo binario como `0.1 + 0.2 = 0.30000000000000004`) y nunca `INT` (que truncaría los centavos).
- **`BOOLEAN`:** valores lógicos `TRUE` / `FALSE`.
- **`DATE` / `TIMESTAMP`:** fechas y marcas de tiempo.

### Restricciones (Constraints) — las guardianas de la integridad
- **`PRIMARY KEY` (Clave Primaria):** identifica de forma **única** cada fila. Implica automáticamente **`NOT NULL` + `UNIQUE`**. Una tabla solo puede tener una `PRIMARY KEY` (aunque puede ser compuesta por 2 columnas).
- **`FOREIGN KEY` (`REFERENCES`):** garantiza **integridad referencial**. Impide crear una orden para un `cliente_id = 999` que no existe en `clientes`.
- **`NOT NULL`:** prohíbe dejar el campo vacío (`NULL`).
- **`UNIQUE`:** prohíbe valores repetidos (ej. dos clientes con el mismo `email`).
- **`CHECK`:** valida reglas de negocio (ej. `porciones > 0` o `propina >= 0`).
- **`DEFAULT`:** valor automático si no se especifica al insertar.

**Error típico de examen:** poner una coma colgante en la última columna justo antes de `);` en `CREATE TABLE`, o olvidar `TABLE` escribiendo `CREATE ordenes (`.

---

## 3. Etapa 02 — Consultas y Orden Real de Ejecución (`SELECT`)
El **DQL (Data Query Language)** consulta datos sin modificarlos.

```sql
SELECT plato, propina
FROM ordenes
WHERE propina >= 5 AND para_llevar = TRUE
ORDER BY propina DESC
LIMIT 3;
```

### El secreto que resuelve el 80% de preguntas de examen: el Orden Lógico de Ejecución
Aunque tú **escribes** `SELECT` primero, el motor de base de datos **ejecuta** las cláusulas en este orden exacto:
1. **`FROM` y `JOIN`:** ubica y une las tablas de origen.
2. **`WHERE`:** filtra **filas individuales** antes de agrupar.
3. **`GROUP BY`:** agrupa filas con el mismo valor en una columna.
4. **`HAVING`:** filtra **grupos ya formados** (aquí sí puedes usar `COUNT(*)`, `SUM()`, etc.).
5. **`SELECT`:** elige las columnas finales y calcula alias (`AS`).
6. **`DISTINCT`:** elimina filas duplicadas del resultado.
7. **`ORDER BY`:** ordena el resultado (`ASC` ascendente por defecto, `DESC` descendente).
8. **`LIMIT` / `OFFSET`:** recorta cuántas filas devolver al final.

> **Por qué esto importa en un examen:**
> - Por esto **`WHERE` NO puede usar `COUNT(*)` ni `SUM()`** (todavía no se ha ejecutado `GROUP BY`).
> - Por esto **`WHERE` NO suele poder usar alias creados en `SELECT`** (`SELECT` corre después de `WHERE`).
> - Por esto **`LIMIT` siempre va al final**, después de `ORDER BY`.

### Reglas críticas de sintaxis SQL (trampas comunes si vienes de Java)
- Igualdad en SQL es un solo **`=`**, NO `==`.
- Operadores lógicos se escriben en palabras: **`AND`**, **`OR`**, **`NOT`** (NO `&&`, `||`, `!`).
- Los textos literales van entre **comillas simples**: `'pizza'` (las comillas dobles en SQL estándar son para identificadores de columnas/tablas).
- **`NULL` no es cero ni texto vacío:** significa *"valor desconocido / ausente"*. Por eso `col = NULL` **nunca** es verdadero (devuelve `UNKNOWN`). Siempre se comprueba con **`IS NULL`** o **`IS NOT NULL`**.
- Operadores útiles en `WHERE`: `IN ('pizza', 'pasta')`, `BETWEEN 5 AND 20`, `LIKE 'P%'` (`%` = cualquier texto, `_` = 1 carácter).

---

## 4. Etapa 03 — Insertar, Actualizar y Borrar Datos (DML)
El **DML (Data Manipulation Language)** modifica las filas (`INSERT`, `UPDATE`, `DELETE`).

```sql
-- Insertar
INSERT INTO ordenes (id, cliente_id, plato, porciones, propina)
VALUES (1, 10, 'pizza', 2, 4.50);

-- Actualizar (NUNCA sin WHERE salvo que quieras cambiar toda la tabla)
UPDATE ordenes
SET plato = 'pasta', propina = 6.00
WHERE id = 1;

-- Borrar (SIEMPRE con WHERE específico)
DELETE FROM ordenes
WHERE id = 1;
```

### Trampas mortales de examen y producción
1. **En `UPDATE ... SET`, varias columnas se separan con coma (`,`), NO con `AND`.** Si pones `AND`, en algunos motores se evalúa como expresión booleana o da error de sintaxis.
2. **`UPDATE` o `DELETE` sin `WHERE`:** modifica o borra **todas** las filas de la tabla. **Regla de oro:** ejecuta primero un `SELECT * FROM tabla WHERE ...` con el mismo `WHERE` para verificar exactamente qué filas vas a tocar.
3. **Diferencia clave de examen: `DELETE` vs `TRUNCATE` vs `DROP`:**
   - **`DELETE FROM ordenes WHERE ...`:** borra filas puntuales (DML), se registra fila por fila, dispara triggers y **se puede revertir con `ROLLBACK`** dentro de una transacción. Mantiene la tabla intacta.
   - **`TRUNCATE TABLE ordenes;`:** vacía **todas** las filas de golpe (muy rápido, reinicia secuencias/auto-increment en muchos motores), mantiene la estructura de la tabla vacía, generalmente no acepta `WHERE`.
   - **`DROP TABLE ordenes;`:** destruye la tabla entera (datos + estructura + índices).

---

## 5. Etapa 04 — Relaciones, Normalización y `JOIN`s

### Tipos de relaciones entre tablas
1. **Uno a Uno (`1:1`):** un cliente tiene un solo perfil fiscal.
2. **Uno a Muchos (`1:N`):** un cliente puede hacer muchas órdenes, pero cada orden pertenece a un solo cliente. **¿Dónde va la `FOREIGN KEY`?** Siempre en el lado **"Muchos"** (`ordenes.cliente_id -> clientes.id`).
3. **Muchos a Muchos (`N:M`):** una orden puede incluir varios platos y un plato aparece en muchas órdenes. **¿Cómo se resuelve en SQL?** Con una **tabla intermedia (puente)**, ej. `orden_platos(orden_id, plato_id, cantidad)`, que convierte `N:M` en dos relaciones `1:N`.

### Normalización explicada sin jerga innecesaria
- **1FN (Primera Forma Normal):** valores atómicos (no meter `"pizza, pasta, jugo"` en una sola celda; 1 dato por celda, sin columnas repetidas como `plato1, plato2, plato3`).
- **2FN (Segunda Forma Normal):** en claves compuestas, cada columna debe depender de **toda** la clave primaria, no solo de una parte.
- **3FN (Tercera Forma Normal):** sin dependencias transitivas — una columna no clave no debe depender de otra columna no clave (ej. no guardar `nombre_cliente` ni `email_cliente` repetidos dentro de `ordenes`; para eso existe la tabla `clientes` y `cliente_id`).

### Los 4 tipos de `JOIN` (y cómo no confundirlos nunca)
Siempre se enlazan usando **`ON`** (ej. `ON o.cliente_id = c.id`), nunca omitiendo `ON` (si no, generas un `CROSS JOIN` / producto cartesiano multiplicando `N × M` filas).

1. **`INNER JOIN`:** devuelve **solo las filas que coinciden en ambas tablas** (órdenes con su cliente). Si un cliente no tiene órdenes, no aparece.
2. **`LEFT JOIN` (`LEFT OUTER JOIN`):** devuelve **todas las filas de la tabla izquierda** (`clientes`) y sus coincidencias de la derecha (`ordenes`). Si un cliente no tiene órdenes, sus columnas de `ordenes` salen como **`NULL`**.
   - **Truco clásico de entrevista:** encontrar clientes que **nunca han pedido nada**:
     ```sql
     SELECT c.nombre
     FROM clientes c
     LEFT JOIN ordenes o ON c.id = o.cliente_id
     WHERE o.id IS NULL;
     ```
3. **`RIGHT JOIN`:** el espejo del `LEFT JOIN` (conserva todo lo de la derecha). En la práctica casi siempre se prefiere reescribirlo como `LEFT JOIN` invirtiendo el orden de las tablas.
4. **`FULL OUTER JOIN`:** conserva todas las filas de ambas tablas, rellenando con `NULL` donde no haya coincidencia.

---

## 6. Etapa 05 — Agrupación, Totales, Subconsultas y CTEs

### Funciones de agregación
- **`COUNT(*)` vs `COUNT(columna)`:** pregunta clásica de examen. **`COUNT(*)` cuenta todas las filas** (incluyendo las que tienen `NULL`), mientras que **`COUNT(propina)` ignora los `NULL`** en esa columna.
- **`SUM(propina)`:** suma valores numéricos (ignora `NULL`).
- **`AVG(propina)`:** promedio (divide entre los valores no nulos, no entre los `NULL`).
- **`MIN()` / `MAX()`:** valor mínimo y máximo.

### `GROUP BY` y `HAVING` vs `WHERE`
```sql
SELECT plato, COUNT(*) AS total_pedidos, SUM(propina) AS propina_total
FROM ordenes
WHERE para_llevar = TRUE
GROUP BY plato
HAVING COUNT(*) >= 3
ORDER BY total_pedidos DESC;
```
- **Regla de oro de `GROUP BY`:** toda columna que aparezca en el `SELECT` **sin** una función de agregación (`plato`) **DEBE** aparecer en el `GROUP BY`.
- **`WHERE` vs `HAVING`:**
  - `WHERE` filtra **filas individuales** *antes* de agrupar (`WHERE para_llevar = TRUE`).
  - `HAVING` filtra **grupos** *después* de agrupar (`HAVING COUNT(*) >= 3`).

### Subconsultas y CTEs (`WITH`)
Cuando necesitas un cálculo previo (ej. órdenes con propina superior al promedio):
```sql
-- Subconsulta
SELECT * FROM ordenes
WHERE propina > (SELECT AVG(propina) FROM ordenes);

-- CTE (Common Table Expression) — más legible para consultas complejas
WITH totales_cliente AS (
    SELECT cliente_id, SUM(propina) AS total
    FROM ordenes
    GROUP BY cliente_id
)
SELECT c.nombre, t.total
FROM clientes c
INNER JOIN totales_cliente t ON c.id = t.cliente_id
WHERE t.total > 20;
```

---

## 7. Etapa 06 — Índices, Rendimiento y Transacciones (ACID)

### Índices (`CREATE INDEX`)
```sql
CREATE INDEX idx_ordenes_cliente ON ordenes(cliente_id);
```
- **Analogía:** un índice en SQL es exactamente como el **índice alfabético al final de un libro**. Sin índice, el motor tiene que hacer un **Full Table Scan** (leer las 500,000 filas una por una). Con un índice **B-Tree**, encuentra la fila en milisegundos ($O(\log n)$).
- **¿Por qué NO poner índices en todas las columnas?** Porque cada índice ocupa espacio en disco y **hace más lentas las escrituras** (`INSERT`, `UPDATE`, `DELETE`), ya que la base de datos tiene que actualizar tanto la tabla como todos sus índices.
- **Dónde sí poner índices:** en claves foráneas (`cliente_id`), columnas muy usadas en `WHERE`, `JOIN` y `ORDER BY` (las `PRIMARY KEY` y `UNIQUE` ya crean índice automáticamente).
- **`EXPLAIN` / `EXPLAIN ANALYZE`:** comando para ver el plan de ejecución real y confirmar si la consulta está usando el índice o haciendo un escaneo completo.

### Transacciones y Propiedades ACID
Imagina cobrar una orden y descontar 2 pizzas del inventario: son dos `UPDATE` distintos. Si se cae la luz entre el primero y el segundo, el cliente pagó pero el inventario quedó mal.

```sql
BEGIN;
UPDATE cuentas SET saldo = saldo - 20.00 WHERE cliente_id = 10;
UPDATE inventario SET stock = stock - 2 WHERE plato = 'pizza';
COMMIT; -- Si algo falla antes de llegar aquí, se ejecuta ROLLBACK;
```

### ACID — Las 4 letras que preguntan en TODO examen de Bases de Datos
1. **A — Atomicidad (Atomicity):** *"Todo o nada"*. Si falla un paso de la transacción, **`ROLLBACK`** revierte todos los pasos anteriores. Nunca queda a medias.
2. **C — Consistencia (Consistency):** la transacción lleva la base de datos de un estado válido a otro estado válido respetando todas las reglas (`PRIMARY KEY`, `FOREIGN KEY`, `CHECK`, `NOT NULL`).
3. **I — Aislamiento (Isolation):** dos transacciones ocurriendo al mismo tiempo (dos meseros cobrando a la vez) no se interfieren ni ven datos a medio cocinar de la otra.
4. **D — Durabilidad (Durability):** una vez que se ejecuta **`COMMIT`**, los datos sobreviven aunque se apague el servidor o se vaya la electricidad un milisegundo después (gracias al registro de escritura adelantada / WAL).

---

## 8. Resumen Rápido de los 12 Errores Clásicos de Examen
1. Usar `==` o `&&` en SQL → en SQL es **`=`** y **`AND`**.
2. Usar `WHERE col = NULL` → siempre **`IS NULL`** / **`IS NOT NULL`**.
3. Usar `WHERE COUNT(*) > 3` → los agregados se filtran con **`HAVING`**.
4. Usar `INT` o `FLOAT` para dinero → siempre **`DECIMAL(p, s)`**.
5. Olvidar el `WHERE` en `UPDATE` o `DELETE` → sobrescribe o borra toda la tabla.
6. Usar `AND` dentro de `UPDATE ... SET` → las asignaciones se separan con **coma `,`**.
7. Confundir `DELETE` (filas, reversible), `TRUNCATE` (vacía tabla) y `DROP` (destruye tabla).
8. Usar `INNER JOIN` cuando piden *"todos los clientes incluso sin órdenes"* → es **`LEFT JOIN`**.
9. Usar `WHERE` en vez de `ON` para unir tablas en un `JOIN`.
10. Poner `LIMIT` antes de `ORDER BY` → `LIMIT` siempre va **al final**.
11. Mezclar una columna normal con `COUNT(*)` sin incluirla en `GROUP BY`.
12. Hacer `COMMIT` después de un error en vez de `ROLLBACK`.

---

## 9. Simulacro de 15 Preguntas de Examen (con Respuesta Modelo)

1. **¿Cuál es la diferencia entre `PRIMARY KEY` y `UNIQUE`?**
   *Respuesta:* Ambas impiden valores duplicados, pero `PRIMARY KEY` **no permite `NULL`** y solo puede haber **una por tabla**; `UNIQUE` puede repetirse en varias columnas y (según el motor) suele permitir valores `NULL`.
2. **¿Por qué se usa `DECIMAL(10,2)` y no `FLOAT` para precios?**
   *Respuesta:* `DECIMAL` almacena decimales en base 10 de forma exacta; `FLOAT` usa aproximación binaria y genera errores de centavos al sumar montos financieros.
3. **¿En qué orden lógico ejecuta SQL una consulta `SELECT`?**
   *Respuesta:* `FROM / JOIN` → `WHERE` → `GROUP BY` → `HAVING` → `SELECT` → `DISTINCT` → `ORDER BY` → `LIMIT`.
4. **¿Por qué `WHERE propina = NULL` devuelve 0 filas aunque haya nulos?**
   *Respuesta:* Porque `NULL` representa un valor desconocido; cualquier comparación con `=` da `UNKNOWN`. Debe escribirse `WHERE propina IS NULL`.
5. **¿Diferencia entre `WHERE` y `HAVING`?**
   *Respuesta:* `WHERE` filtra filas individuales antes de agrupar; `HAVING` filtra grupos después de `GROUP BY` y acepta funciones de agregación como `COUNT(*)`, `SUM()`, `AVG()`.
6. **¿Diferencia entre `COUNT(*)` y `COUNT(propina)`?**
   *Respuesta:* `COUNT(*)` cuenta todas las filas de la tabla (incluyendo nulos); `COUNT(propina)` cuenta solo las filas donde `propina` no es `NULL`.
7. **¿Cómo encuentras clientes que nunca han hecho una orden?**
   *Respuesta:* `SELECT c.* FROM clientes c LEFT JOIN ordenes o ON c.id = o.cliente_id WHERE o.id IS NULL;`.
8. **¿Cómo modelas una relación Muchos a Muchos (`N:M`) entre `ordenes` y `platos`?**
   *Respuesta:* Creando una tabla intermedia (`orden_platos`) con dos claves foráneas (`orden_id` y `plato_id`), convirtiendo `N:M` en dos relaciones `1:N`.
9. **¿Qué es la integridad referencial?**
   *Respuesta:* La garantía (mediante `FOREIGN KEY` / `REFERENCES`) de que toda clave foránea apunta a un registro que realmente existe en la tabla padre, evitando registros huérfanos.
10. **¿Diferencia entre `DELETE`, `TRUNCATE` y `DROP`?**
    *Respuesta:* `DELETE` borra filas seleccionadas con `WHERE` (DML, reversible); `TRUNCATE` vacía todas las filas rápidamente manteniendo la estructura; `DROP` elimina la tabla completa (datos y estructura).
11. **¿Qué pasa si haces un `JOIN` sin cláusula `ON`?**
    *Respuesta:* Un producto cartesiano (`CROSS JOIN`): cada fila de la primera tabla se combina con todas las filas de la segunda (`N × M` filas).
12. **¿Qué hace un índice (`CREATE INDEX`) y cuál es su costo?**
    *Respuesta:* Acelera búsquedas (`WHERE`, `JOIN`, `ORDER BY`) evitando escaneos completos de tabla, a cambio de ocupar espacio extra y volver ligeramente más lentos los `INSERT`/`UPDATE`/`DELETE`.
13. **¿Qué significa cada letra de ACID?**
    *Respuesta:* Atomicidad (todo o nada), Consistencia (siempre respeta reglas/constraints), Aislamiento (transacciones concurrentes no se interfieren) y Durabilidad (tras `COMMIT`, persiste ante fallos).
14. **¿Cuándo usas `COMMIT` y cuándo `ROLLBACK`?**
    *Respuesta:* `COMMIT` cuando todos los pasos de la transacción tuvieron éxito y quieres guardarlos; `ROLLBACK` si falla algún paso intermedio para revertir todo al estado inicial.
15. **¿Qué garantiza la 3ra Forma Normal (3FN)?**
    *Respuesta:* Que la tabla ya cumple 1FN y 2FN, y además ninguna columna no clave depende de otra columna no clave (evitando redundancia como repetir el email del cliente en cada orden).

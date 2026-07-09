# Normalización de base de datos - Any Company Global

## 📝 Descripción del ejercicio

Este ejercicio consiste en normalizar una tabla de ventas no normalizada (`sales_not_normalized`) siguiendo las reglas de la Primera, Segunda y Tercera Forma Normal (1FN, 2FN, 3FN), sin perder ninguna de las relaciones originales entre los datos.

Se parte de una única tabla con información repetida (categoría y subcategoría de producto, país, continente, ciudad y ventas mezclados en las mismas filas) y se descompone en varias tablas relacionadas entre sí mediante claves primarias (PK) y claves foráneas (FK), eliminando así la redundancia y las dependencias transitivas.

### 🛠️ Herramientas utilizadas

- **DBeaver** (con motor **SQLite**) para la creación de la base de datos, las tablas y la migración de los datos.
- **draw.io (diagrams.net)** para el diseño del diagrama Entidad-Relación (modelo de Chen).

### 📅 Pasos realizados

1. Creación de la base de datos SQLite `db_any_company_global` en DBeaver.
2. Creación de la tabla `sales_not_normalized` e inserción de los 10 registros de partida.
3. Diseño del diagrama de Chen con el modelo normalizado (ver sección [Diagrama Entidad-Relación](#diagrama-entidad-relación)).
4. Normalización de la base de datos en DBeaver: creación de 8 tablas (6 entidades + 2 tablas de unión) con sus respectivas claves primarias y foráneas.
5. Migración de los datos desde `sales_not_normalized` hacia las tablas normalizadas, conservando todas las relaciones.
6. Consulta SQL para obtener el país de una venta concreta a partir de su `id`, verificando así que la normalización conserva correctamente las relaciones originales.

## Diagrama Entidad-Relación

![Diagrama de Chen](assets/diagrama_de_Chen.png)

El modelo conceptual consta de **6 entidades**:

- `food_category`
- `food_subcategory`
- `continent`
- `country`
- `cities`
- `sales`

### Relaciones

| Entidad 1 | Relación | Entidad 2 | Cardinalidad |
|---|---|---|---|
| `food_category` | has | `food_subcategory` | 1:N |
| `continent` | has | `country` | 1:N |
| `country` | has | `cities` | 1:N |
| `food_subcategory` | has | `sales` | N:M |
| `cities` | has | `sales` | N:M |

> **Nota**: las relaciones `food_subcategory`↔`sales` y `cities`↔`sales` son de tipo muchos a muchos (N:M), por lo que en el diagrama de Chen se representan con un rombo directo entre ambas entidades, sin necesidad de una tabla intermedia. Esa tabla intermedia sí es necesaria a la hora de implementar la base de datos en SQL (ver siguiente sección), ya que un motor relacional no puede resolver una relación N:M sin una tabla de unión.

## Estructura de las tablas (implementación en SQL)

Para implementar las 2 relaciones N:M en un motor de base de datos relacional, se crean 2 tablas de unión adicionales, resultando en un total de **8 tablas** en la base de datos:

| Tabla | Columnas | Clave primaria | Clave(s) foránea(s) |
|---|---|---|---|
| `food_category` | `id`, `name` | `id` | — |
| `food_subcategory` | `id`, `name`, `food_category_id` | `id` | `food_category_id` → `food_category(id)` |
| `continent` | `id`, `name` | `id` | — |
| `country` | `country_code`, `name`, `continent_id` | `country_code` | `continent_id` → `continent(id)` |
| `cities` | `id`, `name`, `country_code` | `id` | `country_code` → `country(country_code)` |
| `sales` | `id`, `date`, `units` | `id` | — |
| `food_subcategory_sales` | `food_subcategory_id`, `sales_id` | `(food_subcategory_id, sales_id)` | `food_subcategory_id` → `food_subcategory(id)` / `sales_id` → `sales(id)` |
| `cities_sales` | `city_id`, `sales_id` | `(city_id, sales_id)` | `city_id` → `cities(id)` / `sales_id` → `sales(id)` |

## 👤↝ Script SQL final

### Creación de tablas

```sql
CREATE TABLE food_category (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);

CREATE TABLE continent (
    id INTEGER PRIMARY KEY,
    name VARCHAR(50) NOT NULL
);

CREATE TABLE food_subcategory (
    id INTEGER PRIMARY KEY,
    name VARCHAR(150) NOT NULL,
    food_category_id INTEGER NOT NULL,
    FOREIGN KEY (food_category_id) REFERENCES food_category(id)
);

CREATE TABLE country (
    country_code VARCHAR(10) PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    continent_id INTEGER NOT NULL,
    FOREIGN KEY (continent_id) REFERENCES continent(id)
);

CREATE TABLE cities (
    id INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    country_code VARCHAR(10) NOT NULL,
    FOREIGN KEY (country_code) REFERENCES country(country_code)
);

CREATE TABLE sales (
    id INTEGER PRIMARY KEY,
    date DATE NOT NULL,
    units BIGINT NOT NULL
);

CREATE TABLE food_subcategory_sales (
    food_subcategory_id INTEGER NOT NULL,
    sales_id INTEGER NOT NULL,
    PRIMARY KEY (food_subcategory_id, sales_id),
    FOREIGN KEY (food_subcategory_id) REFERENCES food_subcategory(id),
    FOREIGN KEY (sales_id) REFERENCES sales(id)
);

CREATE TABLE cities_sales (
    city_id INTEGER NOT NULL,
    sales_id INTEGER NOT NULL,
    PRIMARY KEY (city_id, sales_id),
    FOREIGN KEY (city_id) REFERENCES cities(id),
    FOREIGN KEY (sales_id) REFERENCES sales(id)
);
```

### Migración de datos desde `sales_not_normalized`

```sql
INSERT INTO food_category (name)
SELECT DISTINCT food_category
FROM sales_not_normalized;

INSERT INTO continent (name)
SELECT DISTINCT continent
FROM sales_not_normalized;

INSERT INTO country (country_code, name, continent_id)
SELECT DISTINCT
    s.country_code,
    s.country,
    c.id
FROM sales_not_normalized s
JOIN continent c ON s.continent = c.name;

INSERT INTO cities (name, country_code)
SELECT DISTINCT
    s.city,
    s.country_code
FROM sales_not_normalized s;

INSERT INTO sales (date, units)
SELECT date, unit_sales
FROM sales_not_normalized;

INSERT INTO food_subcategory (name, food_category_id)
SELECT DISTINCT
    s.food_subcategory,
    fc.id
FROM sales_not_normalized s
JOIN food_category fc ON s.food_category = fc.name;

INSERT INTO food_subcategory_sales (food_subcategory_id, sales_id)
SELECT
    fs.id,
    sa.id
FROM sales_not_normalized s
JOIN food_subcategory fs ON s.food_subcategory = fs.name
JOIN sales sa ON sa.ROWID = s.ROWID;

INSERT INTO cities_sales (city_id, sales_id)
SELECT
    ci.id,
    sa.id
FROM sales_not_normalized s
JOIN cities ci ON s.city = ci.name
JOIN sales sa ON sa.ROWID = s.ROWID;
```

### Consulta: país de la venta con id 3

```sql
SELECT co.name AS country
FROM sales s
JOIN cities_sales cs ON cs.sales_id = s.id
JOIN cities ci ON ci.id = cs.city_id
JOIN country co ON co.country_code = ci.country_code
WHERE s.id = 3;
```

**Output esperado:**

```
Canada
```

## 📷 Capturas del proceso

### Tablas normalizadas creadas en DBeaver

![Tablas normalizadas](assets/imagen1.png)

### Diagrama ER generado por DBeaver

![Diagrama ER DBeaver](assets/Diagrama-ER.png)

### Resultado de la consulta (país de la venta id=3)

![Resultado consulta](assets/imagen2.png)



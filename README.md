# 🧠 Práctica — Personajes

API REST en **Express 5** para listar, crear y filtrar personajes de un universo ficticio.
Proyecto de práctica enfocado en funciones de orden superior (`map`, `filter`, `every`) y modularidad.

## 🧩 Contexto

Contás con una base de datos en formato JSON (`data/personajes.json`) que representa una lista de **personajes**. Cada personaje tiene múltiples atributos:

- `id` (número, asignado por el servidor)
- `nombre` (string)
- `rol` (string)
- `nivel` (número)
- `salud` (número)
- `dano` (número)
- `velocidad` (número)
- `habilidades` (array de strings)
- `faccion` (string)
- `activo` (booleano)

Ejemplo de un personaje:

```json
{
  "id": 24,
  "nombre": "Artemis",
  "rol": "Asesino",
  "nivel": 56,
  "salud": 2145,
  "dano": 167,
  "velocidad": 3.5,
  "habilidades": ["misil", "regeneración", "dash", "invisibilidad"],
  "faccion": "Red Nova",
  "activo": false
}
```

---

## 🎯 Objetivo

Implementar un **servidor Express.js** que reciba desde un endpoint POST una lista de condiciones (filtros) y devuelva solamente aquellos personajes que cumplan **todas** las condiciones.

---

## 🚀 Instalación y ejecución

```bash
npm install

npm run dev    # modo desarrollo con recarga automática (nodemon)
npm start      # ejecución normal
```

El servidor queda escuchando en **`http://localhost:3002`**.

> ⚠️ Los datos se cargan en memoria al iniciar. Los personajes creados con POST **no se persisten en disco**: se pierden al reiniciar el servidor.

---

## 📡 Endpoints

### `GET /personajes`

Devuelve la lista completa de personajes.

### `POST /personajes`

Crea un nuevo personaje. El cuerpo debe cumplir las validaciones (`src/validaciones.js`):

- `nombre`: string de más de 3 caracteres.
- `salud`: número mayor a 0.

El servidor asigna automáticamente el `id` (máximo existente + 1) y `activo: true`.

```json
{
  "nombre": "Ranger",
  "rol": "Explorador",
  "nivel": 12,
  "salud": 1500,
  "dano": 90,
  "velocidad": 3.0,
  "habilidades": ["dash", "cura"],
  "faccion": "Aegis"
}
```

Respuestas: `201` con el personaje creado, o `400` si los datos no son válidos.

### `POST /personajes/filtros`

Recibe un **array** de filtros y devuelve los personajes que cumplen **todas** las condiciones (lógica AND).

Cada filtro tiene la forma:

```json
{ "attribute": "<atributo>", "operator": "<operador>", "value": <valor> }
```

Operadores soportados (`src/filtros/filtros.js`): `==`, `!=`, `>`, `<`, `>=`, `<=`, `includes`.
El operador `includes` verifica si un array (ej. `habilidades`) contiene el valor. Si se envía un operador no soportado, responde `400` con `{ "mensaje": "Operador no soportado" }`.

---

## 🧪 Ejemplos de uso

Ejemplo simple — personajes con **nivel ≥ 50** que además tengan la habilidad **"dash"**:

```json
[
  { "attribute": "nivel", "operator": ">=", "value": 50 },
  { "attribute": "habilidades", "operator": "includes", "value": "dash" }
]
```

Ejemplo combinado (visto en clase) — **id ≥ 27**, **salud < 2000** y que tengan la habilidad **"invisibilidad"**:

```json
[
  { "attribute": "id", "operator": ">=", "value": 27 },
  { "attribute": "salud", "operator": "<", "value": 2000 },
  { "attribute": "habilidades", "operator": "includes", "value": "invisibilidad" }
]
```

Con `curl`:

```bash
curl -X POST http://localhost:3002/personajes/filtros \
  -H "Content-Type: application/json" \
  -d '[{"attribute":"salud","operator":"<","value":2000},{"attribute":"habilidades","operator":"includes","value":"invisibilidad"}]'
```

---

## 🧱 Estructura del proyecto

```
src/
  index.js            # servidor Express y rutas
  validaciones.js     # validación de personajes nuevos
  filtros/filtros.js  # operadores (op) y makeFiltro
data/
  personajes.json     # base de datos en memoria
test.js               # script suelto para probar operadores y closures
```

- **`makeFiltro(attribute, operator, value)`** genera una función de filtro: `personaje => op[operator](personaje[attribute], value)`.
- El array de filtros del POST se mapea a funciones con `makeFiltro` y se aplica con `personajes.filter(p => fns.every(f => f(p)))`.

---

## ✅ Qué aprendimos

- Uso de funciones de orden superior (`map`, `filter`, `every`).
- Modularidad del código (separar la lógica de filtros y validaciones).
- Construcción de una API REST con Express.
- Pruebas con distintos cuerpos de filtros.

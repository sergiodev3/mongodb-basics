# mongodb-basics

Repositorio de práctica con ejemplos de MongoDB usando `mongosh`, desde lo más básico (`use`, `createCollection`) hasta inserciones con `insertOne`/`insertMany` y consultas con `find`/`findOne`.

## Estructura del proyecto

- `createdb.mongodb.js`
	- Selecciona/crea la base `mi_base_de_datos`
	- Crea la colección `usuarios`
	- Inserta documentos con `insertOne` y `insertMany`
	- Incluye ejemplos con tipos simples, arrays y objetos embebidos

- `insertOneyMany.mongodb.js`
	- Trabaja en `mi_base_de_datos`, colección `productos`
	- Ejemplos extensos de `insertOne()`
	- Ejemplos de `insertMany()` con estructuras complejas
	- Tipos usados: `string`, `number`, `bool`, `date`, `array`, objetos anidados y arrays de objetos

- `find.mongodb.js`
	- Ejemplo práctico completo con base `escuela` y colección `estudiantes`
	- Crea colección e inserta 5 estudiantes
	- Consultas con `find()` y `findOne()`
	- Incluye filtros por campos, búsqueda en arrays, proyecciones y ordenamiento

- `updatedb.mongodb.js`
	- Ejemplo práctico completo de `updateOne()` y `updateMany()`
	- Crea base `negocio_demo` con colecciones `usuarios`, `productos`, `notificaciones`
	- Inserta documentos con tipos: `string`, `int`, `double`, `bool`, `date`, `object`
	- Incluye 5 casos reales: actualizar correo, desactivar cuenta, incrementar stock, descuento por categoría, marcar notificaciones leídas

## Requisitos

- Tener MongoDB instalado y corriendo localmente
- Tener `mongosh` disponible en la terminal

## Cómo ejecutar

Desde esta carpeta:

```powershell
cd C:\dev\noSQL-basics\mongodb-basics
```

Ejecuta cualquier script con:

```powershell
mongosh < createdb.mongodb.js
mongosh < insertOneyMany.mongodb.js
mongosh < find.mongodb.js
mongosh < updatedb.mongodb.js
```

## Otras formas de uso (sin terminal)

También puedes ejecutar estos ejemplos conectándote al servidor de MongoDB desde herramientas gráficas:

- MongoDB Compass
	- Abre Compass y conéctate a tu servidor (por ejemplo `mongodb://localhost:27017`).
	- Ve a la base/colección que quieras usar.
	- Abre la pestaña de `Mongosh` integrada y pega el contenido de los scripts.

- VS Code + extensión oficial de MongoDB
	- Instala la extensión `MongoDB for VS Code`.
	- Conéctala a tu servidor MongoDB.
	- Crea o abre un archivo `.mongodb.js` (MongoDB Playground).
	- Ejecuta los comandos (`use`, `createCollection`, `insertOne`, `insertMany`, `find`, `findOne`) directamente desde el Playground.

## Notas

- En MongoDB, `use('nombre_bd')` crea/selecciona la base de datos.
- `db.createCollection('nombre')` crea una colección explícitamente.
- `insertOne()` agrega un documento; `insertMany()` agrega varios.
- `find()` devuelve cursores (múltiples documentos); `findOne()` devuelve solo un documento.
- `updateOne()` modifica un solo documento; `updateMany()` modifica todos los que cumplan el filtro.

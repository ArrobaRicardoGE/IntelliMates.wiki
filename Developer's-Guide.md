# Manejo de base de datos

Para crear la base de datos, sigue los siguientes pasos:

1. Descarga [sqlite3](https://www.sqlite.org/2023/sqlite-tools-win32-x86-3420000.zip). Necesitarás copiar el ejecutable en tu directorio de desarrollo. Recomendamos colocarlo dentro del directorio `scripts`.
2. Crea el archivo de base de datos: `sqlite.exe intellimates.db`.
3. Dentro de la base de datos, crea la tabla ejecutando `.read database/gen.sql`.
4. Popula la base de datos corriendo `.read database/populate.dev.sql`.
5. Clona la base de datos para testing corriendo `.clone intellimates.dev.db`.
6. Verifica que todo funciona como debería ejecutando el test `npm test -- database.test.js`.
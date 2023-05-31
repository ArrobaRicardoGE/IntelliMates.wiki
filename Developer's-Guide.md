# Instalando dependencias

1. Asegúrate de tener instalado NodeJS en tu máquina.
2. Clona el repositorio, y ejecuta `npm install`.
3. Puedes correr el proyecto con `node index.js`

# Manejo de base de datos

Para crear la base de datos, sigue los siguientes pasos:

1. Descarga [sqlite3](https://www.sqlite.org/2023/sqlite-tools-win32-x86-3420000.zip). Necesitarás copiar el ejecutable en tu directorio de desarrollo. Recomendamos colocarlo dentro del directorio `scripts`.
2. Crea el archivo de base de datos: `sqlite.exe intellimates.db`.
3. Dentro de la base de datos, crea la tabla ejecutando `.read database/gen.sql`.
4. Popula la base de datos corriendo `.read database/populate.dev.sql`.
5. Clona la base de datos para testing corriendo `.clone intellimates.dev.db`.
6. Verifica que todo funciona como debería ejecutando el test `npm test -- database.test.js`

# Ejecutando el Game Backend

Se proporciona un binario para el backend de los juegos. Este binario fue compilado para Ubuntu 20.04. Es probable que se necesite compilar de nuevo. Para más información, consulta la [wiki de snake game world controller](https://github.com/ArrobaRicardoGE/IntelliMates/wiki/Snake-Game-World-Controller-(Game-Backend)#compilation).

La ejecución del binario asume que el sistema es Windows y cuenta con [WSL](https://learn.microsoft.com/en-us/windows/wsl/install). Si tu sistema es una distribución de Linux, es probable que tengas que modificar los argumentos en [`runner.js`](https://github.com/ArrobaRicardoGE/IntelliMates/blob/main/runner.js#L25-L42)

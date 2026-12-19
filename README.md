![CI - Suite UI](https://github.com/hamet04/proyecto_final_Hamet_Calderon/actions/workflows/ci.yml/badge.svg)
# Suite de automatización web con Playwright

## ¿Qué es?

Suite de pruebas end-to-end (E2E) para validar flujos esenciales de dos aplicaciones web de práctica: autenticación y tienda en línea. El proyecto usa JavaScript, Node.js 24 y Playwright Test 1.64.1, con el patrón Page Object Model (POM), fixtures reutilizables y datos de prueba externos.

## Requisitos

- Node.js 24
- npm
- Playwright Test 1.64.1
- Navegadores de Playwright instalados para ejecutar las pruebas

## Instalación

Desde la carpeta del proyecto, instala las dependencias y los navegadores:

```bash
npm install
npx playwright install
```

## Configuración del entorno

1. Crea un archivo local `.env` a partir de `.env.example`.
2. Completa las variables con las URLs y credenciales de prueba correspondientes:

```env
BASE_URL=https://url-de-autenticacion
LOGIN_USER=usuario-de-prueba
LOGIN_PASSWORD=contrasena-de-prueba
SHOP_URL=https://practicesoftwaretesting.com/
SHOP_USER=usuario-de-tienda@example.com
SHOP_PASSWORD=contrasena-de-tienda
```

`BASE_URL` corresponde a la aplicación usada en las pruebas de autenticación; `SHOP_URL` corresponde a la tienda. Las credenciales se leen desde las variables de entorno y no deben guardarse en el repositorio. 

## Ejecución

Puedes ejecutar las pruebas directamente con Playwright o usar los scripts npm definidos en `package.json`.

Ejecuta la suite completa en los proyectos de navegador configurados:

```bash
npx playwright test
npm test
```

Ejecuta la suite solo en Chromium:

```bash
npx playwright test --project=chromium
npm run test:chromium
```

Abre el reporte de Allure generado a partir de los resultados existentes:

```bash
npx allure generate allure-results
npx allure open 
npm run report
```

## Pruebas de API con Newman

Newman ejecuta desde la terminal la colección de Postman `Suite-API-Toolshop-CI.postman_collection.json` con las variables del entorno `Toolshop.postman_environment.json`. La colección tiene 6 peticiones: inicio de sesión, dos de marcas (`brands`), dos de productos (`products`) y el perfil del usuario (`users/me`).

| Archivo | Qué contiene | ¿Se sube al repositorio? |
| --- | --- | --- |
| `api/postman/Suite-API-Toolshop-CI.postman_collection.json` | Las peticiones y sus pruebas | Sí |
| `api/postman/Toolshop.postman_environment.json` | Los nombres de las variables, con `userEmail`, `userPass` y `token` vacíos | Sí |
| `reportes-api/` | Los reportes que genera cada ejecución | No (está en `.gitignore`) |

### 1. Instalar las dependencias

Si ya clonaste el proyecto, las dependencias están declaradas en `package.json`:

```powershell
npm ci
```

Si las instalas por primera vez (así se agregaron al proyecto), Newman y el reportero HTML Extra se instalan como dependencias de desarrollo:

```powershell
npm install --save-dev newman
npm install --save-dev newman-reporter-htmlextra
```

`--save-dev` los registra en `package.json` y `package-lock.json`; por eso GitHub Actions también los instala con `npm ci`.

### 2. Definir las credenciales

El correo y la contraseña no se escriben en la colección, en el entorno ni en el comando. En PowerShell se piden por pantalla y viven solo en esa ventana de la terminal:

```powershell
$env:API_EMAIL = Read-Host "Correo"
$env:API_PASS = Read-Host "Clave"
```

Escribe el dato cuando la terminal lo pida; las palabras entre comillas son solo el texto del aviso. No compartas pantalla mientras lo escribes.

Variables del entorno `Toolshop.postman_environment.json`:

| Variable | Qué es | De dónde sale |
| --- | --- | --- |
| `baseUrl` | URL base de la API | Archivo de entorno |
| `apiVersion` | Versión de la API que declara el entorno | Archivo de entorno |
| `userEmail` | Correo del usuario | `--env-var`, desde `API_EMAIL` |
| `userPass` | Contraseña del usuario | `--env-var`, desde `API_PASS` |
| `token` | Token de la sesión | Lo guarda la colección al iniciar sesión |
| `productoId` | Producto elegido por las pruebas | Lo guarda la colección al ejecutarse |

### 3. Ejecutar la colección

Desde la raíz del proyecto:

```powershell
npx newman run api/postman/Suite-API-Toolshop-CI.postman_collection.json -e api/postman/Toolshop.postman_environment.json --env-var "userEmail=$env:API_EMAIL" --env-var "userPass=$env:API_PASS"
```

| Parte del comando | Qué hace |
| --- | --- |
| `npx newman run <colección>` | Ejecuta las peticiones y sus pruebas |
| `-e <entorno>` | Carga el archivo de entorno |
| `--env-var "nombre=valor"` | Entrega una variable sin escribirla en ningún archivo |

Resultado esperado: 6 peticiones y 12 aserciones ejecutadas, 0 fallidas, en unos 5 segundos. El aviso `DEP0176 fs.F_OK is deprecated` que aparece al inicio es de Node y no es un error.

### 4. Generar reportes

Newman puede guardar el resultado en archivos con la opción `-r` (`--reporters`):

```powershell
npx newman run api/postman/Suite-API-Toolshop-CI.postman_collection.json -e api/postman/Toolshop.postman_environment.json --env-var "userEmail=$env:API_EMAIL" --env-var "userPass=$env:API_PASS" --reporters cli,htmlextra,junit --reporter-htmlextra-export reportes-api/newman-api.html --reporter-htmlextra-skipSensitiveData --reporter-junit-export reportes-api/newman-api.xml
```

| Opción | Qué hace |
| --- | --- |
| `--reporters cli,htmlextra,junit` | Muestra la tabla en la terminal (`cli`) y genera el reporte HTML (`htmlextra`) y el XML (`junit`) |
| `--reporter-htmlextra-export <archivo>` | Dónde guardar el HTML |
| `--reporter-htmlextra-skipSensitiveData` | Omite datos sensibles del HTML |
| `--reporter-junit-export <archivo>` | Dónde guardar el XML |

Newman crea la carpeta `reportes-api/` si no existe. Para abrir el reporte visual:

```powershell
Start-Process reportes-api/newman-api.html
```

Resultados:

- `reportes-api/newman-api.html`: reporte visual con solicitudes, respuestas, tiempos y pruebas aprobadas o fallidas.
- `reportes-api/newman-api.xml`: reporte en formato JUnit, pensado para que otras herramientas lo lean.

Si solo quieres uno de los dos, deja un solo reportero. Por ejemplo, solo el XML:

```powershell
npx newman run api/postman/Suite-API-Toolshop-CI.postman_collection.json -e api/postman/Toolshop.postman_environment.json --env-var "userEmail=$env:API_EMAIL" --env-var "userPass=$env:API_PASS" -r cli,junit --reporter-junit-export reportes-api/newman-api.xml
```

### 7. En GitHub Actions

El workflow ejecuta las pruebas de API antes de instalar Chromium y de correr la suite de UI. Las credenciales llegan desde los secretos `SHOP_USER` y `SHOP_PASSWORD` del repositorio, y solo existen dentro de ese paso:

```yaml
      - name: Ejecutar pruebas de API
        env:
          API_EMAIL: ${{ secrets.SHOP_USER }}
          API_PASS: ${{ secrets.SHOP_PASSWORD }}
        run: >-
          npx newman run api/postman/Suite-API-Toolshop-CI.postman_collection.json
          -e api/postman/Toolshop.postman_environment.json
          --env-var "userEmail=$API_EMAIL"
          --env-var "userPass=$API_PASS"
```

## Estructura del proyecto

```text
.
├── pages/                     # Page Objects y acciones de cada página
├── api/postman/
│   ├── Suite-API-Toolshop-CI.postman_collection.json
│   └── Toolshop.postman_environment.json
├── tests/
│   ├── auth/                  # Pruebas de autenticación
│   ├── demo/                  # Pruebas demostrativas de reportes y esperas
│   ├── shop/                  # Pruebas de catálogo, carrito y checkout
│   └── fixtures.js            # Fixtures compartidas y preparación de sesión
├── test-data/                 # Datos de pruebas en archivos JSON
├── reportes-api/              # Reportes HTML y XML generados con Newman
├── .env.example               # Plantilla de variables de entorno
├── playwright.config.js       # Configuración de Playwright y reporteros
├── package.json               # Dependencias y comandos npm
└── README.md
```

## Métricas iniciales

La siguiente tabla refleja la ejecución inicial para Chromium. Esa corrida incluyó 4 archivos y 19 pruebas; es una referencia histórica, no el inventario actual completo, que también contiene pruebas demostrativas.

| Métrica                       | Valor inicial |
|-------------------------------|-------------: |
| Navegador                     | Chromium      |
| Archivos de prueba ejecutados | 4             |
| Pruebas ejecutadas            | 19            |
| Pruebas aprobadas             | 19            |
| Pruebas fallidas              | 0             |
| Pruebas inestables (flaky)    | 0             |
| Pruebas omitidas              | 0             |
| Duración registrada           | 74,3 s        |
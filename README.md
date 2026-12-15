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

## Estructura del proyecto

```text
.
├── pages/                     # Page Objects y acciones de cada página
├── tests/
│   ├── auth/                  # Pruebas de autenticación
│   ├── demo/                  # Pruebas demostrativas de reportes y esperas
│   ├── shop/                  # Pruebas de catálogo, carrito y checkout
│   └── fixtures.js            # Fixtures compartidas y preparación de sesión
├── test-data/                 # Datos de pruebas en archivos JSON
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

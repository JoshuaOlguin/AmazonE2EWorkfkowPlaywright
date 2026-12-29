# Amazon E2E Workflow con Playwright

Suite de pruebas end-to-end desarrollada con **Playwright**, **TypeScript** y el patrón Page Object Model. La automatización valida el flujo de búsqueda, selección, agregado y eliminación de productos en Amazon.com.

## Flujo automatizado

Cada caso de prueba realiza estas acciones:

1. Abre Amazon.com.
2. Atiende los mensajes de ubicación o navegación, cuando están disponibles.
3. Busca un producto.
4. Selecciona el primer resultado con precio.
5. Comprueba que el precio del listado coincida con el precio de la página de detalle.
6. Agrega el producto al carrito.
7. Rechaza la cobertura opcional, si aparece.
8. Abre el carrito y verifica el contador y el subtotal.
9. Elimina el producto y valida el estado de carrito vacío.

## Casos cubiertos

| Prueba | Producto buscado |
| --- | --- |
| `ValidateEndToEndShoppingWorkflow_XboxSeriesX` | Xbox Series X 1TB |
| `ValidateEndToEndShoppingWorkflow_PlayStation5` | PlayStation 5 Disc Edition Console |

## Tecnologías

- Playwright Test
- TypeScript
- Node.js
- Page Object Model
- GitHub Actions

## Requisitos

- Node.js 20 o superior
- npm
- Conexión a Internet

## Instalación

```bash
git clone https://github.com/JoshuaOlguin/AmazonE2EWorkfkowPlaywright.git
cd AmazonE2EWorkfkowPlaywright
npm ci
npx playwright install --with-deps
```

## Ejecutar las pruebas

Ejecuta la suite completa:

```bash
npx playwright test
```

Ejecuta un archivo o prueba específica:

```bash
npx playwright test tests/AmazonTestCases.spec.ts
npx playwright test -g "ValidateEndToEndShoppingWorkflow_XboxSeriesX"
```

Ejecuta la suite en un navegador específico:

```bash
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit
```

Ejecuta las pruebas con navegador visible:

```bash
npx playwright test --headed
```

Abre el modo interactivo de Playwright:

```bash
npx playwright test --ui
```

## Navegadores

La configuración ejecuta las pruebas en estos proyectos:

- Chromium / Desktop Chrome
- Firefox / Desktop Firefox
- WebKit / Desktop Safari

## Reportes y evidencias

Después de ejecutar las pruebas se generan:

- `playwright-report/`: reporte HTML.
- `test-results/results.xml`: reporte JUnit.
- `test-results/`: capturas, videos y traces generados por Playwright.

Para abrir el reporte HTML localmente:

```bash
npx playwright show-report
```

Los fallos pueden incluir:

- Capturas de pantalla.
- Grabaciones de video.
- Trace del navegador.

Estas configuraciones se definen en `playwright.config.ts`.

## Integración continua

GitHub Actions ejecuta automáticamente las pruebas en `push` y `pull_request` hacia las ramas `Master` y `main`.

También existe un workflow manual mediante **Actions > Run Manually Playwright and TypeScript Tests and Test Result Visualization > Run workflow**.

Los workflows realizan lo siguiente:

- Instalan Node.js y las dependencias.
- Instalan los navegadores de Playwright y sus componentes.
- Ejecutan todas las pruebas.
- Publican los resultados JUnit.
- Guardan el reporte HTML y las evidencias como artifacts durante 30 días.

## Estructura del proyecto

```text
.
├── .github/workflows/
│   ├── manualexecution.yml
│   └── playwright.yml
├── pages/
│   ├── Home.ts
│   ├── SearchFor.ts
│   ├── DetailPage.ts
│   └── Cart.ts
├── tests/
│   └── AmazonTestCases.spec.ts
├── playwright.config.ts
├── package.json
└── package-lock.json
```

### Page Objects

- `Home`: búsqueda y manejo de los avisos iniciales de Amazon.
- `SearchFor`: selección del primer producto disponible y extracción de su precio.
- `DetailPage`: agregado al carrito, coberturas opcionales y contador del carrito.
- `Cart`: subtotal, eliminación del producto y validación de carrito vacío.

## Consideraciones

Las pruebas utilizan el sitio público de Amazon.com y selectores basados en su interfaz actual. Cambios en Amazon pueden requerir actualizar los locators o el flujo.

No se realizan compras ni pagos: las pruebas agregan y luego eliminan los productos del carrito.

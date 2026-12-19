# Taller Mecánico · Frontend

Interfaz en **Angular 18** para la [API del taller mecánico](https://github.com/Octavio-Byteh/taller-mecanico-api). Permite abrir órdenes de servicio, avanzar su estado, agregar mano de obra y refacciones, y registrar clientes y vehículos.

## Pantallas

| Ruta | Qué hace |
| --- | --- |
| `/ordenes` | Lista de órdenes con filtro por estado y total de cada una |
| `/ordenes/nueva` | Abre una orden: elige cliente, vehículo y falla. El kilometraje se llena solo |
| `/ordenes/:id` | Detalle de la orden, botones para avanzar el estado y conceptos con total |
| `/clientes` | Busca y registra clientes; al elegir uno, registra sus vehículos |

## Requisitos

- [Node.js](https://nodejs.org/) 20 o superior (LTS)
- La API del taller corriendo (ver el README de la API para el puerto)

## Cómo ejecutarlo

```bash
npm install
npm start
```

Abre `http://localhost:4200`.

La API no tiene CORS configurado: en desarrollo, `proxy.conf.js` redirige todo lo que empieza con `/api` a la API. Por defecto usa `http://localhost:5080`; para otro puerto, cambia `destino` en ese archivo o corre `API_URL=http://localhost:7080 npm start`.

Para generar la versión de producción:

```bash
npm run build
```

Los archivos quedan en `dist/taller-mecanico-web/`.

## Estructura

```
src/app/
├── api.service.ts        Único punto que llama a la API (HttpClient)
├── models.ts             Tipos que espejan los DTOs de la API
├── app.routes.ts         Rutas
├── ordenes/              Listado, detalle y alta de órdenes
├── clientes/             Clientes y vehículos
└── shared/
    ├── estado.ts         Etiquetas, acciones y flujo de estados
    └── errores.ts        Convierte los ProblemDetails de la API en mensajes
```

## Decisiones

- **Componentes standalone** y control de flujo nuevo (`@if`, `@for`), sin módulos.
- **Formularios reactivos** con validaciones que reflejan las de la API (longitudes, rangos de año, placas).
- **El flujo de estados se muestra, pero lo decide la API.** `shared/estado.ts` solo decide qué botones aparecen; si la API rechaza un cambio, el mensaje de error viene de ella.
- **Formato mexicano** (`es-MX`): fechas, montos en pesos y números.

## Pendiente

- [ ] Pantalla de reportes con `/api/reportes/ingresos-mensuales/{anio}`
- [ ] Pruebas unitarias de componentes con Jasmine/Karma
- [ ] Autenticación por roles (recepción, mecánico, administrador)
"# taller-mecanico-web" 

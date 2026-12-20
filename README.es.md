# Portal web para el personal veterinario

[Read in English](README.md)

**Next.js · React · Axios** — El personal puede registrar propietarios, vincular mascotas y revisar consultas. Desarrollé este portal en mi práctica profesional junto con la [API de Express](https://github.com/Sexernal/api_express_mysql_produccion) y la [aplicación de los propietarios](https://github.com/Sexernal/sistema_veterinario_mobile).

![Filtro y visualización de reportes · RangoFechas → GET /reportes/resumen → BarChart](docs/flow.svg)

## Elegí la versión

**[Abrí el portal ampliado](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida)** para ver citas, expedientes, facturación y reportes. La rama predeterminada, `main`, contiene las pantallas iniciales de registro y consulta.

| Tarea | Código |
| --- | --- |
| Registrar propietarios y asociar mascotas | [Propietarios](https://github.com/Sexernal/sistema_veterinario/blob/main/app/propietarios/page.js) · [Mascotas](https://github.com/Sexernal/sistema_veterinario/blob/main/app/mascotas/page.js) en `main` |
| Revisar los cambios de estado de una cita | [Agenda](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/app/citas/page.js) |
| Consultar cobros y notas clínicas | [Componentes de fichas](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida/components/fichas) · [Facturación](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/app/facturacion/page.js) |
| Filtrar resultados y descargar PDF o CSV | [Reportes](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/app/reportes/page.js) · [Gráficos](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/components/reportes/graficas.js) |

## Ejecutar la versión ampliada

Usá Node.js y npm. Para las funciones conectadas también necesitás una API compatible, el esquema correspondiente y una cuenta de personal de prueba. Revisá los [requisitos de la API](https://github.com/Sexernal/api_express_mysql_produccion/blob/main/INSTALL.es.md).

```sh
git clone --branch update-2026-02-07-ultima-subida https://github.com/Sexernal/sistema_veterinario.git
cd sistema_veterinario
npm install
```

Creá un archivo `.env.local` en la raíz del proyecto. Para una API local en el puerto 3000, la dirección pública sería la siguiente.

```dotenv
NEXT_PUBLIC_EXPRESS_API_URL=http://localhost:3000/api/v1
```

Ejecutá `npm run dev -- --port 3001` y abrí `http://localhost:3001`. El portal ampliado solicita la cédula para el acceso del personal. La versión anterior de Express en `main` espera un correo. Usá versiones del cliente y de la API que coincidan en este campo.

**Comprobación manual.** Con datos ficticios, seleccioná un rango de fechas y descargá el reporte. Compará el total que muestra la pantalla con el del CSV para el mismo período.

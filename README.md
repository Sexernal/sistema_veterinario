# Veterinary clinic staff portal

[Leer en español](README.es.md)

**Next.js · React · Axios** — A staff interface for managing owners, pets and clinical visits. This is the web part of my university placement, alongside the [Express API](https://github.com/Sexernal/api_express_mysql_produccion) and [owner app](https://github.com/Sexernal/sistema_veterinario_mobile).

![Report filter and display · RangoFechas → GET /reportes/resumen → BarChart](docs/flow.svg)

## Choose a version

**[Open the extended portal](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida)** for appointments, medical records, billing and reports. The default branch, `main`, contains the earlier registration and directory screens.

| Workflow | Source |
| --- | --- |
| Register owners and link their pets | [Owners](https://github.com/Sexernal/sistema_veterinario/blob/main/app/propietarios/page.js) · [Pets](https://github.com/Sexernal/sistema_veterinario/blob/main/app/mascotas/page.js) on `main` |
| Check an appointment's status history | [Schedule](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/app/citas/page.js) |
| Review charges and clinical notes | [Visit components](https://github.com/Sexernal/sistema_veterinario/tree/update-2026-02-07-ultima-subida/components/fichas) · [Billing](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/app/facturacion/page.js) |
| Filter results and download a PDF or CSV | [Reports](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/app/reportes/page.js) · [Charts](https://github.com/Sexernal/sistema_veterinario/blob/update-2026-02-07-ultima-subida/components/reportes/graficas.js) |

## Run the extended version locally

Use Node.js and npm. You also need a compatible API, database schema and staff test account for the connected features. See the [API setup notes](https://github.com/Sexernal/api_express_mysql_produccion/blob/main/INSTALL.md) before starting.

```sh
git clone --branch update-2026-02-07-ultima-subida https://github.com/Sexernal/sistema_veterinario.git
cd sistema_veterinario
npm install
```

Create `.env.local` in the project root. For a local API on port 3000, use the following public base URL.

```dotenv
NEXT_PUBLIC_EXPRESS_API_URL=http://localhost:3000/api/v1
```

Run `npm run dev -- --port 3001` and open `http://localhost:3001`. The extended staff sign-in expects an ID number. The earlier Express sign-in on `main` expects an email address. Use the client and API versions that agree on this field.

**Manual check.** In a test environment, choose a date range and export the report. Compare the total shown on screen with the value in the CSV for the same range.

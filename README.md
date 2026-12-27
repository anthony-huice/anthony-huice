# Anthony Huice

**Full-Stack Software Engineer** · TypeScript · React / Next.js · Node.js · PostgreSQL (Supabase) · B2B Automation & LLMs

[![LinkedIn](https://img.shields.io/badge/LinkedIn-anthony--huice-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/anthony-huice)
[![Email](https://img.shields.io/badge/Email-anthonyhuice92%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:anthonyhuice92@gmail.com)
![Modalidad](https://img.shields.io/badge/Modalidad-Remoto_%28UTC--4%29-2E7D32?style=flat)

Desarrollador Full-Stack especializado en **TypeScript, React, Next.js (App Router), Node.js y PostgreSQL (Supabase)** para plataformas operativas en producción (**CRM, ERP, WMS para operadoras ISP/FTTH y automatización B2B**). Experiencia práctica en aislamiento multi-tenant con RLS, consistencia transaccional e integraciones con APIs, ERPs y LLMs.

---

## Proyectos Públicos (Muestras de Arquitectura con CI en GitHub Actions)

> Los sistemas en producción residen en repositorios privados por acuerdos con clientes. Estos repositorios públicos son muestras de arquitectura y PoCs con pruebas automatizadas y CI en GitHub Actions para auditar decisiones de diseño, esquema SQL y código TypeScript.

| Repositorio | Enfoque Técnico y Verificación | Stack | CI |
| :--- | :--- | :--- | :--- |
| **[`fieldops-isp-blueprint`](https://github.com/anthony-huice/fieldops-isp-blueprint)** | Esquema SQL multi-tenant con RLS por JWT claims, protección ABAC/roles en RPC transaccional y tests reales de aislamiento contra **PostgreSQL 16**. | `TypeScript` · `PostgreSQL 16 RLS` · `Supabase SQL` · `node --test` | [![CI](https://github.com/anthony-huice/fieldops-isp-blueprint/actions/workflows/ci.yml/badge.svg)](https://github.com/anthony-huice/fieldops-isp-blueprint/actions/workflows/ci.yml) |
| **[`whatsapp-gemini-conciliator`](https://github.com/anthony-huice/whatsapp-gemini-conciliator)** | Motor desacoplado de conciliación de pagos y triaje con firma **HMAC-SHA256**, envelope Meta real, simulador CLI (`npm run simulate`) y tests de failover. | `Node.js` · `TypeScript` · `Google Gemini API` · `Zod` | [![CI](https://github.com/anthony-huice/whatsapp-gemini-conciliator/actions/workflows/ci.yml/badge.svg)](https://github.com/anthony-huice/whatsapp-gemini-conciliator/actions/workflows/ci.yml) |
| **[`autoparts-atomic-ecommerce`](https://github.com/anthony-huice/autoparts-atomic-ecommerce)** | **PoC / Muestra de Arquitectura** en Next.js App Router + TanStack Query demostrando bloqueo pesimista `SELECT ... FOR UPDATE`, sandbox concurrente con `Promise.all` y protección open-redirect/PostgREST. | `Next.js` · `TypeScript` · `TanStack Query` · `PostgreSQL (Supabase)` | [![CI](https://github.com/anthony-huice/autoparts-atomic-ecommerce/actions/workflows/ci.yml/badge.svg)](https://github.com/anthony-huice/autoparts-atomic-ecommerce/actions/workflows/ci.yml) |

---

## Stack Principal

* **Lenguajes:** TypeScript, SQL / PLpgSQL, JavaScript (Node.js)
* **Frontend y Móvil:** React, Next.js (App Router), React Native / Expo (Web, PWA y Android), TanStack Query, Zustand, Zod
* **Backend y Datos:** PostgreSQL (Supabase, RLS, funciones RPC, triggers, índices GIN), Node.js (Vercel Serverless, Express), Webhooks, REST APIs, SQLite
* **Integraciones y Entorno:** Meta WhatsApp Cloud API, Google Gemini API, Telegram Bot API, Google Sheets API, Vercel, integraciones ERP/API, Git / GitHub Actions (CI)

---

## Sistemas en Producción (Resumen)

* **Technological Project (`Metrica` · SaaS CRM/ERP/WMS para ISPs FTTH, 01/2026 – Actualidad):** Suite operativa multi-tenant en Web, PWA y Android con flujos Kanban, georreferenciación GPS, WMS serializado de ONUs, aislamiento multi-tenant en PostgreSQL (**+100 políticas RLS** por JWT claims y `tenant_id` denormalizado sin JOINs), **backend serverless de 12 endpoints** integrando el ERP administrativo (`SAE Plus`) y **+200 conciliaciones de pago y tickets/mes** vía WhatsApp Cloud API + Google Gemini con fallback heurístico.
* **Automatización y Desarrollo Freelance (`Mercatodo 8000` y clientes privados, 06/2024 – Actualidad):** Automatización de flujos administrativos y reportes operativos (Node.js/Express, Google Sheets API/Excel, generación de PDFs y Telegram Bot API) y aplicaciones internas/microservicios serverless en TypeScript/Node.js, SQLite y Vercel para pymes locales.

---

## Educación e Idiomas

* **Ingeniería en Informática** — Instituto Universitario Adventista de Venezuela (IUNAV) · En curso
* **T.S.U. en Informática (Técnico Superior Universitario)** — Instituto Universitario Adventista de Venezuela (IUNAV) · Culminado
* **Idiomas:** Español (Nativo) · Inglés (Lectura y documentación técnica)

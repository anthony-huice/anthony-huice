# Anthony Huice

**Full-Stack Software Engineer** · TypeScript · Next.js · Node.js · PostgreSQL (Supabase) · B2B Automation & LLMs

[![LinkedIn](https://img.shields.io/badge/LinkedIn-anthony--huice-0A66C2?style=flat&logo=linkedin)](https://www.linkedin.com/in/anthony-huice)
[![Email](https://img.shields.io/badge/Email-anthonyhuice92%40gmail.com-EA4335?style=flat&logo=gmail)](mailto:anthonyhuice92@gmail.com)
![Modalidad](https://img.shields.io/badge/Modalidad-Remoto_%28UTC--4%29-2E7D32?style=flat)

Desarrollador Full-Stack enfocado en diseño y operación de sistemas empresariales en producción (**CRM, ERP, WMS para operadoras ISP/FTTH, e-commerce transaccional y automatización B2B**). Trabajo principalmente con **TypeScript, Next.js (App Router), Node.js y PostgreSQL (Supabase)**, con experiencia práctica en aislamiento multi-tenant con RLS, consistencia transaccional bajo concurrencia e integraciones con APIs de mensajería y LLMs.

---

## Proyectos Públicos (Muestras de Arquitectura con CI en GitHub Actions)

> Los sistemas en producción residen en repositorios privados por acuerdos con clientes. Estos repositorios públicos son implementaciones y muestras sanitizadas con pruebas automatizadas y CI verde para auditar decisiones de diseño, esquema SQL y código TypeScript/Python.

| Repositorio | Enfoque Técnico y Verificación | Stack |
| :--- | :--- | :--- |
| **[`autoparts-atomic-ecommerce`](https://github.com/anthony-huice/autoparts-atomic-ecommerce)** | Marketplace automotriz en Next.js App Router con `SELECT ... FOR UPDATE`, sandbox interactivo con `Promise.all`, protección open-redirect/PostgREST, tests y CI en GitHub Actions. | `Next.js` · `TypeScript` · `TanStack Query` · `PostgreSQL (Supabase)` |
| **[`whatsapp-gemini-conciliator`](https://github.com/anthony-huice/whatsapp-gemini-conciliator)** | Motor desacoplado de conciliación de pagos y triaje NOC con firma HMAC-SHA256, envelope Meta real, simulador CLI (`npm run simulate`), tests de failover mockeando `fetch` y CI verde. | `Node.js` · `TypeScript` · `Google Gemini API` · `Zod` |
| **[`fieldops-isp-blueprint`](https://github.com/anthony-huice/fieldops-isp-blueprint)** | Esquema SQL multi-tenant (RLS con JWT claims, FKs compuestas y RPC transaccional) verificado con pruebas reales de aislamiento contra **PostgreSQL 16** en GitHub Actions. | `TypeScript` · `PostgreSQL 16 RLS` · `Supabase SQL` · `node --test` |
| **[`titan-architecture-case-study`](https://github.com/anthony-huice/titan-architecture-case-study)** | Caso de estudio de sistema *offline-first* para control de accesos biométrico en red local, cuadre de caja por turnos, respaldos íntegros SQLite y puente hacia Supabase Realtime. | `Python` · `SQLite` · `LAN TCP/IP` · `Supabase Realtime` |

---

## Stack Principal

* **Lenguajes:** TypeScript, SQL / PLpgSQL, JavaScript (Node.js), Python 3
* **Frontend y Móvil:** Next.js (App Router, RSC), React, Tailwind CSS, TanStack Query, Zustand, Zod, React Native / Expo (PWA y Android en producción)
* **Backend y Datos:** Node.js (Vercel Serverless, Express), PostgreSQL (Supabase, RLS, funciones RPC, triggers, índices GIN), SQLite, REST APIs, Webhooks, WebSockets
* **Integraciones y Entorno:** Meta WhatsApp Cloud API, Google Gemini API, integraciones ERP/API, Telegram Bot API, Google Sheets API, Linux, Git / GitHub Actions

---

## Sistemas en Producción (Resumen)

* **Plataforma Operativa Multi-Tenant ISP / FTTH (`Technological Project`, 2026–Actualidad):** Suite CRM, ERP y WMS en Web, PWA y Android con flujos Kanban de ventas/instalaciones, aislamiento multi-tenant en PostgreSQL (RLS por JWT claims sin JOINs costosos), integración serverless con ERP administrativo (`SAE Plus`) y automatización de **+200 conciliaciones de pago y tickets técnicos/mes** vía WhatsApp Cloud API + Google Gemini.
* **Sistemas Comerciales y Automatización Freelance (`Mercatodo 8000` y clientes privados, 2024–Actualidad):** Automatización administrativa (Excel/Google Sheets, Node.js/Express, PDFs y Telegram Bot API), marketplace transaccional automotriz en Next.js/PostgreSQL y **TitanClub** (control biométrico *offline-first* en Python/SQLite + panel Next.js/Supabase Realtime).

---

## Educación e Idiomas

* **Ingeniería en Informática** — Instituto Universitario Adventista de Venezuela (IUNAV) · En curso
* **T.S.U. en Informática (Técnico Superior Universitario)** — Instituto Universitario Adventista de Venezuela (IUNAV) · Culminado
* **Idiomas:** Español (Nativo) · Inglés (Lectura y documentación técnica)

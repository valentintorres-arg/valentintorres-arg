<p align="center">
  <img src="header.svg" alt="Valentín Torres · PostgreSQL, bases de datos y desarrollo full-stack" width="100%">
</p>

Estudiante de 4.º año de Ingeniería en Sistemas de Información en la UTN FRLP, a un final de recibirme de Analista y Desarrollador de Sistemas.
Hago sistemas de gestión que usan clientes reales, y me estoy especializando en **PostgreSQL y administración de bases de datos**.

<p align="center">
  <img src="stats.svg" alt="1.372 contribuciones en el último año, 35 repositorios, 3 sistemas en producción" width="100%">
</p>

---

## En qué estoy trabajando

- **IPS** (pasantía, desde ago 2026): auditoría de accesos y permisos en PostgreSQL, monitoreo de bases en varios servidores con Grafana + Prometheus, desarrollo de ETL en Python. También Docker, Solaris y Adabas.
- **UTN FRLP, Soporte IT** (desde oct 2024): infraestructura y redes con equipos Cisco, Mikrotik y Fortinet, VLANs y gestión de incidentes.
- **valtinq** (desde oct 2025): mi emprendimiento de software a medida. Sistemas de gestión, facturación electrónica y automatizaciones.

---

## En producción

**CPMotos** *(repo privado, cliente real)*
Sistema de stock y ventas de escritorio para una concesionaria de motos: ventas en cuotas, compras, caja, presupuestos y canjes. Descuento de stock atómico para evitar sobreventa, roles y auditoría, backups diarios con subida a Google Drive y un modo red para que varias PCs compartan una base Postgres. Integra facturación electrónica de ARCA y cobros con Mercado Pago.
`Electron` `React` `TypeScript` `Express` `Prisma` `SQLite / PostgreSQL` `Vitest`

**Facturador ARCA** *(repo privado)*
Servicio de facturación electrónica multi-comercio que habla directo con los web services de ARCA (WSAA y WSFEv1). Decide el tipo de factura, discrimina IVA, pide el CAE y no duplica ni pierde comprobantes gracias a claves de idempotencia. Claves privadas cifradas en la base y panel protegido con Cloudflare Access.
`Node.js` `TypeScript` `SQLite` `Docker` `Cloudflare Tunnel`

**Control de acceso y asistencia** *(repo privado)*
PWA para registrar entradas y salidas del personal de un organismo público: QR dinámico, credencial personal o DNI + PIN, reportes de asistencia, auditoría completa y opción de funcionar solo dentro de la red interna.
`Java` `Spring Boot` `PostgreSQL` `Flyway` `React` `PWA` `Docker`

---

## Proyectos públicos

### [StonksView](https://github.com/valentintorres-arg/StonksView-DesarrolloCloud2026)
Dashboard de patrimonio que consolida exchanges, wallets, brokers y bancos, con transferencias internas atómicas que conservan el costo base e insights generados con IA. Trabajo integrador de Desarrollo de Software Cloud, equipo de 3.
`Next.js` `AWS Lambda` `API Gateway` `S3 + CloudFront` `Supabase (Postgres + RLS)` `GitHub Actions`

### [Emparejados](https://github.com/valentintorres-arg/Emparejados)
Sistema para organizar torneos de pádel: parejas armadas por QR, inscripciones, fixture automático y resultados. Las reglas de negocio viven también en la base, con restricciones CHECK, exclusión de horarios superpuestos y triggers.
`NestJS` `Prisma` `PostgreSQL` `Next.js` `PWA`

### [LinkedNodes](https://github.com/valentintorres-arg/LinkedNodes)
Convierte una carpeta en un grafo de conocimiento que une código, notas, imágenes y links guardados. Funciona como skill de Claude Code, con visor interactivo, integración con git y app de escritorio.
`Python` `NetworkX` `pywebview` `GitHub Actions`

### [ProspectorQ](https://github.com/valentintorres-arg/ProspectorQ)
Prospección comercial por zona: dibujás un polígono en el mapa, trae los negocios desde OpenStreetMap y los pasa por un pipeline de ventas.
`Next.js` `Supabase + PostGIS` `Leaflet` `Docker` `VPS propio`

### [DevTree](https://github.com/valentintorres-arg/DevTree)
Analiza un proyecto React/TypeScript con el compilador de TypeScript y dibuja el grafo de componentes y sus dependencias.
`TypeScript` `ts-morph` `React Flow` `Vitest`

---

## Stack

**Bases de datos**<br>
<img src="https://img.shields.io/badge/PostgreSQL-0d9488?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/SQL%20Server-0d9488?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" alt="SQL Server"> <img src="https://img.shields.io/badge/MongoDB-0d9488?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB"> <img src="https://img.shields.io/badge/SQLite-0d9488?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite"> <img src="https://img.shields.io/badge/Supabase-0d9488?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase"> <img src="https://img.shields.io/badge/Prisma-0d9488?style=for-the-badge&logo=prisma&logoColor=white" alt="Prisma"> <img src="https://img.shields.io/badge/Flyway-0d9488?style=for-the-badge&logo=flyway&logoColor=white" alt="Flyway">

**Backend**<br>
<img src="https://img.shields.io/badge/Node.js-0891b2?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"> <img src="https://img.shields.io/badge/Express-0891b2?style=for-the-badge&logo=express&logoColor=white" alt="Express"> <img src="https://img.shields.io/badge/NestJS-0891b2?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS"> <img src="https://img.shields.io/badge/Python-0891b2?style=for-the-badge&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Spring%20Boot-0891b2?style=for-the-badge&logo=springboot&logoColor=white" alt="Spring Boot">

**Frontend**<br>
<img src="https://img.shields.io/badge/React-4f46e5?style=for-the-badge&logo=react&logoColor=white" alt="React"> <img src="https://img.shields.io/badge/Next.js-4f46e5?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js"> <img src="https://img.shields.io/badge/TypeScript-4f46e5?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript"> <img src="https://img.shields.io/badge/Tailwind-4f46e5?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind"> <img src="https://img.shields.io/badge/Electron-4f46e5?style=for-the-badge&logo=electron&logoColor=white" alt="Electron"> <img src="https://img.shields.io/badge/PWA-4f46e5?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA">

**Infra y DevOps**<br>
<img src="https://img.shields.io/badge/Docker-6d28d9?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"> <img src="https://img.shields.io/badge/Linux-6d28d9?style=for-the-badge&logo=linux&logoColor=white" alt="Linux"> <img src="https://img.shields.io/badge/Nginx-6d28d9?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx"> <img src="https://img.shields.io/badge/Cloudflare-6d28d9?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare"> <img src="https://img.shields.io/badge/GitHub%20Actions-6d28d9?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions"> <img src="https://img.shields.io/badge/AWS-6d28d9?style=for-the-badge" alt="AWS">

**Monitoreo**<br>
<img src="https://img.shields.io/badge/Grafana-9333ea?style=for-the-badge&logo=grafana&logoColor=white" alt="Grafana"> <img src="https://img.shields.io/badge/Prometheus-9333ea?style=for-the-badge&logo=prometheus&logoColor=white" alt="Prometheus">

**Redes**<br>
<img src="https://img.shields.io/badge/Cisco-c026d3?style=for-the-badge&logo=cisco&logoColor=white" alt="Cisco"> <img src="https://img.shields.io/badge/MikroTik-c026d3?style=for-the-badge&logo=mikrotik&logoColor=white" alt="MikroTik"> <img src="https://img.shields.io/badge/Fortinet-c026d3?style=for-the-badge&logo=fortinet&logoColor=white" alt="Fortinet">

## Contacto

<a href="https://www.linkedin.com/in/valen-t"><img src="https://img.shields.io/badge/LinkedIn-valen--t-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>

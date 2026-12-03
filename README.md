# Hola, soy Valentín Torres

Estudiante de 4.º año de Ingeniería en Sistemas de Información en la UTN FRLP, a un final de recibirme de Analista y Desarrollador de Sistemas.
Hago sistemas de gestión que usan clientes reales, y me estoy especializando en **PostgreSQL y administración de bases de datos**.

Buenos Aires, Argentina · Inglés B1

---

## En qué estoy trabajando

- **IPS** (pasantía, desde ago 2026): auditoría de accesos y permisos en PostgreSQL, monitoreo de bases en varios servidores con Grafana + Prometheus, desarrollo de ETL en Python. También Docker, Solaris y Adabas.
- **UTN FRLP, Soporte IT** (desde oct 2024): infraestructura y redes con equipos Cisco, Mikrotik y Fortinet, VLANs, monitoreo con Zabbix y gestión de incidentes.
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

| Área | Herramientas |
|---|---|
| Bases de datos | PostgreSQL, SQL Server, MongoDB, SQLite, Supabase, Prisma, Flyway |
| Backend | Node.js, Express, NestJS, Python, Java (Spring Boot) |
| Frontend | React, Next.js, TypeScript, Tailwind, Electron, PWA |
| Infra y DevOps | Docker, Linux, Nginx, Cloudflare Tunnel, GitHub Actions, AWS |
| Monitoreo | Grafana, Prometheus, Zabbix |
| Redes | Cisco, Mikrotik, Fortinet, VLANs |

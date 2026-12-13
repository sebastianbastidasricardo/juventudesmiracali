# Juventudes MIRA Cali – Plataforma de Caracterización y Gestión Territorial

Es una aplicación web optimizada para móviles que usamos para registrar, caracterizar y movilizar a las juventudes en Cali en tiempo real, reemplazando las planillas físicas por un sistema ágil, seguro y con respaldo legal.

🌐 **En producción:** [miravecaliesdetodos.pages.dev](https://miravecaliesdetodos.pages.dev/)

<p align="center">
  <img src="docs/inicio.jpg" alt="Pantalla de inicio de la plataforma en un celular" width="320">
</p>

## ¿Qué permite hacer?

- **Caracterización en campo y eventos:** Registro rápido desde el celular por comuna, barrio, perfil e intereses.
- **Autorización legal de menores:** Firma digital de padres y acudientes mediante enlace único, con acta descargable.
- **Certificados verificables:** Emisión y validación pública de certificados con código de radicado y QR.
- **Admin Portal (Panel Administrativo):** Acceso privado con control de roles para visualizar métricas por comuna, gestionar registros y autorizaciones, emitir certificados y lanzar campañas de difusión por WhatsApp.

## Stack Tecnológico e Infraestructura

- **Frontend:** React, TypeScript, Vite y Tailwind CSS, desplegado en el edge mediante **Cloudflare Pages** (alta velocidad y disponibilidad global).
- **Backend y Datos:** Supabase (PostgreSQL, autenticación de administradores y seguridad a nivel de base de datos).

## Capa de Inteligencia Artificial (Privada)

En paralelo y sobre una arquitectura desacoplada en **Cloudflare Workers**, contamos con agentes de Inteligencia Artificial especializados en Cali que analizan datos territoriales y dinámicas de toda la ciudad. Por el momento, estos agentes operan en un entorno estrictamente privado y confidencial.

## Configuración
1. Copia `.env.example` a `.env`.
2. Crea un proyecto en [Supabase](https://supabase.com).
3. Ejecuta el script de SQL ubicado en `/supabase/schema.sql` en el SQL Editor de tu Dashboard de Supabase.
4. Configura las variables `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.

## Ejecución Local
```bash
npm install
npm run dev
```

## Arquitectura
- `/src/modules`: Lógica de dominio (Landing, Survey, Admin).
- `/src/lib`: Clientes de servicios externos.
- `/src/hooks`: Hooks de React personalizados.
- `/src/components`: UI components reutilizables.
- `/src/utils`: Validadores y helpers.

## Validaciones Críticas
- **Edad**: Rango estricto 14-28 años (calculada automáticamente).
- **Documento**: Longitud y formato numérico.
- **Teléfono**: Formato 3xx xxx xxxx.
- **Correo**: Estructura de email válida.

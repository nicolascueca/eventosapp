# 🎉 Aplicativo para event planners – Frontend

Aplicación web responsive para la gestión y descubrimiento de eventos sociales.  
Desarrollada para conectar organizadores (event planners), proveedores y asistentes en un solo ecosistema digital, eliminando la dependencia de grupos informales en WhatsApp y Facebook.

> Proyecto de Software – Corporación Universitaria Iberoamericana (2026)

---

## ✨ Características principales

- **Registro y autenticación** de usuarios (organizadores, colaboradores, visitantes).
- **Gestión de eventos** (CRUD, duplicar, archivar, publicar/ocultar).
- **Landing pages personalizables** para cada evento.
- **Búsqueda inteligente** con filtros por categoría, fecha, ubicación y palabras clave.
- **Sistema de mensajería** en tiempo real (chat entre organizadores e interesados).
- **Módulo de terceros** (clientes y proveedores) con generación de cotizaciones PDF.
- **Control de acceso basado en roles (RBAC)** para colaboradores.
- **Diseño responsive** – funciona en móviles, tablets y escritorio.

---

## 🛠️ Tecnologías utilizadas

| Área          | Tecnología                         |
|---------------|------------------------------------|
| Framework     | React.js (Vite)                    |
| Estado global | Context API / Redux Toolkit        |
| Enrutamiento  | React Router DOM                   |
| Autenticación | JWT (almacenado en HttpOnly cookie o localStorage) |

---

## 📦 Requisitos previos

- Node.js (v18 o superior)
- npm o yarn
- Backend del proyecto en ejecución (ver README del backend)

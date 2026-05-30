# ⌨️ Cyber-Key

> Teclados mecánicos personalizados — diseñados por ti, para ti.

Plataforma e-commerce especializada en teclados mecánicos custom. Incluye configurador 3D en tiempo real, catálogo de componentes, checkout completo y dashboard de usuario.

---

## 🚀 Stack tecnológico

| Capa | Tecnología |
|------|------------|
| Frontend | React + Vite |
| Backend | Node.js + Express |
| Base de datos | Por definir |
| Deploy | Por definir |

---

## 📁 Estructura del proyecto

```
cyber-key/
├── client/               # Frontend — React + Vite
│   ├── src/
│   │   ├── components/   # Componentes reutilizables
│   │   ├── pages/        # Vistas principales
│   │   ├── assets/       # Imágenes, íconos, fuentes
│   │   └── styles/       # Estilos globales
│   └── public/
│
├── server/               # Backend — Node.js + Express
│   ├── routes/           # Rutas de la API
│   ├── controllers/      # Lógica de negocio
│   ├── models/           # Modelos de datos
│   └── middleware/       # Middlewares (auth, etc.)
│
└── README.md
```

---

## 📄 Páginas del proyecto

- **Home Page** — hero, categorías, sound test, comunidad
- **Configurador (PDP)** — configurador de teclado en tiempo real con selección de case, plate, switches, keycaps y cable
- **Catálogo (PLP)** — listado de productos con filtros por categoría, switch, precio y marca
- **Checkout** — flujo de compra en 4 pasos (información, envío, pago, confirmación)
- **Dashboard de usuario** — resumen de pedidos, diseños guardados, puntos y estado de envíos

---

## ⚙️ Instalación y setup local

### Requisitos previos
- Node.js v18+
- npm o yarn

### 1. Clonar el repositorio

```bash
git clone https://github.com/[tu-organizacion]/cyber-key.git
cd cyber-key
```

### 2. Instalar dependencias del frontend

```bash
cd client
npm install
npm run dev
```

### 3. Instalar dependencias del backend

```bash
cd server
npm install
npm run dev
```

### 4. Variables de entorno

Crea un archivo `.env` en `/server` basándote en `.env.example`:

```env
PORT=3000
# Agregar variables según se definan (DB, JWT, etc.)
```

---

## 🤝 Equipo

| Nombre | Rol |
|--------|-----|
| Dani, Migue, Ivan | Frontend / UI |
| Ivan, Miguel, Dani | Backend / API |
| Miguel, Dani, Miguel | PM / Fullstack |

---

## 📋 Estado del proyecto

- [ ] Diseño UI completado (Figma)
- [x] Repositorio creado
- [ ] Setup inicial del proyecto
- [ ] Home Page
- [ ] Configurador
- [ ] Catálogo
- [ ] Checkout
- [ ] Dashboard
- [ ] Deploy

---

## 📌 Convenciones del equipo

- **Ramas:** `main` (producción) · `dev` (desarrollo) · `feature/nombre-feature`
- **Commits:** en español, descriptivos — ej: `feat: agregar filtro de precio en catálogo`
- **Pull Requests:** siempre con descripción de lo que se hizo, mínimo 1 aprobación para mergear a `dev`

---

## 📄 Licencia

Proyecto privado — © 2024 Trikede-Dev. Todos los derechos reservados.

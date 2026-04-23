# 💰 Nomo — Finanzas Personales

Aplicación web de gestión financiera personal. Funciona 100% en el navegador, sin servidor ni base de datos. Los datos se guardan en `localStorage`.

## 🗂️ Estructura del proyecto

```
nomo/
├── index.html          ← Punto de entrada principal
├── css/
│   └── main.css        ← Todos los estilos de la app
├── js/
│   └── app.js          ← Lógica completa de la aplicación
├── assets/             ← Imágenes, íconos u otros recursos estáticos
└── README.md
```

## 🚀 Uso rápido

### Opción 1 — Abrir directo en el navegador
Clona el repo y abre `index.html` en tu navegador:
```bash
git clone https://github.com/TU_USUARIO/nomo.git
cd nomo
# Abre index.html con doble clic o:
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

### Opción 2 — GitHub Pages (recomendado)
1. Ve a **Settings → Pages** en tu repositorio.
2. Selecciona rama `main` y carpeta `/ (root)`.
3. Tu app estará disponible en `https://TU_USUARIO.github.io/nomo/`.

### Opción 3 — Servidor local (evita posibles restricciones CORS)
```bash
# Con Python 3
python -m http.server 8080

# Con Node.js (npx)
npx serve .
```
Luego abre `http://localhost:8080`.

## 🔑 Credenciales por defecto
| Usuario | Contraseña |
|---------|-----------|
| admin   | 1234      |

> Puedes cambiarlas desde **Configuración** dentro de la app.

## ✨ Funcionalidades
- 📊 **Dashboard** — KPIs de ingresos, gastos, ahorro y disponible
- 🎯 **Metas de ahorro** — Objetivos con progreso visual
- 🗂️ **Gestión de registros** — Ingresos y gastos fijos/variables
- 📜 **Histórico** — Tendencias por período
- ⚙️ **Configuración** — Usuario, logo, tema y datos

## 🛠️ Tecnologías
- HTML5 / CSS3 (Vanilla, sin frameworks)
- JavaScript ES6+ (Vanilla, sin frameworks)
- [Chart.js 4.4](https://www.chartjs.org/) — gráficas
- Google Fonts — tipografías Outfit y DM Sans
- `localStorage` — persistencia de datos

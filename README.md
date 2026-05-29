# Nova Streetwear — AP2 JavaScript Avanzado

Aplicación web e-commerce desarrollada con **Angular 17**, **Bootstrap 5** y **JSON Server**.

---

## Tecnologías
- Angular 17 (standalone components)
- Bootstrap 5.3
- JSON Server (base de datos simulada)
- TypeScript, HTML, CSS

---

## Instalación

```bash
# 1. Instalar dependencias
npm install

# 2. Levantar JSON Server (en una terminal separada)
npx json-server db.json --port 3000

# 3. Levantar la app Angular (en otra terminal)
ng serve
```

Abrir en: `http://localhost:4200`

---

## Credenciales de prueba

| Usuario | Email | Contraseña |
|---------|-------|------------|
| Admin Nova | admin@nova.com | Admin123 |
| Usuario Demo | demo@nova.com | Demo123 |

---

## Páginas

| Ruta | Descripción |
|------|-------------|
| `/` | Home |
| `/productos` | Catálogo con buscador y filtros |
| `/ofertas` | Productos en descuento |
| `/tienda` | Info del local |
| `/contacto` | Formulario de contacto |
| `/mi-cuenta` | Perfil del usuario |
| `/login` | Inicio de sesión |
| `/dashboard` | Panel protegido (requiere login) |
| `/**` | Página 404 personalizada |

---

## Requisitos cumplidos (AP2)

- Navbar y Footer reutilizables
- Routing con Angular Router
- Página 404 personalizada
- Guard de autenticación (`/dashboard` protegido)
- Login simulado con ngModel + LocalStorage
- Data Binding: interpolación, property, event, two-way
- Directivas: *ngFor, *ngIf, [ngClass], [ngStyle]
- Pipes: CurrencyPipe, UpperCasePipe, LowerCasePipe, DatePipe, SlicePipe
- Bootstrap: grid responsive, cards, navbar, formularios, tablas
- JSON Server con db.json
- Consumo REST con HttpClient
- Página Productos con buscador y filtro por categoría
- Dashboard protegido con estadísticas e inventario

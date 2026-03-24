# BookList SPA – Gestor de Libros con Vue.js

Proyecto del módulo 6: Desarrollo de Interfaces Interactivas con Framework Vue.

## Instalación

```bash
npm install
npm run dev
```

## Estructura

```
src/
├── components/
│   └── Libro.vue          # Componente reutilizable de libro
├── views/
│   ├── InicioView.vue     # Vista de inicio con contador
│   ├── ListaLibros.vue    # Lista + formulario para agregar libros
│   └── DetalleLibro.vue   # Detalle de libro por ruta dinámica
├── router/
│   └── index.js           # Configuración de Vue Router
├── App.vue                # Componente raíz con navegación
└── main.js                # Punto de entrada
```

## Funcionalidades

- Agregar libros con título, autor, categoría y descripción
- Lista reactiva con eliminación
- Vista previa en tiempo real al escribir
- Navegación entre vistas con Vue Router
- Rutas dinámicas para detalle de libro
- Eventos de teclado (Enter para agregar)

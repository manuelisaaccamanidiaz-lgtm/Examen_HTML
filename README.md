# 🛍️ Mobile eCommerce Clothing Store

Esta es una aplicación web de comercio electrónico de moda, diseñada con una interfaz mobile-first, limpia e intuitiva. El proyecto reduce la fricción del proceso de compra con una UI clara, jerarquías visuales bien definidas y una ruta directa hacia el checkout, todo desarrollado con HTML y CSS nativo.

------

## 📸 Vistas del Proyecto

| Inicio                          | Detalle del Producto                  | Checkout                     |
| ------------------------------- | ------------------------------------- | ---------------------------- |
| Catálogo con búsqueda y filtros | Imagen, tallas, colores y descripción | Carrito, pago y confirmación |

------

## 🚀 Características Principales

### 🏠 Página de Inicio (`index.html`)

- Saludo personalizado con nombre y avatar del usuario
- Barra de búsqueda con sugerencias desplegables (CSS puro)
- Filtro de categorías: All Items, Dress, T-Shirt, Pant
- Grid de productos con imagen, nombre, categoría, precio y calificación
- Botón de wishlist por producto (activo/inactivo)
- Navegación flotante inferior con 4 accesos rápidos

### 👗 Página de Detalle (`views/detail.html`)

- Hero visual con imagen del producto a pantalla completa
- Botones de volver y favoritos superpuestos
- Selección de talla (S, M, L, XL) con radio buttons CSS puro
- Selección de color con indicador visual de selección
- Control de cantidad (+/−)
- Modal "Read More" con descripción completa (CSS only)
- Botón de compra con precio actual y precio anterior tachado

### 🛒 Página de Checkout (`views/checkout.html`)

- Lista de productos en carrito con imagen, nombre y precio
- Control de cantidad por ítem
- Menú hamburguesa CSS puro con navegación lateral
- Selector de método de pago (Crédito / Débito)
- Resumen de compra: items, envío, descuento y subtotal
- Modal de confirmación de pago exitoso (CSS only)

------

## 🗂️ Estructura de Archivos

```
app_de_ecommerce_de_ropa/
├── css/
│   ├── variables.css      # Variables globales, reset y tokens de diseño
│   ├── style.css          # Estilos base y página de inicio
│   ├── detail.css         # Estilos de la página de detalle
│   └── checkout.css       # Estilos de la página de checkout
├── storage/
│   ├── font/
│   │   └── encode_sans/
│   └── img/               # Imágenes de productos y avatar
├── views/
│   ├── detail.html        # Vista de detalle del producto
│   └── checkout.html      # Vista del carrito y pago
└── index.html             # Página principal
```

------

## 🎨 Diseño y Tecnologías

| Elemento        | Detalle                                                      |
| --------------- | ------------------------------------------------------------ |
| **Lenguajes**   | HTML5, CSS3 nativo                                           |
| **Tipografía**  | [Encode Sans](https://fonts.google.com/specimen/Encode+Sans) (Google Fonts) |
| **Paleta**      | `#292526` dark · `#787676` secondary · `#A3A1A2` muted · `#F2F2F2` fondo · `#121111` black |
| **Diseño base** | Figma wireframe del equipo de diseño                         |
| **Responsive**  | Mobile (320px+), Tablet (768px+), Desktop (1024px+)          |
| **Sin JS**      | Todas las interacciones implementadas con CSS puro           |

### Tokens de Diseño (`variables.css`)

```css
--color-01:      #292526   /* Dark Brown — textos principales, botones */
--color-02:      #787676   /* Gray Medium — textos secundarios          */
--color-03:      #A3A1A2   /* Gray Light — textos deshabilitados, muted */
--color-04:      #F2F2F2   /* Off White — fondos, superficies           */
--color-05:      #121111   /* Near Black — énfasis máximo               */
--padding-x:     24px
```

------

## ⚙️ Instalación y Uso

1. **Clona el repositorio**

   ```bash
   git clone https://github.com/tu-usuario/app_de_ecommerce_de_ropa.git
   cd app_de_ecommerce_de_ropa
   ```

2. **Abre el proyecto**

   ```bash
   # Opción A: abrir directamente en el navegador
   open index.html
   
   # Opción B: usar Live Server en VS Code
   # Instala la extensión Live Server y haz clic en "Go Live"
   ```

3. **Navega entre vistas**

   - `index.html` → Inicio
   - `views/detail.html` → Detalle del producto
   - `views/checkout.html` → Carrito y checkout

> ⚠️ No requiere instalación de dependencias ni servidor backend. Solo HTML y CSS.

------

## 📱 Responsive Design

El proyecto maneja tres breakpoints definidos en los archivos CSS:

| Breakpoint | Ancho mínimo    | Comportamiento                          |
| ---------- | --------------- | --------------------------------------- |
| Mobile     | 320px (default) | 2 columnas en grid de productos         |
| Tablet     | 768px           | 3 columnas, espaciados ampliados        |
| Desktop    | 1024px          | 4 columnas, contenedor máximo de 1200px |

------

## ✨ Técnicas CSS Destacadas

- **Checkbox hack** — Modales y menú hamburguesa sin JavaScript
- **Radio buttons ocultos** — Selección de talla y color con feedback visual
- **`:focus-within`** — Sugerencias de búsqueda desplegables
- **CSS Grid + Flexbox** — Layout adaptable en todas las vistas
- **CSS Custom Properties** — Sistema de tokens de diseño consistente
- **`position: fixed` + `translateX(-50%)`** — Barra de navegación y barra de acción flotantes

------

## 🔗 Navegación entre Vistas

```
index.html
  └── product-card → views/detail.html
        └── "Add to Cart" → views/checkout.html
              └── "Pay" → Modal de confirmación ✓

  └── bottom-nav cart icon → views/checkout.html
  checkout.html
        └── back button → index.html
  detail.html
        └── back button → index.html
```

------

## 👤 Autor

**Andres Guerra** y **Manuel Isaac Camani Diaz** Proyecto desarrollado como parte de un ejercicio de diseño y desarrollo frontend mobile-first.

------

## 📄 Licencia

Este proyecto es de uso educativo. Todos los derechos de las imágenes y recursos gráficos pertenecen a sus respectivos autores.

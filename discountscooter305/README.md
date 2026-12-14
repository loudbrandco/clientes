# Discount Scooters 305 · discountscooter305.com

Sitio estático en español (HTML + CSS, sin compilación) para hispanohablantes en todo EE.UU.
Incluye la promoción **Especial Navideño** con los 4 modelos del flyer.

## Estructura
```
discountscooter305/
├── index.html      → toda la página (inicio, modelos, financiamiento, envíos, contacto)
├── styles.css      → estilos
├── robots.txt
└── img/            → fotos de las motos (webp) y flyer navideño (jpg, imagen al compartir)
```

## Cómo publicar
Sube el contenido de esta carpeta tal cual a la raíz del hosting (`public_html/` en GoDaddy/cPanel).
No hay que instalar ni compilar nada.

## Cambiar precios o modelos
Cada moto es un bloque `<article class="card">` en `index.html`. Edita el nombre, los cc, el precio
y el texto del enlace de WhatsApp (`?text=...`) del mismo bloque.

## Datos del negocio usados
- Teléfono / WhatsApp: (786) 329-0590
- Dirección: 5710 NW 7th Ave, Miami, FL 33127
- Horario: lunes a sábado, 9:00 a. m. a 6:00 p. m.
- Facebook: facebook.com/Discountscooters · Instagram: @discountscooters1

## Pendiente de confirmar con el cliente
- Logo oficial (hoy se usa un monograma "DS" provisional).
- Alcance de "envío incluido": ¿a todo EE.UU., a Cuba, o a ambos? El flyer dice "Precios en Cuba".
- Fecha de fin de la promoción navideña.

## Publicación automática
`.github/workflows/discountscooter-pages.yml` publica esta carpeta en GitHub Pages cada vez que cambia en `main`.
Para usar el dominio propio: en GitHub, Settings → Pages → Custom domain = `discountscooter305.com`, y en el
registrador del dominio crea los registros A de GitHub Pages (185.199.108.153, 185.199.109.153, 185.199.110.153,
185.199.111.153) y un CNAME `www` → `loudbrandco.github.io`.

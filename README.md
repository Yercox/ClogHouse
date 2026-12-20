# ClogHouse – Tienda virtual de Crocs

Proyecto de la asignatura **Programación Integrativa de Componentes Web** (ESPE, Sede Santo Domingo).

- **Unidad 1:** sitio multipágina solo con HTML.
- **Unidad 2:** estilos con CSS aplicando **Mobile First** y diseño adaptable.

**Autor:** Jean Yugsi · **Docente:** Ing. Kevin Chuquitarco

## Cómo verlo
Abrir `Proyecto-Fundamentos/tienda-crocs/index.html` en el navegador. No necesita instalación ni servidor.

## Estructura
```
Proyecto-Fundamentos/tienda-crocs/
├── index.html
├── css/styles.css        ← única hoja de estilos
├── imagenes/
└── pages/                ← catalogo, facturacion, galeria, encuestas,
                            contacto, conocenos, gracias
```

## Mobile First
`css/styles.css` se escribe primero para móvil; las consultas `min-width` solo agregan reglas.

| Rango | Consulta | Cambios |
|---|---|---|
| Móvil (320–767 px) | estilos base | una columna, menú hamburguesa, tablas como tarjetas, galería de 2 columnas |
| Tableta (≥ 768 px) | `min-width: 768px` | tablas normales, inicio y perfil en 2 columnas |
| Escritorio (≥ 1024 px) | `min-width: 1024px` | menú horizontal, galería de 4 columnas, ancho máximo 1100 px |

## Identidad visual
Verde Crocs `#84BD00`, verde oscuro `#14301F`, verde medio `#1E5B2C`, amarillo `#FFD23F` y crema `#F6FAEC`, definidos como variables CSS en `:root`. Todos los textos superan el contraste 4.5:1 (WCAG 2.2).

## Pruebas
Las 8 páginas se probaron en anchos de 320, 360, 414, 768, 1024, 1280 y 1920 px sin desbordamiento horizontal.

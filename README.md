# AudioRead Studio (Modo Híbrido)

Web estática de audiolibros sincronizados pensada para escritorio y alojada en GitHub Pages.

## Estructura del repositorio

```text
├── index.html          # Aplicación web (no hace falta tocarla)
├── catalogo.json       # Índice de libros disponibles
└── libros/
    └── 01-grand-horizon-hotel/
        └── libro.json  # Capítulos, diálogo, voces y vocabulario
```

## Cómo añadir un audiolibro nuevo (sin tocar HTML)

1. Crea una carpeta dentro de `libros/` (por ejemplo, `libros/02-airport/`).
2. Guarda dentro su `libro.json`.
3. Añade una entrada al array `"libros"` de `catalogo.json`.
4. Sube los cambios a GitHub.

## Cómo activar el modo MP3 + VTT (opcional en el futuro)

Si algún día generas un `.mp3` y un `.vtt` con Python (`edge-tts`) para un capítulo:
1. Sube `cap1.mp3` y `cap1.vtt` a la carpeta de ese libro.
2. En su `libro.json`, cambia `"audio": null, "vtt": null` por `"audio": "cap1.mp3", "vtt": "cap1.vtt"`.
3. La web cambiará automáticamente a **Modo Audio MP3** para ese capítulo.

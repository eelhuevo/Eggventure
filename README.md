# Amneggsia — Eggventure

Página web del proyecto académico **Eggventure**. Presenta el juego **Amneggsia**, un juego de memoria y ritmo en 3D desarrollado con Unity.

## Estructura

```
EggventureWeb/
├── index.html
├── trailer.mp4
├── GDD.pdf
├── Build/                     # Exportación WebGL de Unity
│   └── index.html
├── assets/
│   ├── huevos-amneggsia.svg
│   └── screenshots/           # Capturas para la galería
└── README.md
```

## Capturas de pantalla

La galería se muestra automáticamente cuando hay imágenes en `assets/screenshots/`. Nombres esperados:

- `captura-1.png`
- `captura-2.png`
- `captura-3.png`
- `captura-4.png`
- `captura-5.png`
- `captura-6.png`

También puedes usar `.jpg`/`.webp` ajustando la extensión en `index.html`.

## Contenido incluido

- **Juego:** build WebGL incrustado, controles, pantalla completa y aviso de compatibilidad.
- **Galería:** capturas del juego (visible cuando existen los archivos).
- **Tráiler:** video local `trailer.mp4`.
- **GDD:** descarga directa del PDF.
- **Sobre el juego:** mecánica, reglas, dificultades, personajes, escenario y ficha técnica.
- **Equipo y créditos:** información académica del proyecto.
- **Producción:** componentes integrados y recursos utilizados.

## Prueba local

Para evitar restricciones del navegador con WebGL, sirve la carpeta con un servidor local:

```bash
python -m http.server 8080
```

Luego abre `http://localhost:8080`.

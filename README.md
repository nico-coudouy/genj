# GEN J — portfolio

Web estática (un solo `index.html`, sin build) con los trabajos de GEN J: reels, webs y cursos, con sus métricas.

## Cómo agregar o editar un trabajo

Todo está en la lista `TRABAJOS` dentro de `index.html`. Cada trabajo es un objeto:

- `id`: identificador único (se usa en el link, ej. `#t-casa-blanco-lamparas`)
- `cliente`, `titulo`, `cuando`, `orden` (para ordenar), `hizo`, `objetivo` (opcional)
- `tipo`: `reel` | `web` | `curso` | `ads`
- `red`: `instagram` | `tiktok` | `youtube` | `web` | `meta`
- `url`: link a la publicación o a la web
- `video` y `poster`: archivos en `media/` (video comprimido a 720 px de ancho y una imagen de portada)
- `yt`: id de YouTube (para cursos)
- `m`: métricas, por ejemplo `{vistas:18000, likes:900}`

Los planes están en la lista `PLANES`. El WhatsApp está en la constante `WA`.

## Comprimir un video nuevo

```
ffmpeg -i original.mp4 -vf scale=720:-2 -c:v libx264 -crf 27 -preset veryfast -movflags +faststart -c:a aac -b:a 96k media/nombre.mp4
ffmpeg -ss 3 -i media/nombre.mp4 -frames:v 1 -q:v 4 media/nombre.jpg
```

## Deploy

Conectado a Vercel: cada push a `main` publica la web.

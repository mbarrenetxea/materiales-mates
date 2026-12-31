# materiales-mates

Repositorio privado para gestionar apuntes y exámenes de matemáticas en LaTeX con compilación automática a PDF mediante GitHub Actions.

## Estructura del repositorio

```text
materiales-mates/
├── 1-eso/                          # Apuntes y exámenes de 1.º ESO
├── 1-bach/                         # Apuntes y exámenes de 1.º Bachillerato
├── plantillas/
│   └── examen_base.tex             # Plantilla base en español (amsmath + TikZ)
├── .devcontainer/
│   └── devcontainer.json           # Entorno LaTeX + vista previa para Codespaces
└── .github/
    └── workflows/
        └── compile-latex.yml       # Compilación automática de .tex modificados
```

## Flujo de trabajo rápido desde el instituto

### Opción A: cambios rápidos con `github.dev`

1. Abre el repositorio en GitHub desde el navegador.
2. Pulsa la tecla `.` (punto) en tu teclado — o cambia `github.com` por `github.dev` en la barra de direcciones — para abrir VS Code en el navegador.
3. Edita el archivo `.tex` que necesites.
4. Ve al icono de **Control de código fuente** (barra lateral izquierda), escribe un mensaje breve (por ejemplo, `Actualiza examen tema 3`) y pulsa **Confirmar e insertar (Commit & Push)**.
5. En ~1 minuto, GitHub Actions compilará automáticamente solo los `.tex` que hayas cambiado y subirá el `.pdf` actualizado junto a tu archivo `.tex`.
6. Descarga o imprime el `.pdf` directamente desde GitHub.

### Opción B: edición con vista previa en tiempo real (GitHub Codespaces)

1. En el repositorio de GitHub, pulsa el botón verde **Code → Codespaces → Create codespace on main**.
2. La primera vez tardará ~1–2 minutos en preparar TeX Live y la extensión **LaTeX Workshop**.
3. Abre cualquier `.tex` y pulsa el icono **View LaTeX PDF** (arriba a la derecha) para ver el PDF al lado del código.
4. Cada vez que guardes (`Ctrl+S` / `Cmd+S`), el PDF se actualizará automáticamente en segundos.
5. Cuando termines, haz **Commit & Push** desde **Control de código fuente** (y detén el Codespace al cerrar para ahorrar horas gratuitas).

## Cómo crear un nuevo examen

1. Copia `plantillas/examen_base.tex` dentro de la carpeta del curso correspondiente (`1-eso/` o `1-bach/`).
2. Renómbralo de forma descriptiva y sin espacios (por ejemplo, `1-eso/examen_tema02_fracciones.tex`).
3. Edita el título, la fecha y los ejercicios en el archivo `.tex`.
4. Haz **commit y push** (desde `github.dev` o desde tu ordenador).
5. GitHub Actions detectará el nuevo `.tex`, lo compilará y generará automáticamente `examen_tema02_fracciones.pdf` en la misma carpeta.

> **Nota:** Si solo editas este `README.md` o archivos que no sean `.tex`, la compilación no se ejecutará. Los commits automáticos de PDF incluyen `[skip ci]` para evitar bucles.

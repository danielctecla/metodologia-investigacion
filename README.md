# Proyecto de investigación — Metodología de la Investigación

Documento del proyecto de la materia Metodología de la Investigación
(ESCOM-IPN), escrito en LaTeX.

- `main.tex`: todo el documento (formato, portada, capítulos, referencias y
  anexos).
- `figuras/`: logos e imágenes.
- `main.pdf`: la última versión compilada, para leerla sin instalar nada.

## Cómo compilarlo

Hay que compilar con **pdfLaTeX** dos veces seguidas. La primera pasada
genera el índice y las citas, y la segunda los acomoda. Elige una de estas
opciones.

### Opción 1: Overleaf, sin instalar nada

1. En GitHub: botón verde **Code** → **Download ZIP**.
2. En [overleaf.com](https://www.overleaf.com): **New Project** →
   **Upload Project** → sube el ZIP.
3. Abre `main.tex` y presiona **Recompile**. Overleaf ya usa pdfLaTeX y
   compila las veces necesarias.

Overleaf gratis no se sincroniza con GitHub: los cambios hechos ahí hay que
pasarlos al repo a mano (descargar `main.tex` y subirlo).

### Opción 2: en tu computadora

Instala una distribución de LaTeX:

| Sistema | Qué instalar |
|---|---|
| Windows | [MiKTeX](https://miktex.org/download). La primera vez pedirá instalar paquetes faltantes: acepta. |
| macOS | [MacTeX](https://www.tug.org/mactex/) |
| Ubuntu/Debian | `sudo apt install texlive-latex-extra texlive-fonts-extra texlive-lang-spanish` |
| Fedora | `sudo dnf install texlive-scheme-full` |

Después, con cualquiera de estos editores:

- **VS Code** con la extensión *LaTeX Workshop*: abre la carpeta del repo (ya
  trae la configuración en `.vscode/`) y
  guarda `main.tex`; compila sola y muestra el PDF a un lado.
- **TeXstudio**: abre `main.tex` y presiona F5.
- **Terminal**, dentro de la carpeta del repo:

  ```bash
  pdflatex main.tex
  pdflatex main.tex
  ```

## Cómo trabajar en equipo

1. Antes de editar, trae lo último: `git pull`.
2. Edita `main.tex` y compila para revisar que el PDF salga bien.
3. Sube `main.tex` y `main.pdf` juntos:

   ```bash
   git add main.tex main.pdf
   git commit -m "Describe qué cambiaste"
   git push
   ```

Si al hacer `git pull` hay conflicto solo en `main.pdf`, no lo resuelvas a
mano: compila otra vez y sube el PDF nuevo.

## Convenciones del documento

- Párrafos separados por una línea en blanco (no uses `\\` para separarlos).
- Citas con `\cite{clave}`; varias juntas en uno solo: `\cite{a,b}`.
- Una referencia nueva se agrega como `\bibitem` en la lista del final,
  **en la posición de su primera cita en el texto**, para que la numeración
  IEEE salga en orden de aparición.
- Figuras: la imagen va en `figuras/` y se usa
  `\includegraphics[width=0.6\textwidth]{nombre.png}`.
- Apartados sin número que sí salen en el índice (como Conclusiones):
  `\capitulo{Título}`.

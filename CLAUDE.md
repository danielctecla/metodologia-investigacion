# CLAUDE.md

Proyecto de investigación de la materia Metodología de la Investigación
(ESCOM-IPN, equipo de 5). Tema: verificación de referencias bibliográficas
generadas por ChatGPT. Origen: un .docx convertido a LaTeX el 2026-12-03.

## Reglas

- Todo vive en un solo `main.tex` (preámbulo, portada, capítulos, referencias
  y anexos). Imágenes en `figuras/`. **No** separar en varios archivos ni
  meter biber/`.bib`: el usuario lo quiere simple de compilar.
- Compilar: `pdflatex main.tex` dos veces (índice y citas). Funciona igual en
  Overleaf.
- Referencias en `thebibliography`, estilo IEEE, numeradas por orden de
  `\bibitem`. Una referencia nueva va en la posición de su **primera cita** en
  el texto. Varias citas juntas: `\cite{a,b}` (el paquete `cite` las ordena y
  comprime).
- Capítulos numerados en romanos ("Capítulo I."), secciones 1.1, 1.1.1.
  Figuras y tablas con numeración corrida (Figura 1, Tabla 1).
- Partes sin número que salen en el índice: `\capitulo{Título}`.
- `parskip` activo: párrafos separados por línea en blanco, sin `\\`.

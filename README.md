# GA-EXP-02 - FORM: Coevaluación de exposiciones

Aplicaciones Distribuidas (ISR-701), UTEQ, 7.º nivel paralelo B.
Evaluador: Erwin Daniel Bueno Troya.

Aquí están las fichas de coevaluación de los equipos que observé en las exposiciones del primer corte. No incluyo a mi propio equipo porque no se coevalúa.

## Sesiones

| Sesión | Fecha | Equipo | Tema |
|---|---|---|---|
| 1 | 26/11/2026 | BMRZ | Servicios y microservicios |
| 1 | 26/11/2026 | PQZ | RPC, gRPC y RMI |
| 2 | 03/12/2026 | ACMM | Cloud computing |
| 2 | 03/12/2026 | SLZ | Computación paralela |

## Estructura

```
GA-EXP-02- FORM/
├── README.md
├── informe.tex / informe.pdf
├── BMRZ/
│   ├── Benites_Perez_Dariem.tex / .pdf
│   ├── Mendoza_Bermello_Angello.tex / .pdf
│   ├── Rivas_Piloso_Dayver.tex / .pdf
│   └── hojas_campo/
├── PQZ/
│   ├── Pozo_Castillo_Steven.tex / .pdf
│   ├── Quintero_Rico_Luis.tex / .pdf
│   ├── Zambrano_Trivino_Leonel.tex / .pdf
│   ├── Loor_Suarez_Jordan.tex / .pdf
│   └── hojas_campo/
├── ACMM/
│   ├── Apunte.tex / .pdf
│   ├── Cedeno.tex / .pdf
│   ├── Mendoza.tex / .pdf
│   ├── Munoz.tex / .pdf
│   └── hojas_campo/
└── SLZ/
    ├── Loor_Stefanny.tex / .pdf
    ├── Sanchez.tex / .pdf
    ├── Zambrano.tex / .pdf
    └── hojas_campo/
```

`informe.tex` es el informe completo: una sección por equipo observado y, dentro de cada una, la ficha de cada integrante. Su PDF compilado es `informe.pdf`.

Cada carpeta lleva las iniciales del equipo evaluado. Hay una ficha por integrante, en `.tex` y ya compilada en `.pdf`. En `hojas_campo/` está la foto de la hoja de campo y su transcripción en `.txt`.

Cada ficha tiene las seis dimensiones (D1 a D6) con su nivel de 0 a 4, la evidencia observada, la nota sugerida con su cálculo, una fortaleza, una mejora y la declaración de uso de IA.

## Compilación

Se necesita una distribución de LaTeX (TeX Live o MiKTeX) con el paquete de idioma español de babel. El informe completo se compila dos veces con pdflatex desde la raíz (la segunda pasada genera el índice):

```bash
pdflatex informe.tex
pdflatex informe.tex
```

Cada ficha individual se compila igual, desde la carpeta de su equipo:

```bash
cd BMRZ
pdflatex Benites_Perez_Dariem.tex
pdflatex Benites_Perez_Dariem.tex
```

En Linux, si falta el idioma español: `sudo apt install texlive-lang-spanish`. MiKTeX lo descarga solo la primera vez.

Para compilar todas las fichas de una vez en Linux o Git Bash:

```bash
for f in */*.tex; do (cd "$(dirname "$f")" && pdflatex -interaction=nonstopmode "$(basename "$f")" && pdflatex -interaction=nonstopmode "$(basename "$f")"); done
```

Los archivos auxiliares (`.aux`, `.log`) no se suben al repositorio.

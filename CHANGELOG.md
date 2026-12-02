# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **memoria**: bishop gdb-script para ver la memoria en vivo desde un depurador (Ola 42) (`183b815`)
- **layout**: --abi y brett fijado en el commit publicado (Ola 28) (`3d4fdba`)
- **layout**: bishop layout dibuja un struct byte por byte con el relleno resaltado (Ola 18, QoL #58) (`7402bfd`)
- **diagramas**: forma de árboles y listas en Typst y Mermaid (--tda, Ola 10) (`eda98c0`)
- **trace**: --hasta-falla abre la traza HTML en el paso de la falla (Ola 10) (`5e6511a`)
- **diagramas**: formato Typst para los exámenes (QoL #57) (`3662dd8`)
- **memoria**: snapshot con la API Python de gdb, con listas dobles y circulares y matrices de punteros (QoL #58, #49) (`18027ca`)
- **diagram**: diagramas de memoria en Mermaid o ASCII desde un fuente o una traza JSON (`8c8d07d`)
- **trace**: ejecución paso a paso visual en HTML con la API Python de gdb (revisión 05 §3) (`8f45ad7`)

### Cambiado

- **memoria**: leer el heap de /proc/<pid>/maps en lugar de la salida de gdb (`c3aae00`)
- **tracer**: dejar la API Python de gdb como único motor de memoria (ola R3) (`ec44906`)
- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`d0f5dba`)

### Corregido

- **diagrama**: no generar diagramas ni informes con un dibujo del fuente (`e020287`)
- **memoria**: una ruta de Windows sin comillas conserva las barras (`029ab19`)
- **memoria**: ayuda de los comandos de gdb en ASCII para cargar con LC_ALL=C (`43a11e6`)
- **test**: tolerar ausencia de flush y wrap de línea en Windows (`32bbe22`)
- **traza**: lo apuntado por un char * sin el símbolo más cercano (N-ECO-10) (`15ac0ac`)
- **windows**: heap encuentra los bloques de malloc sin /proc (N-ECO-10) (`158f7ba`)
- **traza**: el primer paso no es la llave de main con stack protector y sin \r en Windows (`f8993dd`)
- **windows**: la traza paso a paso y el heap en el runner de Windows (N-ECO-10) (`80f818f`)
- **heap**: reconocer los bloques del heap sin /proc, como en Windows (N-ECO-10) (`9bb5012`)
- **plugin**: informar a ripley la versión real de bishop (`2593eaa`)

### Documentación

- **readme**: actualizar información de contacto (`280f045`)
- **readme**: regenerar la referencia de comandos (`b3b29a2`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`272fe02`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`81e7ce3`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`ff6132b`)

### Mantenimiento

- **deps**: actualizar pines de dependencias con yutani en INGCOM-UNRN (`55c4d1e`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`a1cc0d0`)
- **deps**: apuntar yutani a INGCOM-UNRN (`d003119`)
- **memoria**: crear las carpetas y nombrar el .exe en las pruebas de rutas (`f34ab0e`)
- **windows**: tope de 20 minutos para el job de Windows (`3a26ba9`)
- **workflows**: actualizar setup-uv a v7 para soporte nativo de Node 24 (`09a0f93`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`e5f6f4e`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`d16d4cd`)
- **imports**: quitar los imports sin usar y exigirlo en el CI (ruff F401, N-ECO-08) (`8b1d66e`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`bde1ee0`)
- **deps**: subir yutani a 31f79c9 (taxonomía común de hallazgos) (`ca0eafe`)
- **windows**: el job de Windows pasa a ser bloqueante (N-ECO-10) (`ad47345`)
- **windows**: tampoco la salida del último paso, que en Windows llega al terminar (N-ECO-10) (`b44cbf0`)
- **windows**: la salida por paso de la traza solo se verifica donde hay stdbuf (N-ECO-10) (`849a21c`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`1f890fa`)
- probar en Windows con MSYS2 UCRT64, por ahora como informativo (N-ECO-10) (`16f26e5`)
- **deps**: declarar daedalus como extras en lugar de importarlos de carpetas hermanas (N-ECO-01) (`0d584e9`)

## [Sin publicar]

### Agregado

- `bishop gdb-script` y el módulo `gdb_memoria.py`, que un depurador carga en su sesión de gdb:
  - `bishop-seguir` numera cada reserva del programa con su línea, sin detenerlo.
  - `bishop-memoria` escribe la memoria de la parada actual: marcos, bloques con sus campos, fugas sin referencias y lo que pasó con el heap desde la foto anterior.
  - jonesy lo dibuja en cada paso (Ola 42).
- `bishop layout --abi`: el layout con los tamaños de los tipos de otra plataforma (`x86_64-windows` para MSYS2, `i386`…), con la misma tabla de brett que usa kane (Ola 28).

### Cambiado

- `snapshot`, `heap` y `diagram` usan el mismo módulo:
  - Las reservas se siguen con breakpoints que no detienen el programa.
  - Sólo cuentan las del código del programa (más `strdup`).
  - Un bloque vivo sin referencias aparece como fuga.
- brett fijado en `044dfa4` (publicado, con `ABIS`).

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`c527b8b`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`cb2353a`)
- incorporar manual de uso integral y referencia tecnica (bishop) (`c9133e6`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`b129106`)
- **deps**: mover las dependencias de desarrollo a dependency-groups (N-ECO-07) (`3f63048`)

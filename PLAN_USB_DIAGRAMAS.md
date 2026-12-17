# Plan: asistente portable (USB) para diagramas de clases UML y entidad-relación

> Pega este documento completo como primer mensaje en una sesión de Claude Code **en tu computadora**
> (Claude Desktop → Code, en una carpeta nueva, por ejemplo `C:\PROYECTOS\diagramas-usb`).
> Así todo se crea y queda en tu PC.

---

## 1. Objetivo

Una carpeta que se copia a un USB y funciona en cualquier PC con Windows 10/11 (Core i3/i5, 8 GB de RAM),
**sin instalar nada, sin permisos de administrador y sin internet**. Hace dos cosas:

1. **Consultas de teoría (sin IA):** pego una pregunta sobre UML, diagramas de clases o entidad-relación
   y el programa busca en un banco de preguntas y respuestas guardado la más parecida, aunque esté redactada
   distinto ("¿qué es UML?" ≈ "explique con sus palabras qué significa la sigla UML"). Me muestra las 3 mejores coincidencias.
2. **Generar diagramas (con IA local pequeña):** pego el enunciado completo de un problema ("un restaurante necesita…")
   y me devuelve un **borrador** de diagrama de clases o de diagrama entidad-relación: clases o entidades, atributos, métodos,
   relaciones y cardinalidades. Lo veo dibujado, lo corrijo y lo exporto.

Restricciones:
- Todo corre desde el USB. Nada se escribe fuera de la carpeta del USB (ni en el registro ni en AppData).
- Sin Java, sin Python, sin Node instalados en la PC destino.
- Tamaño total entre 2 y 5 GB (cabe en un USB de 8 GB).
- Interfaz en español.

## 2. Arquitectura

```
USB:\DiagramasUML\
├── INICIAR.bat              ← doble clic: arranca el servidor local y abre el navegador
├── DETENER.bat              ← cierra el servidor
├── descargar_modelo.bat     ← se ejecuta UNA vez con internet (en mi PC) para bajar el modelo
├── LEEME.txt
├── bin\                     ← llama.cpp para Windows (llama-server.exe + DLLs), build CPU x64
├── models\                  ← archivo .gguf del modelo (1.5–5 GB)
└── web\                     ← interfaz (HTML/JS/CSS 100% local, sin CDN)
    ├── index.html
    ├── app.js
    ├── estilos.css
    ├── lib\mermaid.min.js   ← dibuja classDiagram y erDiagram sin internet
    ├── lib\fuse.min.js      ← búsqueda difusa (o implementación propia TF-IDF)
    ├── conocimiento\qa.json ← banco de preguntas/respuestas
    └── prompts\             ← instrucciones y ejemplos para el modelo
```

**Cómo funciona:**
- `llama-server.exe` (de llama.cpp) carga el modelo y además sirve la carpeta `web\` con la opción `--path`.
  Escucha solo en `127.0.0.1`, así no salta el firewall de Windows.
- El navegador que ya tiene la PC (Edge/Chrome) abre `http://127.0.0.1:8080`.
- La búsqueda de teoría corre en JavaScript dentro de la página (no usa el modelo, responde al instante).
- La generación de diagramas llama a `/v1/chat/completions` del servidor local.

## 3. Componentes y decisiones

### 3.1 Motor: llama.cpp
- Descargar la última release oficial de GitHub `ggml-org/llama.cpp`, el ZIP **`llama-*-bin-win-cpu-x64.zip`**.
- Comprobar en una PC "limpia" si hace falta el runtime de Visual C++. Si falta, copiar `vcruntime140.dll`,
  `vcruntime140_1.dll` y `msvcp140.dll` junto a `llama-server.exe` (despliegue local permitido por Microsoft); así no hay que instalar nada.
- Parámetros de arranque: `-m models\<modelo>.gguf --path web --host 127.0.0.1 --port 8080 -c 4096 -t <núcleos físicos>`.

### 3.2 Modelo
- Elegir el **mejor modelo instruct pequeño con buen español disponible al momento**, en formato GGUF y cuantizado Q4_K_M.
  Referencia: familia Qwen (2.5 o más reciente) de 3–4B parámetros, unos 2–2.5 GB. Es rápido en un i3/i5 solo con CPU.
- Opcional, para PCs i5/i7 con 16 GB: una variante de 7–8B (unos 4.5 GB), más precisa pero más lenta. La interfaz deja elegir si hay más de un `.gguf` en `models\`.
- `descargar_modelo.bat` usa `curl.exe`, que viene con Windows 10/11, para bajar el `.gguf` desde Hugging Face a `models\` y verifica el tamaño o el SHA256.

### 3.3 Generación fiable con un modelo pequeño
Los modelos pequeños fallan si se les pide el diagrama "a mano alzada". Para que sea confiable:
1. **Salida estructurada:** pedir al modelo **JSON** con un esquema fijo, usando el parámetro `json_schema` / `response_format`
   de llama-server, que fuerza una gramática y por lo tanto JSON siempre válido. Esquema de ejemplo:
   ```json
   {
     "tipo": "clases | er",
     "elementos": [{"nombre": "", "atributos": [{"nombre": "", "tipo": "", "pk": false, "fk": null}], "metodos": [""]}],
     "relaciones": [{"origen": "", "destino": "", "tipo": "asociacion|agregacion|composicion|herencia|dependencia|uno_a_muchos|muchos_a_muchos|uno_a_uno",
                     "card_origen": "1", "card_destino": "0..*", "etiqueta": ""}],
     "supuestos": [""]
   }
   ```
2. **JavaScript convierte el JSON a Mermaid** (`classDiagram` o `erDiagram`) de forma determinista. El modelo nunca escribe la sintaxis Mermaid.
3. **Validador de reglas en JS** (sin IA) que revisa el resultado y avisa:
   - clases o entidades sin atributos, nombres repetidos, relaciones hacia elementos que no existen;
   - en ER: cada entidad con PK; N:M resuelta con entidad intermedia (o se ofrece botón "resolver N:M"); FK del lado "muchos";
   - herencia sin ciclos; composición con multiplicidad 1 del lado del todo.
4. **Proceso en dos pasos** (más preciso para modelos pequeños):
   a) Análisis: extraer sustantivos candidatos → clases o entidades y atributos; verbos → relaciones; cuantificadores ("cada", "varios", "al menos uno") → cardinalidades.
   b) Construcción: con esa lista, armar el JSON final.
5. **Prompt de sistema con las reglas** (en `web\prompts\reglas_clases.md` y `reglas_er.md`), más 3–4 **ejemplos resueltos** (restaurante, colegio, biblioteca, clínica) como few-shot.
6. Temperatura baja (0.2) y límite de tokens razonable.

### 3.4 Banco de conocimiento (búsqueda sin IA)
- `qa.json` con **al menos 150 pares** pregunta/respuesta en español, con campos `pregunta`, `variantes[]`, `respuesta`, `tema`, `etiquetas[]`.
- Temas: qué es UML, tipos de diagramas UML, clase/objeto, atributos y visibilidad (+ - # ~), métodos, asociación, agregación vs composición,
  herencia/generalización, dependencia, realización/interfaces, clases abstractas, multiplicidad, clase de asociación, navegabilidad;
  modelo ER (Chen y pata de gallo), entidad fuerte/débil, atributos (simple, compuesto, multivaluado, derivado), claves (PK, FK, candidata, compuesta),
  cardinalidad y participación, relaciones N:M y tabla intermedia, paso de ER a modelo relacional, normalización (1FN, 2FN, 3FN, FNBC), diferencias entre diagrama de clases y ER.
- Búsqueda: normalizar texto (minúsculas, sin tildes, sin palabras vacías en español), stemming simple, puntuación TF-IDF + coincidencia difusa (Fuse.js) sobre `pregunta` + `variantes`.
  Mostrar las 3 mejores con su porcentaje de similitud.
- Botón opcional "Explicar con IA" cuando ninguna coincidencia supera el umbral.

### 3.5 Interfaz (`web\`)
- Dos pestañas: **Preguntas de teoría** | **Generar diagrama**.
- Generar: área de texto para el enunciado, selector "Diagrama de clases / Entidad-relación", botón Generar, indicador de progreso con streaming.
- Resultado: diagrama dibujado (Mermaid), panel de avisos del validador, lista de supuestos del modelo, editor del código Mermaid (al editarlo, el dibujo se actualiza en vivo).
- Exportar: **copiar código Mermaid**, **copiar como PlantUML** (conversión en JS), **descargar SVG** y **PNG**.
- Historial guardado en `localStorage`; además un botón "Guardar en USB" que descarga un archivo `.json` o `.md`.
- Todo funciona sin conexión: ninguna fuente, script o CSS desde internet.

### 3.6 Lanzadores
- `INICIAR.bat`: se ubica en su propia carpeta (`cd /d "%~dp0"`), verifica que exista el modelo, busca un puerto libre (8080–8090),
  detecta núcleos (`%NUMBER_OF_PROCESSORS%`), arranca `bin\llama-server.exe` minimizado, espera a que responda `/health` y abre el navegador.
- `DETENER.bat`: cierra solo ese `llama-server.exe`, por PID guardado en un archivo temporal dentro del USB.
- Mensajes claros en español si algo falla (no hay modelo, puerto ocupado, la ejecución está bloqueada).

## 4. Limitaciones a tener en cuenta
- Si una PC tiene políticas que **bloquean ejecutar programas desde USB** (AppLocker, políticas de grupo), no funcionará ahí. No se intenta saltar esas políticas.
- Algunos antivirus pueden revisar el `.exe` la primera vez; los binarios oficiales de llama.cpp son legítimos.
- El diagrama generado es un **borrador**: un modelo pequeño acierta en lo principal pero hay que revisar cardinalidades y casos ambiguos.
- La primera carga del modelo desde un USB 2.0 puede tardar entre 20 y 60 s. Con USB 3.0 es mucho más rápido.

## 5. Etapas de construcción (para la sesión de Claude Code)
1. Crear la estructura de carpetas, `LEEME.txt` y `.gitignore` (excluir `models\*.gguf` y `bin\`).
2. Script `preparar_usb.ps1` (se corre una vez en mi PC con internet): descarga llama.cpp (CPU x64), mermaid.min.js, fuse.min.js y el modelo, y los deja en su lugar.
3. `INICIAR.bat` / `DETENER.bat`; probar que el servidor sirve `web\` y responde.
4. Interfaz base con las dos pestañas y el render de Mermaid offline.
5. Banco `qa.json` (150+ entradas) y búsqueda TF-IDF/difusa; probar con 20 preguntas parafraseadas.
6. Prompts de reglas y ejemplos; llamada con `json_schema`; conversor JSON → Mermaid (clases y ER).
7. Validador de reglas y panel de avisos; botón "resolver N:M".
8. Exportaciones (Mermaid, PlantUML, SVG, PNG) e historial.
9. Pruebas con 5 enunciados reales (restaurante, colegio, biblioteca, clínica, tienda) en modo clases y ER; medir tiempos en CPU.
10. Prueba final: copiar la carpeta a un USB, **desconectar internet**, ejecutarla en otra PC sin permisos de administrador.

## 6. Criterios de terminado
- Doble clic en `INICIAR.bat` → en menos de 60 s está la interfaz abierta, sin internet y sin instalar nada.
- Una pregunta de teoría parafraseada devuelve la respuesta correcta entre las 3 primeras.
- Un enunciado de unas 10 líneas produce un diagrama válido en menos de 2 minutos en un Core i5, sin errores del validador o con avisos claros.
- Se puede exportar el diagrama como imagen y como código.
- La carpeta completa pesa menos de 5 GB.

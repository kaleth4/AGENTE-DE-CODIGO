<div align="center">

```
 ██████╗██╗   ██╗███████╗████████╗ ██████╗ ███╗   ███╗    ███████╗████████╗██╗   ██╗██╗     ███████╗
██╔════╝██║   ██║██╔════╝╚══██╔══╝██╔═══██╗████╗ ████║    ██╔════╝╚══██╔══╝╚██╗ ██╔╝██║     ██╔════╝
██║     ██║   ██║███████╗   ██║   ██║   ██║██╔████╔██║    ███████╗   ██║    ╚████╔╝ ██║     █████╗  
██║     ██║   ██║╚════██║   ██║   ██║   ██║██║╚██╔╝██║    ╚════██║   ██║     ╚██╔╝  ██║     ██╔══╝  
╚██████╗╚██████╔╝███████║   ██║   ╚██████╔╝██║ ╚═╝ ██║    ███████║   ██║      ██║   ███████╗███████╗
 ╚═════╝ ╚═════╝ ╚══════╝   ╚═╝    ╚═════╝ ╚═╝     ╚═╝    ╚══════╝   ╚═╝      ╚═╝   ╚══════╝╚══════╝

     ██╗ █████╗     ████████╗██╗   ██╗    ███████╗███████╗████████╗██╗██╗      ██████╗
     ██║██╔══██╗    ╚══██╔══╝██║   ██║    ██╔════╝██╔════╝╚══██╔══╝██║██║     ██╔═══██╗
     ██║███████║       ██║   ██║   ██║    █████╗  ███████╗   ██║   ██║██║     ██║   ██║
██   ██║██╔══██║       ██║   ██║   ██║    ██╔══╝  ╚════██║   ██║   ██║██║     ██║   ██║
╚█████╔╝██║  ██║       ██║   ╚██████╔╝    ███████╗███████║   ██║   ██║███████╗╚██████╔╝
 ╚════╝ ╚═╝  ╚═╝       ╚═╝    ╚═════╝     ╚══════╝╚══════╝   ╚═╝   ╚═╝╚══════╝ ╚═════╝
```

# Guía Definitiva: Entrenar una IA con tus Scripts

**Cómo hacer que una IA escriba código exactamente como tú — sin entrenamiento desde cero**

[![AI](https://img.shields.io/badge/Modelo-Gemini%20%7C%20Claude%20%7C%20GPT-cc785c?style=flat-square)]()
[![Python](https://img.shields.io/badge/Python-3.8+-3776ab?style=flat-square&logo=python)]()
[![Method](https://img.shields.io/badge/Método-Fine--Tuning%20%7C%20Few--Shot%20%7C%20RAG-4a4a4a?style=flat-square)]()
[![Level](https://img.shields.io/badge/Nivel-Principiante%20→%20Avanzado-2e7d32?style=flat-square)]()

> Fusión de conocimiento: guía completa para personalizar y "entrenar" una IA con tu estilo propio de escritura de scripts — desde el método más sencillo hasta el ajuste fino real.

</div>

---

## Índice

- [El problema que resuelve esta guía](#-el-problema-que-resuelve)
- [Los 3 métodos ordenados por complejidad](#-los-3-métodos)
- [Método 1: Gems / Agentes personalizados (sin código)](#-método-1-gems--agentes-personalizados)
- [Método 2: Contexto dinámico con Python (código)](#-método-2-contexto-dinámico-con-python)
- [Método 3: Fine-Tuning real (avanzado)](#-método-3-fine-tuning-real)
- [Cómo preparar tus scripts correctamente](#-cómo-preparar-tus-scripts)
- [Flujo de trabajo recomendado](#-flujo-de-trabajo-recomendado)
- [Herramientas compatibles](#-herramientas-compatibles)

---

## 🎯 El Problema que Resuelve

Cuando le pides a una IA que escriba un script, el resultado suena genérico. No usa tus convenciones, no tiene tu estructura, no escribe los comentarios como tú. Esta guía resuelve eso: **hacer que la IA escriba código como si fueras tú**.

```
Sin personalización:                  Con personalización:
─────────────────────                 ─────────────────────
def get_data(url):                    # -- fetch :: str -> dict
    """Get data from URL"""           def fetch(url: str) -> dict:
    response = requests.get(url)          r = requests.get(url, timeout=10)
    data = response.json()                if not r.ok: raise RuntimeError(r.status_code)
    return data                           return r.json()
                                      # --
```

---

## 📊 Los 3 Métodos

```
Complejidad →
Baja                                                          Alta
 │                                                              │
 ▼                                                              ▼
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────────┐
│  MÉTODO 1       │     │  MÉTODO 2        │     │  MÉTODO 3           │
│  Gems / Agentes │     │  Contexto        │     │  Fine-Tuning        │
│                 │     │  Dinámico        │     │  (Ajuste fino)      │
│  ✓ Sin código   │     │  ✓ Con Python    │     │  ✓ Entrenamiento    │
│  ✓ 10 minutos   │     │  ✓ API + scripts │     │    real             │
│  △ Menos preciso│     │  △ Requiere API  │     │  △ Técnico          │
│  △ Solo Gemini  │     │  △ Paga por uso  │     │  △ Datos necesarios │
└─────────────────┘     └──────────────────┘     └─────────────────────┘
```

---

## 🟢 Método 1: Gems / Agentes Personalizados

**El más accesible. Sin escribir una sola línea de código.**

Este método funciona creando un asistente personalizado que tiene tus scripts como contexto permanente y recibe instrucciones específicas sobre tu estilo.

### En Gemini (Google AI)

```
1. Ir a gemini.google.com
2. Menú lateral → "Explorar Gems" → "Nueva Gem"
3. Completar:
   ┌──────────────────────────────────────────────────────────┐
   │ Nombre: Mi Asistente de Scripts                          │
   │                                                          │
   │ Instrucciones:                                           │
   │ "Eres un asistente de programación que replica          │
   │  exactamente mi estilo de escritura. Mis reglas:        │
   │  - Uso snake_case siempre                               │
   │  - Mis funciones tienen comentarios tipo # -- nombre :: │
   │  - Prefiero una línea sobre múltiples líneas verbosas   │
   │  - Uso type hints en Python                             │
   │  - Mis scripts empiezan siempre con un bloque de config │
   │  Analiza los archivos adjuntos y escribe exactamente    │
   │  como yo."                                              │
   │                                                          │
   │ Archivos (máx. 10): [adjuntar tus mejores scripts]     │
   └──────────────────────────────────────────────────────────┘
4. Guardar → Usar en cualquier conversación
```

### En Claude (Anthropic)

```
1. claude.ai → Ajustes → "Preferencias de usuario"
2. En el campo de instrucciones:

"Cuando me ayudes con código, analiza los ejemplos que te comparta 
y replica mi estilo exacto. Identifica: convenciones de nombrado, 
estructura de funciones, estilo de comentarios, preferencias de 
indentación y patrones recurrentes."

3. Al iniciar una conversación de código:
   "Aquí están 3 de mis scripts. Analiza mi estilo:
   [PEGAR SCRIPTS]
   Ahora escribe [nueva tarea] con exactamente ese estilo."
```

### Técnica de 3 pasos (cualquier IA)

```
Paso 1 — ANÁLISIS
  "Analiza estos 3 scripts míos. Identifica mi:
   tono, estructura, convenciones, vocabulario técnico y 
   patrones recurrentes."
  [PEGAR SCRIPTS]

Paso 2 — GUÍA DE ESTILO
  "Crea una guía de estilo detallada basada en lo que acabas de leer."
  → La IA genera un documento de referencia de TU estilo.

Paso 3 — GENERACIÓN
  "Escribe un nuevo script sobre [tema] siguiendo 
   exactamente esa guía de estilo."
```

---

## 🟡 Método 2: Contexto Dinámico con Python

**Con código. Más flexible, funciona con cualquier modelo vía API.**

Este método carga tus scripts localmente y los incluye en cada prompt como "ejemplos" para que el modelo los imite.

### Instalación

```bash
pip install google-generativeai tabulate
```

### Script completo

```python
#!/usr/bin/env python3
"""
Script Style Learner
Aprende tu estilo de scripting y genera código como tú lo escribirías.

Uso:
    python style_learner.py                    # Modo interactivo
    python style_learner.py --tema "parser de logs"   # Directo
"""

import os
import sys
import glob
import argparse
from pathlib import Path

import google.generativeai as genai


# ── Configuración ─────────────────────────────────────────────────────────────
API_KEY         = os.environ.get("GEMINI_API_KEY", "TU_API_KEY_AQUI")
CARPETA_SCRIPTS = "./mis_scripts"        # Donde guardas tus scripts de ejemplo
EXTENSIONES     = [".py", ".sh", ".js", ".ps1", ".rb"]
MAX_SCRIPTS     = 10                     # Cuántos cargar como contexto
MAX_CHARS_TOTAL = 15000                  # Límite para no exceder contexto


# ── Carga de scripts ──────────────────────────────────────────────────────────
def cargar_scripts(carpeta: str, extensiones: list, max_scripts: int) -> str:
    """
    Carga los scripts de ejemplo desde el directorio especificado.
    Retorna un string con todos los scripts etiquetados.
    """
    todos = []
    for ext in extensiones:
        patron = os.path.join(carpeta, f"**/*{ext}")
        archivos = glob.glob(patron, recursive=True)
        todos.extend(archivos)

    if not todos:
        raise FileNotFoundError(
            f"No se encontraron scripts en '{carpeta}' con extensiones {extensiones}"
        )

    # Ordenar por fecha de modificación (más recientes primero = más representativos)
    todos.sort(key=lambda f: os.path.getmtime(f), reverse=True)
    todos = todos[:max_scripts]

    bloques = []
    chars_total = 0

    for ruta in todos:
        try:
            contenido = Path(ruta).read_text(encoding='utf-8', errors='replace')
            if chars_total + len(contenido) > MAX_CHARS_TOTAL:
                break
            bloques.append(f"### Archivo: {os.path.basename(ruta)}\n```\n{contenido}\n```")
            chars_total += len(contenido)
        except Exception as e:
            print(f"⚠️  No se pudo leer {ruta}: {e}")

    print(f"✅ {len(bloques)} scripts cargados ({chars_total:,} caracteres)")
    return "\n\n".join(bloques)


# ── Generación de guía de estilo ─────────────────────────────────────────────
def generar_guia_estilo(model, scripts: str) -> str:
    """
    Analiza los scripts y genera una guía de estilo de tu autoría.
    Se usa internamente para mejorar la precisión de la generación.
    """
    prompt = f"""
Eres un analizador de estilo de código experto.
Analiza estos scripts y crea una guía de estilo detallada del autor:

{scripts}

La guía debe cubrir:
1. Convenciones de nombrado (variables, funciones, clases)
2. Estructura típica de los scripts (imports, config, funciones, main)
3. Estilo de comentarios y docstrings
4. Patrones y construcciones favoritas
5. Librerías o módulos preferidos
6. Manejo de errores típico
7. Longitud de líneas y estilo de indentación

Devuelve SOLO la guía en formato markdown, sin introducción.
"""
    response = model.generate_content(prompt)
    return response.text


# ── Generación de script ──────────────────────────────────────────────────────
def generar_script(model, scripts: str, tema: str, guia: str = "") -> str:
    """
    Genera un script nuevo imitando el estilo detectado.
    """
    contexto_guia = f"\n\nGuía de estilo del autor:\n{guia}" if guia else ""

    prompt = f"""
Eres un asistente de programación. Tu única tarea es escribir código
EXACTAMENTE con el mismo estilo que el autor de los siguientes scripts.

Ejemplos del autor:
{scripts}
{contexto_guia}

TAREA: Escribe un script completo sobre el siguiente tema:
"{tema}"

Reglas estrictas:
- Sigue EXACTAMENTE el mismo estilo del autor (naming, estructura, comentarios)
- No expliques el código, solo escríbelo
- Si el autor usa type hints, úsalos. Si no, no los uses.
- Replica su forma de manejar errores
- Usa las mismas librerías que el autor prefiere si aplica
- El script debe estar listo para usar, no como esqueleto

Escribe únicamente el código:
"""
    response = model.generate_content(prompt)
    return response.text


# ── Modo interactivo ──────────────────────────────────────────────────────────
def modo_interactivo(model, scripts: str, guia: str):
    """Loop interactivo para pedir scripts continuamente."""
    print("\n" + "═"*55)
    print("  Modo interactivo — escribe 'salir' para terminar")
    print("═"*55)

    historial = []

    while True:
        tema = input("\n¿Qué script necesitas? → ").strip()
        if tema.lower() in ('salir', 'exit', 'quit', 'q'):
            break
        if not tema:
            continue

        print("\n⏳ Generando script...\n")
        resultado = generar_script(model, scripts, tema, guia)

        print("─"*55)
        print(resultado)
        print("─"*55)

        # Guardar en archivo opcional
        guardar = input("\n¿Guardar este script? (nombre_archivo / Enter para omitir): ").strip()
        if guardar:
            nombre = guardar if '.' in guardar else guardar + '.py'
            Path(nombre).write_text(resultado, encoding='utf-8')
            print(f"✅ Guardado como: {nombre}")

        historial.append({'tema': tema, 'script': resultado})


# ── Punto de entrada ──────────────────────────────────────────────────────────
def main():
    parser = argparse.ArgumentParser(description="Style Learner — IA que escribe como tú")
    parser.add_argument('--tema',    '-t', type=str, help='Tema del script a generar')
    parser.add_argument('--carpeta', '-c', type=str, default=CARPETA_SCRIPTS)
    parser.add_argument('--analizar','-a', action='store_true', help='Mostrar guía de estilo detectada')
    args = parser.parse_args()

    # Configurar API
    genai.configure(api_key=API_KEY)
    model = genai.GenerativeModel('gemini-1.5-flash')

    # Cargar scripts
    print(f"\n📂 Cargando scripts desde: {args.carpeta}")
    scripts = cargar_scripts(args.carpeta, EXTENSIONES, MAX_SCRIPTS)

    # Generar guía de estilo
    print("🔍 Analizando tu estilo de escritura...")
    guia = generar_guia_estilo(model, scripts)

    if args.analizar:
        print("\n📋 GUÍA DE ESTILO DETECTADA:")
        print("─"*55)
        print(guia)
        print("─"*55)

    # Generar o modo interactivo
    if args.tema:
        print(f"\n⏳ Generando script sobre: '{args.tema}'...\n")
        resultado = generar_script(model, scripts, args.tema, guia)
        print(resultado)
    else:
        modo_interactivo(model, scripts, guia)


if __name__ == "__main__":
    main()
```

### Uso

```bash
# Configurar API key
export GEMINI_API_KEY="tu_api_key_aqui"

# Modo directo
python style_learner.py --tema "script para monitorear logs de apache"

# Ver estilo detectado primero
python style_learner.py --analizar

# Modo interactivo (pedir múltiples scripts)
python style_learner.py

# Especificar otra carpeta
python style_learner.py --carpeta ~/proyectos/scripts --tema "parser CSV"
```

---

## 🔴 Método 3: Fine-Tuning Real

**El más preciso. El modelo aprende tu estilo de forma nativa, sin enviar ejemplos en cada prompt.**

### ¿Cuándo usar esto?

- Tienes 50+ scripts de ejemplo
- Necesitas consistencia extrema
- El costo de la API acumulada supera el costo del tuning
- Quieres un modelo que "sea" tú sin instrucciones adicionales

### Preparación del dataset

```python
# Formato JSONL requerido para fine-tuning en Gemini/OpenAI
# Cada línea = un ejemplo de entrenamiento

import json

ejemplos = [
    {
        "input":  "Escribe un script que lea un CSV y filtre filas por fecha",
        "output": """# -- csv_filter :: str, str -> None
import csv
from datetime import datetime

def csv_filter(input_path: str, fecha_inicio: str) -> None:
    cutoff = datetime.fromisoformat(fecha_inicio)
    with open(input_path) as f:
        reader = csv.DictReader(f)
        for row in reader:
            if datetime.fromisoformat(row['fecha']) >= cutoff:
                print(row)
# --

if __name__ == "__main__":
    csv_filter("datos.csv", "2024-01-01")
"""
    },
    # ... más ejemplos
]

# Guardar en formato JSONL
with open("dataset.jsonl", "w") as f:
    for ejemplo in ejemplos:
        f.write(json.dumps({"text_input": ejemplo["input"],
                            "output": ejemplo["output"]}) + "\n")

print(f"Dataset: {len(ejemplos)} ejemplos")
```

### Fine-Tuning con Gemini

```python
import google.generativeai as genai
import time

genai.configure(api_key="TU_API_KEY")

# Cargar dataset
training_data = []
with open("dataset.jsonl") as f:
    for linea in f:
        training_data.append(json.loads(linea))

# Crear modelo ajustado
operation = genai.create_tuned_model(
    source_model="models/gemini-1.0-pro-001",   # Modelo base
    training_data=training_data,
    id="mi-estilo-scripts-v1",                  # Nombre del modelo
    epoch_count=5,                              # Épocas de entrenamiento
    batch_size=4,
    learning_rate=0.001,
)

# Esperar entrenamiento
print("Entrenando... (puede tomar varios minutos)")
for estado in operation.wait_bar():
    time.sleep(10)

modelo_tuned = operation.result()
print(f"Modelo listo: {modelo_tuned.name}")

# Usar el modelo ajustado
model = genai.GenerativeModel(model_name=modelo_tuned.name)
response = model.generate_content("Escribe un scraper de precios en mi estilo")
print(response.text)
```

---

## 📁 Cómo Preparar tus Scripts

### Estructura recomendada de carpeta

```
mis_scripts/
├── mejores/           ← Los más representativos de tu estilo (prioridad)
│   ├── scraper.py
│   ├── parser.sh
│   └── monitor.ps1
│
├── utilidades/        ← Scripts de uso cotidiano
│   ├── backup.py
│   └── cleaner.sh
│
└── proyectos/         ← Scripts más complejos
    └── automation.py
```

### Cuántos scripts necesitas

| Método | Mínimo | Óptimo | Calidad |
|---|---|---|---|
| Gems / Agente | 3 | 8-10 | Buena |
| Contexto dinámico | 5 | 10-15 | Muy buena |
| Fine-tuning | 50 | 200+ | Excelente |

### Qué hace que un script sea un buen ejemplo

```python
# ✅ BUEN EJEMPLO — muestra tu estilo claramente
# -- procesar_logs :: str, int -> list[dict]
def procesar_logs(ruta: str, max_lineas: int = 1000) -> list[dict]:
    """Lee logs y retorna errores críticos."""
    errores = []
    with open(ruta) as f:
        for i, linea in enumerate(f):
            if i >= max_lineas: break
            if "CRITICAL" in linea:
                errores.append({"linea": i+1, "msg": linea.strip()})
    return errores
# --

# ❌ MAL EJEMPLO — demasiado genérico, no muestra estilo
def read_file(file):
    with open(file) as f:
        return f.read()
```

---

## 🔄 Flujo de Trabajo Recomendado

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  1. RECOLECTAR   → Junta 10+ scripts representativos           │
│                                                                 │
│  2. ANALIZAR     → Pide a la IA que detecte tu estilo          │
│                    "Crea una guía de estilo de estos scripts"   │
│                                                                 │
│  3. VALIDAR      → Lee la guía de estilo generada              │
│                    Corrige si algo no es preciso                │
│                                                                 │
│  4. GENERAR      → Pide un script con contexto + guía          │
│                                                                 │
│  5. ITERAR       → Si el resultado no es fiel a tu estilo:     │
│                    Agrega más ejemplos → volver al paso 1      │
│                                                                 │
│  6. AFINAR       → Con 50+ ejemplos → considera fine-tuning    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Herramientas Compatibles

| Herramienta | Método 1 | Método 2 | Método 3 |
|---|---|---|---|
| **Gemini (Google)** | ✅ Gems | ✅ API | ✅ Fine-tuning |
| **Claude (Anthropic)** | ✅ Projects | ✅ API | ❌ No disponible aún |
| **ChatGPT (OpenAI)** | ✅ GPTs | ✅ API | ✅ Fine-tuning |
| **Ollama (local)** | ⚠️ Limitado | ✅ Sin costo | ⚠️ Manual |
| **LM Studio (local)** | ⚠️ Limitado | ✅ Sin costo | ⚠️ Manual |

### Obtener API Keys gratuitas

```
Gemini: aistudio.google.com  → "Get API Key" → gratuito para desarrollo
Claude: console.anthropic.com → gratuito con límites
OpenAI: platform.openai.com  → requiere crédito de pago
```

---

## 💡 Consejos para Mejores Resultados

```
✓ Da fragmentos cortos (2-3 párrafos) en lugar de pedir scripts largos completos
  → Mantiene mejor coherencia con tu "voz" técnica

✓ Incluye scripts de distintos tipos (parsing, web, CLI, automatización)
  → Expone más facetas de tu estilo

✓ Sé explícito con las cosas que NO quieres
  "Nunca uses variables de una sola letra excepto en loops cortos"
  "No uses f-strings anidados"

✓ Revisa la guía de estilo generada antes de pedir scripts
  → Es tu oportunidad de corregir interpretaciones erróneas

✓ Actualiza tus scripts de ejemplo periódicamente
  → Tu estilo evoluciona, tu dataset también debe hacerlo
```

---

<div align="center">

**Método 1 para empezar · Método 2 para automatizar · Método 3 para escalar**

`Tu estilo + IA = código que suena como tú`

</div>

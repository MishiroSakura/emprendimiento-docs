# Ejemplo: "El cerebro de tu empresa" (RAG interno)

Este ejemplo muestra cómo funciona la **oferta A** con un caso concreto: un asistente interno para un estudio contable ficticio, el *Estudio Delta*. El asistente responde las preguntas del equipo usando solo los documentos del estudio, y cita de dónde sale cada dato.

## El problema del cliente

- Los empleados nuevos les preguntan lo mismo a los socios una y otra vez.
- Los procedimientos están repartidos en carpetas de Drive, mails y planillas.
- La normativa cambia seguido y nadie sabe cuál es la versión vigente del procedimiento.
- Cada consulta repetida le cuesta horas de trabajo a la gente más cara del estudio.

## Qué hace el asistente

Un empleado escribe una pregunta en lenguaje natural y recibe una respuesta corta, con las fuentes.

**Ejemplo de uso** (contenido ficticio):

> **Pregunta:** ¿Cómo doy de alta a un cliente monotributista?
>
> **Respuesta:** Hay que pedir la constancia de inscripción, el DNI y la clave fiscal delegada al estudio [1]. El responsable de cuenta carga los datos en la ficha del cliente dentro de las 48 horas y después agenda la primera recategorización [1].
>
> *Fuentes: [1] Manual de procedimientos, sección "Alta de cliente monotributista".*

Si la respuesta no está en los documentos, el asistente lo dice y sugiere a quién consultar, en lugar de inventar:

> **Pregunta:** ¿Cuál es el sueldo inicial de un junior?
>
> **Respuesta:** No encontré esa información en los documentos internos. Consultalo con el área de RRHH.

## Cómo funciona

RAG significa *Retrieval-Augmented Generation*: antes de responder, el sistema **busca** los fragmentos relevantes en los documentos de la empresa y se los pasa al modelo de lenguaje para que responda **solo con eso**.

```text
 PREPARACIÓN (una vez, y cada vez que cambian los documentos)

 Documentos ──► 1. Lectura ──► 2. División en ──► 3. Embeddings ──► Base vectorial
 (PDF, Word,       y limpieza     fragmentos         (texto a
  Drive, etc.)                                         números)

 CONSULTA (cada pregunta)

 Pregunta ──► 4. Búsqueda de los ──► 5. Modelo de lenguaje ──► Respuesta
               fragmentos más           (instrucciones +          con fuentes
               parecidos                 fragmentos + pregunta)
```

| Paso | Qué pasa | Por qué importa |
| --- | --- | --- |
| 1. Lectura | Se extrae el texto de PDF, Word, Markdown, etc. | Los PDF escaneados necesitan OCR; si no, quedan vacíos |
| 2. Fragmentos | Se corta el texto en partes de ~1.000 caracteres, con algo de solapamiento | Fragmentos chicos dan búsquedas más precisas |
| 3. Embeddings | Cada fragmento se convierte en un vector que representa su significado | Permite encontrar textos parecidos aunque usen otras palabras |
| 4. Búsqueda | Se buscan los 5 fragmentos más cercanos a la pregunta | Es el "retrieval": define qué información ve el modelo |
| 5. Generación | El modelo responde usando solo esos fragmentos y los cita | Evita respuestas inventadas y deja todo verificable |

## Stack sugerido

| Componente | MVP (para la demo) | Versión para producción |
| --- | --- | --- |
| Lectura de documentos | `pypdf`, `python-docx` | Lo anterior + OCR para escaneados |
| Embeddings | Modelo multilingüe open source (`sentence-transformers`) | Embeddings por API, o el mismo modelo en un servidor propio |
| Base vectorial | Chroma, local | PostgreSQL con `pgvector`, o Qdrant |
| Modelo de lenguaje | Claude por API | Claude por API, con registro de uso y costos |
| Interfaz | Terminal o Streamlit | Web interna con login, o integración con Slack, Teams o WhatsApp |
| Hosting | La computadora del desarrollador | Servidor del cliente o nube, según dónde deban quedar los datos |

## Código mínimo

Un prototipo funcional en Python, con tres archivos. Sirve para armar una demo con documentos reales del cliente.

### Estructura

```text
rag-interno/
├── documentos/        # PDF, .docx, .txt y .md del cliente
├── comun.py           # configuración compartida
├── ingesta.py         # lee, fragmenta y guarda en la base vectorial
├── preguntar.py       # busca y responde
└── requirements.txt
```

### requirements.txt

```text
chromadb
sentence-transformers
anthropic
pypdf
python-docx
```

### comun.py

```python
"""Configuración compartida entre la ingesta y las preguntas."""
import chromadb
from chromadb.utils import embedding_functions

CARPETA_DOCS = "documentos"      # donde van los PDF, Word, .txt y .md
CARPETA_BASE = "base_vectorial"  # donde Chroma guarda el índice
COLECCION = "conocimiento_interno"

# Modelo de embeddings multilingüe (funciona bien en español).
# Se descarga solo la primera vez.
embeddings = embedding_functions.SentenceTransformerEmbeddingFunction(
    model_name="paraphrase-multilingual-MiniLM-L12-v2"
)


def abrir_coleccion():
    cliente = chromadb.PersistentClient(path=CARPETA_BASE)
    return cliente.get_or_create_collection(
        name=COLECCION, embedding_function=embeddings
    )
```

### ingesta.py

```python
"""Lee los documentos, los divide en fragmentos y los guarda en la base vectorial.

Uso: python ingesta.py
"""
from pathlib import Path

from docx import Document
from pypdf import PdfReader

from comun import CARPETA_DOCS, abrir_coleccion

TAMANO = 1000      # caracteres por fragmento
SOLAPAMIENTO = 200 # caracteres que se repiten entre fragmentos


def leer(archivo: Path) -> str:
    ext = archivo.suffix.lower()
    if ext == ".pdf":
        return "\n".join(p.extract_text() or "" for p in PdfReader(archivo).pages)
    if ext == ".docx":
        return "\n".join(p.text for p in Document(archivo).paragraphs)
    if ext in (".txt", ".md"):
        return archivo.read_text(encoding="utf-8")
    return ""


def fragmentar(texto: str) -> list[str]:
    texto = " ".join(texto.split())  # limpia espacios y saltos de línea
    fragmentos, inicio = [], 0
    while inicio < len(texto):
        fin = min(inicio + TAMANO, len(texto))
        if fin < len(texto):  # cortar en el último punto, para no partir oraciones
            punto = texto.rfind(". ", inicio, fin)
            if punto > inicio + TAMANO // 2:
                fin = punto + 1
        fragmentos.append(texto[inicio:fin].strip())
        if fin >= len(texto):
            break
        inicio = fin - SOLAPAMIENTO
    return fragmentos


def main():
    coleccion = abrir_coleccion()
    total = 0
    for archivo in sorted(Path(CARPETA_DOCS).rglob("*")):
        if not archivo.is_file():
            continue
        fragmentos = fragmentar(leer(archivo))
        if not fragmentos:
            print(f"Salteado (vacío o formato no soportado): {archivo.name}")
            continue
        coleccion.upsert(
            ids=[f"{archivo.name}-{i}" for i in range(len(fragmentos))],
            documents=fragmentos,
            metadatas=[{"fuente": archivo.name, "parte": i + 1} for i in range(len(fragmentos))],
        )
        total += len(fragmentos)
        print(f"{archivo.name}: {len(fragmentos)} fragmentos")
    print(f"Listo: {total} fragmentos en la base.")


if __name__ == "__main__":
    main()
```

### preguntar.py

```python
"""Responde preguntas usando solo los documentos de la empresa.

Uso: python preguntar.py "¿Cómo doy de alta a un cliente monotributista?"
"""
import sys

import anthropic

from comun import abrir_coleccion

MODELO = "claude-sonnet-5-5"
CANTIDAD = 5  # fragmentos que se le pasan al modelo

INSTRUCCIONES = """Sos el asistente interno de la empresa. Respondé en español rioplatense,
claro y breve, usando SOLO la información de los fragmentos que te paso.
- Citá la fuente de cada dato con el número del fragmento, por ejemplo [2].
- Si la respuesta no está en los fragmentos, decí: "No encontré esa información
  en los documentos internos" y sugerí a quién consultar. No inventes nada."""


def buscar(pregunta: str):
    res = abrir_coleccion().query(query_texts=[pregunta], n_results=CANTIDAD)
    return list(zip(res["documents"][0], res["metadatas"][0]))


def responder(pregunta: str) -> str:
    fragmentos = buscar(pregunta)
    contexto = "\n\n".join(
        f"[{n}] (Fuente: {meta['fuente']}, parte {meta['parte']})\n{texto}"
        for n, (texto, meta) in enumerate(fragmentos, start=1)
    )
    cliente = anthropic.Anthropic()  # lee la clave de ANTHROPIC_API_KEY
    mensaje = cliente.messages.create(
        model=MODELO,
        max_tokens=1024,
        system=INSTRUCCIONES,
        messages=[{
            "role": "user",
            "content": f"Fragmentos:\n\n{contexto}\n\nPregunta: {pregunta}",
        }],
    )
    respuesta = mensaje.content[0].text
    fuentes = "\n".join(
        f"[{n}] {meta['fuente']} (parte {meta['parte']})"
        for n, (_, meta) in enumerate(fragmentos, start=1)
    )
    return f"{respuesta}\n\nFuentes consultadas:\n{fuentes}"


if __name__ == "__main__":
    if len(sys.argv) < 2:
        sys.exit('Uso: python preguntar.py "tu pregunta"')
    print(responder(" ".join(sys.argv[1:])))
```

### Cómo correrlo

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY="tu-clave"      # en Windows: set ANTHROPIC_API_KEY=tu-clave
python ingesta.py                        # una vez, y cada vez que cambien los documentos
python preguntar.py "¿Cómo doy de alta a un cliente monotributista?"
```

La clave de API se genera en la consola de Anthropic (console.anthropic.com).

## Cómo medir la calidad

Un RAG no se entrega "porque anda": se mide. Antes del desarrollo se arma con el cliente un **set de 30 a 50 preguntas reales**, cada una con su respuesta esperada y el documento de donde sale.

| Métrica | Qué mide | Meta orientativa |
| --- | --- | --- |
| Respuestas correctas | La respuesta coincide con la esperada | Definirla con el cliente en el diagnóstico |
| Fuente correcta | Cita el documento que corresponde | Igual o mayor que las respuestas correctas |
| "No sé" bien usado | Dice que no sabe cuando la info no está, en vez de inventar | Ninguna respuesta inventada en el set |

El set se vuelve a correr después de cada cambio (nuevos documentos, otro tamaño de fragmento, otro modelo) para confirmar que nada empeoró.

## Seguridad y privacidad

- **Permisos:** cada usuario solo debe poder consultar los documentos de su área. Se resuelve guardando el área en los metadatos de cada fragmento y filtrando la búsqueda.
- **Datos personales:** si los documentos tienen datos de clientes o empleados, aplica la Ley 25.326. Conviene anonimizar lo que no haga falta para responder.
- **Dónde quedan los datos:** definir con el cliente si la base vectorial vive en su servidor o en la nube, y revisar las condiciones de uso de datos de cada proveedor de API.
- **Registro:** guardar las preguntas y respuestas permite auditar y mejorar el sistema, pero también es información sensible: hay que protegerla igual que los documentos.

## Cómo se vende este proyecto

| Etapa | Duración orientativa | Entregable |
| --- | --- | --- |
| Diagnóstico | 1 semana | Inventario de documentos, set de preguntas de prueba, alcance cerrado |
| MVP | 3 a 4 semanas | Asistente funcionando con los documentos reales y métricas del set de prueba |
| Puesta en producción | 1 a 2 semanas | Login, permisos por área, interfaz final, capacitación |
| Abono mensual | Continuo | Actualización de documentos, monitoreo, mejoras y reporte de uso |

## Mejoras para la versión de producción

- **Búsqueda híbrida:** combinar la búsqueda por significado con la búsqueda por palabras exactas (útil para números de resolución, códigos o nombres propios).
- **Reordenamiento (reranking):** un segundo paso que reordena los fragmentos encontrados y mejora la precisión.
- **Conectores:** sincronizar automáticamente con Google Drive, SharePoint o Notion, en vez de copiar archivos a mano.
- **Fragmentación por secciones:** cortar respetando títulos y artículos en lugar de una cantidad fija de caracteres.
- **Interfaz conversacional:** permitir repreguntas manteniendo el contexto de la conversación.

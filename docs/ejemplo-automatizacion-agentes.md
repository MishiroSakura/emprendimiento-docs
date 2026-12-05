# Ejemplo: Automatización de procesos con agentes

Este ejemplo muestra cómo funciona la **oferta B** con un caso concreto: la carga automática de facturas de proveedores en una distribuidora ficticia, *Distribuidora Norte*. La IA lee cada factura en PDF, extrae los datos, los controla y deja lista la planilla para importar al ERP. Solo las facturas con problemas pasan por una persona.

## El problema del cliente

- Administración recibe cientos de facturas de proveedores por mes, por mail y en PDF.
- Una persona copia a mano tipo, número, CUIT, neto, IVA, percepciones y total en el sistema.
- Los errores de tipeo aparecen recién en el cierre del mes, o cuando el contador detecta diferencias en el IVA.
- Cuando hay picos de trabajo, la carga se atrasa y se pierden vencimientos o descuentos por pronto pago.

## Qué hace la automatización

Cada factura recorre el mismo camino: **lectura → extracción → controles → planilla**. Las que pasan todos los controles quedan listas para importar. Las demás van a una lista de revisión, con el motivo escrito.

**Ejemplo de resultado** (datos ficticios):

| Archivo | Proveedor | Total | Resultado |
| --- | --- | --- | --- |
| factura_0451.pdf | Proveedora Sur SA | $ 1.240,00 | Lista para importar |
| factura_0452.pdf | Proveedora Sur SA | $ 1.240,00 | A revisar: factura duplicada (ya fue cargada) |
| factura_0453.pdf | Insumos Oeste SRL | $ 200,00 | A revisar: los importes no suman el total |
| scan_0454.pdf | — | — | A revisar: no se pudo leer el archivo |

## Cómo funciona

```text
 Facturas PDF (carpeta o mail)
        │
        ▼
 1. Lectura del PDF
        │
        ▼
 2. Extracción de datos con la IA
        │
        ▼
 3. Controles automáticos
        │
        ├──► todo bien ──► para_importar.csv ──► importación al ERP
        │
        └──► problemas ──► a_revisar.csv ──► revisión de una persona
```

| Paso | Qué pasa | Por qué importa |
| --- | --- | --- |
| 1. Lectura | El PDF se envía completo al modelo, que lee texto, tablas y también facturas escaneadas | No hace falta una plantilla por proveedor: cada uno tiene su diseño |
| 2. Extracción | El modelo devuelve los datos con una estructura fija (tipo, número, CUIT, importes, etc.) | Siempre los mismos campos, en el mismo formato, listos para validar |
| 3. Controles | El código verifica CUIT, suma de importes, fechas y duplicados | La IA puede equivocarse; los controles atrapan los errores antes de que lleguen al sistema |
| 4. Separación | Lo correcto va a la planilla de importación; lo dudoso, a revisión humana | La persona revisa solo excepciones, no todo |

## ¿Agente o automatización?

Un **agente** es un sistema de IA que decide por su cuenta qué pasos dar y qué herramientas usar. En procesos administrativos y contables conviene darle **poca autonomía**: la IA se encarga de lo difícil (leer documentos distintos entre sí), pero el flujo es fijo, los controles son reglas claras y una persona aprueba las excepciones.

| Nivel | Qué decide la IA | Cuándo conviene |
| --- | --- | --- |
| Flujo fijo + IA en un paso (este ejemplo) | Solo cómo leer cada documento | Procesos con plata o impuestos de por medio |
| Agente con herramientas | Qué consultar y en qué orden (por ejemplo, buscar la orden de compra antes de cargar) | Procesos con muchas variantes y bajo riesgo por error |
| Agente autónomo | Todo, incluso ejecutar acciones finales | Casi nunca en finanzas: siempre dejar la aprobación final a una persona |

## Stack sugerido

| Componente | MVP (para la demo) | Versión para producción |
| --- | --- | --- |
| Entrada de facturas | Una carpeta local | Casilla de mail dedicada, o carpeta compartida en Drive o SharePoint |
| Extracción | Claude por API, con salida estructurada | Lo mismo, con registro de costos y reintentos |
| Controles | Reglas en Python | Lo mismo, más cruce con órdenes de compra y padrón de proveedores |
| Salida | CSV para Excel | Importación directa al ERP (Tango, Bejerman, SAP) por archivo o API |
| Revisión humana | Abrir `a_revisar.csv` | Panel web con la factura al lado de los datos, para corregir con un clic |
| Ejecución | A mano, con un comando | Programada (cada hora o cada día) en un servidor |

## Código mínimo

Un prototipo funcional en Python, con dos archivos. Alcanza para una demo con facturas reales del cliente.

### Estructura

```text
facturas-auto/
├── entrada/            # PDF de facturas a procesar
├── procesadas/         # se mueven acá después de procesarlas
├── validaciones.py     # controles automáticos
├── procesar.py         # lectura, extracción y separación
└── requirements.txt
```

### requirements.txt

```text
anthropic
```

### validaciones.py

```python
"""Controles automáticos sobre los datos extraídos de cada factura."""
from datetime import date


def cuit_valido(cuit: str) -> bool:
    """Verifica el dígito verificador de un CUIT/CUIL argentino."""
    numeros = "".join(c for c in cuit if c.isdigit())
    if len(numeros) != 11:
        return False
    pesos = [5, 4, 3, 2, 7, 6, 5, 4, 3, 2]
    suma = sum(int(d) * p for d, p in zip(numeros[:10], pesos))
    verificador = 11 - (suma % 11)
    if verificador == 11:
        verificador = 0
    if verificador == 10:
        return False
    return verificador == int(numeros[10])


def revisar(f: dict, ya_cargadas: set) -> list[str]:
    """Devuelve la lista de problemas encontrados (vacía si está todo bien)."""
    problemas = []

    if not cuit_valido(f.get("cuit_emisor", "")):
        problemas.append("CUIT del proveedor inválido")

    suma = (f.get("neto_gravado", 0) + f.get("no_gravado_exento", 0)
            + f.get("iva", 0) + f.get("otros_tributos", 0))
    if abs(suma - f.get("total", 0)) > 0.05:
        problemas.append(f"Los importes no suman el total ({suma:.2f} vs {f.get('total', 0):.2f})")

    try:
        if date.fromisoformat(f.get("fecha", "")) > date.today():
            problemas.append("Fecha futura")
    except ValueError:
        problemas.append("Fecha ilegible")

    clave = (f.get("cuit_emisor"), f.get("punto_venta"), f.get("numero"))
    if clave in ya_cargadas:
        problemas.append("Factura duplicada (ya fue cargada)")

    if f.get("confianza") == "baja":
        problemas.append("El modelo marcó la lectura como dudosa")

    return problemas
```

### procesar.py

```python
"""Lee las facturas en PDF de la carpeta 'entrada', extrae los datos con Claude,
los valida y los separa en 'para_importar.csv' y 'a_revisar.csv'.

Uso: python procesar.py
"""
import base64
import csv
import shutil
from pathlib import Path

import anthropic

from validaciones import revisar

MODELO = "claude-sonnet-5-5"
ENTRADA, PROCESADAS = Path("entrada"), Path("procesadas")
PARA_IMPORTAR, A_REVISAR = Path("para_importar.csv"), Path("a_revisar.csv")

CAMPOS = ["archivo", "tipo", "punto_venta", "numero", "fecha", "cuit_emisor",
          "razon_social", "neto_gravado", "no_gravado_exento", "iva",
          "otros_tributos", "total"]

# Le pedimos a Claude que devuelva los datos con esta estructura exacta.
HERRAMIENTA = {
    "name": "registrar_factura",
    "description": "Registra los datos de una factura de proveedor argentina.",
    "input_schema": {
        "type": "object",
        "properties": {
            "tipo": {"type": "string", "enum": ["A", "B", "C", "M", "otro"]},
            "punto_venta": {"type": "string", "description": "5 dígitos, ej. 00003"},
            "numero": {"type": "string", "description": "8 dígitos, ej. 00012345"},
            "fecha": {"type": "string", "description": "Fecha de emisión, AAAA-MM-DD"},
            "cuit_emisor": {"type": "string", "description": "CUIT del proveedor, solo números"},
            "razon_social": {"type": "string"},
            "neto_gravado": {"type": "number"},
            "no_gravado_exento": {"type": "number", "description": "0 si no hay"},
            "iva": {"type": "number", "description": "Suma de todas las alícuotas de IVA"},
            "otros_tributos": {"type": "number", "description": "Percepciones e impuestos internos; 0 si no hay"},
            "total": {"type": "number"},
            "confianza": {"type": "string", "enum": ["alta", "baja"],
                          "description": "baja si algún dato es ilegible o ambiguo"},
        },
        "required": ["tipo", "punto_venta", "numero", "fecha", "cuit_emisor",
                     "razon_social", "neto_gravado", "no_gravado_exento", "iva",
                     "otros_tributos", "total", "confianza"],
    },
}


def extraer(cliente, pdf: Path) -> dict:
    datos_pdf = base64.standard_b64encode(pdf.read_bytes()).decode()
    respuesta = cliente.messages.create(
        model=MODELO,
        max_tokens=1024,
        tools=[HERRAMIENTA],
        tool_choice={"type": "tool", "name": "registrar_factura"},
        messages=[{
            "role": "user",
            "content": [
                {"type": "document",
                 "source": {"type": "base64", "media_type": "application/pdf", "data": datos_pdf}},
                {"type": "text",
                 "text": "Extraé los datos de esta factura del proveedor. "
                         "No inventes valores: si algo no se lee, marcá confianza baja."},
            ],
        }],
    )
    bloque = next(b for b in respuesta.content if b.type == "tool_use")
    return bloque.input


def numero_ar(valor) -> str:
    """Formato para Excel en español: coma decimal."""
    return f"{valor:.2f}".replace(".", ",") if isinstance(valor, (int, float)) else valor


def guardar(ruta: Path, fila: dict, campos: list[str]):
    nuevo = not ruta.exists()
    with ruta.open("a", newline="", encoding="utf-8-sig") as f:
        escritor = csv.DictWriter(f, fieldnames=campos, delimiter=";", extrasaction="ignore")
        if nuevo:
            escritor.writeheader()
        escritor.writerow({k: numero_ar(v) for k, v in fila.items()})


def ya_cargadas() -> set:
    if not PARA_IMPORTAR.exists():
        return set()
    with PARA_IMPORTAR.open(encoding="utf-8-sig") as f:
        return {(r["cuit_emisor"], r["punto_venta"], r["numero"])
                for r in csv.DictReader(f, delimiter=";")}


def main():
    cliente = anthropic.Anthropic()  # lee la clave de ANTHROPIC_API_KEY
    PROCESADAS.mkdir(exist_ok=True)
    cargadas = ya_cargadas()
    ok = revisar_n = 0

    for pdf in sorted(ENTRADA.glob("*.pdf")):
        try:
            datos = extraer(cliente, pdf)
        except Exception as error:  # PDF dañado, error de red, etc.
            guardar(A_REVISAR, {"archivo": pdf.name, "problemas": f"No se pudo leer: {error}"},
                    CAMPOS + ["problemas"])
            revisar_n += 1
            continue

        datos["archivo"] = pdf.name
        problemas = revisar(datos, cargadas)
        if problemas:
            datos["problemas"] = " | ".join(problemas)
            guardar(A_REVISAR, datos, CAMPOS + ["problemas"])
            revisar_n += 1
            print(f"A revisar: {pdf.name} -> {datos['problemas']}")
        else:
            guardar(PARA_IMPORTAR, datos, CAMPOS)
            cargadas.add((datos["cuit_emisor"], datos["punto_venta"], datos["numero"]))
            ok += 1
            print(f"OK: {pdf.name}")
        shutil.move(str(pdf), PROCESADAS / pdf.name)

    print(f"\nListas para importar: {ok} | Para revisión humana: {revisar_n}")


if __name__ == "__main__":
    main()
```

### Cómo correrlo

```bash
pip install -r requirements.txt
export ANTHROPIC_API_KEY="tu-clave"      # en Windows: set ANTHROPIC_API_KEY=tu-clave
python procesar.py
```

Al terminar vas a tener:

- **para_importar.csv**: las facturas que pasaron todos los controles. Se abre directo en Excel (separado por `;`, con coma decimal).
- **a_revisar.csv**: las facturas con problemas, con una columna que explica cada uno.
- **procesadas/**: los PDF ya procesados. Los que no se pudieron leer quedan en `entrada/` para reintentar.

El formato exacto de importación depende de cada ERP. En el proyecto real se adapta el CSV a lo que pida el sistema del cliente.

## Cómo medir el resultado

Antes de arrancar se mide el proceso manual, para poder mostrar el antes y el después con números del cliente.

| Métrica | Cómo se mide |
| --- | --- |
| Precisión por campo | Sobre 50 a 100 facturas reales, comparar lo extraído contra lo correcto, campo por campo |
| Facturas sin intervención | Porcentaje que llega a `para_importar.csv` sin pasar por revisión |
| Errores atrapados | Facturas frenadas por los controles que tenían un error real |
| Tiempo por factura | Minutos de carga manual antes vs. minutos de revisión después |
| Horas liberadas por mes | Tiempo por factura × cantidad de facturas por mes |

## Seguridad y control

- **Siempre hay una persona al final:** la automatización carga, pero no paga ni presenta nada ante ARCA. Las acciones con impacto económico las aprueba alguien.
- **Permisos mínimos:** el usuario del ERP que usa la automatización solo puede cargar comprobantes, no modificar ni borrar.
- **Trazabilidad:** cada fila guarda el nombre del archivo original, para poder auditar cualquier dato.
- **Datos fiscales:** las facturas tienen datos de terceros. Hay que definir dónde se guardan y revisar las condiciones de uso de datos del proveedor de API.

## Otros procesos con el mismo esquema

La misma receta (leer → extraer → controlar → separar excepciones) sirve para muchos procesos.

| Proceso | Qué lee | Qué controla | Qué entrega |
| --- | --- | --- | --- |
| Conciliación bancaria | Extractos bancarios y registros contables | Que cada movimiento tenga su contrapartida | Movimientos conciliados + lista de diferencias |
| Cobranzas | Cuenta corriente de clientes | Vencimientos y pagos recibidos | Recordatorios automáticos por mail o WhatsApp |
| Remitos y órdenes de compra | Remitos de entrega | Que coincidan con la orden de compra y la factura | Alertas de faltantes o diferencias de precio |
| Bot de WhatsApp | Mensajes de clientes | Si la consulta está dentro de lo que puede responder | Turnos, presupuestos o derivación a una persona |

## Cómo se vende este proyecto

| Etapa | Duración orientativa | Entregable |
| --- | --- | --- |
| Diagnóstico | 1 semana | Medición del proceso actual, muestra de facturas, formato de importación del ERP |
| MVP | 2 a 3 semanas | Automatización funcionando con facturas reales y métricas de precisión |
| Puesta en producción | 1 a 2 semanas | Entrada por mail, importación al ERP, panel de revisión, capacitación |
| Abono mensual | Continuo | Monitoreo, ajustes por proveedores nuevos, reporte de horas ahorradas |

Se puede cobrar por proceso automatizado o como porcentaje del ahorro demostrado, usando las métricas de la sección anterior.

## Mejoras para la versión de producción

- **Entrada por mail:** leer automáticamente los adjuntos de una casilla dedicada (por ejemplo, facturas@empresa.com).
- **Cruce con órdenes de compra:** verificar que lo facturado coincida con lo pedido y lo recibido.
- **Validación contra el padrón:** confirmar que el proveedor existe y su condición frente al IVA.
- **Aprendizaje de excepciones:** registrar las correcciones de la persona para detectar proveedores problemáticos.
- **Panel de revisión:** mostrar el PDF al lado de los datos extraídos para corregir en segundos.

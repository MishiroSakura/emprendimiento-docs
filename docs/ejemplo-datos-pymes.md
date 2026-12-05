# Ejemplo: Datos para dueños de pymes

Este ejemplo muestra cómo funciona la **oferta C** con un caso concreto: un tablero para el dueño de una ferretería industrial ficticia, *Ferretería Sur*. En una sola pantalla ve cómo vienen las ventas y el margen, qué productos tiene que reponer, qué clientes le deben plata, y puede hacerle preguntas a sus datos en lenguaje natural.

## El problema del cliente

- La información está en el sistema de gestión, pero sacar un reporte lleva horas de exportar y armar planillas.
- El dueño se entera de que se quedó sin stock de un producto cuando un cliente lo pide.
- No sabe qué productos le dejan más margen; solo sabe cuáles vende más.
- La deuda vencida de clientes se revisa "cuando hay tiempo", y la plata tarda más en entrar.

## Qué hace el tablero

![Tablero de ejemplo con ventas, margen, alertas de stock y deuda vencida](tablero-ejemplo.png)

*Captura del tablero de ejemplo, con datos ficticios generados por el código de esta página.*

| Bloque | Qué muestra | Qué decisión ayuda a tomar |
| --- | --- | --- |
| Indicadores principales | Ventas y margen del último mes cerrado contra el anterior, productos con poco stock, deuda vencida total | Saber en 10 segundos si el mes viene bien o mal |
| Ventas y margen por mes | La evolución de los últimos 12 meses | Ver la estacionalidad y si los aumentos de costo se están comiendo el margen |
| Reponer pronto | Productos con stock para menos de 2 semanas y cuánto pedir | Comprar antes de quedarse sin mercadería |
| Clientes con deuda vencida | Saldo vencido, cantidad de facturas y días de atraso por cliente | Ordenar la cobranza: a quién llamar primero |
| Ranking de productos | Los que más margen dejaron en los últimos 90 días | Decidir qué empujar, qué promocionar y qué dejar de traer |
| Preguntale a tus datos | Respuestas a preguntas escritas en castellano | Resolver dudas puntuales sin pedirle un reporte a nadie |

## Cómo funciona

```text
 Sistema de gestión / ERP / planillas
        │
        ▼
 1. Extracción de datos (diaria o cada hora)
        │
        ▼
 2. Base de datos ordenada (ventas, productos, clientes, cobranzas)
        │
        ├──► 3. Indicadores y alertas ──► Tablero
        │
        └──► 4. Pregunta en castellano ──► IA genera la consulta ──► Respuesta
                                           (solo lectura)
```

| Paso | Qué pasa | Por qué importa |
| --- | --- | --- |
| 1. Extracción | Se traen los datos del ERP, por exportación automática, base de datos o API | Suele ser la parte que más trabajo lleva: cada sistema guarda los datos a su manera |
| 2. Base ordenada | Se limpian y unifican en pocas tablas claras | Con datos ordenados, cualquier reporte nuevo se hace en minutos |
| 3. Indicadores | Fórmulas fijas y probadas: ventas, márgenes, cobertura de stock, deuda | Los números del tablero tienen que coincidir siempre con los del contador |
| 4. Preguntas | La IA traduce la pregunta a SQL y se ejecuta sin permiso de escritura | Respuestas flexibles sin riesgo de modificar datos |

## Cómo se calcula la alerta de stock

La alerta usa un pronóstico simple y fácil de explicar al cliente:

1. **Venta semanal promedio:** unidades vendidas en las últimas 8 semanas, dividido 8.
2. **Semanas de stock:** stock actual dividido la venta semanal promedio.
3. **Alerta:** si el stock alcanza para menos de 2 semanas.
4. **Pedido sugerido:** lo necesario para cubrir 4 semanas de venta, menos lo que ya hay.

Los tres parámetros (8, 2 y 4) se ajustan con el cliente según los plazos de entrega de sus proveedores. Más adelante se puede sumar estacionalidad o un modelo de pronóstico más avanzado, pero empezar con algo simple y entendible genera confianza.

## Stack sugerido

| Componente | MVP (para la demo) | Versión para producción |
| --- | --- | --- |
| Origen de datos | Exportación del ERP a Excel o CSV | Conexión directa a la base del ERP o a su API, con actualización automática |
| Base de datos | SQLite | PostgreSQL, o BigQuery si el volumen es grande |
| Cálculos | Python con pandas | Lo mismo, programado para correr solo, o dbt para modelos más grandes |
| Tablero | Streamlit | Streamlit con login, o Metabase / Power BI / Looker Studio si el cliente ya los usa |
| Preguntas en castellano | Claude por API, con conexión de solo lectura | Lo mismo, con registro de preguntas y respuestas |
| Alertas | En pantalla | Mail o WhatsApp diario con lo urgente |

## Código mínimo

Un prototipo funcional en Python. Trae un generador de datos ficticios, para poder mostrarlo sin datos del cliente; en el proyecto real ese paso se reemplaza por la conexión a su sistema.

### Estructura

```text
tablero-pyme/
├── generar_datos.py    # crea datos.db con un año de ventas ficticias
├── indicadores.py      # ventas, márgenes, alertas de stock y deuda vencida
├── preguntar.py        # "preguntale a tus datos" (IA + SQL de solo lectura)
├── tablero.py          # el tablero que se abre en el navegador
└── requirements.txt
```

### requirements.txt

```text
pandas
streamlit
anthropic
```

### generar_datos.py

```python
"""Crea una base de ejemplo (datos.db) con un año de ventas ficticias.

En un proyecto real, este paso se reemplaza por la conexión al ERP
o a las planillas del cliente.
Uso: python generar_datos.py
"""
import random
import sqlite3
from datetime import date, timedelta

random.seed(7)
hoy = date.today()

PRODUCTOS = [  # nombre, categoría, costo, precio
    ("Taladro percutor 750W", "Herramientas", 52000, 79000),
    ("Amoladora 115mm", "Herramientas", 41000, 63000),
    ("Juego de llaves combinadas", "Herramientas", 18000, 31000),
    ("Disco de corte 115mm", "Insumos", 900, 1700),
    ("Electrodo 2,5mm x kg", "Insumos", 6500, 9800),
    ("Guantes de trabajo", "Seguridad", 2200, 4200),
    ("Casco de seguridad", "Seguridad", 7800, 13500),
    ("Antiparras", "Seguridad", 2600, 5200),
    ("Tornillo autoperforante x100", "Fijaciones", 3100, 5600),
    ("Tarugo 8mm x100", "Fijaciones", 1900, 3700),
    ("Cinta métrica 5m", "Medición", 4300, 7900),
    ("Nivel de aluminio 60cm", "Medición", 9100, 15800),
]
CLIENTES = [f"Cliente {letra}" for letra in "ABCDEFGHIJKLMNOPQRST"]

con = sqlite3.connect("datos.db")
con.executescript("""
DROP TABLE IF EXISTS productos; DROP TABLE IF EXISTS ventas; DROP TABLE IF EXISTS cuentas_por_cobrar;
CREATE TABLE productos (id INTEGER PRIMARY KEY, nombre TEXT, categoria TEXT,
                        costo REAL, precio REAL, stock INTEGER);
CREATE TABLE ventas (id INTEGER PRIMARY KEY, fecha TEXT, cliente TEXT, producto_id INTEGER,
                     cantidad INTEGER, precio_unitario REAL, costo_unitario REAL);
CREATE TABLE cuentas_por_cobrar (id INTEGER PRIMARY KEY, cliente TEXT, factura TEXT,
                                 vencimiento TEXT, saldo REAL);
""")

for i, (nombre, cat, costo, precio) in enumerate(PRODUCTOS, start=1):
    con.execute("INSERT INTO productos VALUES (?,?,?,?,?,?)",
                (i, nombre, cat, costo, precio, random.randint(5, 300)))

inicio = date(hoy.year - 1, hoy.month, 1)  # 12 meses completos + el mes en curso
for d in range((hoy - inicio).days):
    dia = inicio + timedelta(days=d)
    if dia.weekday() == 6:  # domingo cerrado
        continue
    temporada = 1.3 if dia.month in (3, 4, 9, 10) else 1.0
    for _ in range(int(random.randint(8, 16) * temporada)):
        pid = random.randint(1, len(PRODUCTOS))
        _, _, costo, precio = PRODUCTOS[pid - 1]
        ajuste = 1 + d / 365 * 0.25  # aumentos de precio a lo largo del año
        cantidad = random.randint(1, 12 if PRODUCTOS[pid - 1][1] != "Herramientas" else 2)
        con.execute("INSERT INTO ventas (fecha, cliente, producto_id, cantidad, precio_unitario, costo_unitario) "
                    "VALUES (?,?,?,?,?,?)",
                    (dia.isoformat(), random.choice(CLIENTES), pid, cantidad,
                     round(precio * ajuste), round(costo * ajuste)))

for n in range(40):
    venc = hoy + timedelta(days=random.randint(-90, 45))
    con.execute("INSERT INTO cuentas_por_cobrar (cliente, factura, vencimiento, saldo) VALUES (?,?,?,?)",
                (random.choice(CLIENTES), f"A-0001-{n + 1:08d}", venc.isoformat(),
                 random.randint(20, 900) * 1000))

con.commit()
con.close()
print("Base de ejemplo creada: datos.db")
```

### indicadores.py

```python
"""Cálculos del tablero: ventas, márgenes, alertas de stock y deuda vencida."""
import sqlite3
from datetime import date

import pandas as pd

BASE = "datos.db"
SEMANAS_PROMEDIO = 8      # semanas para calcular la venta promedio
COBERTURA_MINIMA = 2      # alertar si el stock alcanza para menos de 2 semanas
COBERTURA_OBJETIVO = 4    # sugerir un pedido que cubra 4 semanas


def leer(sql: str) -> pd.DataFrame:
    with sqlite3.connect(BASE) as con:
        return pd.read_sql(sql, con)


def ventas_detalle() -> pd.DataFrame:
    df = leer("""SELECT v.fecha, v.cliente, p.nombre AS producto, p.categoria,
                        v.cantidad, v.cantidad * v.precio_unitario AS venta,
                        v.cantidad * (v.precio_unitario - v.costo_unitario) AS margen
                 FROM ventas v JOIN productos p ON p.id = v.producto_id""")
    df["fecha"] = pd.to_datetime(df["fecha"])
    return df


def resumen_mensual(df: pd.DataFrame) -> pd.DataFrame:
    """Totales por mes, solo meses cerrados (el mes en curso distorsiona la comparación)."""
    mensual = df.groupby(df["fecha"].dt.to_period("M"))[["venta", "margen"]].sum()
    mensual = mensual[mensual.index < pd.Timestamp.today().to_period("M")]
    mensual["margen_%"] = (mensual["margen"] / mensual["venta"] * 100).round(1)
    mensual.index = mensual.index.astype(str)
    return mensual


def ranking_productos(df: pd.DataFrame, dias: int = 90) -> pd.DataFrame:
    recientes = df[df["fecha"] >= df["fecha"].max() - pd.Timedelta(days=dias)]
    tabla = recientes.groupby("producto")[["venta", "margen"]].sum()
    tabla["margen_%"] = (tabla["margen"] / tabla["venta"] * 100).round(1)
    return tabla.sort_values("margen", ascending=False)


def alertas_stock(df: pd.DataFrame) -> pd.DataFrame:
    desde = df["fecha"].max() - pd.Timedelta(weeks=SEMANAS_PROMEDIO)
    semanal = (df[df["fecha"] > desde].groupby("producto")["cantidad"].sum()
               / SEMANAS_PROMEDIO).round(1).rename("venta_semanal")
    stock = leer("SELECT nombre AS producto, stock FROM productos").set_index("producto")
    tabla = stock.join(semanal).fillna({"venta_semanal": 0})
    tabla["semanas_de_stock"] = (tabla["stock"] / tabla["venta_semanal"]).round(1)
    tabla["pedido_sugerido"] = (tabla["venta_semanal"] * COBERTURA_OBJETIVO
                                - tabla["stock"]).clip(lower=0).round()
    alertas = tabla[tabla["semanas_de_stock"] < COBERTURA_MINIMA]
    return alertas.sort_values("semanas_de_stock")


def deuda_vencida() -> pd.DataFrame:
    df = leer("SELECT cliente, factura, vencimiento, saldo FROM cuentas_por_cobrar")
    df["dias_vencida"] = (pd.Timestamp(date.today()) - pd.to_datetime(df["vencimiento"])).dt.days
    vencida = df[df["dias_vencida"] > 0]
    return (vencida.groupby("cliente")
            .agg(saldo_vencido=("saldo", "sum"), facturas=("factura", "count"),
                 dias_max=("dias_vencida", "max"))
            .sort_values("saldo_vencido", ascending=False))
```

### preguntar.py

```python
"""'Preguntale a tus datos': convierte una pregunta en SQL con Claude y la ejecuta
en modo solo lectura.

Uso: python preguntar.py "¿Qué cliente compró más en los últimos 3 meses?"
"""
import sqlite3
import sys
from datetime import date

import anthropic
import pandas as pd

from indicadores import BASE

MODELO = "claude-sonnet-5-5"

ESQUEMA = """Base SQLite de una ferretería.
productos(id, nombre, categoria, costo, precio, stock)
ventas(id, fecha TEXT 'AAAA-MM-DD', cliente, producto_id -> productos.id,
       cantidad, precio_unitario, costo_unitario)
  -- importe de una venta = cantidad * precio_unitario
  -- margen de una venta = cantidad * (precio_unitario - costo_unitario)
cuentas_por_cobrar(id, cliente, factura, vencimiento TEXT 'AAAA-MM-DD', saldo)"""

HERRAMIENTA = {
    "name": "consultar",
    "description": "Ejecuta una consulta SQL de solo lectura sobre la base.",
    "input_schema": {
        "type": "object",
        "properties": {
            "sql": {"type": "string", "description": "Una sola consulta SELECT para SQLite"},
            "explicacion": {"type": "string", "description": "En una oración, qué calcula la consulta"},
        },
        "required": ["sql", "explicacion"],
    },
}


def generar_sql(pregunta: str) -> dict:
    cliente = anthropic.Anthropic()  # lee la clave de ANTHROPIC_API_KEY
    respuesta = cliente.messages.create(
        model=MODELO,
        max_tokens=1024,
        system=(f"Convertís preguntas de negocio en SQL para SQLite. Hoy es {date.today()}.\n"
                f"{ESQUEMA}\nUsá solo estas tablas. Redondeá importes a 2 decimales "
                "y limitá los resultados a 50 filas."),
        tools=[HERRAMIENTA],
        tool_choice={"type": "tool", "name": "consultar"},
        messages=[{"role": "user", "content": pregunta}],
    )
    return next(b for b in respuesta.content if b.type == "tool_use").input


def ejecutar(sql: str) -> pd.DataFrame:
    limpio = sql.strip().rstrip(";")
    if ";" in limpio or not limpio.lower().startswith(("select", "with")):
        raise ValueError("Solo se permiten consultas SELECT de una sola instrucción.")
    # Conexión de solo lectura: aunque la consulta intentara modificar algo, no podría.
    with sqlite3.connect(f"file:{BASE}?mode=ro", uri=True) as con:
        return pd.read_sql(limpio, con)


def preguntar(pregunta: str):
    consulta = generar_sql(pregunta)
    return consulta, ejecutar(consulta["sql"])


if __name__ == "__main__":
    if len(sys.argv) < 2:
        sys.exit('Uso: python preguntar.py "tu pregunta"')
    consulta, tabla = preguntar(" ".join(sys.argv[1:]))
    print(consulta["explicacion"], "\n")
    print(tabla.to_string(index=False))
    print("\nSQL usado:\n" + consulta["sql"])
```

### tablero.py

```python
"""Tablero para el dueño: se abre en el navegador.

Uso: streamlit run tablero.py
"""
import streamlit as st

import indicadores as ind
from preguntar import preguntar

st.set_page_config(page_title="Tablero del negocio", layout="wide")
st.title("Tablero del negocio")

ventas = ind.ventas_detalle()
mensual = ind.resumen_mensual(ventas)
alertas = ind.alertas_stock(ventas)
deuda = ind.deuda_vencida()

mes_actual, mes_anterior = mensual.iloc[-1], mensual.iloc[-2]
c1, c2, c3, c4 = st.columns(4)
c1.metric(f"Ventas de {mensual.index[-1]}", f"$ {mes_actual['venta']:,.0f}".replace(",", "."),
          f"{(mes_actual['venta'] / mes_anterior['venta'] - 1) * 100:.1f}% vs. mes anterior")
c2.metric("Margen bruto", f"{mes_actual['margen_%']:.1f}%",
          f"{mes_actual['margen_%'] - mes_anterior['margen_%']:.1f} pp")
c3.metric("Productos con poco stock", len(alertas))
c4.metric("Deuda vencida", f"$ {deuda['saldo_vencido'].sum():,.0f}".replace(",", "."))

st.subheader("Ventas y margen por mes (meses cerrados)")
st.line_chart(mensual[["venta", "margen"]])

izq, der = st.columns(2)
with izq:
    st.subheader("Reponer pronto")
    st.caption(f"Stock para menos de {ind.COBERTURA_MINIMA} semanas, según la venta de las "
               f"últimas {ind.SEMANAS_PROMEDIO}.")
    st.dataframe(alertas, use_container_width=True)
with der:
    st.subheader("Clientes con deuda vencida")
    st.dataframe(deuda, use_container_width=True)

st.subheader("Productos que más margen dejaron (últimos 90 días)")
st.dataframe(ind.ranking_productos(ventas).head(10), use_container_width=True)

st.subheader("Preguntale a tus datos")
pregunta = st.text_input("Por ejemplo: ¿qué cliente compró más en los últimos 3 meses?")
if pregunta:
    try:
        consulta, tabla = preguntar(pregunta)
        st.write(consulta["explicacion"])
        st.dataframe(tabla, use_container_width=True)
        with st.expander("Ver la consulta SQL"):
            st.code(consulta["sql"], language="sql")
    except Exception as error:
        st.error(f"No se pudo responder: {error}")
```

### Cómo correrlo

```bash
pip install -r requirements.txt
python generar_datos.py                  # crea la base de ejemplo
export ANTHROPIC_API_KEY="tu-clave"      # en Windows: set ANTHROPIC_API_KEY=tu-clave
streamlit run tablero.py                 # abre el tablero en el navegador
```

El tablero funciona sin clave de API; solo la sección "Preguntale a tus datos" la necesita. También se puede preguntar desde la terminal:

```bash
python preguntar.py "¿Qué cliente compró más en los últimos 3 meses?"
```

## Seguridad de las preguntas en lenguaje natural

Dejar que una IA escriba consultas sobre la base de un cliente requiere cuidados. El ejemplo aplica dos capas:

- **Control del texto:** solo se aceptan consultas que empiezan con `SELECT` o `WITH` y tienen una sola instrucción.
- **Conexión de solo lectura:** la base se abre en modo lectura. Aunque una consulta intentara borrar o modificar algo, la base lo rechaza.

En producción se suma un usuario de base de datos con permiso de lectura únicamente sobre las tablas necesarias, y un registro de todas las preguntas.

## Cómo medir el resultado

| Métrica | Cómo se mide |
| --- | --- |
| Tiempo de reportes | Horas por mes armando planillas antes vs. después |
| Quiebres de stock | Veces por mes que faltó un producto pedido por un cliente |
| Días de cobro | Días promedio entre vencimiento y cobro, antes y después de usar el listado de deudores |
| Uso real | Cuántas veces por semana el dueño abre el tablero o hace preguntas |
| Exactitud | Los totales del tablero coinciden con los del contador en el cierre de mes |

## Cómo se vende este proyecto

| Etapa | Duración orientativa | Entregable |
| --- | --- | --- |
| Diagnóstico | 1 semana | Acceso a los datos, lista de las 5 a 10 preguntas que el dueño se hace todas las semanas |
| MVP | 2 a 3 semanas | Tablero con datos reales, alertas de stock y deudores |
| Puesta en producción | 1 semana | Actualización automática, login, alertas por mail o WhatsApp |
| Abono mensual | Continuo | Nuevos indicadores, ajustes, soporte y reunión mensual de lectura de números |

La reunión mensual para leer los números con el dueño es lo que más valor percibido genera, y la que hace que el abono se mantenga en el tiempo.

## Mejoras para la versión de producción

- **Pronóstico con estacionalidad:** usar el mismo mes del año anterior para anticipar temporadas altas.
- **Rentabilidad por cliente:** cruzar margen y días de cobro para ver qué clientes realmente dejan plata.
- **Alertas proactivas:** un resumen diario por WhatsApp con lo urgente (stock crítico, deudas que vencen hoy).
- **Precios de reposición:** alertar cuando el costo de un producto subió y el precio de venta no se actualizó.
- **Resumen escrito con IA:** un párrafo mensual que explique qué cambió y por qué, para leer en dos minutos.

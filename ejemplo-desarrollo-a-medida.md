# Ejemplo: Desarrollo a medida rápido

Este ejemplo muestra cómo funciona la **oferta D** con un caso concreto: una app interna para un servicio técnico ficticio, *TecnoService*, que hasta ahora manejaba las órdenes de trabajo en una planilla compartida y por WhatsApp. El objetivo es tener una primera versión en uso real en 4 a 6 semanas, con un equipo de 2 o 3 personas.

## El problema del cliente

- Las órdenes se anotan en una planilla que editan varias personas a la vez; se pisan cambios y se borran filas.
- Cuando un cliente llama para saber cómo está su equipo, hay que buscar en la planilla y en los chats.
- No hay forma simple de ver qué órdenes están trabadas esperando un repuesto.
- Ningún software del mercado se adapta al circuito del taller sin pagar licencias caras por funciones que no usan.

## Qué se construye

![App de órdenes de trabajo con formulario de alta y lista de órdenes con su estado](ordenes-ejemplo.png)

*Captura del prototipo de esta página, funcionando con datos de prueba.*

La clave del desarrollo rápido es **separar lo imprescindible de lo deseable**. La primera versión resuelve el problema principal; el resto se suma con el uso real.

| Funcionalidad | Primera versión (MVP) | Después, según el uso |
| --- | --- | --- |
| Alta de órdenes | Cliente, teléfono, equipo y problema | Fotos del equipo, firma del cliente |
| Seguimiento | Estados fijos y filtro por estado | Historial de cambios, tiempos por etapa |
| Usuarios | Un acceso para todo el equipo | Login por persona y permisos por rol |
| Avisos al cliente | — | WhatsApp automático cuando el equipo está listo |
| Reportes | — | Órdenes por técnico, tiempos promedio, repuestos más pedidos |
| Presupuestos | — | Presupuesto en PDF y aprobación del cliente por link |

## Cómo se trabaja: sprint de 6 semanas

| Semana | Qué se hace | Qué ve el cliente |
| --- | --- | --- |
| 0. Descubrimiento | Entrevistas con quienes usan la planilla, mapa del circuito real, alcance cerrado por escrito | Documento de alcance de 2 páginas y precio cerrado |
| 1. Diseño | Pantallas en borrador y modelo de datos | Maquetas navegables para opinar antes de programar |
| 2 y 3. Desarrollo | Funciones del MVP, con pruebas automáticas | Una demo cada viernes, con lo construido en la semana |
| 4. Prueba real | El equipo usa la app en paralelo con la planilla | Lista de ajustes priorizada con ellos |
| 5. Ajustes | Correcciones, migración de datos de la planilla, capacitación | App con sus datos reales |
| 6. Lanzamiento | Puesta en producción, backups, se deja la planilla | App en uso y manual corto |

La demo de cada viernes es innegociable: el cliente ve avances concretos, se detectan malentendidos temprano y el alcance no se desvía.

## Cómo la IA acelera el desarrollo

Un equipo chico entrega rápido porque usa asistentes de programación (por ejemplo, Claude Code) en las tareas repetitivas, y reserva el criterio humano para las decisiones importantes.

| Tarea | Qué hace la IA | Qué hace la persona |
| --- | --- | --- |
| Estructura del proyecto | Genera el esqueleto, la base de datos y los endpoints | Define la arquitectura y revisa |
| Pantallas | Arma formularios y tablas a partir de la descripción o una maqueta | Ajusta la experiencia de uso con el cliente |
| Pruebas automáticas | Escribe casos de prueba para cada función | Decide qué casos importan para el negocio |
| Migración de datos | Escribe el script que pasa la planilla vieja a la base nueva | Valida los datos con el cliente |
| Documentación | Redacta el manual de uso y el técnico | Revisa que se entienda |

Todo el código generado se revisa y se prueba antes de llegar al cliente. La velocidad viene de no escribir a mano lo repetitivo, no de saltear controles.

## Stack sugerido

| Componente | MVP | Cuando crece |
| --- | --- | --- |
| Backend | Python con FastAPI | Lo mismo, o Django si hace falta un panel de administración completo |
| Pantallas | HTML y JavaScript simple | React o Next.js para interfaces más complejas o app móvil |
| Base de datos | SQLite | PostgreSQL con backups automáticos |
| Login | — | Usuarios por persona con roles (administración, técnico, mostrador) |
| Hosting | Un servidor chico en la nube | Servidor con HTTPS, monitoreo y entorno de pruebas separado |
| Pruebas | pytest | Lo mismo, corriendo solo en cada cambio (integración continua) |

## Código mínimo

Un prototipo funcional: una API con FastAPI, una pantalla web y pruebas automáticas. Es lo que se mostraría al final de la semana 2.

### Estructura

```text
ordenes-trabajo/
├── app.py            # API y base de datos
├── index.html        # la pantalla que usa el taller
├── test_app.py       # pruebas automáticas
└── requirements.txt
```

### requirements.txt

```text
fastapi
uvicorn
pytest
httpx
```

### app.py

```python
"""App interna de órdenes de trabajo: reemplaza la planilla compartida del taller.

Uso: uvicorn app:app --reload   (y abrir http://127.0.0.1:8000)
"""
import sqlite3
from datetime import datetime
from pathlib import Path

from fastapi import FastAPI, HTTPException
from fastapi.responses import HTMLResponse
from pydantic import BaseModel, Field

BASE = "ordenes.db"
ESTADOS = ["Recibido", "En diagnóstico", "Esperando repuesto", "En reparación", "Listo", "Entregado"]

app = FastAPI(title="Órdenes de trabajo")


def conectar():
    con = sqlite3.connect(BASE)
    con.row_factory = sqlite3.Row
    return con


with conectar() as con:
    con.execute("""CREATE TABLE IF NOT EXISTS ordenes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        cliente TEXT NOT NULL, telefono TEXT, equipo TEXT NOT NULL, problema TEXT NOT NULL,
        estado TEXT NOT NULL, creada TEXT NOT NULL, actualizada TEXT NOT NULL)""")


class NuevaOrden(BaseModel):
    cliente: str = Field(min_length=2)
    telefono: str = ""
    equipo: str = Field(min_length=2)
    problema: str = Field(min_length=3)


class CambioEstado(BaseModel):
    estado: str


def ahora() -> str:
    return datetime.now().strftime("%Y-%m-%d %H:%M")


@app.get("/api/ordenes")
def listar(estado: str | None = None):
    sql, params = "SELECT * FROM ordenes", []
    if estado:
        sql, params = sql + " WHERE estado = ?", [estado]
    with conectar() as con:
        return [dict(fila) for fila in con.execute(sql + " ORDER BY id DESC", params)]


@app.post("/api/ordenes", status_code=201)
def crear(orden: NuevaOrden):
    with conectar() as con:
        cur = con.execute(
            "INSERT INTO ordenes (cliente, telefono, equipo, problema, estado, creada, actualizada) "
            "VALUES (?,?,?,?,?,?,?)",
            (orden.cliente, orden.telefono, orden.equipo, orden.problema, ESTADOS[0], ahora(), ahora()))
        return {"id": cur.lastrowid, "estado": ESTADOS[0]}


@app.patch("/api/ordenes/{orden_id}")
def cambiar_estado(orden_id: int, cambio: CambioEstado):
    if cambio.estado not in ESTADOS:
        raise HTTPException(400, f"Estado inválido. Opciones: {', '.join(ESTADOS)}")
    with conectar() as con:
        cur = con.execute("UPDATE ordenes SET estado = ?, actualizada = ? WHERE id = ?",
                          (cambio.estado, ahora(), orden_id))
        if cur.rowcount == 0:
            raise HTTPException(404, "La orden no existe")
    return {"id": orden_id, "estado": cambio.estado}


@app.get("/api/estados")
def estados():
    return ESTADOS


@app.get("/", response_class=HTMLResponse)
def pantalla():
    return Path("index.html").read_text(encoding="utf-8")
```

### index.html

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Órdenes de trabajo</title>
<style>
  body { font-family: system-ui, sans-serif; margin: 0; background: #f5f6f8; color: #1f2328; }
  header { background: #1e3a8a; color: white; padding: 14px 24px; font-size: 20px; font-weight: 600; }
  main { max-width: 1000px; margin: 24px auto; padding: 0 16px; }
  section { background: white; border-radius: 10px; padding: 18px; margin-bottom: 20px;
            box-shadow: 0 1px 3px rgba(0,0,0,.08); }
  h2 { margin: 0 0 12px; font-size: 17px; }
  form { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  input, textarea, select, button { font: inherit; padding: 8px 10px; border: 1px solid #cfd4dc;
                                    border-radius: 6px; }
  textarea { grid-column: 1 / -1; min-height: 60px; }
  button { grid-column: 1 / -1; background: #2563eb; color: white; border: none; cursor: pointer; }
  table { width: 100%; border-collapse: collapse; font-size: 14px; }
  th, td { text-align: left; padding: 8px; border-bottom: 1px solid #e5e7eb; vertical-align: top; }
  th { color: #6b7280; font-weight: 600; }
  .filtro { margin-bottom: 10px; }
</style>
</head>
<body>
<header>Órdenes de trabajo</header>
<main>
  <section>
    <h2>Nueva orden</h2>
    <form id="nueva">
      <input name="cliente" placeholder="Cliente" required>
      <input name="telefono" placeholder="Teléfono">
      <input name="equipo" placeholder="Equipo (ej. Notebook Lenovo T14)" required>
      <input name="problema" placeholder="Problema informado" required>
      <button type="submit">Crear orden</button>
    </form>
  </section>
  <section>
    <h2>Órdenes</h2>
    <select id="filtro" class="filtro"><option value="">Todos los estados</option></select>
    <table>
      <thead><tr><th>#</th><th>Cliente</th><th>Equipo</th><th>Problema</th><th>Estado</th><th>Actualizada</th></tr></thead>
      <tbody id="lista"></tbody>
    </table>
  </section>
</main>
<script>
let ESTADOS = [];

async function cargar() {
  const filtro = document.getElementById("filtro").value;
  const ordenes = await (await fetch("/api/ordenes" + (filtro ? "?estado=" + encodeURIComponent(filtro) : ""))).json();
  const lista = document.getElementById("lista");
  lista.innerHTML = "";
  for (const o of ordenes) {
    const fila = document.createElement("tr");
    for (const valor of [o.id, o.cliente, o.equipo, o.problema]) {
      const celda = document.createElement("td");
      celda.textContent = valor;
      fila.appendChild(celda);
    }
    const select = document.createElement("select");
    for (const e of ESTADOS) select.add(new Option(e, e, false, e === o.estado));
    select.onchange = async () => {
      await fetch("/api/ordenes/" + o.id, { method: "PATCH",
        headers: { "Content-Type": "application/json" }, body: JSON.stringify({ estado: select.value }) });
      cargar();
    };
    const celdaEstado = document.createElement("td");
    celdaEstado.appendChild(select);
    fila.appendChild(celdaEstado);
    const celdaFecha = document.createElement("td");
    celdaFecha.textContent = o.actualizada;
    fila.appendChild(celdaFecha);
    lista.appendChild(fila);
  }
}

document.getElementById("nueva").onsubmit = async (evento) => {
  evento.preventDefault();
  const datos = Object.fromEntries(new FormData(evento.target));
  const respuesta = await fetch("/api/ordenes", { method: "POST",
    headers: { "Content-Type": "application/json" }, body: JSON.stringify(datos) });
  if (!respuesta.ok) { alert("Revisá los datos: faltan campos o son muy cortos."); return; }
  evento.target.reset();
  cargar();
};

document.getElementById("filtro").onchange = cargar;

(async () => {
  ESTADOS = await (await fetch("/api/estados")).json();
  const filtro = document.getElementById("filtro");
  for (const e of ESTADOS) filtro.add(new Option(e, e));
  cargar();
})();
</script>
</body>
</html>
```

### test_app.py

```python
"""Pruebas automáticas. Uso: pytest"""
import importlib

import pytest
from fastapi.testclient import TestClient


@pytest.fixture
def cliente(tmp_path, monkeypatch):
    monkeypatch.chdir(tmp_path)  # cada prueba usa una base vacía en una carpeta temporal
    import app
    importlib.reload(app)
    return TestClient(app.app)


def nueva(http, **cambios):
    datos = {"cliente": "Ana Pérez", "telefono": "11 5555-0000",
             "equipo": "Notebook Lenovo T14", "problema": "No enciende"}
    return http.post("/api/ordenes", json={**datos, **cambios})


def test_crear_y_listar(cliente):
    r = nueva(cliente)
    assert r.status_code == 201 and r.json()["estado"] == "Recibido"
    assert len(cliente.get("/api/ordenes").json()) == 1


def test_cambiar_estado_y_filtrar(cliente):
    orden_id = nueva(cliente).json()["id"]
    nueva(cliente, cliente="Luis Gómez")
    assert cliente.patch(f"/api/ordenes/{orden_id}", json={"estado": "Listo"}).status_code == 200
    listos = cliente.get("/api/ordenes", params={"estado": "Listo"}).json()
    assert [o["id"] for o in listos] == [orden_id]


def test_estado_invalido(cliente):
    orden_id = nueva(cliente).json()["id"]
    assert cliente.patch(f"/api/ordenes/{orden_id}", json={"estado": "Perdido"}).status_code == 400


def test_orden_inexistente(cliente):
    assert cliente.patch("/api/ordenes/999", json={"estado": "Listo"}).status_code == 404


def test_datos_incompletos(cliente):
    assert nueva(cliente, equipo="").status_code == 422
```

### Cómo correrlo

Requiere Python 3.10 o superior.

```bash
pip install -r requirements.txt
pytest                      # corre las pruebas automáticas
uvicorn app:app --reload    # levanta la app
```

Después abrí http://127.0.0.1:8000 en el navegador. La documentación de la API se genera sola en http://127.0.0.1:8000/docs.

## Del prototipo a producción

El prototipo sirve para validar con el cliente. Antes de que lo use todo el equipo, hace falta:

- **Login y roles:** cada persona con su usuario; el mostrador crea órdenes, los técnicos cambian estados.
- **HTTPS y servidor propio:** que nadie de afuera pueda ver ni modificar las órdenes.
- **Backups automáticos:** copia diaria de la base, guardada en otro lugar, y una prueba de restauración.
- **Historial:** quién cambió qué y cuándo, para resolver reclamos.
- **Migración de datos:** pasar las órdenes abiertas de la planilla vieja, revisadas con el cliente.

## Cómo se cobra

| Concepto | Modalidad | Por qué |
| --- | --- | --- |
| Descubrimiento | Precio fijo, chico | Filtra clientes que no están decididos y define el alcance |
| MVP | Precio cerrado por alcance cerrado | El cliente sabe cuánto paga; el equipo sabe qué entrega |
| Cambios fuera de alcance | Presupuesto aparte, o a la lista de la siguiente etapa | Evita que el proyecto crezca sin control |
| Mantenimiento | Abono mensual | Hosting, backups, actualizaciones de seguridad y horas de mejoras |

## Riesgos y cómo evitarlos

| Riesgo | Cómo se evita |
| --- | --- |
| El alcance crece sin parar | Alcance por escrito; todo lo nuevo va a una lista para la siguiente etapa |
| El equipo del cliente no la usa | Involucrar a los usuarios reales desde la semana 0 y probar en paralelo en la semana 4 |
| Depender de una sola persona del equipo | Código con pruebas, documentación y repositorio a nombre del cliente o compartido |
| Pérdida de datos | Backups automáticos probados antes del lanzamiento |

## Cómo medir el resultado

| Métrica | Cómo se mide |
| --- | --- |
| Adopción | Porcentaje de órdenes cargadas en la app vs. por fuera, a las 2 y 4 semanas |
| Tiempo de respuesta | Minutos para contestar "¿cómo está mi equipo?", antes y después |
| Órdenes trabadas | Cantidad de órdenes en "Esperando repuesto" por más de X días |
| Errores | Órdenes perdidas o duplicadas por mes |

## Otros proyectos con el mismo enfoque

- **Portal de clientes:** que el cliente vea el estado de sus pedidos, facturas y saldo sin llamar.
- **App de relevamiento en campo:** formularios con fotos y ubicación para técnicos, inspectores o vendedores.
- **Reemplazo de planillas críticas:** cualquier Excel que edita mucha gente y del que depende la operación.
- **MVP para startups:** la primera versión de un producto, para validar con usuarios reales antes de invertir más.

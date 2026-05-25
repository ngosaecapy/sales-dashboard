# 📊 Sales HQ — Dashboard de Ventas

Dashboard web para seguimiento de objetivos de venta, análisis de ventas y tablero de tareas para Brand Managers y Analistas.  
Desplegado en **GitHub Pages** (cero costo, cero servidor).

---

## 🗂 Estructura del proyecto

```
sales-dashboard/
├── index.html              ← Dashboard principal (una sola página)
├── data.json               ← Datos generados por el script (se actualiza diario)
├── dash.csv                ← CSV exportado del Cubo (lo ponés acá antes de actualizar)
├── scripts/
│   └── actualizar_datos.py ← Script de actualización diaria
└── README.md
```

---

## 🚀 Cómo publicar en GitHub Pages (primera vez)

1. Creá un repositorio en GitHub (puede ser privado o público).
2. Subí todos estos archivos al repo.
3. En el repo → **Settings → Pages → Branch: `main` → / (root) → Save**.
4. En ~1 minuto tu dashboard estará en:  
   `https://<tu-usuario>.github.io/<nombre-repo>/`

---

## 🔄 Flujo de actualización diaria (manual, ~2 minutos)

### Paso 1 — Exportar del Cubo
Exportá el reporte de ventas desde tu Cubo en formato CSV.  
Guardalo como `dash.csv` en la carpeta raíz del proyecto (reemplazá el anterior).

> **Columnas requeridas:**  
> `EMPRESA, Fecha, NombreMes, Año, DESCRIPCION_MARCA, DESCRIPCION_CATEGORIA,`  
> `DESCRIPCION_LINEA, CODIGO_ARTICULO_CORTO, DESCRIPCION_ARTICULO,`  
> `CODIGO_CLIENTE, NOMBRE_CLIENTE, DESCRIPCION_DEPARTAMENTO,`  
> `VENDEDOR_FACTURA, DIVISION_VENDEDOR, Cantidad, Montol_GS`

### Paso 2 — Correr el script
```bash
# Instalar pandas la primera vez (solo una vez)
pip install pandas

# Actualizar data.json
python scripts/actualizar_datos.py
```

Verás algo así:
```
📂 Leyendo dash.csv ...
✅ data.json actualizado correctamente (2025-05-26)
   Años procesados : [2022, 2023, 2024, 2025, 2026]
   Filas procesadas: 1,048,562
   Ventas 2025        : Gs. 493,304,708,790
   Crecimiento vs 2024: -49.5%
```

### Paso 3 — Subir a GitHub
```bash
git add data.json
git commit -m "datos: actualización $(date +%Y-%m-%d)"
git push
```

GitHub Pages actualiza automáticamente en ~30 segundos. ¡Listo!

---

## ✨ Funcionalidades del dashboard

| Sección | Descripción |
|---------|-------------|
| **Dashboard** | KPIs principales, evolución mensual, top marcas y categorías, distribución por división |
| **Objetivos** | Define metas por marca/categoría con barra de progreso vs ventas reales |
| **Análisis** | Histórico multianual, comparativo por división, rankings detallados |
| **Tablero** | Kanban con 4 estados (Pendiente / En Progreso / Completado / Bloqueado), filtro por persona y rol |

Los **objetivos** y **tareas del tablero** se guardan en el navegador (`localStorage`), no requieren servidor.

---

## 🛠 Requisitos

- Python 3.8+ con `pandas` instalado
- Git
- Cuenta en GitHub (gratuita)

---

## 💡 Tips

- **Agregar objetivo:** En la sección *Objetivos*, hacer clic en "+ Agregar Objetivo" e ingresar el nombre de la marca exactamente como aparece en los datos (ej: `TOKYO`, `TCL`, `WHIRLPOOL`).
- **Tablero multi-persona:** Las tarjetas se pueden filtrar por persona o por rol (Brand Manager / Analista).
- **Datos históricos:** El script detecta automáticamente todos los años presentes en el CSV.

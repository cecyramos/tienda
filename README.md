## Ejercicio individual - Django ORM y SQL

Este README documenta los pasos, comandos y ejemplos para resolver los ejercicios solicitados sobre el uso del ORM de Django, consultas SQL (raw), índices, cursores y procedimientos almacenados.

Trabajo realizado en la carpeta raíz del proyecto donde se encuentra `manage.py` (archivo `manage.py` en la raíz del repo).

## Contrato rápido
- Inputs: proyecto Django con la app `productos` y modelo `Producto`.
- Outputs: ejemplos de consultas (ORM y SQL), instrucciones para migraciones, creación de índices, uso de cursores y `callproc()`.
- Errores esperados: nombres de tablas personalizados o cambios en `db` requieren adaptar SQL.

## Requisitos previos / Activar entorno (PowerShell)
Desde la carpeta del proyecto (donde está `manage.py`):

```powershell
# Activar el entorno virtual (PowerShell)
.\env\Scripts\activate

# Verificar Python y Django
python -V
python -c "import django; print(django.get_version())"
```

Si el entorno virtual tiene otro nombre o ubicación, ajuste la ruta.

## Ubicación de referencia
- App: `productos/`
- Modelo: `productos/models.py`
- Archivo de proyecto: `manage.py`

---

## Ejercicios y Comandos
- comandos.txt

---

## Archivos relevantes
- `productos/models.py` — definición del modelo `Producto`.
- `productos/migrations/` — migraciones del modelo.
- `manage.py` — comandos de administración.
- `tienda/settings.py` — configuración de base de datos.

---

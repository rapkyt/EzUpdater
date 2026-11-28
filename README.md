# EzUpdater

Notebook de Python para cargar gastos e ingresos por lote en una cuenta explícita de ezBookkeeping. Antes de enviar movimientos, valida la cuenta, resuelve las categorías y muestra los totales y posibles duplicados.

## Preparación

Necesitás uv, acceso a la instancia de ezBookkeeping y un token de API.

```sh
uv sync --locked
uv run --locked jupyter lab
```

En una instalación nueva, copiá `.env.example` a `.env` en la raíz del repo y editá `EZBOOKKEEPING_API_URL`. Iniciá Jupyter desde esa carpeta. Una variable exportada en la terminal tiene prioridad sobre el archivo.

Abrí [import_transactions_by_account.ipynb](import_transactions_by_account.ipynb) y ejecutá las celdas en orden.

## Cargar un lote

1. Si falta la URL en la configuración, ingresá la URL base de la API, por ejemplo `https://ezbookkeeping.example.com/api/v1`. También podés definir `EZBOOKKEEPING_API_URL` antes de iniciar Jupyter. El notebook pide el token en un campo oculto.
2. Cargá las cuentas y categorías desde la API. Asigná a `ACCOUNT` el nombre de la cuenta para todo el lote.
3. Completá `expenses` e `incomes` con tuplas `(fecha, importe, categoría, comentario, categoría_padre)`. Usá fechas `AAAA-MM-DD`, importes positivos con hasta dos decimales y `None` si el nombre de la categoría basta para identificarla. Podés escribir los importes como texto, por ejemplo `"1234.56"`.
4. Ejecutá **Validate the entire batch** y revisá los totales y las filas marcadas `REVIEW`. La validación compara fecha local, tipo, cuenta e importe dentro del lote y contra los movimientos existentes.
5. Cambiá `APPLY_CHANGES` a `True` y ejecutá **Apply changes** para enviar el lote. Esta celda vuelve a validar el lote antes de enviar el primer movimiento y se detiene si encuentra un posible duplicado.

El notebook usa la zona horaria `America/Argentina/Salta` (UTC−03:00). Para gastos en la categoría `Super` sin categoría padre explícita, asigna `Comida y bebida` a importes menores que `100000` y `Vivienda y artículos para el hogar` a partir de ese importe. Podés cambiar el umbral en `SUPER_THRESHOLD` o indicar la categoría padre en la fila.

La API recibe los movimientos uno por uno. Si la carga se interrumpe, revisá qué quedó registrado en ezBookkeeping y quitá esas filas del lote antes de volver a validarlo. Antes de guardar cambios en Git, restaurá `APPLY_CHANGES = False`, vaciá las listas y limpiá las salidas de las celdas.

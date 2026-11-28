# EzUpdater

Notebook de Python para cargar gastos, ingresos y transferencias por lote en una cuenta explícita de ezBookkeeping. Antes de enviar movimientos, valida la cuenta, resuelve las categorías y muestra los totales y posibles duplicados.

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
3. Guardá cada lote en su propio archivo dentro de `batches/` (carpeta ignorada por Git). En la sección **Batch**, ingresá solo el nombre del archivo, por ejemplo `galicia.toml`. Dejá el campo vacío si preferís completar las listas del notebook a mano.
4. Ejecutá **Validate the entire batch** y revisá los totales y las filas marcadas `REVIEW`. La validación compara fecha local, tipo, cuenta e importe dentro del lote y contra los movimientos existentes. En transferencias también compara la cuenta y el importe de destino.
5. Cambiá `APPLY_CHANGES` a `True` y ejecutá **Apply changes** para enviar el lote. Esta celda vuelve a validar el lote antes de enviar el primer movimiento y se detiene si encuentra un posible duplicado.

### Formato del lote TOML

Indicá `account` y agregá una tabla por movimiento. Podés omitir las secciones que no uses y los campos opcionales `comment` y `parent`. Escribí las fechas e importes entre comillas. Usá importes positivos con hasta dos decimales. Cada transferencia tiene que incluir la cuenta del lote y usar la misma moneda en ambas cuentas.

```toml
account = "Cuenta corriente"

[[expenses]]
date = "2026-01-15"
amount = "1234.56"
category = "Super"

[[incomes]]
date = "2026-01-16"
amount = "100.00"
category = "Rendimientos"

[[transfers]]
date = "2026-01-17"
amount = "5000.00"
source = "Ahorros"
destination = "Cuenta corriente"
category = "Transferencia"
```

El notebook usa la zona horaria `America/Argentina/Salta` (UTC−03:00). Para gastos en la categoría `Super` sin categoría padre explícita, asigna `Comida y bebida` a importes menores que `100000` y `Vivienda y artículos para el hogar` a partir de ese importe. Podés cambiar el umbral en `SUPER_THRESHOLD` o indicar la categoría padre en la fila.

La API recibe los movimientos uno por uno. Si la carga se interrumpe, revisá qué quedó registrado en ezBookkeeping y quitá esas filas del lote antes de volver a validarlo. Antes de guardar cambios en Git, restaurá `APPLY_CHANGES = False`, vaciá las listas y limpiá las salidas de las celdas.

## Eliminar movimientos por ID

Cada línea `[CREATED]` muestra el ID devuelto por ezBookkeeping. En **Delete transactions by ID**, pegá los IDs entre comillas en `DELETE_IDS` y ejecutá la celda para revisar la lista. Cambiá `APPLY_DELETIONS` a `True` y volvé a ejecutarla para eliminar. Si la operación se interrumpe, quitá de la lista los IDs marcados `[DELETED]` antes de reintentar.

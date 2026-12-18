# Casación bancaria automática para Odoo

Asistente que propone y concilia movimientos bancarios pendientes con apuntes contables del mismo importe. Si hay varios candidatos, propone el que más se parece (empresa, referencias, fechas) y, opcionalmente, deja elegir a ChatGPT con un prompt versionado y editable desde Odoo.

Una rama por versión de Odoo: `12.0`, `16.0`, `17.0`, `18.0`, `19.0`.

| Rama | Conciliación | Dependencias |
|---|---|---|
| 19.0 | `account_reconcile_oca` (OCA/account-reconcile) | `account_reconcile_oca` (la API se llama con `requests`) |
| 18.0 / 17.0 / 16.0 | `account_reconcile_oca` (OCA/account-reconcile) | `account_reconcile_oca`, librería Python `openai` |
| 12.0 | Widget estándar de Odoo 12 (`process_reconciliation`) | solo `account` (la API se llama con `requests`) |

## Instalación

```bash
cd /ruta/a/addons_extra
git clone -b <rama> <url-del-repo> casacion_bancaria_automatica_repo
# añadir /ruta/a/addons_extra/casacion_bancaria_automatica_repo al addons_path
pip install openai          # ramas 16.0, 17.0 y 18.0
odoo-bin -c <conf> -d <bd> -i casacion_bancaria_automatica --stop-after-init
```

Probar primero en una BD desechable y borrarla al terminar.

## Uso

- Contabilidad → Contabilidad → **Casación bancaria automática**: diarios, fechas de movimientos bancarios y de apuntes (vacías = todas), umbral de confianza para marcar, usar ChatGPT y versión del prompt.
- Ajustes → Facturación → **Casación bancaria automática (ChatGPT)**: clave API, modelo (por defecto `gpt-4o-mini`) y URL base.
- Facturación → Configuración → **Prompts IA de casación bancaria**: versiones del prompt. La versión en uso no se edita: «Nueva versión», editar la copia y «Usar esta versión». Para volver atrás se activa una versión anterior.

## Remesas (19.0.1.3.0)

Un abono o cargo de remesa (adeudos SEPA, recibos domiciliados, órdenes de pago) junta facturas de varias empresas y su concepto no nombra a ninguna. Si el concepto es de remesa:

- Con `account_payment_order` instalado: si el concepto trae el número de una remesa de Odoo (p. ej. `PAY0312`), se proponen sus apuntes (confianza 95). Si no trae el número pero el total de una remesa abierta coincide, se propone esa remesa (75).
- Si no, se buscan combinaciones de facturas abiertas de cualquier empresa (clientes si es un cobro, proveedores si es un pago) que sumen el importe, con vencimiento entre 20 días después y 120 antes del movimiento (máx. 40 facturas). Primero las domiciliadas; las combinaciones equivalentes (mismas empresas e importes) se quedan con las facturas más antiguas, y si hay varias distintas baja la confianza.
- Las «liquidaciones» de la remesa (comisión del banco) no se tratan como remesa.

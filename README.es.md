# Migración Odoo 14 → 19: notas de campo

*🇬🇧 [English version](README.md)*

Notas de una actualización en producción de una instalación de Odoo que hace funcionar cuatro empresas
en tres países — unos 228 módulos instalados, de los cuales 41 eran custom.

La mayoría de las guías de migración te dicen que pruebes en staging y revises las dependencias. Ese
consejo es correcto y no es lo que te hace daño. **Lo que te hace daño es el código que sigue
corriendo, reporta éxito y en silencio no hace nada.**

Estas son las fallas que no lanzaron ninguna excepción. Cada entrada está escrita como
síntoma → causa → solución, porque ese es el orden en que te las vas a encontrar.

> Alcance: Odoo 19 Community + Enterprise, actualizado desde 14.0. La mayoría de las entradas son
> comportamiento del framework y aplican sin importar el hosting; las pocas específicas de Odoo.sh están
> marcadas.

---

## Contenido

**Fallas silenciosas — sin error, comportamiento equivocado**
1. [Un valor por defecto cambió y todo filtro heredado devuelve cero filas](#1-un-valor-por-defecto-cambió-y-todo-filtro-heredado-devuelve-cero-filas)
2. [Una vista de lista nueva secuestró la vista por defecto de un modelo, en todas las compañías](#2-una-vista-de-lista-nueva-secuestró-la-vista-por-defecto-de-un-modelo-en-todas-las-compañías)
3. [El módulo que estás editando no es el que se ejecuta](#3-el-módulo-que-estás-editando-no-es-el-que-se-ejecuta)
4. [Los campos related almacenados se desincronizan en silencio](#4-los-campos-related-almacenados-se-desincronizan-en-silencio)
5. [Tareas programadas que sobrevivieron a su código](#5-tareas-programadas-que-sobrevivieron-a-su-código)

**Reportes y QWeb**

6. [Los reportes se renderizan con los permisos del usuario que imprime](#6-los-reportes-se-renderizan-con-los-permisos-del-usuario-que-imprime)
7. [Parchear una vista en vivo no surte efecto hasta invalidar la caché de plantillas](#7-parchear-una-vista-en-vivo-no-surte-efecto-hasta-invalidar-la-caché-de-plantillas)
8. [Verificar un cambio de plantilla desde el shell da un falso verde](#8-verificar-un-cambio-de-plantilla-desde-el-shell-da-un-falso-verde)
9. [El document layout agrega una grilla a toda tabla de todo reporte](#9-el-document-layout-agrega-una-grilla-a-toda-tabla-de-todo-reporte)

**Cambios de esquema y API**

10. [`account_account.code` ya no es una columna](#10-account_accountcode-ya-no-es-una-columna)
11. [`ir_sequence.number_next` es mentira](#11-ir_sequencenumber_next-es-mentira)
12. [Renombres y eliminaciones menores](#12-renombres-y-eliminaciones-menores)

**Trabajos nocturnos**

13. [Pasos nuevos en crons estándar chocan con supuestos viejos](#13-pasos-nuevos-en-crons-estándar-chocan-con-supuestos-viejos)

[Cómo cazar los que no están en esta lista](#cómo-cazar-los-que-no-están-en-esta-lista)

---

## Fallas silenciosas

### 1. Un valor por defecto cambió y todo filtro heredado devuelve cero filas

**Síntoma.** Código que lleva años funcionando sigue corriendo, sigue reportando éxito y no procesa
nada. Sin traceback, sin advertencia, sin trabajo fallido. Te enteras semanas después porque a un
documento le falta contenido que nadie miraba.

**Causa.** En Odoo 14, una línea que representaba un producto real tenía el `display_type` vacío; los
encabezados de sección y las notas llevaban un valor. Así que la forma idiomática de seleccionar líneas
de producto era:

```python
lines = record.line_ids.filtered(lambda l: not l.display_type)
```

En Odoo 19, las líneas de producto llevan un `display_type` explícito de `'product'`. El filtro de
arriba sigue siendo Python válido, sigue corriendo, y ahora no coincide con **nada**.

**Solución.** Aceptar ambas formas:

```python
lines = record.line_ids.filtered(
    lambda l: not l.display_type or l.display_type == 'product'
)
```

**Por qué importa más de lo que parece.** Este único cambio produjo tres errores sin relación entre sí
en áreas distintas antes de que el patrón se hiciera visible: un PDF que dejó de compactar sus líneas,
una rutina que consolida documentos que superan el límite de líneas de un regulador y dejó de
consolidar, y un formato de ticket que perdió su cuerpo. Misma causa, tres síntomas, cero excepciones.

**Cómo encontrarlos todos.** Busca `display_type` en todo el código y audita cada filtro heredado de
v14. Después generaliza la pregunta: *¿qué otros campos cambiaron su valor por defecto, y sobre cuáles
estaba filtrando?*

---

### 2. Una vista de lista nueva secuestró la vista por defecto de un modelo, en todas las compañías

**Síntoma.** Usuarios de países y compañías que no tienen nada que ver con tu funcionalidad empiezan a
ver columnas que no les hacen sentido. Si la lista es `editable`, un clic perdido escribe en un campo
del que jamás oyeron hablar.

**Causa.** `ir.ui.view._order` es `"priority,name,id"`. Entre dos vistas **primary** del mismo modelo
con la misma prioridad, gana la que ordene antes **alfabéticamente por nombre**. Una vista de lista
primary nueva llamada `stock.picking.gd.libro.list` ordena antes que `stock.picking.list` — `g` antes
que `l` — y se convierte en silencio en la lista por defecto de ese modelo en todo el sistema.

**Solución.** Toda vista primary nueva que no deba convertirse en la por defecto lleva una prioridad
baja explícita:

```xml
<record id="my_special_picking_list" model="ir.ui.view">
    <field name="name">stock.picking.special.list</field>
    <field name="model">stock.picking</field>
    <field name="priority">99</field>   <!-- que nunca gane la por defecto -->
    <field name="arch" type="xml">
        <list editable="bottom" open_form_view="1">
            ...
        </list>
    </field>
</record>
```

Ojo también con `open_form_view="1"`: en una lista `editable`, hacer clic en una fila la edita en línea
en vez de abrir el formulario. Los usuarios lo leen como que el registro está roto.

---

### 3. El módulo que estás editando no es el que se ejecuta

*(Odoo.sh, o cualquier despliegue donde los addons de enterprise y los custom comparten addons-path.)*

**Síntoma.** Arreglas un bug, despliegas y no cambia nada. Agregas logging y nunca aparece. Empiezas a
dudar del despliegue.

**Causa.** Cuando dos módulos comparten nombre técnico, gana el que esté antes en el addons-path. En
Odoo.sh, `src/enterprise` se resuelve **antes** que `src/user`. Si tu módulo custom tiene el mismo
nombre que uno que Enterprise incluye en esta versión, tu módulo entero es código muerto.

**Solución.** Antes de depurar nada, confirma qué archivo cargó realmente el registry:

```python
env['ir.module.module'].search([('name', '=', 'tu_modulo')]).read(['state'])
import odoo.modules.module as m
print(m.get_module_path('tu_modulo'))   # la ruta que de verdad cargó
```

**La lección general.** Tras una actualización mayor, cualquier módulo custom cuyo nombre colisione con
un módulo estándar o enterprise recién incorporado se vuelve invisible. Revisa colisiones de nombre
como parte de la actualización, no como parte de la depuración.

---

### 4. Los campos related almacenados se desincronizan en silencio

**Síntoma.** Dos informes no coinciden sobre los mismos registros, y cada uno es internamente
consistente.

**Causa.** Un campo related almacenado cachea un valor copiado desde otro lado. La actualización puede
cambiar la fuente sin recalcular las copias. Ejemplo: un `company_id` almacenado related a la compañía
de la ubicación — la actualización asignó compañías a las ubicaciones, y los registros dependientes
conservaron `NULL`.

**Solución.** Después de la actualización, y tras cualquier cambio de configuración base, busca la
divergencia activamente en vez de esperarla:

```sql
SELECT count(*)
FROM   stock_quant q
JOIN   stock_location l ON l.id = q.location_id
WHERE  q.company_id IS DISTINCT FROM l.company_id;
```

Escribe el chequeo equivalente para cada campo related almacenado del que dependas. `IS DISTINCT FROM`
y no `!=`, para que también se detecten las diferencias con `NULL`.

---

### 5. Tareas programadas que sobrevivieron a su código

**Síntoma.** Ninguno. Un trabajo corre según lo programado, falla con un `AttributeError` porque el
método ya no existe, y se lo traga. También puedes encontrar trabajos duplicados, donde la actualización
recreó uno desde el XML de datos mientras el registro viejo sobrevivía.

**Solución.** Justo después de la actualización, lista los trabajos que están fallando y los que están
duplicados:

```sql
SELECT id, cron_name, active, failure_count
FROM   ir_cron
WHERE  failure_count > 0
ORDER  BY failure_count DESC;

SELECT cron_name, count(*), array_agg(id)
FROM   ir_cron
GROUP  BY cron_name HAVING count(*) > 1;
```

Después verifica que el método de cada trabajo que quede siga existiendo. Nada los saca a la superficie
por sí solo.

---

## Reportes y QWeb

### 6. Los reportes se renderizan con los permisos del usuario que imprime

**Síntoma.** Un grupo entero de usuarios no puede imprimir un documento. Tú, como administrador, lo
imprimes sin problema. El traceback es un `AccessError` sobre un modelo que aparentemente no tiene nada
que ver con el reporte.

**Causa.** Una plantilla QWeb se renderiza con los derechos del usuario que la solicita. Cualquier
`t-if` o `t-out` que atraviese un many2one hacia un modelo restringido revienta para los usuarios sin
ese grupo — y el desarrollador, que suele ser administrador, nunca lo ve.

Un caso real: `doc.company_id.external_report_layout_id.key`. Ese campo es un many2one a **`ir.ui.view`**,
legible solo por los grupos de Ajustes y Editor de Sitio Web. Todos los vendedores perdieron la
capacidad de imprimir presupuestos durante un día.

**Solución.** Todo salto desde una plantilla hacia la configuración del sistema pasa por `sudo()`:

```xml
<t t-if="doc.company_id.sudo().external_report_layout_id.sudo().key == 'web.external_layout_boxed'">
```

El `web.external_layout` estándar hace exactamente esto — es el patrón a copiar, no a inventar.

**Modelos peligrosos de atravesar desde una plantilla:** `ir.ui.view`, `ir.actions.report`,
`ir.config_parameter`, `ir.sequence`, `certificate.certificate`.

**Cómo probarlo de verdad.** Renderiza tus reportes suplantando usuarios reales no administradores de
cada compañía, en un script, como chequeo de regresión:

```python
for user in env['res.users'].search([('share', '=', False)]):
    try:
        env['ir.actions.report'].with_user(user)._render_qweb_html(report_ref, [doc_id])
    except AccessError as e:
        print(f'{user.login}: {e}')
```

> Antes de "restaurar" un permiso que crees que falta: `access_ir_ui_view_group_user,...,,0,0,0,0` es el
> ACL **estándar** de v19. Revisa `base/security/ir.model.access.csv` en el código del servidor antes de
> concluir que el ACL está roto.

---

### 7. Parchear una vista en vivo no surte efecto hasta invalidar la caché de plantillas

**Síntoma.** Actualizas `arch_db` desde `odoo-bin shell`, haces commit, y el servidor sigue sirviendo la
plantilla vieja — mismo traceback, misma línea — durante todo el tiempo que estés dispuesto a mirarla.

**Causa.** Odoo sirve el QWeb ya compilado en memoria. Escribir el registro no lo recompila.

**Solución.**

```python
env.registry.clear_cache('templates')
env.cr.commit()
env.registry.signal_changes()
```

Confírmalo en el log del servidor:

```
Invalidating caches after database signaling: [… 'templates' …]
```

Un deploy también lo arregla — pero por el reinicio, no por tu código.

---

### 8. Verificar un cambio de plantilla desde el shell da un falso verde

**Síntoma.** Pruebas el arreglo en `odoo-bin shell`, renderiza perfecto, cantas victoria, y el usuario
reporta el mismo error.

**Causa.** El shell recompila el QWeb en cada corrida, así que nunca reproduce lo que está sirviendo un
proceso de servidor de larga vida. No puede fallar como falla producción.

**Solución.** Verifica desde el log del servidor o con un usuario real reintentando. Una descarga de
reporte exitosa se ve como un `POST /report/download` que devuelve **200 con unos cientos de queries y
segundos de trabajo**; el fallo muere en ~14 queries y ~0,01 s. La forma de la línea del log te dice
cuál de los dos te tocó.

---

### 9. El document layout agrega una grilla a toda tabla de todo reporte

**Síntoma.** Tablas de reportes custom aparecen de pronto con bordes que nunca pediste, más artefactos
de líneas finísimas.

**Causa.** Los estilos de tabla del layout (`o_table_boxed`, `o_table_striped`) aplican a toda tabla de
un reporte. Aparte, el reboot de Bootstrap deja `border-style: solid` con ancho 0 en
`thead/tbody/tr/td`, y wkhtmltopdf dibuja esos rectángulos degenerados como líneas fantasma.

**Solución.** Opta por salir con la vía oficial:

```xml
<table class="table o_ignore_layout_styling">
```

**Dos trampas relacionadas de wkhtmltopdf:**

- Puede renderizar un `<thead>` **sin su texto** — te queda una franja vacía donde debería ir el
  encabezado. Si un encabezado sale mudo, ponlo como primera fila normal del `tbody` (negrita y
  `border-bottom` grueso).
- El bloque de totales de enterprise lleva un margen negativo (`mt-n3`) que pega los totales a la última
  fila. Sobrescribe `#total { margin-top: … }`.

---

## Cambios de esquema y API

### 10. `account_account.code` ya no es una columna

Los códigos de cuenta pasaron a ser dependientes de compañía y ahora viven en una columna `jsonb`
indexada por id de compañía.

```sql
-- v14
SELECT code FROM account_account WHERE id = 42;

-- v19
SELECT code_store->>'1' AS code FROM account_account WHERE id = 42;
```

La misma forma aplica a cualquier campo dependiente de compañía (properties), por ejemplo
`property_account_expense_id->>'1'`.

Ya que estás escribiendo SQL contable: filtra los asientos publicados con `aml.parent_state = 'posted'`.

---

### 11. `ir_sequence.number_next` es mentira

**Síntoma.** Diagnosticas un problema de numeración leyendo `number_next`, llegas a una conclusión con
total confianza, y la conclusión está equivocada.

**Causa.** Cuando `implementation = 'standard'`, el valor real vive en una secuencia de PostgreSQL.
`number_next` es una vista desfasada de eso; `number_next_actual` es la verdad.

**Solución.** Lee `number_next_actual`, y **nunca escribas por SQL directo** — un `UPDATE` directo no
toca la secuencia de PostgreSQL, así que ambas se separan. Siempre por el ORM:

```python
seq.write({'number_next': 1234})
```

---

### 12. Renombres y eliminaciones menores

| v14 | v19 |
|---|---|
| `ir.ui.view._render(...)` | `env['ir.qweb']._render(ref, vals)` — devuelve `str`, no `bytes` |
| `invalidate_cache()` | `invalidate_model(fnames)` |
| `_recompute_dynamic_lines()` | eliminado |
| `stock_move.name` (columna) | ya no existe — usar `reference` / `origin` |
| `stock_location.scrap_location` (columna) | ya no existe — scrap y ajuste comparten `usage = 'inventory'` |
| `mail_mail.subject` | vive en `mail_message` |

Además: `certificate_certificate.is_valid` es computado — incluirlo en un `SELECT` rompe la consulta.

---

## Trabajos nocturnos

### 13. Pasos nuevos en crons estándar chocan con supuestos viejos

**Síntoma.** Algo se rompe más de veinticuatro horas después del cambio que lo causó, que es tiempo
suficiente para que dejes de sospechar del cambio.

**Causa.** Las rutinas programadas estándar ganan pasos nuevos entre versiones. En v19, `_quant_tasks`
ganó `_clean_reservations`, que resincroniza las reservas de quants contra las líneas de movimiento. Si
tu diseño viola ese invariante a propósito — por ejemplo, bodegas donde `reserved_quantity` es igual a
`quantity` por diseño — el paso nuevo pelea contra tu modelo todas las noches.

**Solución.** Omite el paso nuevo para los registros que legítimamente rompen el invariante, vía
contexto, en vez de desactivar el trabajo completo:

```python
def _quant_tasks(self):
    return super(StockQuant, self.with_context(skip_reservation_sync=True))._quant_tasks()
```

**La lección general.** Tras una actualización, lee los logs **de la mañana siguiente**, no solo los de
la primera hora. Todo lo que corra de noche reporta un día tarde: scheduler de aprovisionamiento, quant
tasks, cola de correo, facturas recurrentes.

---

## Cómo cazar los que no están en esta lista

Las entradas de arriba son instancias de cinco preguntas que vale la pena hacerle a tu propio código:

1. **¿Sobre qué filtré que pueda haber cambiado su valor por defecto?**
   Los conjuntos de resultados vacíos en silencio son el modo de falla más caro de una actualización.

2. **¿Qué escribí que compite por ser el valor por defecto?**
   Vistas, secuencias, ACLs, layouts. Los empates de prioridad se resuelven con reglas que tú no
   elegiste.

3. **¿Qué corre con los permisos de otra persona?**
   Reportes, páginas de portal, cualquier cosa a la que llegue un no administrador. Pruébalo como ellos,
   en un script.

4. **¿Qué está cacheado, y por quién?**
   Plantillas, el registry, campos computados almacenados, secuencias de PostgreSQL. Escribir la fuente
   no es lo mismo que invalidar la copia.

5. **¿Qué corre solo de noche?**
   Su primer síntoma llega un día tarde, y para entonces nadie lo conecta con el deploy.

Y la regla que está debajo de todas ellas:

> **Trata el silencio como no verificado, no como éxito.** Si una rutina reporta que procesó registros,
> revisa el conteo. Un trabajo que dice "listo" sin haber hecho nada es el estado más caro en el que
> puede estar un sistema.

---

## Contribuir

Si te topas con una falla de Odoo 19 que no lanzó ningún error, un PR agregándola con la misma forma
síntoma → causa → solución es bienvenido. Solo comportamiento del framework — nada de datos de tu
empleador, nombres de clientes ni configuración específica de una instalación.

## Licencia

[MIT](LICENSE) — úsalas como quieras.

---

Escrito por [Sebastián Allende](https://ssebv.github.io) tras actualizar un ERP del que dependen cuatro
empresas, en tres países, sin perder un registro. Más en
[ssebv.github.io/es/writing](https://ssebv.github.io/es/writing/).

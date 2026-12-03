# Portal de seguimiento de folios · demo

Prototipo interactivo del portal donde se da seguimiento a cada equipo de un folio (pedido serie P): decidir si se surte de stock o se fabrica, registrar el avance, pactar la fecha de entrega, ubicar la unidad y confirmar la entrega. Servinet es la fuente de solo lectura de los folios; el inventario de producto terminado (hoy en Excel) se migra al portal.

**Demo en línea:** https://robcasjjf.github.io/portal-folios-demo/

> Prototipo con **datos de ejemplo** (clientes, folios y NIV inventados). La fecha de la demo está simulada al 15/01/2027 para que se vean todos los estados.

## Cómo probarlo

1. **Tablero:** filtra con los recuadros (Por decidir, Atrasadas, En riesgo, Listas…), el tipo de equipo o el responsable, o busca un folio, NIV o cliente.
2. **Surtir de stock:** abre **P-4633** (góndola 3 ejes). El portal sugiere una unidad libre y liberada del inventario; asígnala.
3. **Fabricar:** abre **P-4631** (burrita). No hay en inventario: mándala a fabricar y registra el avance como Torre de control hasta 100%.
4. **Unidad en cuarentena:** abre **P-4634**. Hay una encortinada en stock, pero en cuarentena: no se puede asignar.
5. **Entregar:** abre **P-4602** (lista para entrega): programa la entrega (fecha y modalidad) y confírmala. En **Inventario** la unidad queda como «Entregado a cliente».
6. En cualquier equipo puedes pactar o reprogramar la fecha (con motivo), cambiar responsable y comentar; todo queda en el historial.

Los cambios se guardan en el navegador de cada persona. El botón **Reiniciar demo** regresa todo al inicio.

## Qué se está validando

- La unidad de seguimiento es el **equipo (NIV)**, no el folio.
- Flujo: folio nuevo → **¿hay unidad en stock?** → asignar o fabricar → avance (Torre de control) → lista → entrega programada → entregado.
- Semáforo propuesto: **Atrasado** = pasó la fecha pactada sin entregar · **En riesgo** = faltan 5 días o menos y avance < 70% · **Lista para entrega** = avance 100% o unidad de stock liberada.
- Roles propuestos: Ventas pacta y entrega; Torre de control decide stock o fabricar y registra avance; Producción fabrica.
- Equivalencia entre códigos de Servinet (`FPORTA4020`) y nombres del inventario («Portacontenedor 40-20'»): por armar y validar.

## Alcance del portal real

- Sync nocturno de solo lectura desde Servinet, solo con **pedidos dados de alta desde el 01/12/2026**.
- El Excel «Control de Inventario de Equipos» se migra a Supabase; el portal pasa a ser la fuente del inventario de producto terminado.
- Fase futura (por platicar con el equipo): alerta a Compras cuando se fabrica y faltan materiales.

## Archivos

- `index.html`: el prototipo. Un solo archivo, sin servidor ni librerías; solo carga las tipografías de Google Fonts.
- `proceso/seguimiento-folios-tobe-v2.bpmn`: el proceso TO-BE en BPMN 2.0 (se abre en Camunda Modeler, bpmn.io o Bizagi).

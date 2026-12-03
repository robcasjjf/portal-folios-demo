# Portal de seguimiento de folios · demo

Prototipo interactivo del portal donde se da seguimiento a los equipos de cada folio (pedido serie P): fecha de entrega pactada, reprogramaciones con motivo, estatus de entrega y comentarios, con Servinet como fuente de solo lectura.

**Demo en línea:** https://robcasjjf.github.io/portal-folios-demo/

> Prototipo con **datos de ejemplo** (clientes, folios y NIV inventados). La fecha de la demo está simulada al 15/01/2027 para que se vean todos los estados del semáforo.

## Cómo probarlo

1. En el tablero, filtra por semáforo (los recuadros), tipo de equipo o responsable, o busca un folio, NIV o cliente.
2. Abre un equipo **sin fecha pactada** y pacta una fecha.
3. Abre uno **atrasado** y reprográmalo: pide motivo y comentario, y queda en el historial.
4. Abre **P-4602** (lista para entrega): programa la entrega y confírmala.
5. En cualquier otro equipo usa **«Simular avance +25%»** (panel de Servinet) para llevarlo al 100% y moverlo por el estatus de entrega.

Los cambios se guardan en el navegador de cada persona. El botón **Reiniciar demo** regresa todo al inicio.

## Qué se está validando

- Que la unidad de seguimiento sea el **equipo (NIV)**, no el folio.
- Los pasos de entrega: En producción → Lista para entrega → Entrega programada → Entregado.
- La regla del semáforo propuesta: **Atrasado** = pasó la fecha pactada sin entregar · **En riesgo** = faltan 5 días o menos y el avance es menor a 70% · **Lista para entrega** = orden de producción al 100%.
- Quién pacta y reprograma la fecha (supuesto: Ventas) y los roles de los usuarios.

## Alcance del portal real

- Sync nocturno de solo lectura desde Servinet, solo con **pedidos dados de alta desde el 01/12/2026**.
- Servinet sigue siendo dueño del pedido, la orden de fabricación y la orden de producción; el portal es dueño de la fecha pactada, la entrega y los comentarios.

Un solo archivo (`index.html`), sin servidor ni librerías; solo carga las tipografías de Google Fonts (sin internet usa las del sistema).

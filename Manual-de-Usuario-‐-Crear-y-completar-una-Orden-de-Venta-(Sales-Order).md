<html><head></head><body><h1>InvenTree — Crear y completar una Orden de Venta (Sales Order)</h1>
<hr>
<h2>Concepto previo</h2>
<p>Una <strong>Sales Order (SO)</strong> es la orden formal de venta a un cliente. InvenTree no te deja simplemente "restar stock" y listo — el flujo obliga a pasar por asignación de stock y envío antes de dar la venta por completada. Esto garantiza trazabilidad completa.</p>
<p>El flujo es:</p>
<pre><code>Crear SO → Agregar Line Items → Crear Shipment → Asignar Stock → Completar Shipment → Completar Orden
</code></pre>
<blockquote>
<p>⚠️ Antes de crear una venta, el producto debe estar en stock. Si es un ensamblaje, primero debes completar la Build Order correspondiente.</p>
</blockquote>
<hr>
<h2>Paso 1 — Crear la Sales Order</h2>
<ol>
<li>Ve al módulo de <strong>Ventas</strong> en el menú principal</li>
<li>Crea una nueva Sales Order</li>
<li>Completa los campos del formulario:</li>
</ol>

Campo | Qué es
-- | --
Customer | El cliente al que le vendes (debe existir previamente en el sistema)
Reference | Código de referencia de la orden. InvenTree lo genera automáticamente pero puedes personalizarlo
Description | Descripción opcional de la orden
Start Date | Fecha en que se emite la orden
Target Date | Fecha estimada de entrega. Si se pasa sin completarse, la orden se marca como vencida
Responsible | Usuario responsable de la orden
Notes | Notas internas opcionales

</body></html>
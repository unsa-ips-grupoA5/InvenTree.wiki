<html><head></head><body><h1>InvenTree — Fabricar una parte compuesta por otras partes</h1>
<blockquote>
<p><strong>Público objetivo:</strong> Estudiantes de Ingeniería de Sistemas sin experiencia previa en sistemas de inventario.</p>
</blockquote>
<hr>
<h2>Concepto previo: ¿Qué es una parte ensamblada?</h2>
<p>En InvenTree una parte puede estar <strong>compuesta por otras partes</strong>. Por ejemplo, un producto final que necesita 2 componentes para ser fabricado. A esto se le llama <strong>ensamblaje (Assembly)</strong>.</p>
<p>El flujo completo para fabricarlo y eventualmente venderlo es:</p>
<pre><code>BOM definida → Build Order creada → Salida creada → Stock asignado → Orden completada → Producto en stock → Venta
</code></pre>
<hr>
<h2>Paso 1 — Crear las partes componentes</h2>
<p>Cada parte que forma el ensamblaje debe existir previamente en el sistema. Al crearlas, asegúrate de marcar el campo <strong>Component = activado</strong>. Esto le dice a InvenTree que esa parte puede usarse como sub-componente dentro de un ensamblaje.</p>
<p>Campos clave al crear un componente:</p>
<ul>
<li><strong>Name</strong> — nombre de la parte</li>
<li><strong>Category</strong> — categoría a la que pertenece</li>
<li><strong>Component</strong> ✅ — debe estar activado</li>
</ul>
<hr>
<h2>Paso 2 — Crear la parte ensamblada</h2>
<p>Crea una nueva parte que representará el producto final. Al crearla, activa el campo <strong>Assembly = activado</strong>. Esto habilita la BOM para esa parte.</p>
<p>Campos clave:</p>
<ul>
<li><strong>Name</strong> — nombre del ensamblaje</li>
<li><strong>Category</strong> — su categoría</li>
<li><strong>Assembly</strong> ✅ — debe estar activado</li>
</ul>
<hr>
<h2>Paso 3 — Definir la BOM (Lista de Materiales)</h2>
<p>La BOM le dice al sistema qué componentes y en qué cantidad se necesitan para fabricar <strong>1 unidad</strong> del ensamblaje.</p>
<ol>
<li>Entra al detalle de la parte ensamblada</li>
<li>Ve a la pestaña <strong>BOM</strong></li>
<li>Agrega cada componente con:
<ul>
<li><strong>Part</strong> — el componente a usar</li>
<li><strong>Quantity</strong> — cuánto se necesita por unidad fabricada</li>
<li><strong>Reference</strong> — referencia opcional (ej: dónde va físicamente)</li>
<li><strong>Optional</strong> — si puede omitirse</li>
<li><strong>Consumable</strong> — si está activado, el sistema no trackea su asignación, simplemente lo consume al finalizar</li>
</ul>
</li>
</ol>
<blockquote>
<p>⚠️ La BOM es solo planificación. Todavía no pasa nada en el stock.</p>
</blockquote>
<hr>
<h2>Paso 4 — Crear una Build Order (Orden de Fabricación)</h2>
<p>La Build Order inicia el proceso real de fabricación.</p>
<ol>
<li>Desde la parte ensamblada, crea una nueva <strong>Build Order</strong></li>
<li>Indica cuántas unidades quieres fabricar</li>
<li>El sistema calcula automáticamente cuántos componentes necesitas en total según la BOM</li>
</ol>
<p>Dentro de la Build Order verás estas secciones en el menú izquierdo:</p>

Sección | Qué es
-- | --
Detalles de construcción | Resumen general de la orden
Required Parts | Las partes necesarias según la BOM y su estado
Existencias asignadas | El stock que has asignado para esta fabricación
Existencias consumidas | Lo que ya se consumió al completar
Salidas incompletas | Las unidades en proceso de fabricación
Salidas completadas | Las unidades ya terminadas
Child Build Orders | Sub-órdenes de fabricación relacionadas

</body></html>
<html>
<body>
<!--StartFragment--><h1><strong>Wiki de Buenas Prácticas: Power Automate y Power Fx</strong></h1>
<p><em>Guía para escribir código limpio, mantenerable y eficiente</em></p>
<hr>
<h2><strong>1. Introducción</strong></h2>
<p>Este documento recopila las mejores prácticas para desarrollar soluciones en <strong>Power Automate (Flows)</strong> y <strong>Power Fx</strong> (lenguaje de Power Apps), enfocándose en:</p>
<ul>
<li><strong>Legibilidad del código.</strong></li>
<li><strong>Mantenibilidad a largo plazo.</strong></li>
<li><strong>Consistencia en nombres y estructura.</strong></li>
<li><strong>Documentación efectiva.</strong></li>
</ul>
<hr>
<h2><strong>2. Comentarios en el Código</strong></h2>
<h3><strong>Reglas Básicas</strong></h3>
<p>✔ <strong>Explicar el &quot;por qué&quot;, no el &quot;qué&quot;</strong></p>
<ul>
<li>❌ Mal: <code>// Suma 1 a X</code></li>
<li>✅ Bien: <code>// Incrementa contador por nueva factura (requerido para auditoría)</code></li>
</ul>
<p>✔ <strong>Evitar comentarios redundantes</strong></p>
<ul>
<li>
<p>❌ Mal: <code>// Establece el valor a 10</code></p>

<pre><code>Set(varTotal, 10);
</code></pre>
</li>
</ul>
<p>✔ <strong>Usar secciones para código complejo</strong></p>

<pre><code>// ------ INICIALIZACIÓN DE DATOS ------
ClearCollect(colClientes, Filter(DataSource, Status = &quot;Activo&quot;));

// ------ VALIDACIÓN ------
If(CountRows(colClientes) = 0, Notify(&quot;No hay registros&quot;));
</code></pre>
<h3><strong>Estilo Recomendado</strong></h3>
<ul>
<li><strong>Power Fx</strong>: Comentarios con <code>//</code> para una línea o <code>/* */</code> para bloques.</li>
<li><strong>Power Automate</strong>: Usar notas en pasos o acciones descriptivas.</li>
</ul>
<hr>
<h2><strong>3. Variables y Nomenclatura</strong></h2>
<h3><strong>Convenciones de Nombres</strong></h3>

Tipo | Ejemplo | Prefijo/Sufijo
-- | -- | --
Variable | varUsuarioActual | var
Colección | colProductos | col
Componente | cmbCiudades | cmb (ComboBox)
Función | CalcularTotal() | Verbo + Objeto


<hr>
<h2><strong>6. Ejemplos Comparativos</strong></h2>
<h3><strong>Código Confuso</strong></h3>

<pre><code>Set(x, 5); // Asigna 5
If(x &gt; 3, y = &quot;Aprobado&quot;, y = &quot;Rechazado&quot;);
</code></pre>
<h3><strong>Código Optimizado</strong></h3>

<pre><code>// Evalúa si el puntaje supera el mínimo requerido
Set(varPuntaje, 5);
Set(varResultado, If(varPuntaje &gt; 3, &quot;Aprobado&quot;, &quot;Rechazado&quot;));
</code></pre>
<hr>
<h2><strong>7. Recomendaciones Finales</strong></h2>
<ul>
<li><strong>Power Automate</strong>:
<ul>
<li>Dividir flujos complejos en subflujos.</li>
<li>Usar nombres descriptivos en pasos (ej. &quot;Obtener cliente de SharePoint&quot; vs. &quot;Get item&quot;).</li>
</ul>
</li>
<li><strong>Power Fx</strong>:
<ul>
<li>Evitar funciones anidadas excesivas (usar variables intermedias).</li>
<li>Revisar <a href="https://learn.microsoft.com/en-us/power-platform/power-fx/overview">Documentación oficial de Microsoft</a>.</li>
</ul>
</li>
</ul>
<hr>


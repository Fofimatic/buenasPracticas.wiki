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
<p>powerfx</p>
<p>Copy</p>
<pre><code>Set(varTotal, 10);
</code></pre>
</li>
</ul>
<p>✔ <strong>Usar secciones para código complejo</strong></p>
<p>powerfx</p>
<p>Copy</p>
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
<p>powerfx</p>
<p>Copy</p>
<pre><code>Set(x, 5); // Asigna 5
If(x &gt; 3, y = &quot;Aprobado&quot;, y = &quot;Rechazado&quot;);
</code></pre>
<h3><strong>Código Optimizado</strong></h3>
<p>powerfx</p>
<p>Copy</p>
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
<p><strong>Descarga esta guía en PDF</strong> [<em>Enlace simulado</em>] | <strong>Actualizado: Abril 2024</strong></p>
<hr>
<h3><strong>¿Cómo contribuir?</strong></h3>
<ol>
<li>Usa esta plantilla en tus proyectos.</li>
<li>Reporta inconsistencias al equipo.</li>
<li>Actualiza según nuevas features de Power Platform.</li>
</ol>
<hr>
<p><strong>© Equipo de Power Platform - TuEmpresa</strong></p>
<hr>
<p><strong>Nota</strong>: Este documento es un <em>template</em> completo. Puedes personalizarlo con ejemplos específicos de tu organización. ¿Necesitas ajustar algo?</p>
<!-- notionvc: 041ee09b-b30e-4fe2-8a6d-93c8088627ff --><!--EndFragment-->
</body>
</html># **Wiki de Buenas Prácticas: Power Automate y Power Fx**

*Guía para escribir código limpio, mantenerable y eficiente*

---

## **1. Introducción**

Este documento recopila las mejores prácticas para desarrollar soluciones en **Power Automate (Flows)** y **Power Fx** (lenguaje de Power Apps), enfocándose en:

- **Legibilidad del código.**
- **Mantenibilidad a largo plazo.**
- **Consistencia en nombres y estructura.**
- **Documentación efectiva.**

---

## **2. Comentarios en el Código**

### **Reglas Básicas**

✔ **Explicar el "por qué", no el "qué"**

- ❌ Mal: `// Suma 1 a X`
- ✅ Bien: `// Incrementa contador por nueva factura (requerido para auditoría)`

✔ **Evitar comentarios redundantes**

- ❌ Mal: `// Establece el valor a 10`
    
    powerfx
    
    Copy
    
    ```
    Set(varTotal, 10);
    ```
    

✔ **Usar secciones para código complejo**

powerfx

Copy

```
// ------ INICIALIZACIÓN DE DATOS ------
ClearCollect(colClientes, Filter(DataSource, Status = "Activo"));

// ------ VALIDACIÓN ------
If(CountRows(colClientes) = 0, Notify("No hay registros"));
```

### **Estilo Recomendado**

- **Power Fx**: Comentarios con `//` para una línea o `/* */` para bloques.
- **Power Automate**: Usar notas en pasos o acciones descriptivas.

---

## **3. Variables y Nomenclatura**

### **Convenciones de Nombres**

| **Tipo** | **Ejemplo** | **Prefijo/Sufijo** |
| --- | --- | --- |
| **Variable** | `varUsuarioActual` | `var` |
| **Colección** | `colProductos` | `col` |
| **Componente** | `cmbCiudades` | `cmb` (ComboBox) |
| **Función** | `CalcularTotal()` | Verbo + Objeto |

### **Buenas Prácticas**

✔ **Usar camelCase**: `fechaInicio` (no `fecha_inicio`).

✔ **Evitar abreviaturas ambiguas**:

- ❌ `dtF` → ✅ `fechaFactura`.
    
    ✔ **Variables temporales**: Usar `tmp` o `temp` (ej. `tmpResultado`).
    

---

## **4. Documentación del Código**

### **Estructura Recomendada**

powerfx

Copy

```
/*
   Nombre: btnCalcularTotal
   Descripción: Calcula el total de ventas y actualiza el panel de resumen.
   Dependencias: colVentas, varImpuesto
   Autor: Equipo Finanzas - 2024
*/
```

### **En Power Automate**

- **Descripción de pasos**: Usar el campo "Description" en cada acción.
- **Notas globales**: Agregar un paso "Initialize variable" con meta-información.

---

## **5. Nomenclatura de Componentes**

| **Componente** | **Ejemplo** | **Regla** |
| --- | --- | --- |
| **ComboBox** | `cmbPaises` | `cmb` + Nombre lógico |
| **Button** | `btnGuardar` | `btn` + Acción |
| **Gallery** | `galProductos` | `gal` + Contenido |
| **Label** | `lblMensajeError` | `lbl` + Propósito |

---

## **6. Ejemplos Comparativos**

### **Código Confuso**



```
Set(x, 5); // Asigna 5
If(x > 3, y = "Aprobado", y = "Rechazado");
```

### **Código Optimizado**



```
// Evalúa si el puntaje supera el mínimo requerido
Set(varPuntaje, 5);
Set(varResultado, If(varPuntaje > 3, "Aprobado", "Rechazado"));
```

---

## **7. Recomendaciones Finales**

- **Power Automate**:
    - Dividir flujos complejos en subflujos.
    - Usar nombres descriptivos en pasos (ej. "Obtener cliente de SharePoint" vs. "Get item").
- **Power Fx**:
    - Evitar funciones anidadas excesivas (usar variables intermedias).
    - Revisar [[Documentación oficial de Microsoft](https://learn.microsoft.com/en-us/power-platform/power-fx/overview)](https://learn.microsoft.com/en-us/power-platform/power-fx/overview).

---

**Descarga esta guía en PDF** [*Enlace simulado*] | **Actualizado: Abril 2024**

---

### **¿Cómo contribuir?**

1. Usa esta plantilla en tus proyectos.
2. Reporta inconsistencias al equipo.
3. Actualiza según nuevas features de Power Platform.

---

**© Equipo de Power Platform - TuEmpresa**

---

**Nota**: Este documento es un *template* completo. Puedes personalizarlo con ejemplos específicos de tu organización. ¿Necesitas ajustar algo?
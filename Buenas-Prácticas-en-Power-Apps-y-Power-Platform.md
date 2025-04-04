
# Wiki de Buenas Prácticas en Power Apps y Power Platform

## 1. Home / Introducción

Bienvenido a la wiki de Buenas Prácticas para el desarrollo en Power Apps y Power Platform. Este documento recopila recomendaciones, ejemplos y guías que facilitarán la creación de aplicaciones responsivas, escalables y de fácil mantenimiento. Se incluyen pautas para el diseño en Canvas, configuración de variables globales en el `OnStart`, uso de colecciones para pruebas y producción, nomenclatura consistente, consideraciones de delegación en consultas y la importancia de realizar pruebas y supervisiones automatizadas.

---

## 2. Buenas Prácticas en Power Apps

### 2.1 Diseño y Responsividad

- **Aplicaciones Responsivas y Pantalla Completa:**  
  Todo desarrollo en Canvas Apps debe ser responsivo, utilizando el modo pantalla completa para asegurar la correcta visualización en dispositivos de distintos tamaños.

- **Uso de Plantillas:**  
  Se recomienda emplear la plantilla “Screen” para la creación de pantallas, evitando usar plantillas como “Black” que pueden no ajustarse a los lineamientos visuales establecidos.

![image](https://github.com/user-attachments/assets/39ab106a-a927-4dbd-8259-7190bdc57bdb)


### 2.2 Configuración Inicial en OnStart

Para darle consistencia al formato y parametrizar una paleta de colores, es ideal configurar las variables globales en el `OnStart`. A modo de ejemplo, se puede iniciar la aplicación con la siguiente configuración:

```powerfx
// < configuración básica >
Set(fondo, RGBA(252,212,42,1));         // Color de fondo
Set(saludo, "Hola, " & User().FullName);   // Saludo en el header
Set(cargo, Office365Users.MyProfile().JobTitle);         // Cargo del usuario
Set(telefono, Office365Users.MyProfile().TelephoneNumber); // Teléfono del usuario
Set(celular_corporativo, Office365Users.MyProfile().BusinessPhones); // Teléfono corporativo
Set(celular_personal, Office365Users.MyProfile().mobilePhone); // Teléfono personal
Set(firma_rrhh, "https://i.postimg.cc/V6jhZfq8/firma-en-digital.png"); // Firma digital de RRHH
Set(responsableRRHH, LookUp('Empleados Base de datos', RRHH.Value = "SI", 'NOMBRE - APELLIDO')); // Responsable de RRHH
// </ configuración básica >
```

Cada bloque de código debe estar precedido de información del desarrollador, por ejemplo:

```powerfx
// Desarrollador: Franklin Antonio Ramirez Herazo
// Correo: franklinramirez07@hotmail.com - framirez@comunit.co
// Teléfono: 3004882985
// Nombre del proyecto: Intranet Comun It
// Versión del código: V.2.0
// Fecha de última edición: [Fecha]
// ----------------------------------------------------------------------------------------------------------------------------
```

### 2.3 Manejo de Colecciones en Desarrollo y Producción

En ambiente de desarrollo, se recomienda utilizar **colecciones** para simular la conexión con las fuentes de datos, de modo que se eviten errores de dependencia. Una vez que se avance a ambientes de pruebas o producción, estas colecciones deben reemplazarse por las conexiones reales (por ejemplo, a listas de SharePoint).

#### Ejemplo de Código:  
**Modo Desarrollo (Uso de Colecciones):**

```powerfx
// En el OnStart se crea la colección de prueba
ClearCollect(colClientes, 
    [
        {ID: 1, Nombre: "Cliente A", Estado: "Activo"},
        {ID: 2, Nombre: "Cliente B", Estado: "Activo"}
    ]
);
```

**Modo Producción (Uso de SharePoint):**

```powerfx
// En el OnStart se asigna la conexión a la lista de SharePoint
ClearCollect(colClientes, SharePointListClientes);
```

Esta práctica garantiza que durante el desarrollo se minimicen errores y se puedan realizar pruebas de forma aislada, mientras que en producción se utiliza la fuente de datos definitiva.

### 2.4 Variables de Componentes y Clear Code

Para mantener la consistencia y facilitar el mantenimiento del código, se deben crear variables para definir propiedades comunes (colores, tamaños, textos, etc.) y reutilizarlas en todos los componentes.

#### Ejemplo para Botones:

```powerfx
// < botones >
Set(ratio_bordes, 10);  // Tamaño del borde
Set(mostrar, "SOLICITAR"); // Texto a mostrar
// </ botones >
```

### 2.5 Propiedades de Elementos y Nomenclatura

- **Evitar nombres genéricos:**  
  Asigne nombres descriptivos a los controles. Por ejemplo, en lugar de `TextInput1`, utilizar `txtNombreCliente`.

#### Ejemplo:

```powerfx
// Incorrecto:
TextInput1.Text

// Correcto:
txtNombreCliente.Text
```

### 2.6 Delegación y Buenas Prácticas en Bases de Datos

La delegación se convierte en un aspecto crítico para evitar errores en consultas a grandes bases de datos. Se recomienda trabajar siempre con colecciones para pruebas y, una vez validado el comportamiento, migrar a la fuente de datos real. De esta forma se asegura que las funciones delegables sean utilizadas correctamente y se minimicen los errores de carga.

**Recomendación:**  
- Al realizar consultas, asigna los resultados a una colección para facilitar la manipulación y evitar límites de delegación.
- Verifica siempre la documentación de Microsoft para entender cuáles funciones son delegables para cada fuente de datos.

---

## 3. QA y Pruebas Automáticas

### 3.1 App Checker

El **App Checker** es una herramienta esencial que se debe utilizar para garantizar la calidad del código antes de publicar la aplicación. Las siguientes recomendaciones deben tenerse en cuenta:

- **Prueba de Fuego:**  
  Realizar una primera prueba completa para asegurarse de que App Checker no detecte errores críticos.
  
- **Pruebas Automatizadas:**  
  Se deben programar pruebas automáticas periódicas para evaluar el comportamiento de la aplicación y detectar problemas potenciales a lo largo del ciclo de vida del desarrollo.

**Ejemplo de Recomendación en App Checker:**

> "Antes de la publicación, se debe ejecutar App Checker y asegurar que la aplicación no presente errores críticos. En caso de encontrar advertencias, se debe documentar y corregir cada una antes de avanzar al siguiente entorno."

### 3.2 Supervisión y Pruebas

Es fundamental contar con un apartado de supervisión que permita:
- Monitorear el rendimiento de la aplicación.
- Revisar logs y detectar incidencias.
- Programar pruebas periódicas automatizadas que permitan evaluar tanto la calidad del código como la funcionalidad general.

Para más detalles y buenas prácticas sobre monitoreo y pruebas, se recomienda revisar la [documentación oficial de Microsoft](https://learn.microsoft.com/es-es/power-apps/guidance/coding-guidelines/monitoring-testing).

---

## 4. Integración con la Versión Anterior: Power Fx y Power Automate

### 4.1 Introducción

Este documento recopila las mejores prácticas para desarrollar soluciones en Power Automate (Flows) y Power Fx, enfocándose en:
- Legibilidad del código.
- Mantenibilidad a largo plazo.
- Consistencia en nombres y estructura.
- Documentación efectiva.

### 4.2 Comentarios en el Código

**Reglas Básicas:**
- **Explicar el "por qué", no el "qué":**  
  - ❌ Mal: `// Suma 1 a X`  
  - ✅ Bien: `// Incrementa contador por nueva factura (requerido para auditoría)`

- **Evitar comentarios redundantes:**  
  - ❌ Mal: `// Establece el valor a 10`  
    `Set(varTotal, 10);`

- **Uso de secciones para código complejo:**

```powerfx
// ------ INICIALIZACIÓN DE DATOS ------
ClearCollect(colClientes, Filter(DataSource, Status = "Activo"));

// ------ VALIDACIÓN ------
If(CountRows(colClientes) = 0, Notify("No hay registros"));
```

### 4.3 Variables y Nomenclatura

**Convenciones de Nombres:**

| Tipo        | Ejemplo                       | Prefijo/Sufijo        |
|-------------|-------------------------------|-----------------------|
| Variable    | `varUsuarioActual`            | `var`                 |
| Colección   | `colProductos`                | `col`                 |
| Componente  | `cmbCiudades`                 | `cmb` (ComboBox)      |
| Función     | `CalcularTotal()`             | Verbo + Objeto        |

### 4.4 Ejemplos Comparativos

- **Código Confuso:**

```powerfx
Set(x, 5); // Asigna 5
If(x > 3, y = "Aprobado", y = "Rechazado");
```

- **Código Optimizado:**

```powerfx
// Evalúa si el puntaje supera el mínimo requerido
Set(varPuntaje, 5);
Set(varResultado, If(varPuntaje > 3, "Aprobado", "Rechazado"));
```

### 4.5 Recomendaciones Finales

- **Para Power Automate:**  
  - Dividir flujos complejos en subflujos.
  - Usar nombres descriptivos en cada paso (por ejemplo, "Obtener cliente de SharePoint" en lugar de "Get item").

- **Para Power Fx:**  
  - Evitar funciones anidadas excesivas (utilizar variables intermedias).
  - Revisar la documentación oficial de Microsoft para mantenerse actualizado con las mejores prácticas.

---

## 5. Conclusión

Este compendio de buenas prácticas para Power Apps y Power Platform es una guía dinámica que debe actualizarse conforme evolucionen las tecnologías y los requerimientos del negocio. La adopción de estas pautas ayudará a mantener un código limpio, escalable y fácil de mantener, garantizando la calidad y el rendimiento de las aplicaciones a lo largo del tiempo.

Se recomienda a todo el equipo de desarrollo adoptar estas prácticas y actualizar constantemente la documentación para reflejar nuevas experiencias y aprendizajes.

---

**Nota:**  
El uso correcto de colecciones durante la fase de desarrollo, la adecuada configuración de variables en el `OnStart`, la estandarización en nombres y la aplicación de herramientas como App Checker son claves para evitar errores y asegurar la calidad del producto final.

Esta wiki es un documento vivo y se espera que evolucione junto con las mejores prácticas y estándares de desarrollo en el ecosistema Power Platform.

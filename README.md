# Restaurante_Exam
🚀 Características
Menú Predefinido: Carga un menú inicial con al menos seis platos y sus precios en un HashMap.

Toma de Pedidos: Permite a los usuarios ingresar los nombres de los platos de su elección en un bucle while hasta que escriban "FIN".

Validación de Entradas:

Verifica que los platos ingresados existan en el menú.

Asegura que la entrada solo contenga letras y espacios para evitar datos inválidos.

Manejo de Excepciones: Utiliza un bloque try-catch para gestionar errores de manera controlada. Las excepciones incluyen:

PlatoNoEncontradoException: Se lanza si un plato no existe en el menú.

IllegalStateException: Se lanza si el usuario finaliza el pedido sin haber seleccionado ningún plato.

InputMismatchException: Se lanza si la entrada contiene caracteres no válidos (como números o símbolos).

Cálculos Financieros:

Calcula el total de la orden.

Aplica descuentos (10% si el total es superior a $50,000 y 15% si es superior a $100,000).

Calcula el precio promedio de los platos en la orden.

🛠️ Requisitos
Java Development Kit (JDK) 8 o superior.

Un editor de código o IDE (como IntelliJ IDEA, VS Code o Eclipse).

💻 Uso
Clona el repositorio o copia el código en tu entorno de desarrollo.

Compila el archivo Main.java.

Ejecuta la clase Main.

El programa mostrará el menú del restaurante y te pedirá que ingreses los platos que deseas ordenar.

Ejemplo de interacción:

Bash

BIENVENIDO AL RESTAURANTE EL DONDE DORA
Conoce nuestro menu:
🌭🌭sopa de piraña - $15500.0
🌭🌭ensalada de remolacha - $17000.0
...
Escribe el nombre del plato que deseas ordenar. Escribe 'FIN' para terminar.
Plato: sopa de piraña
Plato: pizza de hongos
Plato: FIN

--- Resumen del Pedido ---
✅ sopa de piraña
✅ pizza de hongos
-------------------------
Total sin descuento: $28000.00
Total a pagar (con descuento): $28000.00
Promedio de precios de la orden: $14000.00
-------------------------
📂 Estructura del Código
El código está contenido en un solo archivo Main.java e incluye:

Una clase Main con el método main que contiene la lógica principal del programa.

Una clase PlatoNoEncontradoException para gestionar errores específicos del negocio.

Funciones estáticas (calcularTotal, aplicarDescuento, calcularPromedio) para una mejor organización del código.

Una función utilitaria (contieneSoloLetrasYEspacios) para validar la entrada del usuario.

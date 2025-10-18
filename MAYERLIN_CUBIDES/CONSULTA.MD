### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.
* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[1.1. ¿Qué es el Call Stack en JavaScript?

El Call Stack (o pila de llamadas) es una estructura de datos que usa JavaScript para llevar el control de qué funciones se están ejecutando y en qué orden.
JavaScript es single-threaded, es decir, ejecuta una sola cosa a la vez. Por eso, necesita una forma de recordar en qué punto del programa está, especialmente cuando una función llama a otra.

🧠 Cómo funciona

Cuando llamas una función, se apila (se añade) en el Call Stack.

Si esa función llama a otra, la nueva se pone encima de la anterior.

Cuando una función termina, se desapila (se elimina de la pila).

El motor de JavaScript siempre ejecuta la función que está arriba de la pila.

🔧 Ejemplo simple:
function uno() {
  dos();
}

function dos() {
  tres();
}

function tres() {
  console.log("Ejecutando función tres");
}

uno();

🧩 Orden del Call Stack:

uno() entra → se apila.

uno() llama a dos() → se apila dos().

dos() llama a tres() → se apila tres().

tres() se ejecuta y termina → se desapila.

dos() termina → se desapila.

uno() termina → se desapila.

🪜 Analogía del mundo real:

Imagina el Call Stack como una pila de platos en una cocina:

Cada vez que un chef empieza una nueva tarea (una función), coloca un plato encima.

Si esa tarea necesita otra sub-tarea, añade otro plato arriba.

Solo puede trabajar en el plato que está en la cima.

Cuando termina, quita el plato superior.

👉 Si sigues poniendo platos sin sacar ninguno, la pila crece hasta que se cae: eso es lo que ocurre con el error del stack overflow.

1.2. ¿Qué significa Maximum call stack size exceeded?

Este error aparece cuando la pila de llamadas (Call Stack) se llena demasiado, normalmente por una recursión infinita (una función que se llama a sí misma sin detenerse).

🧨 Ejemplo de cómo provocarlo:

function explota() {
  explota(); // La función se llama a sí misma sin condición de salida
}

explota();

🧩 ¿Qué pasa aquí?

explota() se llama.

Dentro de ella, se vuelve a llamar a explota().

Otra vez… y otra vez… sin fin.

Cada llamada se apila sin llegar nunca a desapilar ninguna.

Finalmente, el navegador o el motor de JavaScript lanza el error:

Uncaught RangeError: Maximum call stack size exceeded

💥 En palabras simples: la pila se desbordó porque nunca se detuvo de crecer.

 ]** 



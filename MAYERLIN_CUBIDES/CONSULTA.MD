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

 ### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[2.1.Un callback en JavaScript es una función que se ejecuta después de que otra termina su tarea. Sirve para que el programa espere a que algo ocurra antes de seguir con lo siguiente, especialmente cuando las tareas tardan un poco, como al pedir datos a un servidor. Es como lavar un plato: primero lo mojas, luego aplicas jabón y después lo enjuagas; cada paso depende del anterior. ]**

**[2.2.  ]**

Callback Hell o Pyramid of Doom

El término “Callback Hell” (también conocido como “Pyramid of Doom”) describe una situación en la que hay demasiadas funciones callback anidadas unas dentro de otras, haciendo que el código se vuelva difícil de leer, mantener y depurar. Esto ocurría comúnmente en JavaScript antes de la introducción de las Promises y async/await, cuando se usaban callbacks para manejar operaciones asíncronas.

🧩 Ejemplo de Callback Hell

getUser(1, function(user) {
  getPosts(user.id, function(posts) {
    getComments(posts[0].id, function(comments) {
      getLikes(comments[0].id, function(likes) {
        console.log("Likes:", likes);
      });
    });
  });
});
En este ejemplo, cada función depende de la anterior y se anida dentro de ella, creando una estructura de sangrías que se asemeja a una “pirámide”.
Esto es problemático porque complica la lectura, el manejo de errores y el mantenimiento del código a medida que el proyecto crece.

✅ Versión mejorada con Promises y async/await
Con Promises:

fetchUser()
  .then(user => fetchPosts(user.id))
  .then(posts => fetchComments(posts[0].id))
  .then(comments => console.log("Comments:", comments))
  .catch(error => console.error("Error:", error));

Con async/await:

async function mostrarDatos() {
  try {
    const user = await fetchUser();
    const posts = await fetchPosts(user.id);
    const comments = await fetchComments(posts[0].id);
    console.log("Comments:", comments);
  } catch (error) {
    console.error("Error:", error);
  }
}

mostrarDatos();



🎯 Conclusión: El Callback Hell es un problema común en JavaScript al trabajar con código asíncrono, pero no es algo con lo que tengas que vivir. Al adoptar Promises y Async/Await, puedes evitar la "Pirámide de la Perdición" y hacer tu código más legible, mantenible y eficiente**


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


### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.

Una API es como un puente o mensajero que permite que dos programas se comuniquen y compartan información. Por ejemplo, una app del clima usa una API para pedir los datos del tiempo a otro servicio sin tener que saber cómo funciona por dentro.

* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.

Una API REST es una interfaz que permite la comunicación entre aplicaciones a través de internet usando reglas simples basadas en HTTP. Utiliza métodos como GET, POST, PUT y DELETE, y normalmente envía los datos en formato JSON.

* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?

Un endpoint es una dirección específica de una API usada para acceder a cierta información.
En https://rickandmortyapi.com/api/character/2, el endpoint es /api/character/2 y devuelve los datos del personaje con ID 2, como su nombre, estado, especie y origen.


* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.

Herramientas como Postman o Thunder Client se utilizan para probar y trabajar con APIs.
Permiten enviar solicitudes (como GET, POST, PUT, DELETE) a una API y ver de inmediato las respuestas que devuelve, sin necesidad de escribir código.

Su función principal en el desarrollo de software es ayudar a los programadores a verificar que una API funciona correctamente, revisar los datos que envía o recibe y detectar errores antes de integrar la API en una aplicación.


* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    
* **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**Propósito:** Indican que la solicitud fue recibida y el servidor continúa procesándola.
**Ejemplo**: 100 Continue → El servidor recibió los encabezados y el cliente puede seguir enviando el resto de la solicitud.
    
* **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**Propósito**: Indican que la solicitud se realizó correctamente.
**Ejemplo**: 200 OK → Todo salió bien; el servidor devolvió la respuesta solicitada.

* **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**Propósito**: Indican que el cliente debe realizar una acción adicional para completar la solicitud (por ejemplo, ir a otra URL).
**Ejemplo**: 301 Moved Permanently → El recurso fue movido de forma permanente a una nueva dirección.

* **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**Propósito**: Indican que la solicitud del cliente tiene un error (mal escrita, no autorizada, etc.).
**Ejemplo**: 404 Not Found → El servidor no encontró el recurso solicitado.

* **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**Propósito**: Indican que el error proviene del servidor, aunque la solicitud del cliente era válida.
**Ejemplo**: 500 Internal Server Error → El servidor encontró un problema inesperado al procesar la solicitud.

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[4.1**. Una **Promesa** (Promise) en JavaScript es un objeto que representa la eventual finalización o el fracaso de una operación asíncrona.
Permite manejar tareas que tardan en completarse (como solicitudes a una API o lectura de archivos) sin bloquear el resto del código.

**Estados de una Promesa:**

**pending (pendiente)**:
La promesa está en proceso; aún no se sabe si tendrá éxito o fallará.
→ Ejemplo: se envió la solicitud, pero aún no llega la respuesta.

**fulfilled (cumplida)**:
La operación se completó correctamente y la promesa devuelve un resultado.
→ Ejemplo: la API respondió con los datos esperados.

**rejected (rechazada)**:
Ocurrió un error o la operación falló.
→ Ejemplo: el servidor no respondió o hubo un error de conexión.]**

**4.2.** Las promesas resuelven el problema del **“Callback Hell”** al permitir escribir código asíncrono de forma más ordenada y legible, evitando la anidación excesiva de funciones.
En lugar de tener muchos callbacks dentro de otros, **las promesas** encadenan acciones con métodos específicos:

**.then() →** Se ejecuta cuando la promesa se cumple (fulfilled). Recibe el resultado exitoso.

**.catch() →** Se ejecuta si la promesa falla (rejected). Maneja los errores de forma clara.

**.finally() →** Se ejecuta siempre, sin importar si la promesa fue cumplida o rechazada (por ejemplo, para limpiar recursos o mostrar un mensaje final).

👉 **En resumen**: las promesas organizan mejor el flujo asíncrono, haciendo el código más fácil de leer y mantener.

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ **5.1.** Las palabras clave async y await simplifican el uso de promesas en JavaScript.
**async** indica que una función devuelve una promesa y **await** detiene su ejecución hasta que la promesa se resuelva.
Hacen el código más claro y fácil de leer que usando .then() y .catch().]**

**5.2.** Cuando se dice que **async/await** es “azúcar sintáctico”, se quiere decir que no cambia cómo funcionan las promesas, solo hace que el código sea más fácil de leer y escribir.
Es como una forma más ordenada de hacer lo mismo que ya hacían las promesas tradicionales.

**5.3.**
// Simulación de una promesa (como en el ejemplo anterior)
function obtenerDatos() {
  return new Promise((resolve, reject) => {
    const exito = true; // cambia a false para probar el error
    setTimeout(() => {
      if (exito) {
        resolve("✅ Datos obtenidos correctamente");
      } else {
        reject("❌ Error al obtener los datos");
      }
    }, 2000);
  });
}

// Versión con async/await
async function ejecutar() {
  try {
    const resultado = await obtenerDatos(); // espera a que la promesa se resuelva
    console.log(resultado);
  } catch (error) {
    console.error(error); // maneja el error si la promesa fue rechazada
  } finally {
    console.log("Proceso finalizado");
  }
}

// Ejecutar la función
ejecutar();

**Explicación breve:**

**await** detiene la ejecución hasta que la promesa termine (éxito o error).

**try** contiene el código que puede fallar.

**catch** captura el error si ocurre.

**finally** se ejecuta siempre, sin importar el resultado.
# Guía de Ejercicios Progresivos de JavaScript

## Conjunto 1 — Fundamentos y tipos
**Ejercicios**
- Declara variables con `var`, `let` y `const`, e intenta reasignarlas.
- Determina el tipo de varios valores (número, string, boolean, `null`, `undefined`, objeto, array).
- Convierte entre tipos: número↔string↔boolean.
- Evalúa truthy/falsy de distintos valores.

**Comandos útiles**
- `var`, `let`, `const`: declaración de variables (alcance y reasignación).
- `typeof`: obtener el tipo de un valor.
- `Number()`, `String()`, `Boolean()`: conversión explícita de tipos.
- Coerción implícita (operadores `+`, `==`, `===`): combinaciones y comparaciones.

---

## Conjunto 2 — Operadores y control de flujo
**Ejercicios**
- Calcula operaciones básicas (suma, resta, módulo) y prioriza con paréntesis.
- Crea una función que determine si un número es par/impar.
- Escribe condiciones anidadas para clasificar un número (negativo, cero, positivo).
- Recorre del 1 al 100 e imprime múltiplos de 3 y 5 con reglas diferentes.

**Comandos útiles**
- Operadores aritméticos: `+ - * / % **`.
- Operadores lógicos/comparación: `&& || !`, `==`, `===`, `>`, `>=`, etc.
- `if / else if / else`, `switch`.
- Bucles: `for`, `while`, `do...while`.
- `continue`, `break`.

---

## Conjunto 3 — Strings
**Ejercicios**
- Invierte un string manualmente (sin `.reverse()`).
- Cuenta vocales y consonantes en una frase.
- Normaliza un texto: mayúsculas, minúsculas, quitar espacios repetidos.
- Verifica si una frase es palíndromo (ignorando espacios y tildes).

**Comandos útiles**
- `.length`, `.toLowerCase()`, `.toUpperCase()`, `.trim()`, `.includes()`, `.indexOf()`, `.slice()`, `.substring()`, `.replace()`, `.replaceAll()`, `.split()`, `.join()`.
- Expresiones regulares: `/.../`, `.test()`, `.match()`.

---

## Conjunto 4 — Arrays (básico)
**Ejercicios**
- Agrega, quita y consulta elementos (inicio/fin).
- Suma todos los números de un array.
- Filtra los números pares de un array.
- Ordena alfabéticamente y numéricamente.

**Comandos útiles**
- `.push()`, `.pop()`, `.unshift()`, `.shift()`.
- `.includes()`, `.indexOf()`, `.lastIndexOf()`.
- `.sort()`, `.reverse()`.
- `.slice()`, `.splice()`.
- `for`, `for...of`.

---

## Conjunto 5 — Arrays (funcional)
**Ejercicios**
- Genera un nuevo array con cada número multiplicado por 2.
- Filtra objetos por condición (edad > X).
- Reduce una colección a un total.
- Encadena map→filter→reduce.

**Comandos útiles**
- `.map()`, `.filter()`, `.reduce()`.
- `.some()`, `.every()`.
- Spread operator `[...arr]`.

---

## Conjunto 6 — Objetos y desestructuración
**Ejercicios**
- Extrae propiedades con desestructuración.
- Combina dos objetos sin mutar originales.
- Convierte array de objetos en array de nombres.
- Accede de forma segura a propiedades anidadas.

**Comandos útiles**
- Desestructuración `{ a, b: aliasB = valorDef }`, `[primero, , tercero]`.
- Propiedades computadas `{ [clave]: valor }`.
- Spread/rest `{ ...obj }`, `function f(...args)`.
- Encadenamiento opcional `obj?.prop?.sub`.

---

## Conjunto 7 — Funciones, scope y closures
**Ejercicios**
- Función closure que acumule un contador.
- Diferencia `var` vs `let` en bucles.
- Función que configure un multiplicador.
- Funciones flecha vs funciones normales.

**Comandos útiles**
- Declaración/expresión de función.
- Scope y hoisting.
- `this`, `bind`, `call`, `apply`.
- Closures.

---

## Conjunto 8 — Manejo del DOM
**Ejercicios**
- Cambia texto de `<p>` al hacer clic.
- Inserta `<li>` en `<ul>` desde `<input>`.
- Cambia color de fondo con `<input type="color">`.
- Cuenta caracteres en `<textarea>`.

**Comandos útiles**
- `getElementById`, `querySelector`.
- `createElement`, `.appendChild`, `.classList`.
- `.addEventListener()`.
- `event.preventDefault()`.

---

## Conjunto 9 — Asincronía
**Ejercicios**
- Simula petición con `setTimeout` (callback).
- Repite con Promesas.
- Repite con `async/await`.
- Contador cada segundo hasta 10s.

**Comandos útiles**
- `setTimeout`, `setInterval`, `clearInterval`.
- Promesas, `.then()`, `.catch()`.
- `async`/`await`, `try/catch`.

---

## Conjunto 10 — Fetch y APIs
**Ejercicios**
- GET y procesar JSON.
- Mostrar lista en pantalla.
- Manejar estados (cargando, éxito, error).
- POST con datos.

**Comandos útiles**
- `fetch(url, { method, headers, body })`.
- `.ok`, `.status`, `.json()`.
- Cabeceras.
- `JSON.stringify`, `JSON.parse`.

---

## Conjunto 11 — POO
**Ejercicios**
- Clase `Persona` con método.
- Clase `CuentaBancaria`.
- Herencia `CuentaAhorro`.
- Clase `Producto` con getter/setter.

**Comandos útiles**
- `class`, `constructor`.
- `extends`, `super`.
- `get` / `set`.
- Métodos estáticos.

---

## Conjunto 12 — Módulos
**Ejercicios**
- Divide código en módulos.
- Exporta/importa funciones.
- Módulo API y módulo UI.
- Índice que orqueste.

**Comandos útiles**
- `export`, `export default`, `import`.
- Export nombrada vs por defecto.
- Estructura carpetas.

---

## Conjunto 13 — Errores y validaciones
**Ejercicios**
- Valida datos de entrada.
- Lanza errores personalizados.
- Función robusta con valor seguro.

**Comandos útiles**
- `try/catch/finally`.
- `throw new Error()`.
- Valores por defecto, `||`, `??`.

---

## Conjunto 14 — Utilidades avanzadas
**Ejercicios**
- Formatea números y fechas.
- Usa `localStorage`.
- `URLSearchParams`.

**Comandos útiles**
- `Intl.NumberFormat`, `Intl.DateTimeFormat`.
- `localStorage.getItem/setItem`.
- `URL`, `URLSearchParams`.

---

## Conjunto 15 — Patrones y buenas prácticas
**Ejercicios**
- Refactoriza función larga.
- Implementa patrón módulo.
- Separa lógica negocio/UI.

**Comandos útiles**
- Patrones Module, Factory.
- SRP, DRY, KISS.
- Funciones puras, nombres descriptivos.

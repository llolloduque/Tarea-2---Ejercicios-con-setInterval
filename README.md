# Tarea-2---Ejercicios-con-setInterval
# Ejercicios de JavaScript - setInterval y DOM

## Alumno:
- Nombre del alumno: Adrian duque bonilla

---

## Descripción

Este repositorio contiene 5 ejercicios de JavaScript centrados en el uso de `setInterval`, `clearInterval` y manipulación del DOM.

Cada ejercicio está en un archivo HTML independiente.

---

## 📌 Ejercicio 1: Reloj en tiempo real

**Archivo:** `ejercicio1.html`

### Enunciado:

Crear un párrafo con id `"reloj"` que muestre la hora actual del sistema y se actualice automáticamente cada segundo.

El reloj debe:

- Iniciarse automáticamente al cargar la página
- Actualizarse cada 1000 ms (1 segundo)
- No requerir botones para funcionar

---

## 📌 Ejercicio 2: Cuenta atrás con parada

**Archivo:** `ejercicio2.html`

### Enunciado:

Crear una cuenta atrás que empiece desde 10 y llegue hasta 0.

Requisitos:

- Mostrar el número en un párrafo
- Al llegar a 0 debe mostrar el texto `"¡Tiempo!"`
- Debe detener el intervalo automáticamente
- Incluir dos botones:
  - Iniciar
  - Parar

---

## 📌 Ejercicio 3: Texto parpadeante

**Archivo:** `ejercicio3.html`

### Enunciado:

Crear un párrafo que simule un efecto de parpadeo.

Requisitos:

- El texto debe alternar entre visible e invisible cada 500 ms
- Usar `setInterval` para controlar el efecto
- Incluir dos botones:
  - Iniciar
  - Detener
- Usar una variable booleana (`true/false`) para alternar el estado

---

## 📌 Ejercicio 4: Barra de progreso animada

**Archivo:** `ejercicio4.html`

### Enunciado:

Crear una barra de progreso animada que simule una carga.

Requisitos:

- La barra empieza en 0%
- Debe llegar a 100% en 10 segundos
- Se incrementa cada 100 ms en 1%
- Al llegar al 100% mostrar el mensaje `"¡Completado!"`
- Incluir un botón "Iniciar" que reinicie la barra si ya estaba completada

---

## 📌 Ejercicio 5: Parar el número

**Archivo:** `ejercicio5.html`

### Enunciado:

Crear un juego de azar con números del 1 al 10.

Requisitos:

- El número cambia automáticamente cada 200 ms
- El usuario debe pulsar el botón `"¡Para!"` para detenerlo
- Si el número detenido es 7, el usuario gana
- Si no es 7, mostrar el mensaje:
  - `"Era el X, inténtalo de nuevo"`
- Incluir un botón "Jugar de nuevo" para reiniciar el juego

---

## 📌 Objetivo del proyecto

Practicar:

- Uso de `setInterval` y `clearInterval`
- Control de temporizadores
- Manipulación del DOM
- Eventos con botones
- Lógica básica de programación en JavaScript

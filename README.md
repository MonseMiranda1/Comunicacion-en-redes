# Comunicacion-en-redes
# 🧩 COMUNICACIÓN DE REDES

Es el proceso de enviar y recibir información entre dispositivos (computadores, celulares, servidores).

---

## 🧩 1. Conceptos base

| Concepto | Definición simple | Nivel técnico breve | Ejemplo real |
|----------|------------------|-------------------|--------------|
| TCP | Envía datos asegurándose de que lleguen bien | Protocolo con conexión y confirmación | Descargar un archivo |
| UDP | Envía datos sin verificar si llegan | Protocolo rápido sin conexión | Streaming o juegos online |
| Puerto | Número que identifica una app en un equipo | Punto de entrada a un servicio | :3000 en una app web |
| HTTP | Forma en que web y servidor se comunican | Protocolo de petición/respuesta | Abrir una página web |

---

## ⚙️ 2. TCP vs UDP

**¿Principal diferencia?**  
TCP confirma que los datos llegan, UDP no.

**¿Más confiable?**  
TCP, porque verifica y reenvía datos si fallan.

**¿Más rápido?**  
UDP, porque no pierde tiempo verificando.

| Protocolo | Característica clave | Uso típico |
|----------|--------------------|------------|
| TCP | Seguro y confiable | Web, login, APIs |
| UDP | Rápido sin control | Juegos, video en vivo |

---

## 🚪 3. Puertos

**¿Qué es un puerto?**  
Un puerto es un número que identifica a qué aplicación o servicio deben llegar los datos en un computador.

**¿Por qué se necesita?**  
Para saber a qué aplicación enviar los datos.

### Puertos comunes:
- 80 → HTTP  
- 443 → HTTPS  
- 3000 → desarrollo (React, Node)  
- 5432 → PostgreSQL  

👉 `npm run dev`  
Levanta un servidor local, normalmente en `localhost:3000`.

---

## 🌐 4. HTTP

**¿Qué es?**  
Es el idioma que usan frontend (cliente) y backend (servidor).

**¿Cómo funciona?**
- Cliente → request  
- Servidor → response  

### Métodos:
- GET → obtener datos  
- POST → enviar datos  
- PUT → actualizar  
- DELETE → borrar  

### Flujo:
Frontend → Request → Backend → Response → Frontend  

---

## 💻 5. Ejemplo real

```js
fetch("http://localhost:3000/api")

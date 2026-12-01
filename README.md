# SystCo IA · Interfaz

Interfaz gráfica de un sistema automatizado para **estacionamientos pequeños**, con registro de entradas apoyado por una cámara que lee el tipo de vehículo y la placa. Caso de estudio: un estacionamiento en Misantla, Veracruz.

Proyecto de tesis de **Ingeniería en Tecnologías de la Información y Comunicaciones** (Instituto Tecnológico Superior de Misantla). Yo hice la interfaz, es decir, la Vista del sistema. El backend y la visión por computadora los hizo mi compañero Jesús Ríos Ramírez.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="capturas/entrada-oscuro.jpg">
  <img src="capturas/entrada-claro.jpg" alt="Pantalla de entrada: la cámara detecta el vehículo y llena la placa sola">
</picture>

> Este repositorio es una vitrina del proyecto. El código fuente está en un repositorio privado.

## El problema

En el estacionamiento todo se anotaba a mano en una libreta: la hora, el vehículo y el cobro. Según el personal, registrar un vehículo tomaba de **5 a 10 minutos** (hasta 15 cuando no encontraban las hojas), las cuentas se hacían de cabeza y, cuando la libreta se perdía o se mojaba, se perdía todo el registro. Los sistemas que hay en el mercado son caros para un negocio de este tamaño.

## Lo que hice

- **Diseño de las interfaces.** Pasó por tres versiones (azul, negro con gris y la actual). Quería algo minimalista, que no se viera genérico, que no cansara la vista y que se viera elegante aunque sea para un estacionamiento pequeño. Blanco y negro, y el color solo en los avisos. Con modo claro y oscuro.
- **Pantallas por perfil.** Encargado (laptop), administrador (laptop) y cliente (celular), cada uno con solo lo que necesita.
- **Cámara en la entrada.** La pantalla muestra el video en vivo y, cuando llega un vehículo, llena sola el tipo y la placa. Si la placa ya está registrada, busca al cliente y le asigna su cajón (reserva o paquete). Si la cámara falla o está apagada, el registro se hace a mano.
- **Formulario que cambia según el vehículo.** Automóvil, motocicleta (con pertenencias) u otro.
- **Ticket digital con QR**, que se le comparte al cliente por WhatsApp.
- **Plano de cajones** que se distinguen por forma (libre, ocupado, reservado) y no solo por color.
- **Cuentas del día** con ingresos por hora y exportación a Excel.

## Pantallas

### Encargado

| Inicio | Entrada con reserva |
|---|---|
| ![Inicio del encargado](capturas/inicio-encargado.jpg) | ![Entrada de un cliente con reserva](capturas/entrada-reserva.jpg) |
| **Entrada de motocicleta** | **Ticket con QR** |
| ![Registro de una motocicleta](capturas/entrada-moto.jpg) | ![Ticket con código QR para el cliente](capturas/ticket-qr.jpg) |
| **Salida y cobro** | **Cuentas del día** |
| ![Salida y cobro](capturas/salida.jpg) | ![Cuentas del día](capturas/cuentas.jpg) |

### Administrador

| Personal | Paquetes |
|---|---|
| ![Gestión del personal](capturas/personal.jpg) | ![Gestión de paquetes](capturas/paquetes.jpg) |
| **Configuración** | **Inicio de sesión** |
| ![Configuración del cobro y los cajones](capturas/configuracion.jpg) | ![Inicio de sesión](capturas/login-claro.jpg) |

### Cliente (celular)

| Inicio | Reservar | Preguntas | Ticket activo |
|---|---|---|---|
| ![Inicio del cliente](capturas/cliente-inicio.jpg) | ![Reservar un cajón](capturas/cliente-reservar.jpg) | ![Preguntas frecuentes](capturas/cliente-preguntas.jpg) | ![Ticket digital](capturas/cliente-ticket.jpg) |

El encargado también puede trabajar desde el celular:

| Entrada | Salida |
|---|---|
| ![Entrada en celular](capturas/cel-entrada.jpg) | ![Salida en celular](capturas/cel-salida.jpg) |

## Cómo está armado

El sistema sigue el modelo Vista Controlador. Mi parte es la Vista.

```mermaid
flowchart LR
    U[Encargado, administrador y cliente] --> V["Interfaz (Vue 3)<br/>mi parte"]
    V -- "peticiones HTTP" --> A["API en Laravel + MySQL<br/>(Jesús Ríos Ramírez)"]
    V -- "video y detecciones" --> C["Servicio de visión en Python<br/>YOLOv8 + lectura de placas<br/>(Jesús Ríos Ramírez)"]
```

El cobro se calcula en el servidor (tarifa por hora, tolerancia opcional y cobro mínimo que configura el administrador), así que no depende del navegador.

**Tecnologías de la interfaz:** Vue 3, Vue Router, Vite, Axios, `qrcode` para el ticket y `xlsx` para exportar a Excel. Diseño propio, sin librerías de componentes.

## Resultados de las pruebas

Pruebas en laboratorio controlado, con la cámara de una laptop (1280×720) y fotos de vehículos mostradas desde un celular.

| Qué se midió | Resultado |
|---|---|
| Registro de una entrada | **57 s** en promedio (contra 5 a 10 min con la libreta) |
| Salida completa con cobro | **20 s** en promedio |
| Cálculo del cobro | **30 de 30** casos correctos (con tolerancia, sin tolerancia y con cobro mínimo) |
| Cuentas del día | Coinciden con la suma de los cobros registrados |
| Cámara: tipo de vehículo | 7 de 8 correctos |
| Cámara: placa exacta | 2 de 8 (por eso el registro a mano es parte del diseño) |

## Pendiente

- Pagos reales: hoy el pago con tarjeta y la compra de paquetes son simulados.
- Una cámara mejor, a distancia fija de la entrada.
- Instalarlo en el estacionamiento y publicarlo en un servidor para otros negocios.

## Autores

- **Jose Juan Juarez Martinez**: diseño e implementación de la interfaz · [Portafolio](https://zerofuann.vercel.app) · [LinkedIn](https://www.linkedin.com/in/josejuanjuarezmartinez)
- **Jesús Ríos Ramírez**: backend y visión por computadora

Las fotos de vehículos que aparecen en la cámara son de Wikimedia Commons con licencias libres. Las capturas usan datos de ejemplo.

© 2026 Jose Juan Juarez Martinez. Todos los derechos reservados.

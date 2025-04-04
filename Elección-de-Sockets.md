# Justificación de la elección del tipo de socket

Para la implementación del servidor del juego "Batalla Naval", se ha optado por utilizar sockets tipo SOCK_STREAM, los cuales implementan el protocolo de transporte TCP (Transmission Control Protocol). Esta decisión se fundamenta en los siguientes aspectos técnicos y funcionales:

## 1. Requerimientos de la Aplicación

El proyecto implica la creación de una aplicación cliente-servidor que:

* Mantiene el estado compartido del juego entre pares de jugadores.

* Requiere una comunicación confiable para transmitir acciones como disparos, turnos, resultados y eventos del juego.

* Necesita garantizar el orden de entrega de los mensajes (por ejemplo, no se puede procesar un disparo antes de haber colocado los barcos).

* Debe permitir una sesión activa y continua entre el cliente y el servidor.

Estos requisitos hacen que el uso de TCP (y por ende SOCK_STREAM) sea la opción más adecuada, ya que este protocolo:

* Garantiza la entrega de datos sin pérdidas.

* Preserva el orden de los mensajes.

* Ofrece control de errores y retransmisión automática.

* Proporciona una conexión persistente y orientada a sesión.

## 2. Comparación con SOCK_DGRAM (UDP)

Aunque los sockets tipo SOCK_DGRAM (basados en UDP) ofrecen menor latencia y menor sobrecarga, no garantizan la entrega ni el orden de los mensajes, lo cual podría comprometer la integridad del estado del juego. En aplicaciones donde se requiere confiabilidad, como en un juego por turnos que debe validar y sincronizar acciones con precisión, el uso de UDP no es recomendable sin implementar complejos mecanismos adicionales de control.


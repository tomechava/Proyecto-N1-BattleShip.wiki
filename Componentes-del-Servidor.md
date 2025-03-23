# 1️⃣ Componentes del Servidor
El servidor tendrá las siguientes partes principales:

**Manejo de Conexiones:**
Crear y configurar un socket TCP.
Aceptar conexiones de múltiples clientes simultáneamente (usando hilos).

**Gestión de Partidas:**
Emparejar jugadores y asignarles una sesión de juego.
Mantener el estado de cada partida (tableros, turnos, disparos).

**Comunicación con Clientes:**
Recibir y procesar mensajes del cliente según el protocolo definido.
Enviar respuestas y notificar eventos importantes (ej. “Tocado”, “Hundido”).

**Registro de Logs:**
Guardar todas las interacciones en un archivo de log con fecha, hora e IP.

**Manejo de Errores y Desconexiones:**
Detectar clientes que se desconectan y liberar recursos.

# 2️⃣ Diagrama de Flujo (Esquemático)
📌 Flujo General del Servidor

* 1️⃣ Inicialización:
Crear socket y enlazarlo a un puerto.

Escuchar conexiones entrantes.
* 2️⃣ Gestión de Clientes:

Aceptar clientes y crear un nuevo hilo para cada conexión.

Asignar jugadores a partidas.
* 3️⃣ Ciclo de Juego:

Recibir jugadas del cliente.

Validar la jugada y actualizar el estado del juego.

Enviar la respuesta al cliente.

Alternar turnos entre jugadores.
* 4️⃣ Finalización de la Partida:

Detectar cuando un jugador gana.

Notificar el fin del juego.
* 5️⃣ Manejo de Errores:

Capturar desconexiones inesperadas.

Cerrar sockets y limpiar memoria.



# 3️⃣ Estructura de Código en C++
Para organizar el código, podríamos usar la siguiente estructura de archivos:

📂 server/

├── 📂 include/        # Archivos de cabecera (.h)

│   ├── server.h       # Declaraciones de funciones del servidor

│   ├── game_logic.h   # Lógica del juego

│   ├── protocol.h     # Protocolo de comunicación

│   ├── log_manager.h  # Manejo de logs

│   ├── utils.h        # Funciones auxiliares

│

├── 📂 src/            # Código fuente (.cpp)

│   ├── server.cpp     # Configuración del servidor y gestión de conexiones

│   ├── game_logic.cpp # Lógica del juego

│   ├── protocol.cpp   # Envío y recepción de mensajes

│   ├── log_manager.cpp # Manejo de logs

│   ├── utils.cpp      # Funciones auxiliares

│

├── Makefile           # Para compilar el proyecto


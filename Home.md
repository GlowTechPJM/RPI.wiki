# Conexión Servidor cliente.

***
## Explicación código servidor
### 1. Inicialización del Servidor
java

public class ChatServer extends WebSocketServer {

    // ...
    public ChatServer(int port) {
        super(new InetSocketAddress(port));
    }
    // ...
}

Aquí se define la clase ChatServer que extiende WebSocketServer. Se proporciona un constructor que toma un puerto como parámetro y llama al constructor de la clase base (WebSocketServer) con una dirección de socket.

### 2. Métodos de Ciclo de Vida del Servidor java

`@Override

public void onStart() {
    // ...
}´


@Override


public void onOpen(WebSocket conn, ClientHandshake handshake) {

    // ...

}


@Override
public void onClose(WebSocket conn, int code, String reason, boolean remote) {
    // ...
}

@Override
public void onMessage(WebSocket conn, String message) {
    // ...
}

@Override
public void onError(WebSocket conn, Exception ex) {
    // ...
}`
Estos métodos son ganchos de eventos proporcionados por la biblioteca org.java_websocket que se llaman en diferentes momentos durante la vida del servidor. Por ejemplo, onStart se llama cuando el servidor se inicia, onOpen cuando un cliente se conecta, onClose cuando un cliente se desconecta, onMessage cuando se recibe un mensaje, y onError en caso de un error.

3. Métodos Funcionales del Servidor
java
`public void runServerBucle() {`
`// ...`
`}`
`public void sendList(WebSocket conn) {`
    `// ...`
`}´# 
`public String getConnectionId(WebSocket connection) {`
    `// ...`
`}`

`public String[] getClients() {`
    `// ...`
`}`

`public WebSocket getClientById(String clientId) {`
    `// ...`
`}`

`private String getWifiIP() {`
    `// ...`
`}``
Estos son métodos adicionales utilizados por el servidor para realizar diversas funciones. Por ejemplo, runServerBucle inicia y detiene el servidor según la entrada del usuario, sendList envía la lista de clientes a un cliente específico, y otros métodos gestionan la obtención de identificadores de conexión, listas de clientes y direcciones IP.

4. Método onMessage
java
`@Override`
`public void onMessage(WebSocket conn, String message) {`
    `// ...`
`}`
Este método maneja los mensajes recibidos por el servidor. Analiza el contenido del mensaje, determina la plataforma desde la que se envió el mensaje (Android, Flutter, lista, privado o difusión) y toma acciones en consecuencia, como enviar mensajes privados, difusiones o listas de clientes.

5. Método getWifiIP
java
`private String getWifiIP() {`
    `// ...`
`}`
Este método obtiene la dirección IP de la interfaz de red Wi-Fi del servidor.

6. Método runServerBucle
java
`public void runServerBucle() {`
    `// ...`
`}`
Este método inicia y detiene el servidor en un bucle hasta que el usuario escribe "exit".

En resumen, el código define un servidor WebSocket que gestiona la comunicación entre clientes a través de mensajes, maneja eventos de conexión y desconexión, y proporciona funcionalidades adicionales para la gestión del servidor. La mayoría de las acciones específicas del servidor ocurren en los métodos de ciclo de vida del servidor y en el método onMessage, donde se procesan los mensajes recibidos.
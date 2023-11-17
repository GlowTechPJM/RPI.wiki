# Servidor de Chat con WebSockets en Java

Este código representa un servidor de chat utilizando websockets en Java.

## Clase `ChatServer`

```java
package com.project;

// Importaciones...

public class ChatServer extends WebSocketServer {

    // Variables miembro...

    public ChatServer(int port) {
        // Constructor...
    }

    @Override
    public void onStart() {
        // Inicialización y configuración al iniciar el servidor...
        // - Obtiene la dirección IP y el puerto del servidor.
        // - Establece ajustes para la conexión perdida.
        // - Ejecuta un comando para mostrar información en la pantalla.
    }

    @Override
    public void onOpen(WebSocket conn, ClientHandshake handshake) {
        // Maneja la conexión de un cliente:
        // - Identifica la plataforma del cliente (Android o escritorio).
        // - Realiza acciones basadas en la plataforma.
        // - Envía mensajes de bienvenida y otros mensajes según la plataforma.
    }

    @Override
    public void onClose(WebSocket conn, int code, String reason, boolean remote) {
        // Maneja la desconexión de un cliente:
        // - Informa a todos sobre la desconexión del cliente.
    }

    @Override
    public void onMessage(WebSocket conn, String message) {
        // Maneja la recepción de un mensaje:
        // - Procesa los mensajes recibidos (texto o imagen) y realiza acciones correspondientes.
    }

    @Override
    public void onError(WebSocket conn, Exception ex) {
        // Maneja los errores:
        // - Muestra los errores que ocurren en el servidor.
    }

    // Otros métodos para operaciones del servidor...

    // Método para mostrar texto en la pantalla.
    public static void executeDisplayCommandtexto(String text) {
        // Implementación para mostrar texto en la pantalla.
    }

    // Método para mostrar una imagen en la pantalla.
    public static void executeDisplayCommandimage(String image) {
        // Implementación para mostrar una imagen en la pantalla.
    }

    // Método para obtener el primer proceso.
    public static String getFirstProcess() {
        // Implementación para obtener información del primer proceso.
    }

    // Método para ejecutar un comando para detener un proceso.
    public static void executeKillCommand(String numeroProceso) {
        // Implementación para detener un proceso específico.
    }

    // Otros métodos de utilidad...
}
# Main.java - Código Principal

Este código representa la lógica principal para iniciar el servidor de chat y obtener la dirección IP WiFi en Java.

## Clase `Main`

```java
package com.project;

// Importaciones...

public class Main {
    public static void main(String[] args) throws InterruptedException, IOException {
        // Configuración inicial y ejecución del servidor de chat.
        int port = 8080;
        String wifi = getWiFiIPAddress();
        System.out.println("Dirección IP WiFi: " + wifi);

        // Deshabilita SSLv3 para clientes Android.
        java.lang.System.setProperty("jdk.tls.client.protocols", "TLSv1,TLSv1.1,TLSv1.2");
        ChatServer server = new ChatServer(port);
        server.runServerBucle();
    }

    // Método para obtener la dirección IP de la WiFi.
    public static String getWiFiIPAddress() throws SocketException, UnknownHostException {
        // Implementación para obtener la dirección IP de la WiFi.
    }
}

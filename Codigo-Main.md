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

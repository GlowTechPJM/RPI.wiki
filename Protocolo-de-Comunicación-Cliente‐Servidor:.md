## Cliente al Servidor:

### Autenticación:

**Mensaje del Cliente:** 
```
"action": "authenticate", "username": "user", "password": "pass" }
```
**Respuesta del Servidor (Éxito - Autenticación):**
```
{ "action": "authentication_result", "success": true, "message": "Autenticación exitosa" }
```
**Respuesta del Servidor (Fallo- Autenticación):**
```
{ "action": "authentication_result", "success": false, "message": "Credenciales inválidas" }
```

### Conexión:

**Notificación de Conexión:**
```
{ "action": "connection_notification", "message": "Bienvenido a la sala de chat" }
```

### Mensajes enviados:

**Recepción de Mensajes de Chat (Texto):**
```
{ "action": "received_message", "sender": "username", "message": "texto aquí" }
```
**Recepción de Mensajes de Chat (Imagen):**
```
{ "action": "received_image", "sender": "username", "image": "ruta_de_la_imagen" }
```
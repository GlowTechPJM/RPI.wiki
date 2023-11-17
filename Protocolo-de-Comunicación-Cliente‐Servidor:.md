### Cliente al Servidor:

#### Autenticación:

**Mensaje del Cliente:** 
```"action": "authenticate", "username": "user", "password": "pass" }

** Respuesta del Servidor (Éxito - Autenticación):**
```{ "action": "authentication_result", "success": true, "message": "Autenticación exitosa" }

** Respuesta del Servidor (Fallo- Autenticación):**
```
{ "action": "authentication_result", "success": false, "message": "Credenciales inválidas" }

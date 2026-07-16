## Alcance del MVP
- [ ] Registro de usuario (con contraseña cifrada)
- [ ] Login (con JWT)
- [ ] Crear una cuenta/billetera asociada al usuario
- [ ] Consultar el saldo de la cuenta
- [ ] Depositar dinero en la cuenta
- [ ] Retirar dinero de la cuenta (validando que no quede negativo)
- [ ] Transferir dinero entre dos cuentas de usuarios distintos
- [ ] Consultar historial de movimientos (transacciones) de una cuenta

## Historias de Usuario
1. Como usuario nuevo, quiero registrarme con email y contraseña, para poder acceder al sistema de forma segura.
2. Como usuario registrado, quiero iniciar sesión con mis credenciales, para acceder a mi cuenta de forma segura.
3. Como usuario autenticado, quiero crear una cuenta/billetera, para empezar a gestionar mi dinero en el sistema.
4. Como titular de la cuenta, quiero consultar mi saldo en la cuenta, para comprobar el valor exacto de la cuenta.
5. Como titular de la cuenta, quiero depositar cierta cantidad de dinero en mi cuenta, para asegurar mi dinero en la cuenta.
6. Como titular de la cuenta, quiero retirar dinero de mi saldo disponible, para disponer de mi dinero cuando lo necesite.
7. Como remitente, quiero transferir dinero desde mi cuenta hacia la cuenta de otro usuario, para enviarle fondos de forma segura y que mi saldo se descuente correctamente.
8. Como destinatario de una transferencia, quiero recibir el dinero enviado por otro usuario en mi cuenta, para que mi saldo se actualice de forma automática e inmediata.
9. Como titular de la cuenta, quiero ver el apartado de historial de movimientos, para saber qué ha ingresado y qué se ha restado.

## Reglas de Negocio
- Un usuario puede tener una única cuenta/billetera asociada a su perfil.
- El saldo de una cuenta nunca puede quedar en negativo.
- Una transferencia o retiro se rechaza si el monto solicitado supera el saldo disponible.
- Un usuario no puede transferirse dinero a sí mismo (misma cuenta origen y destino).
- Toda transacción (depósito, retiro, transferencia) debe quedar registrada con fecha, hora, monto y usuario responsable.
- La contraseña debe tener un mínimo de 8 caracteres, incluyendo al menos una letra y un número.

## Casos Límite
- Transferencia a una cuenta que no existe.
- Depósito o retiro con monto negativo o igual a cero.
- Intentos repetidos de login con credenciales incorrectas.
- Solicitud a un endpoint protegido con un token JWT expirado o inválido.
- Intento de registro con un email que ya está registrado en el sistema.
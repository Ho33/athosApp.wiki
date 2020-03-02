La finalidad de mi aplicación es la de que un administrador/entrador , pueda gestionar los entrenos, dietas, progreso y pagos de los clientes del gimnasio.
El administrador se encargará de crear las cuentas y los perfiles de los usuarios, también podrá asignarle dietas y entrenamiento personalizados a cada uno de ellos, consultar su progreso y el vencimiento de su mensualidad.
Por parte del usuario, obtendrá un usuario y contraseña, al acceder a la aplicación en el caso de que su mensualidad este vencida, le avisara de alguna forma, tendrá un menú para acceder a su dieta, entrenamiento y su ficha de progreso (peso, medidas, etc..)

### HU01 INICIAR SESION
//Card//
Yo como usuario quiero acceder a la plataforma para gestionar mi perfil
//Conversation//
Lo primero que debe aparecer es la posibilidad de ingresar en el sistema con mi nombre de usuario y contraseña. 
//Confirmation//
Poner un dato de identificación incorrecto me informa de manera genérica de la circunstancia permaneciendo en la misma situación.

### HU 02 CREAR PROFILE USERS
//Card//
Crear perfil user
Yo como admin puedo crear el perfil de un user dado de alta
//Conversation//
Aparecera un formulario para dar de alta el perfil del usuario
//Confirmation//
No introducir dichos deniega la creación del perfil

### HU 03 MENU ENTRENAMIENTO
//Card//
Acceder entrenamiento
Yo como user quiero consultar mi tabla de entrenamiento para saber que entreno me toca hoy.
//Conversation//
Mostrara un listado/imagen de su entrenamiento
//Confirmation//
Si el “entrenador” no le ha asignado ningún entreno, no se mostrara nada, solo un aviso.

### HU 04 MENU DIETA
//Card//
ACCESO DIETA
Yo como user quiero consultar mi dieta para ver su estado/cambios.
//Conversation//
Mostrara un su dieta por días.
//Confirmation//
Si el “entrenador” no le ha asignado ningúna dieta, no se mostrara nada, solo un aviso.

### HU 05 MENU PROGRESO
//Card//
Acceso Progreso
Yo como user quiero consultar/modificar mi ficha de progreso.
//Conversation//
Mostrará un listado con todos los “progresos”  guardados por el user
//Confirmation//
Si aún no ha guardado ningún progreso, se mostrará una plantilla vacía.





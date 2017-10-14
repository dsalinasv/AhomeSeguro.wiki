**INSTALACIÓN DE APLICACIONES MANUAL TÉCNICO**

***

**Git**
Instalar Git en Windows es muy fácil. El proyecto msysGit tiene uno de los procesos de instalación más sencillos. 
* Paso 1. Simplemente descarga el archivo exe del instalador desde la página de GitHub, y ejecútalo:
* 	http://msysgit.github.com/
* Paso 2. Se sigue al asistente de instalación dando solo siguiente, y en caso de querer configuraciones avanzados las realizamos.
* Paso 3. Una vez instalado, tendrás tanto la versión de línea de comandos (incluido un cliente SSH que nos será útil más adelante) como la interfaz gráfica de usuario estándar.
* Nota para el uso en Windows: Se debería usar Git con la shell provista por msysGit (estilo Unix), lo cual permite usar las complejas líneas de comandos de este libro. Si por cualquier razón se necesitara usar la shell nativa de Windows, la consola de línea de comandos, se han de usar las comillas dobles en vez de las simples (para parámetros que contengan espacios) y se deben entrecomillar los parámetros terminándolos con el acento circunflejo (^) si están al final de la línea, ya que en Windows es uno de los símbolos de continuación.
**Delphi**
Es muy facil instalar Borland Delphi 7 siguiendo estos pasos. La descripción es para Windows 7 en 32 bit y en 64 Bits (esto está actualizado).
* Paso 1. Al poner el CD de Delphi 7 (o al montar la imagen), no ejecutar en seguida. Explorar el CD y sobre el archivo setup.exe apretar botón derecho y elegir: Ejecutar como administrador.
* Paso 2. Va a salir una ventana diciendo que hay problemas de compatibilidad conocidos, apriete en Ejecutar programa igualmente (esta ventana saldrá tambien la primera vez que ejecute el Delphi).
* Paso 3. Abrirá la ventana conocida del Instalador del Delphi, instalar normalmente.
* Paso 4. Al finalizar la instalación no ejecute aún el Delphi. Vaya al acceso directo que generó en Inicio – Programas, apriete el botón derecho del mouse y elija propiedades.
* Paso 5. En las propiedades del acceso directo, vaya a la solapa Compatibilidad, en Modo de compatibilidad elija modo de compatibilidad para Windows XP (Service Pack 3) y en el nivel de privilegio tilde Ejecutar este programa como administrador.
* Paso 6. Luego hay que ir a la carpeta donde se instaló, en mi caso: C:\Program Files\Borland\Delphi7 (en vez de Program Files puede ser Archivos de programa). Sobre la carpeta Delphi7 apriete botón derecho del mouse y vaya a las propiedades. Destilde la casilla de solo lectura y aplique.
* Paso 7. Saldrá un cartel para confirmar los cambios, asegurese de aplicar los cambios en las subcarpetas.
* Paso 8. Luego hay que ir a la solapa de Seguridad y asegurarse de que el usuario tenga permisos sobre la carpeta y sus subcarpetas, el usuario que tengo tiene permisos de administrador, pero por las dudas agregué el usuario a los permisos y le di acceso a todo. Con eso ya uno no tendrá ningún problema de compatibilidad con Delphi 7.
* Componentes de mapas
  * Paso 1. Descarga Android Studio, siguiendo las guías para descargar e instalar Android Studio.
  * Paso 2. Instala el SDK de Google Play Services, agregando el paquete de Google Play Services a Android Studio.
  * Paso 3. Crea un proyecto de Google Maps.
  * Paso 4. Obtén una clave de Google Maps API. 
       * •		Un método rápido y simple: usa el vínculo proporcionado en el archivo google_maps_api.xml que creó Android Studio.
           * 1.	Copia el vínculo proporcionado en el archivo google_maps_api.xml y pégalo en el navegador. El vínculo te permite acceder a la Google API Console y proporciona la información necesaria sobre esta a través de parámetros de dirección URL, lo cual reduce la intervención manual por tu parte.
           * 2.	Sigue las instrucciones para crear un nuevo proyecto en la Google API Console o selecciona un proyecto existente.
           * 3.	Crea una clave de API con restricción de Android para tu proyecto.
           * 4.	Copia la clave de API obtenida, regresa a Android Studio y pega la clave de API en el elemento <string> del archivo google_maps_api.xml.
     * •	Un método un poco más lento: usa la credencial proporcionada en el archivo google_maps_api.xml que creó Android Studio.
           * 1.	Copia las credenciales proporcionadas en el archivo google_maps_api.xml.
           * 2.	Accede a la Google API Console en tu navegador.
           * 3.	Usa las credenciales copiadas para agregar tu app a una clave de API existente o para crear una clave de API nueva.
     * •	Todo el proceso de obtención de una clave de API: si ninguna de las opciones anteriores funciona en tu caso, realiza el proceso completo.
**Firebird**
El instalador de Firebird le permite escoger entre instalar la versión Super server o la versión Classic Server. Como se dijo antes, Ud. debería elegir Super server a menos que conozca las diferencias y tenga razones para preferir Classic.
Si instala Firebird bajo Windows 95/98/ME, desmarque la opción de instalar el applet del Panel de Control. No funciona en estas plataformas. Más adelante en esta guía le daremos un enlace a un applet usable.
En plataformas de servidor –Windows NT, 2000 and XP– el servicio Firebird estará corriendo cuando la instalación se complete. La próxima vez que reinicie su servidor, el servicio se iniciará automáticamente.
Las plataformas no servidoras –Windows 95, 98 and ME- no soportan servicios. La instalación iniciará el servidor Firebird como una aplicación, protegido por otra aplicación conocida como El Guardián. Si el servidor debe terminarse en forma anormal por alguna razón, el Guardián intentará reiniciarla automáticamente.
**IBExpert**
* •	Paso 1. Primero que nada se ingresa a la página oficial  ibexpert.net/Downloadcenter/ para iniciar a proceso de instalación 
* •	Paso 2. Se selecciona la opción Registrar, se llenan los datos correspondientes y posteriormente se da click en guardar
* •	Paso 3. Posteriormente nos lanza un mensaje donde nos comunica que nos ha enviado la contraseña al correo registrado, se selecciona la opción aceptar
* •	Paso 4. Se inicia sesión en dicho correo registrado
* •	Paso 5. Se visualiza en el correo recibido y se copia dicha contraseña asignada 
* •	Paso 6. Regresamos a Ibexpert e iniciamos sesión, ingresando como usuario el correo que se registró y como contraseña la que nos llegó en nuestro correo
* •	Paso 7. Ahora bien, ya muestra la opción para descargarlo, para lo cual aceptamos los términos, se da click en la opción descargar y posteriormente se inicia la descarga 
* •	Paso 8. Una vez terminado el proceso de descarga se inicia el proceso de instalación, para lo cual se da click en la descarga concluida 
* •	Paso 9. Se da click en siguiente 
* •	Paso 10 . Aceptamos los acuerdos y damos click en siguiente
* •	Paso 11. Damos click en siguiente
* •	Paso 12. Se selecciona la opción siguiente
* •	Paso 13. Click en la opción siguiente
* •	Paso 14. Se selecciona la opción instalar 
* •	Paso 15. Se inicia el proceso de instalación y se da click en finalizar una vez concluido el proceso 
* •	Paso 16. Ingresamos el usuario, la contraseña que nos llegó al correo y se da click en la opción Get code el cual nos enviará un correo más con dicho código
* •	Paso 17. Ingresamos una vez más en el correo registrado y copiamos dicho código 
* •	Paso 18. Se pega en el campo correspondiente y se da click en la opción Ok
* •	Paso 19. Se da click en la opción Si
* •	Paso 20. Finalmente podemos trabajar con IBExpert




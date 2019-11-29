Configuraciones, ejecución y creación:

Configuraciones y creación:
-La clase "cmd4j" es una clase en java que esta dentro de un paquete llamado "fbcmd4j" es importante para que las direcciones concuerden
-El xml "pom.xml" es el encargado de hacer referencia a la pagina de Facebook developers para encontrar la aplicación a la que se le hará conexión y/o relación (nota: si se tiene como clase Java se debe hacer click derecho sobre esta>properties>XML file)
-Se debe tener una cuenta en Facebook Developer y una aplicación creada en esta, después se debe sustituir en las variables String:
- appId="numero identificar de tu aplicación" (que se puede ver en la pantalla principal de la aplicación)
- appSecret="numero secreto de la aplicación que aparece en configuración básica>clave secreta>mostrar"
- accesToken="se genera en Herramientas>API Graphics>selecciona los tokens que necesita tu aplicación>get accessToken"

Ejeción: al correr la clase se mostrará la información del usuario dado de alta en Facebook4J, se mostrará el resultado de la busqueda "LuisMi" y "Atleti"
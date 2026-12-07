# Reflexión individual (300–500 palabras)

Escribe tus respuestas con tus propias palabras:

1. ¿Qué diferencia hay entre estado de interfaz y datos persistentes en tu solución?
- La diferencia es que el estado de la interfaz contiene información temporal que se utiliza para controlar lo que aparece en pantalla, como la pestaña seleccionada, el mes que estoy consultando o los filtros del historial. En cambio, los datos persistentes son aquellos que se guardan utilizando Hive y permanecen almacenados aunque cierre la aplicación. En mi proyecto, los movimientos, las categorías y los presupuestos se conservan mediante Hive, mientras que los cambios visuales de la interfaz pueden volver a sus valores iniciales al abrir la aplicación nuevamente.

2. ¿Cómo prevaliste errores en importes y duplicaciones al editar?
- Para evitar errores con las cantidades de dinero, la aplicación valida que los importes sean positivos y que tengan un máximo de dos posiciones decimales. También se utilizan centavos enteros para almacenar las cantidades, en lugar de trabajar directamente con números decimales, evitando posibles errores en los cálculos. Para prevenir duplicaciones al editar, se utiliza el mismo identificador del movimiento original, de manera que se actualiza el registro existente en lugar de crear uno nuevo. Además, se valida que no se registren categorías con nombres duplicados.

3. ¿Qué error encontraste, cómo lo reprodujiste y cómo comprobaste la corrección?
- Uno de los problemas más importantes que encontré fue un error relacionado con Gradle al trabajar con el proyecto desde una carpeta ubicada en OneDrive. El problema se presentaba cuando intentaba ejecutar o compilar la aplicación desde esa ubicación. Para solucionarlo, tuve que copiar todos los archivos del proyecto al disco local de Windows (Windows-SSD), crear una carpeta nueva y abrir esa ubicación directamente desde Visual Studio Code. Después de realizar ese cambio, volví a ejecutar la aplicación y comprobé que funcionaba correctamente. Esto me permitió continuar desarrollando sin encontrar el mismo inconveniente.

4. ¿Qué cambiarías para permitir respaldo o sincronización entre dispositivos?
- Añadiría una función que permita crear copias de seguridad de los datos para que el usuario pueda conservar sus movimientos, categorías y presupuestos. También implementaría algún servicio de almacenamiento en la nube que permita sincronizar la información entre diferentes dispositivos. De esta manera, si una persona cambia de teléfono o necesita recuperar sus datos, podría acceder nuevamente a su información sin tener que registrarla desde cero. También sería importante implementar medidas de seguridad para proteger los datos financieros de cada usuario.

# DigitalPersona U.are.U 4500 -- Captura de huellas

Este repositorio conserva las pruebas y el desarrollo realizado para
capturar imágenes de huellas digitales utilizando un lector
**DigitalPersona / HID U.are.U 4500**.

> **IMPORTANTE:** existen dos aplicaciones distintas en este
> repositorio. No confundirlas.

## Estructura principal

### `FingerprintCapture/`

Aplicación de captura basada en **Java**.

Corresponde a la aplicación FingerprintCapture utilizada como
alternativa/prueba para trabajar con el lector mediante Java.

### `DigitalPersonaFinal/`

Esta es **mi versión modificada del Enrollment Sample de DigitalPersona
en C/C++**.

Se modificó el sample para conservar la imagen limpia capturada por el
lector y agregar un botón **Save PNG**, permitiendo guardar la huella
como PNG sin puntos/minucias superpuestos.

Esta es la versión principal modificada durante el proyecto.

## Configuración que funcionó

La combinación que finalmente permitió utilizar correctamente el lector
fue:

1.  Instalar el **driver del lector DigitalPersona/HID U.are.U 4500**.
2.  Instalar **DigitalPersona One Touch for Windows RTE 1.6.1 (2010)**.
3.  Reiniciar Windows.
4.  Conectar el lector U.are.U 4500.
5.  Ejecutar la aplicación.

Durante las pruebas fue importante realizar una instalación limpia.
Otros runtimes instalados simultáneamente produjeron problemas de
detección.

El **SDK completo no fue necesario para ejecutar la aplicación ya
compilada**. El SDK sí es necesario para disponer de las bibliotecas,
headers y proyecto si se quiere volver a compilar o modificar el código.

## Si el lector no funciona

Si la aplicación abre pero el lector no responde:

1.  Cerrar la aplicación.
2.  Desconectar el lector USB.
3.  Comprobar el driver del U.are.U 4500.
4.  Comprobar **One Touch for Windows RTE 1.6.1 (2010)**.
5.  Reiniciar Windows después de instalar driver/RTE.
6.  Volver a conectar físicamente el lector.

Durante las pruebas, después de reinstalar los componentes, fue
necesario desconectar y volver a conectar el lector para que Enrollment
comenzara a capturar correctamente.

## DigitalPersonaFinal -- versión C/C++

### Qué hace

Flujo:

`U.are.U 4500 → One Touch RTE → captura DigitalPersona → imagen limpia → Save PNG → archivo PNG`

La captura utiliza `DPFPConvertSampleToBitmap()`. La imagen mostrada por
Enrollment se conserva como `HBITMAP` y el botón **Save PNG** permite
guardarla utilizando GDI+.

### Archivos modificados/importantes

Conservar especialmente:

-   `EnrollmentDlg.cpp`
-   `EnrollmentDlg.h`
-   `SampleReg.rc`
-   `resource.h`
-   `Enrollment.vcxproj`
-   `Enrollment.vcxproj.filters`

También deben conservarse los demás archivos fuente del Enrollment
Sample que formen parte del proyecto.

### Volver a compilar

1.  Tener una copia del **DigitalPersona One Touch SDK original**.
2.  Restaurar el `Enrollment Sample Code` original si fuera necesario.
3.  Sustituir los archivos originales por los modificados guardados en
    `DigitalPersonaFinal`.
4.  Mantener disponibles `Include` y `Lib` del SDK original.
5.  Abrir `Enrollment.vcxproj` con Visual Studio.
6.  Seleccionar `x64` o `Win32`.
7.  Compilar/Recompilar la solución.

Las carpetas de compilación (`Debug`, `Release`, `Bin`, `x64`, `Win32`,
etc.) pueden volver a generarse automáticamente.

## Ejecutar DigitalPersonaFinal

Con el driver del U.are.U 4500 y **DigitalPersona One Touch for Windows
RTE 1.6.1 (2010)** instalados:

1.  Ejecutar `Enrollment.exe`.
2.  Abrir Fingerprint Enrollment.
3.  Colocar el dedo en el lector.
4.  Esperar a que aparezca la imagen limpia.
5.  Presionar **Save PNG**.
6.  Elegir nombre y ubicación.
7.  Guardar la imagen.

## Archivos que no es necesario guardar en Git

``` gitignore
.vs/
Debug/
Release/
x64/
Win32/
Bin/
IntDir/

*.pdb
*.obj
*.ipch
*.db
*.suo
*.user
*.aps
```

Son archivos/cachés generados por Visual Studio y pueden volver a
crearse.

## SDK vs RTE

**RTE (Runtime Environment):** permite que la aplicación compilada
utilice los componentes de DigitalPersona para comunicarse con el
lector.

**SDK (Software Development Kit):** se utiliza para desarrollar o volver
a compilar el proyecto y contiene headers, bibliotecas y samples.

## Resumen rápido

-   **Aplicación Java:** carpeta `FingerprintCapture`.
-   **Mi aplicación C/C++ modificada:** carpeta `DigitalPersonaFinal`.
-   **Para ejecutar DigitalPersonaFinal:** driver U.are.U 4500 + One
    Touch RTE 1.6.1 (2010).
-   **Si el lector no responde:** reiniciar y desconectar/conectar
    físicamente el lector.
-   **Para recompilar:** usar el One Touch SDK original y reemplazar con
    los archivos modificados de `DigitalPersonaFinal`.

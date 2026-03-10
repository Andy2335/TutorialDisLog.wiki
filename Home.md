# Tutorial_Uso FPGA Tanq Nano 9K_Diseño Lógico

> En este tutorial se explican los primeros pasos para utilizar la **herramienta FPGA Tanq Nano 9k**. Iniciando desde el setup, pasando por ejemplo tipo "Hello world" llamado **"BlinkyLed"**, además de dos ejemplos más complejos **"LCD_SPI"** y **"Seven_Seg"** y finaliza con la explicación de plantillas y sus partes para generar proyectos propios, utilizando Git y GitHub como control de versiones y repositorio.

## Indice
>[1. Inicio del Tutorial                     (Explicación)](https://github.com/Andy2335/TutorialDisLog/wiki)

>[2. Instalación de herramientas             (VSCode, LushayCode, Verilog, OSS-CAD-Suite)](https://github.com/Andy2335/TutorialDisLog/wiki#2-instalaci%C3%B3n-de-herramientas)

> [3. Entorno de desarrollo                   (Toolchain FPGA Tanq Nano 9k)](https://github.com/Andy2335/TutorialDisLog/wiki/2.-Entorno-de-desarrollo-(Toolchain-FPGA-Tanq-Nano-9k))

> [4. Uso plantilla para proyectos            (Git & Github)](https://github.com/Andy2335/TutorialDisLog/wiki/4.-Uso-plantilla-para-proyectos-(Git-&-Github))

> [5. Ejemplo Display 7 Segmentos             (Circuito, Código, Simulación, Resultados)]f(https://github.com/Andy2335/TutorialDisLog/wiki/5.-Ejemplo-Display-7-Segmentos) 


## Desarrollo

### 2. Instalación de herramientas
> En esta sección se instalan las herramientas de código abierto para implementar proyectos en la FPGA.

> > **Instalación de Visual Studio Code**

> > ![InstVisualCode.PNG](https://github.com/Andy2335/TutorialDisLog/blob/CompletandoReadme/doc/Anexos/Instalaci%C3%B3n%20Herramienta/InstVisualCode.PNG)

> > **Instalación de Lushay Code**

> > ![InstLushay code.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/InstLushay%20code.PNG)

> > **Instalación de la extensión Verilog-HDL/SystemVerilog**

> > ![InstVerilog.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/InstVerilog.PNG)

> > **Instalación de OSS-Cad-Suite de YosysHQ**

> > ![InstOSSSUIT.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/InstOSSSUIT.PNG)

> > **Configuración de la extensión Lushay Code**

> > ![RutaOSSCADSUITE.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/RutaOSSCADSUITE.PNG)

> > **Instalación de Zadig**

> > ![InstZadiac.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/InstZadiac.PNG)

> > **Instalación de GNU-Make**

> > ![InstGNUWIN32.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/InstGNUWIN32.PNG)

> > **Agregar Make al Path**

> > ![Variables de entorno.PNG](https://github.com/Andy2335/TutorialDisLog/blob/main/doc/Anexos/Instalaci%C3%B3n%20Herramienta/Variables%20de%20entorno.PNG)

## A Continuación: [3. Entorno de desarrollo                   (Toolchain FPGA Tanq Nano 9k)](https://github.com/Andy2335/TutorialDisLog/wiki/2.-Entorno-de-desarrollo-(Toolchain-FPGA-Tanq-Nano-9k))
>> En la siguiente sección se expondra el funcionamiento del entorno de desarrollo para generar proyectos para la herramienta FPGA Tanq Nano 9k utilizando las herramientas instaladas anteriormente.


## Abreviaturas y definiciones
- **FPGA**: Field Programmable Gate Arrays

## Referencias
[0] David Harris y Sarah Harris. *Digital Design and Computer Architecture. RISC-V Edition.* Morgan Kaufmann, 2022. ISBN: 978-0-12-820064-3

[0] FZumb4do. *open_source_fpga_environment.* https://github.com/FZumb4do/open_source_fpga_environment.git

[0] LUSHAYLABS. *Tang Nano 9K: Getting Setup.* https://learn.lushaylabs.com/getting-setup-with-the-tang-nano-9k/

[0] Sipeed Wiki — Tang Nano 9K: https://wiki.sipeed.com/hardware/en/tang/Tang-Nano-9K/Nano-9K.html
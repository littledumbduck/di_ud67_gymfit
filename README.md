# GymFit Manager · Tarea 6-7

**Desarrollo de Interfaces · Temas 6 y 7 (Usabilidad)**
**Alumno:** Alberto Larios Espina
**RA 4** · Diseña interfaces gráficas identificando y aplicando criterios de usabilidad · CE a) – h)

---

## Parte 1 · Evaluación heurística

**Pantalla evaluada:** *Alta de socio nuevo* de GymFit Manager v2.3 (`[Ventana 1 de 4] - socios_DEF_bueno2.dat`), usada en recepción para dar de alta socios.

**Escala de gravedad (Tema 6):** 0 = No es problema · 1 = Estético · 2 = Menor · 3 = Grave · 4 = Catastrófico

**Pautas de referencia:**

- **Tema 6:** principios de diseño centrado en el usuario (conoce al usuario, minimiza la memoria, agiliza lo frecuente, evita y explica errores) y normas ISO 9241 (-12 presentación de la información, -14 diálogos por menús, -17 diálogos por formularios).
- **Tema 7:** pautas de diseño. Estructura clara (punto focal, consistencia, relación, legibilidad y flujo), menús intuitivos, colores y diseño, tipografía legible, elementos interactivos, control del usuario (regla de los 3 clics, mensajes claros y positivos, poder deshacer), y el control adecuado para cada dato.

### Ficha de evaluación

| # | Problema detectado | Dónde | Pauta que incumple | Gravedad (0-4) | Propuesta de mejora |
|:-:|---|---|---|:-:|---|
| 1 | Los menús están desordenados y tienen nombres vagos. «Ayuda» va el primero, «Archivo» está en medio y «Editar» casi al final. «COSAS», «Opciones2», «Varios» y «Otros» no dicen qué contienen, y «Salir» es un menú en lugar de una opción. | Barra de menús | **Menús intuitivos** (orden estándar, acciones claras) · **Consistencia** · ISO 9241-14 | 3 | Usar el orden estándar: Archivo · Editar · Ver · Socios · Cuotas · Informes · Ayuda. Repartir el contenido de «COSAS», «Opciones2», «Varios» y «Otros» en el menú que le corresponda. «Salir» pasa a ser la última opción de Archivo. |
| 2 | Las acciones más frecuentes están enterradas. Para dar de alta hay que recorrer cuatro niveles en cascada («Socios ▸ Gestión ▸ Altas ▸ Nuevo ▸»). Para guardar hay que seguir seis pasos («Archivo ▸ Opciones2 ▸ Datos ▸ Persistencia ▸ Guardar socio ▸ Confirmar»), que solo aparecen escritos en la barra de estado. No hay atajos de teclado. | Barra de menús y barra de estado | **Regla de los 3 clics** · **Menús intuitivos** (evitar cascadas complejas) · **Agiliza lo frecuente** · **Atajos de teclado** | 3 | Dejar «Socios ▸ Nuevo socio» (**Ctrl+N**) y «Archivo ▸ Guardar socio» (**Ctrl+S**) a un solo nivel, también como botones en la barra de herramientas y en el formulario. Mostrar los atajos junto a cada opción del menú (Ctrl+N, Ctrl+S, Ctrl+F, Ctrl+Z, Supr, Esc). |
| 3 | El menú contextual tiene 17 opciones y 6 submenús en cascada («Imprimir ▸», «Exportar ▸», «Enviar ▸», «Historial ▸», «Pagos ▸», «Etiquetas ▸»). Además, solo se descubre por un texto escrito bajo la tabla. | Menú contextual de la lista de socios (clic derecho) | **Menús contextuales:** 7 opciones como máximo (enunciado; 7-10 en los temas) y sin cascadas · **Sobrecarga visual** | 3 | Reducirlo a 7 opciones sin cascadas: Editar · Renovar cuota · Congelar · Pagos · Notas · Imprimir ficha · Dar de baja… Copiar, Cortar y Pegar pasan al menú Editar. Exportar, Enviar, Etiquetas e Historial pasan a Socios o Informes, para que todo siga siendo accesible desde otro sitio. |
| 4 | «Dar de baja» está mezclada entre «Enviar» y «Editar», sin separador y sin confirmación. Explica que *«algunos han borrado fichas sin querer»*. | Menú contextual de la lista de socios | **Evita y explica errores** · **Supr = eliminar con confirmación** · **Poder deshacer acciones** | 4 | Ponerla la última, tras un separador y en rojo. Pedir confirmación con el nombre del socio («¿Dar de baja a Ana Ruiz?» con los botones «Dar de baja» y «Cancelar») y permitir reactivar o deshacer. |
| 5 | Dos datos de una sola opción entre pocas usan el control equivocado. El sexo se escribe a mano («escriba H, M u O»), así que se puede escribir cualquier cosa. El tipo de cuota usa casillas, así que se pueden marcar varias cuotas aunque un socio solo tiene una. | Formulario de alta · «Sexo» y «Tipo cuota» | **El control adecuado para cada dato** (una opción entre pocas → botones de radio) · **Minimiza la memoria** · ISO 9241-17 | 3 | Usar botones de radio en los dos campos: Hombre · Mujer · Otro, y Básica · Plus · Premium · Joven · Senior, cada grupo con una sola selección. |
| 6 | La fecha y la provincia obligan a recordar formatos y códigos. La fecha es un campo de texto que admite dos formatos («dd/mm/aaaa o mm-dd-aa»), y la tabla ya muestra el efecto: «07-21-01» junto a «12/03/99». La provincia se introduce con su código INE, y en la tabla aparecen números (41, 21, 29) en lugar del nombre. | Formulario de alta · «F. nac» y «Prov. (cód. INE)» | **Minimiza la memoria** («Sevilla» en vez de «41») · **El control adecuado para cada dato** (fecha → DatePicker; una entre muchas → ComboBox) · **Evita errores** | 3 | Usar un selector de fecha (DatePicker) con formato único dd/mm/aaaa y ejemplo visible («ej.: 14/05/2003»), y un ComboBox con el nombre de las provincias y autocompletado. |
| 7 | La botonera destaca lo peligroso y confunde lo demás. «BORRAR TODO» es el elemento más grande y llamativo del formulario, rojo intenso y pegado a «OK», y no pide confirmación. Además, «OK» y «Aceptar» parecen hacer lo mismo y «Cancel» está en inglés. | Formulario de alta · botonera inferior | **Punto focal** (destacar lo importante) · **Botones con verbos** («Guardar», no «OK») · **Evita errores** · **Consistencia** | 4 | Destacar la acción principal, «Guardar socio», junto a «Cancelar». Separar «Borrar formulario…» con un estilo discreto (solo borde rojo) y confirmación. Todo en castellano y con verbos. |
| 8 | El aspecto no ayuda a leer ni a entender. Hay texto rojo y naranja sobre fondo oliva oscuro, y texto rojo sobre verde en la tabla: poco contraste y un rojo usado para todo. El título «ALTA DE SOCIO NUEVO!!!» va en mayúsculas, subrayado y con triple exclamación, en una fuente informal. Los iconos de la barra (⚙ ☼ ⌘ ✿ ⚑ ☢) no se reconocen ni tienen texto ni tooltip. | Pantalla completa · formulario, tabla, título y barra de herramientas | **Colores y diseño** (paleta coherente, no abusar del color) · **Tipografía legible** (fuentes familiares, texto oscuro sobre claro, sin exceso de negritas o subrayados) · **Iconos sencillos y reconocibles; si dudas, icono + texto** | 3 | Usar una paleta de 3-4 colores con contraste ≥ 4,5:1: fondo claro, texto oscuro, un color de acento para la acción principal y el rojo solo para peligro. Título «Alta de socio» en una sans-serif del sistema (Segoe UI). Iconos estándar (nuevo, guardar, buscar, imprimir, ayuda) con texto o tooltip que incluya el atajo. |
| 9 | El mensaje de error «⚠ ERROR 0x45 · Dato inválido. Operación abortada por el usuario. ¿Desea no cancelar?» tiene varios fallos. Usa un código interno y no dice qué dato falla. Culpa al usuario. Tiene una doble negación y botones ambiguos («Sí» / «No»). Además aparece en un panel lejos del campo erróneo. | Panel de error (bajo la tabla) | **Mensajes claros, positivos y con salida** · **Lenguaje del usuario, nunca códigos internos** · **Sin culpar** · **Botones con verbos** · **Relación** | 4 | Reescribirlo: «Revisa la fecha de nacimiento. Escríbela con el formato dd/mm/aaaa, por ejemplo 14/05/2003.» con el botón «Corregir». Mostrarlo junto al campo afectado y llevar el foco a él. |

### Cobertura de las categorías pedidas

| Categoría exigida | Problemas |
|---|---|
| Menús | 1, 2 |
| Menú contextual | 3, 4 |
| Controles | 5, 6, 7 |
| Color o tipografía | 8 |
| Mensajes | 9 |

### Resumen por gravedad

| Gravedad | Nº | Problemas |
|---|:-:|---|
| 4 · Catastrófico | 3 | 4, 7, 9 |
| 3 · Grave | 6 | 1, 2, 3, 5, 6, 8 |

Los tres problemas catastróficos explican las quejas de recepción. Por el 4 y el 7 se borran fichas sin querer, y por el 9 el usuario no sabe qué ha fallado ni cómo seguir. Los graves de menús y controles (2, 5 y 6) explican que tarden mucho y se equivoquen al rellenar los datos.


---

# Tarea 8 · Distribución de GymFit Manager

**Desarrollo de Interfaces · Distribución de aplicaciones**
**Alumno:** Alberto Larios Espina

GymFit Manager se instalará en los ordenadores de recepción de la cadena GymFit. Esta parte documenta cómo se ha empaquetado, firmado e instalado la aplicación rediseñada.

## Descargas

| Fichero | Descripción | Descarga |
|---|---|---|
| `GymFitManager-Setup-1.0.exe` | Instalador de Windows con asistente | [Descargar](https://github.com/littledumbduck/di_ud67_gymfit/releases/download/v1.0/GymFitManager-Setup-1.0.exe) |
| `gymfit-manager.jar` | JAR ejecutable **firmado** | [Descargar](https://github.com/littledumbduck/di_ud67_gymfit/releases/download/v1.0/gymfit-manager.jar) |
| Release v1.0 | Página con todos los ficheros | [Ver release](https://github.com/littledumbduck/di_ud67_gymfit/releases/tag/v1.0) |

**Requisito:** Java 21 instalado (por ejemplo, [Eclipse Temurin 21](https://adoptium.net/temurin/releases/?version=21)).

**Sumas SHA-256** para comprobar la descarga:

```
ab3703ea09c8a51ad58e8cd502f09d55dfca2b0a9b51c9358930c92b3b524355  gymfit-manager.jar
d0f3ea5a222903c92801c3c908664676fe1064018b73a5ed51f8195d5c026f6f  GymFitManager-Setup-1.0.exe
```

## 1. JAR ejecutable

El proyecto se empaqueta con Maven y el plugin `maven-shade-plugin`, que genera un único JAR con las clases de la aplicación, los ficheros FXML y CSS y las librerías (JavaFX, ValidatorFX e Ikonli). La clase con el método `main` es `com.example.di_ud67_gymfit.Launcher`, que llama a `Application.launch`. Se usa `Launcher` y no `GymFitApplication` porque una clase que extiende `Application` no arranca desde un JAR sin módulos.

Configuración relevante del `pom.xml`:

- `ManifestResourceTransformer` con `mainClass` = `com.example.di_ud67_gymfit.Launcher`.
- `ServicesResourceTransformer`, que fusiona los ficheros `META-INF/services`. Sin él Ikonli no encuentra sus iconos (error `Cannot resolve 'fas-user-plus'`).
- Filtros que excluyen `module-info.class` y las firmas `*.SF`, `*.DSA` y `*.RSA` de las librerías, para que no choquen con la firma propia.

Se construye con JDK 21 (el proyecto usa `release 21`):

```powershell
.\mvnw.cmd clean package
```

El resultado es `target/gymfit-manager.jar`, que se prueba con:

```powershell
java -jar target\gymfit-manager.jar
```

## 2. Firma digital con jarsigner

**Keystore.** Es un fichero protegido con contraseña que guarda claves privadas y certificados. Aquí es `gymfit-keystore.jks` (formato PKCS12), guardado **fuera del repositorio**, igual que la contraseña.

**Alias.** Es el nombre de una entrada dentro del keystore. La clave de la firma se llama `gymfit`, y `jarsigner` lo usa para saber con qué clave firmar.

Creación del keystore y firma (la contraseña se teclea cuando la herramienta la pide):

```powershell
keytool -genkeypair -alias gymfit -keyalg RSA -keysize 2048 -validity 365 `
  -keystore gymfit-keystore.jks -storetype PKCS12 `
  -dname "CN=Alberto Larios, OU=DAM, O=GymFit, C=ES"

jarsigner -keystore gymfit-keystore.jks -tsa http://timestamp.digicert.com `
  target\gymfit-manager.jar gymfit
```

Verificación:

```powershell
jarsigner -verify target\gymfit-manager.jar
```

El resultado es `jar verified.` Jarsigner avisa de que el certificado es autofirmado: esa es la razón por la que Windows muestra «Editor desconocido» al instalar. Garantiza que el JAR no se ha modificado después de firmarlo, pero no identifica a una entidad de confianza.

**Ficheros que añade la firma** (dentro de `META-INF/` del JAR):

| Fichero | Qué es |
|---|---|
| `GYMFIT.SF` | *Signature File*. Contiene el resumen (hash) de cada entrada del `MANIFEST.MF`. Es lo que se firma. |
| `GYMFIT.RSA` | Bloque de firma. Contiene la firma digital del `.SF` y el certificado con la clave pública. La extensión depende del algoritmo de la clave: `.DSA` para una clave DSA, `.RSA` para RSA (nuestro caso) y `.EC` para curva elíptica. |

Si se modifica cualquier fichero del JAR después de firmarlo, su resumen deja de coincidir y la verificación falla.

## 3. Ejecutable EXE con Launch4j

Se usó Launch4j 3.50 para envolver el JAR en `GymFitManager.exe`. La configuración queda guardada en [`distribucion/launch4j.xml`](distribucion/launch4j.xml).

| Pestaña | Campo | Valor |
|---|---|---|
| Basic | Output file | `dist\GymFitManager.exe` |
| Basic | Jar | `dist\gymfit-manager.jar` (el JAR firmado) |
| Basic | Icon | [`distribucion/gymfit.ico`](distribucion/gymfit.ico) |
| Header | Header type | **GUI** (sin ventana de consola) |
| JRE | Min JRE version | **21** |
| JRE | JDK preference | Preferir JRE |
| Version info | Producto / versión | GymFit Manager · 1.0 |

El `.exe` busca Java 21 en `JAVA_HOME` y en el registro de Windows. Si no lo encuentra, muestra el mensaje «This application requires a Java Runtime Environment 21». Se comprobó en el equipo de pruebas antes de instalar Java 21.

## 4. Asistente de instalación con Inno Setup

El instalador se genera con Inno Setup 6 a partir del script [`distribucion/gymfit.iss`](distribucion/gymfit.iss). La licencia que muestra está en [`distribucion/LICENSE.txt`](distribucion/LICENSE.txt).

| Aspecto | Valor |
|---|---|
| Aplicación | GymFit Manager, versión 1.0, editor Alberto Larios |
| Ruta por defecto | `C:\Program Files\GymFit Manager` (el usuario puede cambiarla) |
| Ficheros instalados | `GymFitManager.exe`, `gymfit-manager.jar` y `LICENSE.txt` |
| Asistente | En español, con licencia, carpeta de destino, carpeta del Menú Inicio, resumen, progreso y fin |
| Accesos | Menú Inicio, desinstalador y, opcionalmente, escritorio |
| Permisos | Administrador (necesario para escribir en Program Files) |

Compilación (el instalador queda en `dist\`):

```powershell
ISCC.exe distribucion\gymfit.iss
```

### Capturas del asistente

| Paso | Captura |
|---|---|
| Aviso de SmartScreen (el instalador no tiene firma de confianza) | ![SmartScreen](capturas/smartscreen.png) |
| Acuerdo de licencia | ![Licencia](capturas/asistente-licencia.png) |
| Carpeta de destino (elegible) | ![Ruta](capturas/asistente-ruta.png) |
| Carpeta del Menú Inicio | ![Menú Inicio](capturas/asistente-menu-inicio.png) |
| Listo para instalar | ![Listo](capturas/asistente-listo.png) |
| Instalación completada | ![Fin](capturas/asistente-fin.png) |

## 5. Paquete Linux (DEB) con checkinstall

> **Nota:** no tengo actualmente un equipo con Linux ni similar, por lo que tras consultar con una IA no puedo generar un .deb. Los pasos que describo han sido asistidos por IA, explicando cómo se debe hacer e intentando aprender cómo hacerlo. Aquí **describo el proceso** tal y como se haría en Ubuntu. Según supervisión de la IA, estos comandos son los correctos para realizar el ejecutable.

### ¿Qué es checkinstall?

`checkinstall` observa lo que hace `make install` y, en vez de copiar los ficheros directamente al sistema, los empaqueta en un `.deb`. Así el programa queda registrado en el gestor de paquetes y se puede desinstalar limpiamente con `apt`/`dpkg`.

### Proceso

1. **Preparar el equipo** (Ubuntu/Debian) con las herramientas necesarias:

   ```bash
   sudo apt update
   sudo apt install checkinstall make git maven openjdk-21-jdk
   ```

2. **Descargar y compilar el proyecto en Linux.** El JAR hay que recompilarlo en Linux, porque Maven incluye las librerías nativas de JavaFX del sistema donde se compila (el JAR de Windows no sirve en Linux).

   ```bash
   git clone https://github.com/littledumbduck/di_ud67_gymfit.git
   cd di_ud67_gymfit
   mvn clean package
   ```

   Se genera `target/gymfit-manager.jar`.

3. **Crear un `Makefile`** con una regla `install` que copie el JAR y cree un lanzador:

   ```makefile
   PREFIX = /opt/gymfit-manager

   install:
   	install -d $(PREFIX) /usr/local/bin
   	install -m 644 target/gymfit-manager.jar $(PREFIX)/gymfit-manager.jar
   	echo '#!/bin/sh' > /usr/local/bin/gymfit-manager
   	echo 'exec java -jar $(PREFIX)/gymfit-manager.jar "$$@"' >> /usr/local/bin/gymfit-manager
   	chmod 755 /usr/local/bin/gymfit-manager
   ```

   (Las líneas de cada regla empiezan con un tabulador, no con espacios.)

4. **Generar el DEB** con checkinstall en lugar de ejecutar `make install` a mano:

   ```bash
   sudo checkinstall --pkgname=gymfit-manager --pkgversion=1.0 --pkgrelease=1 \
     --pkgarch=all --maintainer="Alberto Larios" --requires="default-jre" \
     --nodoc --default make install
   ```

   Se crea el fichero `gymfit-manager_1.0-1_all.deb` y queda instalado el programa. La dependencia `default-jre` hace que apt instale Java si falta.

5. **Ejecutar la aplicación** desde una terminal con `gymfit-manager`.

### Comandos para instalar, desinstalar, limpiar y purgar

| Acción | Comando | Qué hace |
|---|---|---|
| Instalar | `sudo dpkg -i gymfit-manager_1.0-1_all.deb` | Instala el paquete `.deb` descargado. |
| Desinstalar | `sudo apt-get remove gymfit-manager` | Quita el programa pero conserva sus ficheros de configuración. |
| Limpiar | `sudo apt-get clean` | Borra de la caché (`/var/cache/apt/archives`) los paquetes `.deb` descargados. No desinstala nada. |
| Purgar | `sudo apt-get purge gymfit-manager` | Quita el programa **y** sus ficheros de configuración. |

Si `dpkg -i` se queja de dependencias que faltan, se resuelve con `sudo apt-get install -f`.

## 6. Distribución y prueba

### Publicación

Los ficheros se publican en **GitHub Releases** (etiqueta `v1.0`), no dentro del código del repositorio. Se creó con la CLI de GitHub:

```powershell
gh release create v1.0 "dist\GymFitManager-Setup-1.0.exe" "dist\gymfit-manager.jar" `
  --title "GymFit Manager 1.0" `
  --notes "Primera versión distribuible de GymFit Manager. Requiere Java 21. El JAR está firmado con un certificado autofirmado."
```

| Release publicada | Ficheros adjuntos |
|---|---|
| ![Release](capturas/release-panel.png) | ![Ficheros](capturas/release-assets.png) |

### Prueba de instalación

La instalación se probó en **mi equipo de trabajo** (Windows 11), no en una máquina virtual. Aunque ese equipo ya tiene herramientas de desarrollo, se hizo una instalación completa partiendo de cero: se descargó el instalador desde el enlace de la Release y se ejecutó el asistente.

1. Descarga del instalador desde la Release:

   ![Descarga](capturas/descarga-guardar.png)

2. Instalación con el asistente (capturas del apartado 4) y arranque al terminar con la casilla «Ejecutar GymFit Manager».

3. La aplicación arranca y muestra la pantalla de alta de socio:

   ![Aplicación instalada](capturas/app-instalada.png)

4. Desinstalación desde **Configuración → Aplicaciones → Aplicaciones instaladas** (GymFit Manager versión 1.0, 24,5 MB, editor Alberto Larios), con el desinstalador creado por Inno Setup:

   | Aplicaciones instaladas | Confirmación | Resultado |
   |---|---|---|
   | ![Aplicaciones](capturas/desinstalar-aplicaciones.png) | ![Confirmar](capturas/desinstalar-confirmar.png) | ![Fin](capturas/desinstalar-fin.png) |

   Windows indica que GymFit Manager «se desinstaló satisfactoriamente de su sistema».

## Uso de IA

He usado IA (Claude, de Anthropic) como ayuda en esta tarea. En concreto, para:

- Preparar una guía en PDF con los pasos de la tarea para que me ayude en el paso a paso. Adjunto el PDF ([`guia-distribucion.pdf`](guia-distribucion.pdf)) en la raíz del proyecto por si se quiere revisar. El PDF se generó al principio de la tarea, por lo que algunas cosas puede que no concuerden porque surgieron problemas mientras hacía la tarea y el PDF no se ha modificado.
- Asistirme en escribir la configuración de Launch4j y el script de Inno Setup. He generado el icono `gymfit.ico` y el texto de `LICENSE.txt` con Claude ya que no tengo demasiados conocimientos sobre licencias y legalidad en ello.
- Redactar la descripción del paquete DEB, la explicación de la firma y las tablas de este README, ya que no tengo Linux ni similar en ningún PC para poder probarlo. Por ello, no he podido comprobar si es funcional el paso a paso que he hecho.

Las decisiones de qué hacer y en qué orden, la ejecución de los commits, la publicación de la Release y las pruebas de instalación con las capturas las hice yo. Todo paso que he hecho en esta tarea que me ha ayudado la IA ha estado bajo mi supervisión para poder entender cómo se hace y poder aprender, así poder hacerlo por mí mismo en el futuro.
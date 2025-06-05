# Acerca de

Sistema de Administración de Citas Médicas desarrollado en Java. Permite registrar doctores y pacientes, crear y gestionar citas médicas, y controlar el acceso mediante administradores. Toda la información se almacena en archivos CSV para garantizar portabilidad y simplicidad.

# Proyecto

## Diagrama de flujo

![Diagrama de flujo](ruta/al/diagrama.png)

## Descripción de Clases

### Doctor
- **Atributos**: 
  - `id`: Identificador único del doctor.
  - `nombre`: Nombre completo del doctor.
  - `especialidad`: Especialidad médica del doctor.
- **Métodos**:
  - `getId()`: Retorna el identificador del doctor.
  - `getNombre()`: Retorna el nombre del doctor.
  - `getEspecialidad()`: Retorna la especialidad del doctor.
  - `setId(id)`: Establece el identificador del doctor.
  - `setNombre(nombre)`: Establece el nombre del doctor.
  - `setEspecialidad(especialidad)`: Establece la especialidad del doctor.

### Paciente
- **Atributos**: 
  - `id`: Identificador único del paciente.
  - `nombre`: Nombre completo del paciente.
- **Métodos**:
  - `getId()`: Retorna el identificador del paciente.
  - `getNombre()`: Retorna el nombre del paciente.
  - `setId(id)`: Establece el identificador del paciente.
  - `setNombre(nombre)`: Establece el nombre del paciente.

### Cita
- **Atributos**: 
  - `id`: Identificador único de la cita.
  - `fecha`: Fecha de la cita.
  - `hora`: Hora de la cita.
  - `motivo`: Motivo de la cita.
  - `doctor`: Doctor asignado a la cita.
  - `paciente`: Paciente asignado a la cita.
- **Métodos**:
  - `getId()`: Retorna el identificador de la cita.
  - `getFecha()`: Retorna la fecha de la cita.
  - `getHora()`: Retorna la hora de la cita.
  - `getMotivo()`: Retorna el motivo de la cita.
  - `getDoctor()`: Retorna el doctor asignado a la cita.
  - `getPaciente()`: Retorna el paciente asignado a la cita.
  - `setId(id)`: Establece el identificador de la cita.
  - `setFecha(fecha)`: Establece la fecha de la cita.
  - `setHora(hora)`: Establece la hora de la cita.
  - `setMotivo(motivo)`: Establece el motivo de la cita.
  - `setDoctor(doctor)`: Establece el doctor asignado a la cita.
  - `setPaciente(paciente)`: Establece el paciente asignado a la cita.

### Administrador
- **Atributos**: 
  - `usuario`: Nombre de usuario del administrador.
  - `contraseña`: Contraseña del administrador.
- **Métodos**:
  - `getUsuario()`: Retorna el nombre de usuario del administrador.
  - `getContraseña()`: Retorna la contraseña del administrador.
  - `setUsuario(usuario)`: Establece el nombre de usuario del administrador.
  - `setContraseña(contraseña)`: Establece la contraseña del administrador.

### DBInitializer
- **Métodos**:
  - `crearArchivosSiNoExisten()`: Crea los archivos necesarios si no existen.

### Main
- **Métodos**:
  - `main()`: Método principal que inicia la ejecución del programa.

# Guías

## Configuración

### Requisitos
- Java 11 o superior
- IntelliJ IDEA o cualquier otro IDE compatible con Java

### Clonar el repositorio

git clone https://github.com/tu_usuario/fbcmd4j.git
cd fbcmd4j

Ejecución del Programa

Desde IntelliJ IDEA

Abre IntelliJ IDEA.

Ve a File > Open y selecciona la carpeta del proyecto fbcmd4j.

Espera a que el IDE cargue el proyecto y resuelva las dependencias.

Navega a la clase Main.java.

Haz clic derecho sobre el archivo y selecciona Run 'Main.main()'.

El programa se ejecutará en la consola integrada.

Desde la Terminal

Abre una terminal y navega a la carpeta del proyecto.

Compila el proyecto con:

javac -d out src/*.java

Ejecuta el programa con:

java -cp out Main

Generación del FAT JAR

Usando IntelliJ IDEA

Abre IntelliJ IDEA.

Ve a File > Project Structure.

En la sección Artifacts, haz clic en el botón + y selecciona JAR > From modules with dependencies.

Selecciona el módulo principal (Main) y asegúrate de que esté marcada la opción Extract to the target JAR.

Define la clase principal (Main) en el campo correspondiente.

Haz clic en OK y luego en Apply.

Ve a Build > Build Artifacts > Build.

El archivo .jar se generará en la carpeta out/artifacts.

Usando Gradle

Asegúrate de tener un archivo build.gradle con el siguiente contenido:

plugins {
    id 'java'
    id 'application'
}

mainClassName = 'Main'

jar {
    manifest {
        attributes 'Main-Class': mainClassName
    }
    from {
        configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) }
    }
    duplicatesStrategy = DuplicatesStrategy.EXCLUDE
}

Ejecuta el siguiente comando para generar el .jar:

./gradlew clean build

El archivo .jar estará en build/libs.
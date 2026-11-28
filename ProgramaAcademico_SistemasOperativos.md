Diseñado por [Prof. Saúl Zalimben](https://www.szalimben.com.py)
**Programa Académico**

# Sistemas Operativos

## Descripción del Curso

Este curso introduce al estudiante en los fundamentos de los sistemas operativos, abordando los conceptos esenciales relacionados con su estructura, funcionamiento y administración. Se estudian la evolución y clasificación de los sistemas operativos, la gestión de usuarios y procesos, el entorno de trabajo, las herramientas de administración y la organización del sistema de archivos.

Mediante actividades sincrónicas y asincrónicas, el estudiante desarrollará competencias para utilizar y administrar de forma básica un sistema operativo, aplicando herramientas de línea de comandos e interfaces gráficas para la gestión de usuarios, procesos, archivos y recursos del sistema, fortaleciendo una base sólida para asignaturas avanzadas de informática y administración de sistemas.


## Objetivos del Curso 

### Objetivo General

Identificar los conceptos y variables fundamentales que componen un
sistema operativo.

### Objetivos Específicos

#### Conocimientos -- Saber

Al finalizar la asignatura, el estudiante será capaz de:

- Describir la evolución histórica de los sistemas operativos, identificando sus principales generaciones, características y tendencias.
- Explicar la arquitectura básica y los componentes fundamentales de un sistema operativo, incluyendo la gestión de usuarios, procesos, memoria, archivos y dispositivos.
- Diferenciar los distintos tipos y clasificaciones de sistemas operativos según su arquitectura, propósito y forma de procesamiento.
- Identificar los mecanismos de autenticación, autorización y seguridad utilizados en la administración de usuarios y grupos.
- Reconocer la estructura lógica del sistema de archivos, la organización del disco y la jerarquía de directorios en sistemas operativos modernos.

#### Habilidades -- Saber hacer

Al finalizar la asignatura, el estudiante será capaz de:

- Administrar usuarios, grupos y permisos básicos mediante herramientas del sistema operativo y la línea de comandos.
- Utilizar comandos fundamentales para la gestión de archivos, directorios, procesos y servicios en un entorno de sistema operativo.
- Instalar y configurar un sistema operativo básico, realizando las operaciones iniciales de instalación, inicio de sesión y administración de cuentas de usuario.
- Interpretar el estado del sistema mediante herramientas de monitoreo para identificar procesos, consumo de recursos y servicios en ejecución.
- Organizar la información del sistema utilizando adecuadamente la estructura de directorios y los mecanismos de almacenamiento disponibles.

#### Competencias -- Saber ser y saber integrar

Al finalizar la asignatura, el estudiante será capaz de:

- Aplicar buenas prácticas en la administración básica de sistemas operativos, considerando criterios de seguridad, organización y uso eficiente de los recursos.
- Resolver problemas básicos relacionados con la administración de usuarios, procesos y archivos utilizando herramientas propias del sistema operativo.
- Seleccionar las herramientas más apropiadas para realizar tareas de administración y mantenimiento según las características del sistema operativo utilizado.
- Trabajar de manera autónoma en ambientes Linux o Windows, ejecutando procedimientos de administración con responsabilidad y criterio técnico.
- Valorar la importancia del sistema operativo como componente fundamental para el funcionamiento, administración y seguridad de los sistemas informáticos.

## Unidades de Aprendizaje

### Unidad 1. Fundamentos de los Sistemas Operativos

**Resultado de aprendizaje:** Comprender la función, estructura y
componentes fundamentales de un sistema operativo.

- Introducción a los Sistemas Operativos 
- Evolución histórica 
- Clasificación de los Sistemas Operativos 
- Arquitectura general del Sistema Operativo 
- Componentes principales 
- El computador y el Sistema Operativo 
- Llamadas al Sistema (System Calls) 
- Shell y Terminales


### Unidad 2. Instalación, Arranque y Administración del Sistema

**Resultado de aprendizaje:** Administrar el ciclo de vida del sistema
operativo y sus servicios básicos.

- Instalación de un Sistema Operativo 
- Secuencia de arranque (Boot Process) 
- BIOS y UEFI 
- Proceso `init` 
- `systemd` 
- Archivos de inicio 
- Alta y baja del sistema 
- Sincronización memoria-disco 
- Comandos `halt`, `reboot` y `shutdown` 
- Administración de servicios con `systemctl`

### Unidad 3. Administración de Usuarios y Seguridad

**Resultado de aprendizaje:** Administrar usuarios, grupos y permisos
aplicando principios básicos de seguridad.

- Autenticación y autorización 
- Usuarios 
- Grupos 
- Permisos 
- Administración de cuentas 
- Administración de grupos
- Seguridad básica 
- Privilegios 
- Control de acceso

### Unidad 4. Administración mediante Shell

**Resultado de aprendizaje:** Automatizar tareas administrativas
mediante la línea de comandos y scripts.

- Terminal y Bash 
- Variables 
- Alias 
- Pipes 
- Redirecciones 
- Expansión de comandos 
- Scripts Bash 
- Automatización 
- Cron 
- Comandos básicos del sistema

### Unidad 5. Virtualización

**Resultado de aprendizaje:** Diferenciar las principales tecnologías de
virtualización utilizadas actualmente.

- Concepto de Virtualización 
- Emulación 
- Hipervisores Tipo I 
- Hipervisores Tipo II 
- Virtualización asistida por hardware
- Paravirtualización 
- Máquinas virtuales 
- VirtualBox 
- Contenedores 
- Introducción a Docker


### Unidad 6. Gestión de Procesos (Fundamentos)

**Resultado de aprendizaje:** Explicar cómo el sistema operativo
administra procesos e hilos.

- Concepto de proceso 
- Estados de un proceso 
- PCB 
- Creación y destrucción de procesos 
- Jerarquía de procesos 
- Procesos del sistema 
- Procesos de usuario 
- Alta y baja de procesos 
- Hilos de ejecución 
- Implementación de procesos


### Unidad 7. Planificación de Procesos

**Resultado de aprendizaje:** Comparar los principales algoritmos de
planificación y su impacto en el rendimiento.

- Objetivos de la planificación 
- Planificación a largo, mediano y corto plazo 
- FCFS 
- SJF 
- Prioridades 
- Round Robin 
- Planificación de hilos 
- Planificación en multiprocesadores

### Unidad 8. Concurrencia y Sincronización

**Resultado de aprendizaje:** Aplicar mecanismos de sincronización para
coordinar procesos e hilos concurrentes.

- Concurrencia 
- Paralelismo 
- Comunicación entre procesos (IPC) 
- Condiciones de carrera 
- Sección crítica 
- Mutex
- Semáforos 
- Monitores 
- Variables de condición 
- Patrones de hilos (Productor--Consumidor, Lectores--Escritores, Thread Pool)

### Unidad 9. Interbloqueos (Deadlocks)

**Resultado de aprendizaje:** Analizar y resolver problemas asociados a
interbloqueos.

- Concepto 
- Condiciones necesarias 
- Prevención
- Evasión 
- Detección 
- Recuperación 
- Algoritmo del Banquero 
- Algoritmo del Avestruz

### Unidad 10. Administración de Memoria

**Resultado de aprendizaje:** Explicar los mecanismos utilizados para la
administración eficiente de la memoria.

- Organización de memoria 
- Espacio de direccionamiento
- Memoria caché 
- Asignación contigua 
- Fragmentación 
- Segmentación 
- Paginación 
- Memoria virtual 
- Reemplazo de páginas

### Unidad 11. Sistemas de Archivos y Almacenamiento

**Resultado de aprendizaje:** Comprender la organización lógica y física
del almacenamiento administrado por el sistema operativo.

- Directorios y Archivos
- Organización de archivos
- Sistemas de archivos 
- Organización física del disco 
- Asignación contigua, ligada e indexada 
- Datos y metadatos 
- Integridad 
- Fallos y recuperación 
- Compresión y Deduplicación 
- RAID 
- Sistemas de archivos remotos y por red (NFS, SSHFS, NAS, etc.)

## Bibliografía Básica
- Gunnar Wolf, Mokhtar Ebrahim e Igor Iztok Kovačić — Fundamentos de Sistemas Operativos.
- Remzi H. Arpaci-Dusseau & Andrea C. Arpaci-Dusseau — Operating Systems: Three Easy Pieces.

## Bibliografía Complementaria
- Abraham Silberschatz, Peter B. Galvin & Greg Gagne — Operating System Concepts.
- Andrew S. Tanenbaum & Herbert Bos — Modern Operating Systems.
- Brian Ward — How Linux Works.

## Notas Adicionales
- Preparado para un curso de grado o de introducción de 11/12 semanas lectivas, con 2 clases síncronas por semana de 1,5 horas por clase (3 horas semanales).
- La misma puede desarrollarse en modalidad virtual (sincrónica y asincrónica) o presencial.

### Recomendación de horas
- Carga horaria total: 144 horas 
    - Hs Teóricas: 36 horas
    - Hs Prácticas: 36 horas
    - Hs Independientes: 72 horas (Trabajos Individuales y Prácticos)


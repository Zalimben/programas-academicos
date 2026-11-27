# Programa académico - Compiladores

## Descripción del curso

La asignatura Compiladores estudia los principios, técnicas y estructuras que permiten traducir un programa escrito en un lenguaje fuente a una representación ejecutable. Integra conocimientos de lenguajes formales, algoritmos, estructuras de datos, arquitectura de computadores, sistemas operativos e ingeniería de software para explicar el recorrido completo desde el código fuente hasta su ejecución.

El curso adopta un enfoque teórico-práctico centrado en la construcción incremental de un compilador para **MiniC**, un subconjunto pedagógico del lenguaje C. El compilador se implementa en C e incorpora análisis léxico, análisis sintáctico, árbol de sintaxis abstracta, análisis semántico, tabla de símbolos, traducción dirigida por sintaxis, representación intermedia, generación de código y ejecución mediante una máquina virtual de pila. Esta construcción permite relacionar cada concepto formal con un componente observable y verificable.

El programa conserva los fundamentos de la construcción de compiladores y los vincula con prácticas contemporáneas: diseño modular, diagnósticos precisos, pruebas automatizadas, representaciones intermedias, validación de entradas y comparación con infraestructuras como LLVM, máquinas virtuales y WebAssembly. El alcance prioriza la comprensión y la implementación rigurosa de un compilador pequeño antes que la complejidad de una infraestructura industrial. Su orientación se corresponde con las áreas de traducción y ejecución de lenguajes, representación de programas, análisis sintáctico, análisis semántico, generación de código y sistemas de ejecución contempladas en CS2023.

## Objetivos del curso

### Objetivo general

Diseñar, implementar y justificar un compilador incremental para un lenguaje imperativo reducido, aplicando fundamentos de lenguajes formales, técnicas de análisis y traducción, representaciones intermedias y mecanismos de generación y ejecución de código.

### Objetivos específicos

#### Conocimientos — Saber

Al finalizar la asignatura, el estudiante será capaz de:

- **Identificar** los componentes y artefactos que intervienen en un sistema de traducción de lenguajes.
- **Explicar** las funciones del *frontend*, la representación intermedia, el *backend* y el entorno de ejecución.
- **Comparar** compilación, interpretación, transpilación, ejecución mediante bytecode y compilación JIT.
-  **Relacionar** expresiones regulares y autómatas finitos con el análisis léxico.
-  **Analizar** gramáticas libres de contexto, derivaciones, ambigüedad, precedencia y asociatividad.
-  **Explicar** la función de los ámbitos, las tablas de símbolos, los sistemas de tipos y las reglas semánticas.
-  **Distinguir** las propiedades de diferentes representaciones intermedias y arquitecturas de ejecución.
-  **Analizar** la relación entre generación de código, ensamblado, enlazado, carga y ejecución.

#### Habilidades — Saber hacer

Al finalizar la asignatura, el estudiante será capaz de:

-  **Especificar** el léxico y la sintaxis de un lenguaje reducido mediante expresiones regulares y EBNF.
-  **Implementar** un analizador léxico que produzca tokens, conserve ubicaciones del código fuente y diagnostique entradas inválidas.
-  **Construir** un analizador sintáctico que reconozca programas y produzca un árbol de sintaxis abstracta.
-  **Implementar** una tabla de símbolos, resolver identificadores y comprobar restricciones semánticas.
-  **Traducir** el árbol de sintaxis abstracta a una representación intermedia independiente del mecanismo de ejecución.
-  **Generar** instrucciones para una máquina virtual de pila y ejecutar programas MiniC.
-  **Aplicar** transformaciones y optimizaciones básicas que preserven el comportamiento observable del programa.
-  **Diseñar** pruebas unitarias, negativas, de integración y extremo a extremo para validar el compilador.
-  **Diagnosticar** errores en las diferentes etapas de traducción mediante información precisa y trazable.

#### Competencias — Saber ser y saber integrar

Al finalizar la asignatura, el estudiante será capaz de:

-  **Integrar** fundamentos formales y decisiones de ingeniería en la construcción de un sistema de software complejo.
-  **Justificar** decisiones de diseño mediante criterios de corrección, simplicidad, modularidad y mantenibilidad.
-  **Evaluar** críticamente alternativas de implementación y reconocer sus limitaciones técnicas.
-  **Demostrar** el funcionamiento de una solución mediante código, pruebas, documentación y explicación técnica.
-  **Trabajar** de manera incremental, conservando trazabilidad de cambios y evidencia del proceso de desarrollo.
-  **Utilizar** herramientas de asistencia, incluida la inteligencia artificial, de forma crítica, transparente y subordinada a la comprensión del problema.
-  **Actuar** con rigor ante errores, entradas no confiables, resultados inesperados y limitaciones conocidas del sistema.

## Unidades de Aprendizaje

### Unidad 1. Fundamentos y arquitectura de los sistemas de traducción

**Resultado de aprendizaje:** Explica y compara las etapas, componentes, artefactos y modelos de ejecución de un sistema de traducción, relacionándolos con la arquitectura del compilador MiniC.

#### Lenguajes y sistemas de traducción

- Lenguaje fuente, lenguaje objetivo y semántica del programa.
- Compiladores, intérpretes, ensambladores y transpiladores.
- Compilación anticipada, interpretación, bytecode y compilación JIT.
- Ventajas, limitaciones y contextos de aplicación de cada modelo.

#### Arquitectura de un compilador

- Fases de análisis y síntesis.
- *Frontend*, representación intermedia y *backend*.
- Análisis léxico, sintáctico y semántico.
- Optimización y generación de código.
- Comunicación entre etapas y manejo de errores.

#### Programas y artefactos relacionados

- Preprocesador, compilador, ensamblador, *linker* y *loader*.
- Código ensamblador, código objeto relocalizable y ejecutable.
- Enlazado estático y dinámico.
- Relación entre arquitectura objetivo, sistema operativo y formato de archivo.

#### Arquitectura del proyecto MiniC

- Alcance incremental del lenguaje fuente.
- Organización modular y contratos entre componentes.
- *Compiler driver* y control del proceso de compilación.
- Comparación introductoria con GCC, LLVM, JVM y WebAssembly.

### Unidad 2. Especificación del lenguaje y análisis léxico

**Resultado de aprendizaje:** Especifica e implementa el análisis léxico de MiniC, produciendo tokens con ubicación precisa y diagnósticos ante entradas inválidas.

#### Fundamentos léxicos

- Alfabetos, cadenas, lenguajes, lexemas, patrones y tokens.
- Operaciones regulares y expresiones regulares.
- Autómatas finitos deterministas y no deterministas.
- Correspondencia entre expresiones regulares y autómatas finitos.

#### Especificación léxica de MiniC

- Palabras reservadas e identificadores.
- Constantes enteras.
- Operadores y delimitadores.
- Espacios en blanco y comentarios.
- Coincidencia más larga y prioridad entre reglas.

#### Diseño del analizador léxico

- Contrato de entrada y salida del lexer.
- Representación de tokens, lexemas y valores literales.
- Posiciones y rangos del código fuente mediante `SourceSpan`.
- Recorrido seguro del búfer de entrada.
- Tabla de palabras reservadas.

#### Diagnóstico y validación

- Caracteres no reconocidos.
- Literales fuera de rango.
- Comentarios sin cerrar.
- Estrategias iniciales de recuperación.
- Pruebas del lexer y comparación conceptual con generadores léxicos.

### Unidad 3. Gramáticas, análisis sintáctico y árbol de sintaxis abstracta

**Resultado de aprendizaje:** Diseña la gramática de MiniC e implementa un parser que reconoce su estructura, construye un AST y comunica errores sintácticos útiles.

#### Gramáticas libres de contexto

- Terminales, no terminales, producciones y símbolo inicial.
- Notaciones BNF y EBNF.
- Derivaciones, formas sentenciales y árboles de derivación.
- Ambigüedad gramatical.
- Precedencia y asociatividad de operadores.

#### Preparación de gramáticas para el análisis

- Recursividad izquierda.
- Factorización izquierda.
- Conjuntos FIRST y FOLLOW.
- Propiedades de las gramáticas LL(1).
- Introducción comparativa a los métodos LR.

#### Implementación del parser

- Interfaz entre lexer y parser.
- Análisis descendente recursivo.
- *Lookahead* y consumo de tokens.
- Análisis de expresiones por niveles de precedencia.
- Reconocimiento de declaraciones e instrucciones.

#### Representación sintáctica y errores

- Árbol sintáctico concreto y árbol de sintaxis abstracta.
- Diseño, construcción, recorrido y liberación del AST.
- Asociación de nodos con rangos del código fuente.
- Detección y recuperación básica de errores sintácticos.
- Pruebas positivas y negativas del parser.

### Unidad 4. Análisis semántico y traducción dirigida por sintaxis

**Resultado de aprendizaje:** Implementa la resolución de nombres y las comprobaciones semánticas de MiniC, anotando la representación del programa para preparar su traducción.

#### Fundamentos del análisis semántico

- Diferencia entre sintaxis y semántica estática.
- Reglas y restricciones semánticas.
- Recorridos del AST.
- Separación entre reconocimiento y validación.

#### Tabla de símbolos y ámbitos

- Símbolos, atributos y categorías.
- Inserción, búsqueda y detección de duplicados.
- Declaraciones, vinculaciones y resolución de identificadores.
- Ámbitos, visibilidad y ocultamiento.
- Identificadores internos únicos.

#### Tipos y comprobaciones semánticas

- Tipos básicos y representación interna.
- Compatibilidad y conversión de tipos.
- Validación de expresiones, asignaciones e instrucciones de retorno.
- Uso antes de declaración y redeclaraciones inválidas.
- Diagnósticos semánticos y acumulación controlada de errores.

#### Traducción dirigida por sintaxis

- Definiciones y esquemas de traducción.
- Atributos sintetizados y heredados.
- Dependencias entre atributos.
- Anotación y enriquecimiento del AST.
- Preparación de información para la representación intermedia.

### Unidad 5. Representación intermedia y optimización básica

**Resultado de aprendizaje:** Traduce construcciones de MiniC a una representación intermedia y aplica transformaciones básicas justificando que preservan el comportamiento del programa.

#### Función de la representación intermedia

- Separación entre lenguaje fuente y arquitectura objetivo.
- Propiedades deseables de una IR.
- Representaciones lineales, gráficas y basadas en pila.
- Código de tres direcciones, temporales, etiquetas y saltos.
- Comparación conceptual con LLVM IR y WebAssembly.

#### Traducción del AST

- Traducción de constantes, variables y expresiones.
- Traducción de asignaciones e instrucciones de retorno.
- Traducción de expresiones lógicas con cortocircuito.
- Traducción de estructuras condicionales e iterativas.
- Reglas de traducción y trazabilidad con el código fuente.

#### Flujo de control

- Líderes y bloques básicos.
- Grafo de flujo de control.
- Predecesores, sucesores y alcanzabilidad.
- Introducción a cadenas definición-uso y forma SSA.

#### Optimización elemental

- Preservación semántica.
- Plegado y propagación de constantes.
- Simplificación algebraica.
- Eliminación de código inalcanzable o muerto.
- Validación mediante comparación antes y después de la transformación.

### Unidad 6. Generación de código, ejecución e integración del compilador

**Resultado de aprendizaje:** Genera y ejecuta código para una máquina virtual de pila e integra las etapas del compilador en un sistema funcional, probado y técnicamente justificable.

#### Máquinas abstractas y entorno de ejecución

- Máquinas de pila y máquinas de registros.
- Estado de ejecución, memoria y pila de operandos.
- Contador de programa e instrucciones.
- Representación de valores y control de errores de ejecución.

#### Diseño de la máquina virtual de pila

- Conjunto y formato de instrucciones.
- Constantes, operaciones aritméticas y lógicas.
- Carga, almacenamiento, comparación y saltos.
- Retorno y finalización del programa.
- Codificación, decodificación y validación del bytecode.

#### Generación y ejecución de código

- Correspondencia entre la IR y las instrucciones de la VM.
- Generación de código para expresiones y variables.
- Generación de código para control de flujo.
- Ejecución del bytecode.
- Desensamblado o representación legible de instrucciones.

#### Integración y calidad del compilador

- Integración del lexer, parser, AST, análisis semántico, IR y backend.
- Pruebas unitarias, de integración, regresión y extremo a extremo.
- Pruebas con entradas inválidas y casos límite.
- Gestión de memoria y uso de sanitizadores.
- Comparación de resultados con implementaciones de referencia.
- Limitaciones, extensibilidad y deuda técnica.
- Relación comparativa con la generación de ensamblador y el uso de GCC para ensamblado y enlazado.

## Bibliografía Básica

- Louden, K. C. (1997). Compiler construction: principles and practice. PWS Publishing
- Aho, A. V., Lam, M. S., Sethi, R., & Ullman, J. D. (2006). *Compilers: Principles, Techniques, and Tools* (2.ª ed.). Pearson.

## Bibliografía Complementaria

- Sandler, N. (2024). *Writing a C Compiler: Build a Real Programming Language from Scratch*. No Starch Press.
- Cooper, K. D., & Torczon, L. (2022). *Engineering a Compiler* (3.ª ed.). Morgan Kaufmann.
- Nystrom, R. (2021). *Crafting Interpreters*. Genever Benning.
- Appel, A. W., & Palsberg, J. (2002). *Modern Compiler Implementation in Java* (2.ª ed.). Cambridge University Press.
- Levine, J. R. (2009). *flex & bison*. O'Reilly Media.
- LLVM Project. *LLVM Language Reference Manual* y *Kaleidoscope Tutorial*. Documentación oficial.
- WebAssembly Community Group. *WebAssembly Core Specification*. Especificación oficial del W3C.
- ACM, IEEE Computer Society, & AAAI. (2023). *Computer Science Curricula 2023 (CS2023)*.

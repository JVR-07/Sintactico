![Wallpaper](https://raw.githubusercontent.com/JVR-07/College-Projects/refs/heads/main/Resource/wallpaper_itt.png)
---
**Autor:** Javier Machado Sánchez
  
**Institución:** Instituto Tecnológico de Tijuana
  
**Materia:** Lenguajes y Autómatas II.
  
**Profesor:** Erasmo Estrada Peña.
  
**Fecha:** 21 de Noviembre del 2025.
# Analizador Sintáctico Multilenguaje – JavaCC

## 1\. Descripción General

Este proyecto implementa un analizador léxico y sintáctico utilizando **JavaCC**. El lenguaje definido es de tipado estático y dinámico, soportando programación imperativa, orientada a objetos y características funcionales. El punto de entrada principal es la clase `Main`, que ofrece una interfaz interactiva en consola para analizar texto ingresado manualmente o archivos `.txt`.

El parser valida que la estructura del código cumpla con las reglas gramaticales definidas en `main.jj`.

## 2\. Ejecución y Uso

La clase `Main` inicia un menú interactivo con las siguientes opciones:

1. **Ingresar texto manualmente**: Permite escribir código línea por línea en la consola hasta escribir "salir".  
2. **Analizar archivo .txt**: Solicita la ruta de un archivo para analizar su contenido completo.  
3. **Salir**: Termina la ejecución.

El análisis reporta **"Sintaxis Correcta"** si el código cumple con la gramática, o **"Sintaxis Incorrecta"** detallando el error encontrado.

## 3\. Especificación Léxica (Tokens)

El lenguaje cuenta con un vocabulario extenso (aprox. 300 palabras reservadas y operadores).

### Tipos de Datos y Variables

Soporta declaración explícita de tipos y tipos dinámicos:

* **Primitivos**: `int`, `long`, `float`, `double`, `boolean`, `char`, `byte`.  
* **Dinámicos**: `var`, `let`, `dynamic`.  
* **Complejos**: `string`, `array`, `list`, `vector`, `complex`.

### Palabras Reservadas Principales

* **Control de Flujo**: `if`, `else`, `while`, `loop`, `switch`, `try`, `catch`.  
* **Funciones y Clases**: `function`, `return`, `class`, `extends`, `import`, `export`.  
* **Entrada/Salida**: `print`, `read`.  
* **Operadores Especiales**: `swap`, `|>` (pipe), `=>` (flecha), `<=>` (operador tres vías).

## 4\. Reglas Sintácticas (Gramática)

El símbolo inicial de la gramática es `PROGRAMA`, el cual consiste en un `BLOQUE` de instrucciones seguido del fin de archivo (`EOF`). Un `BLOQUE` puede contener una o más de las siguientes instrucciones:

### 4.1 Declaración y Asignación

* **Declaración**: Tipo de dato seguido de una asignación.  
```csharp
  // Regla: DEFINIR_TIPO_VARIABLE() ESTRUCTURA_ASIGNACION()  
    
  let contador = 10;  
    
  string mensaje = "Hola";  
``` 
* **Asignación**: Variable existente recibiendo un nuevo valor.  
```csharp
  contador = -5;
```
### 4.2 Estructuras de Control

* **Condicional SI (`if`)**: Estructura `if` estándar con paréntesis y llaves.  
```csharp
  if (contador > 0) { ... };  
```
* **Ciclo MIENTRAS (`while`)**:  
```csharp 
  while (condicion) { ... };  
```
* **Ciclo HASTA (`loop-until`)**: Un bucle `do-while` invertido sintácticamente. Ejecuta el bloque y evalúa al final.  
```csharp 
  loop {  
    
      print(i);  
    
  } until (i < 1);  
```
* **Selección Múltiple (`switch`)**: Utiliza `case`, `default` y flechas `=>` para definir los bloques.  
```csharp
  switch (variable) {  
    
      case 1 => { ... }  
    
      default => { ... }  
  };  
```
* **Manejo de Excepciones (`try-catch`)**:  
```csharp 
  try { ... } catch() { ... };
```
### 4.3 Funciones y Métodos

* **Definición (`function`)**: Soporta parámetros opcionales y tipo de retorno (opcional usando sintaxis `: type`).  
```csharp 
  function miFuncion(a, b) : int {  
    
      return a;  
    
  };  
```
* **Llamada**: Se utiliza la palabra reservada `use` o `using` antes del nombre de la función.  
```csharp 
  use miFuncion(1, 2.5);  
```
* **Tubería de Datos (`|>`)**: Permite encadenar llamadas a funciones pasando el resultado como argumento.  
```csharp 
  |> let val = 10 |> use funcion(val);
```
### 4.4 Clases y Objetos

La definición de clases (`DEFINIR_CLASE`) tiene una estructura única dividida en secciones explícitas para herencia, campos y métodos mediante el uso de `extends`, `fields` y `methods` separados por dos puntos `:`.
```csharp
class MiClase -> extends {

    // Bloque de herencia o inicialización

} : fields {

    let atributo = 1;

} : methods;
```
### 4.5 Operaciones Especiales

* **Intercambio (`swap`)**: Intercambia los valores de dos variables usando el operador `<=>`.  
```csharp 
  swap variable1 <=> variable2;  
```
* **Operación Ternaria Estructurada (`?:`)**: Una versión extendida del operador ternario que soporta bloques completos de código para las ramas verdadera y falsa.  
```csharp 
  ?: condicion -> {  
      print("Verdadero");  
  } : {  
      print("Falso");  
  };
```
### 4.6 Entrada y Salida

* **Impresión**: `print("texto");`.  
* **Lectura**: `read => variable;` Utiliza el operador flecha para asignar la entrada a una variable.

## 5\. Estructura del Código Java

El archivo `main.jj` genera las siguientes clases principales:

1. **Main**: Clase principal. Contiene el mapa `TOKEN_NAMES` para depuración y métodos estáticos `analizarInteractivo` y `analizarArchivo` para manejar el flujo de entrada.  
2. **InstruccionInfo**: Clase interna auxiliar utilizada para almacenar metadatos de instrucciones (nombre y línea).  
3. **MainTokenManager**: Gestor de tokens generado por JavaCC.  
4. **ParseException / TokenMgrError**: Clases de manejo de errores sintácticos y léxicos.

## 6\. Ejemplo de Código Soportado

El siguiente fragmento (basado en `codigo-simulado.txt`) demuestra la integración de varias características:
```csharp
// Importación

import std.game.engine as Game;

// Variables globales

let score \= 0;

let high\_score \= 1000;

// Función

function calculateBonus(base) : int {

  return base \+ 100;

};

// Bucle principal

while (RUNNING \== true) {

    read \=\> player\_input;

    

    // Condicional

    if (player\_input \== "swap") {

        // Intercambio de valores

        swap score \<=\> high\_score;

    };

};

// Tubería de datos

|\> let new\_score \= 10 |\> use calculateBonus(new\_score);  
```
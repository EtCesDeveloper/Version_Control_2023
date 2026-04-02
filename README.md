# Version_Control_2023
En este repositorio se explica de manera clara y práctica los conceptos fundamentales del control de versiones, incluyendo Git y buenas prácticas para gestionar cambios en proyectos de software.

# Práctica 01 de Entornos: uso del control de versiones
- Vais a trabajar en equipos de 3 (o 2). Si sois 3, el alumno uno hará las tareas etiquetadas con A y D, el dos B y E, y el 3, C y F. Si sois dos, uno hará A, C y E, el otro B, D y F.
- Usareis un repositorio común, pero trabajaremos en ramas auxiliares, nunca directamente en la principal. 
- No mergearemos las ramas directamente a la principal. Usaremos merge requests que serán aceptados por el siguiente compañero (B revisa y acepta lo de A, C lo de B...).
- Aseguraros de que cada uno utiliza su cuenta de github.
- No borréis las ramas utilizadas.
- Llevad un diario, en el fichero diarioA.md, diarioB.md o diarioC.md, en el que cada uno indique, de manera secuencial, los pasos que va haciendo. Podéis aprovechar el formato md para “poner bonito” el documento. Debería serviros de manual de git para el futuro. Debéis irlo commiteando a lo largo de la práctica. Poned vuestro nombre en la primera línea.
Ej:
```
Pepe Pérez
clono el repositorio con el comando git clone [URL]
creo la rama "ramaA" con el comando git …
```
## Pasos
1. A crea una clase Calculadora, con un método main vacío. Crea una etiqueta ligera “PuntoPartida”.
2. Cada uno crea un fichero alumnoA.txt, alumnoB.txt o alumnoC.txt con 4 líneas con: su nombre completo, su número de matrícula, su email y su nombre de usuario de github.
3. B crea el esqueleto de los métodos suma, multiplica, divide, resta y modulo. Todos los métodos tienen dos parámetros enteros y devuelven un entero. 
Para que compile, todos los métodos devuelven un return 0; // TODO
Ej.
```
private static int suma(int a, int b) {
	return 0; // TODO
}
```
4. C añade al main 3 llamadas a cada método con valores que permitan probarlo, e imprime el resultado:
Ej.
``` 
int suma32 = suma(3, 2);
System.out.println("Suma 3 + 2 = " + suma32 + " ¿Está bien? " + (suma32 == 5));
```
Por ahora todos los métodos darán 0, así que muchos no darán el resultado esperado.
De forma "simultánea":

5. D implementa los métodos suma y divide
6. E implementa los métodos multiplica y resta
7. F implementa el método modulo

Habrá que resolver los conflictos que pueda haber.

8. B comprueba que todo funciona bien. Si todo está bien, crea una etiqueta anotada v1.00. Si hay fallos, se ven con los compañeros y cada uno corrige los errores de sus métodos.
9. Cada uno elimina su fichero alumno*.txt.
10. A sube un fichero log.txt con el resultado del comando git log en la rama principal.
11. B sube un fichero branches.txt con el resultado de listar las ramas existentes.
12. C sube un fichero diff.txt con la comparación entre las dos etiquetas creadas.
## Evaluación: 
- 10 puntos sobre el repositorio (igual para todos los componentes del grupo)
- 10 puntos sobre el trabajo individual

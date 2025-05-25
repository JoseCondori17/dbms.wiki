# Introducción
El presente proyecto tiene como objetivo diseñar un mini gestor de bases de datos que implemente técnicas eficientes de organización de archivos y estructuras de indexación sobre datos estructurados y multidimensionales. Esto incluye la aplicación de métodos como archivos secuenciales, ISAM, hashing extendible, B+ Trees y R-Trees para mejorar el rendimiento en operaciones básicas como inserción, búsqueda y eliminación.

Como aplicación concreta, se plantea un sistema que permita gestionar registros con atributos tanto tabulares como espaciales, por ejemplo...

Se espera como resultado que el sistema optimice el acceso a memoria secundaria, reduzca el tiempo de ejecución de consultas, y demuestre de forma práctica cómo estas estructuras permiten manejar eficientemente datos con múltiples características en un entorno controlado.

# Técnicas utilizadas

## Caso de Datos Estructurados

### B+Tree

### Hashing

Estructura que almacena un archivo binario. Esta técnica es utilizada para manejar archivos de índices dinámicos sin necesidad de reorganizar todo el archivo cuando hay colisiones o desbordes.

### Estructura General

...

### Funciones implementadas

#### Insert

1. Se aplica una función hash a la clave y se obtiene su bucket correspondiente.
2. Si existe espacio en el bucket, se agrega el dato.
3. Si no hay espacio:
   - Si `local_depth == global_depth`, se duplica el directorio.
   - Se dividen los buckets en dos.
   - Se intenta nuevamente la inserción de forma recursiva.
4. Si el dato ya existe, se reemplaza.

#### Search

*falta *

#### Delete

1. Leemos el directorio
2. Aplicamos funcion hash a la clave para encontrar el bucket_index
3. Obtenemos el Bucket_id
4. Leemos el bucket con la lista de registros 
5. Procedemos a recorrer los registros:
  - Si encontramos la clave, la eliminamos con pop(i)
  - Procedemos a reescribir el bucket con los registros restantes. (Usando la función write_bucket)
6. Caso no se encuentre la llave solo se retorna un "False"

*Podemos mostrar el codigo*

### ISAM
#### Estructura General
Index Sequential Acces Method,organiza los datos en bloques fijos en disco, con varios niveles de indices y bloques hojas que contienen las claves
#### Insert
1. Se busca el bloque de hoja correcto, usando los niveles como indice
2. Se intena guardar pero:
  - Si existe espacio, se guarda ordenadamente
  - Si no existe espacio, crea un bloque extra (overflow) y lo guarda ahi
3. Caso en el que nuestros bloque overflow se llene, si siguen creando mas bloques overflow
#### Search
#### Delete
...

### AVL
#### Insert
#### Search
#### Delete
...

---

## Caso de Datos Multidimensionales

### R-Tree
#### Insert
#### Search
#### Delete
...

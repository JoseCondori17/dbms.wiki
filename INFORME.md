# Introducción
El presente proyecto tiene como objetivo diseñar un mini gestor de bases de datos que implemente técnicas eficientes de organización de archivos y estructuras de indexación sobre datos estructurados y multidimensionales. Esto incluye la aplicación de métodos como archivos secuenciales, ISAM, hashing extendible, B+ Trees y R-Trees para mejorar el rendimiento en operaciones básicas como inserción, búsqueda y eliminación.

Como aplicación concreta, se plantea un sistema que permita gestionar registros con atributos tanto tabulares como espaciales, por ejemplo...

Se espera como resultado que el sistema optimice el acceso a memoria secundaria, reduzca el tiempo de ejecución de consultas, y demuestre de forma práctica cómo estas estructuras permiten manejar eficientemente datos con múltiples características en un entorno controlado.

# Técnicas utilizadas

## Caso de Datos Estructurados

### B+Tree

### Extendible Hashing

#### Estructura General

| Elemento                  | Detalle                                                                                                                                         |
|--------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| **Estructura física**    | Archivo binario compuesto por un encabezado, un directorio (arreglo de punteros a buckets) y una secuencia de buckets con datos y metadatos.   |
| **Organización**         | Índice dinámico que usa hashing para distribuir claves en buckets, con posibilidad de expansión del directorio y división de buckets.           |
| **Hashing**              | Usa la función `xxh64` para obtener un valor hash de 64 bits por cada clave. Se truncan los bits más significativos según `global_depth`.       |
| **Buckets**              | Estructuras que contienen registros `(clave, offset)` y un campo `local_depth`. Cada bucket puede almacenar hasta `bucket_size` elementos.      |
| **Desbordes**            | Cuando un bucket se llena, se divide en dos si es necesario. Si `local_depth == global_depth`, se duplica el directorio.                        |
| **Expansión dinámica**   | Cuando hay colisiones y ya se alcanzó la profundidad global, se llama a `_expand_directory()`, duplicando el tamaño del directorio.              |
| **División de buckets**  | `_split_bucket()` separa los registros del bucket en dos listas usando el bit correspondiente del hash (`local_depth`) como criterio.           |
| **Acceso aleatorio**     | Cada bucket se accede directamente mediante su `bucket_id` usando offsets en el archivo (`seek`) calculados por `_get_bucket_position()`.       |
| **Empaquetado binario**  | Se usa `struct.pack()` para guardar claves y offsets en formato binario, y se rellenan los registros con `\0` si hay espacio libre.              |
| **Resistencia a colisiones** | Soporta colisiones mediante duplicación del directorio y distribución de claves entre buckets con diferentes bits hash.                    |
| **Inicialización**       | El archivo se inicializa con un solo bucket y un directorio de tamaño 1. Se expande y adapta conforme crecen los datos insertados.              |


...

### **Funciones implementadas**

#### **Insert(key,data_position)**

1. Lectura del directorio cargando la memoria con read_directory(). Cada entrada apunta a un bucket_id
2. Se calcula el indice del bucket
* Se aplica xxh64(key) para obtener un hash de 64 bits.
* Se toman los primeros bits (más significativos) del hash para obtener el índice del directorio.

3.Obtenemos el bucket
* Se recupera el bucket_id desde el directorio.
* Se lee el contenido del bucket desde el archivo, utilizando la profundidad local y registros

4. Inserción
* Si la clave ya existe, se actualiza el offset.
* Si hay espacio, se inserta y se reescribe el bucket
* Si no hay espacio
* * Se duplica el directorio y se duplica la cantidad de entradas
* * Luego se divide el bucket
* * * Se redistribuyen los registros entre dos buckets usando el bit en la posición mas profunda del hash
* * * Se crea un nuevo bucket_id y se actualiza el header
* * * Se reescriben ambos buckets con una nueva profundidad
* * Actualizamos el directorio

 
#### **Search**

*falta *

#### **Delete**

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


| Elemento                  | Detalle                                                                                                                                     |
|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| **Estructura física**    | Archivo binario organizado en bloques. Cada bloque tiene una cabecera (`level`, `record_count`, `next_overflow`) y una lista de registros. |
| **Organización**         | Índice estático multinivel. Puede tener varios niveles de bloques índice y una capa de bloques hoja.                                       |
| **Tamaño de bloque**     | Fijo: `BLOCK_HEADER_SIZE + (block_factor × record_size)`. Calculado al instanciar la clase.                                                |
| **Bloques índice**       | Contienen claves y punteros a bloques hijos. Se usan para navegación jerárquica del árbol.                                                  |
| **Bloques hoja**         | Contienen pares `(clave, offset)` ordenados. Son el destino final de las búsquedas e inserciones.                                           |
| **Desbordes**            | Cuando un bloque hoja se llena, se encadena un bloque overflow mediante el campo `next_overflow`.                                           |
| **Comparaciones**        | Las claves se comparan como strings para mantener el orden lexicográfico.                                                                  |
| **Acceso aleatorio**     | Mediante `seek(pos)` se accede directamente a un bloque, cuya posición se calcula con `_get_block_position(block_id)`.                     |
| **Empaquetado binario**  | Se usa `struct.pack()` para guardar claves (padded con `\0`) y offsets; permite almacenar todo en binario compacto.                        |
| **Niveles del índice**   | Determinados por `levels`. Si es 1, solo hay hojas. Si ≥ 2, hay navegación desde raíz hasta hoja.                                           |
| **Inicialización**       | El archivo se inicializa vacío o se carga desde disco con `_initialize_file()` o `_load_header()` según exista el archivo.                 |

#### Insert (key, data_position)
Los datos se almacenan en bloques con cabecera (level, record_count, next_overflow) y una lista de registros (clave, offset) empaquetados.
Se escribe usando struct.pack() y seek() para ubicar el bloque exacto en disco.

1. Se busca el bloque de hoja correcto, usando los niveles como indice
2. Se intenta insertar en bloque hoja:
  - Si existe espacio, se guarda ordenadamente
  - Si no existe espacio, crea un bloque extra (overflow) y lo guarda ahi
3. Caso en el que nuestros bloque overflow se llene, si siguen creando mas bloques overflow
#### Search (key)
Tener en cuenta que todo se esta leyendo en un archivo binario, ubicado mediante el metodo "seek" y "block_id".
Ademas de utilizar "struct_unpack()" para lograr decodificar los datos desde binario
1. Se navega por los niveles del indice hasta llegar al bloque hoja
2. Se busca en el bloque hoja:
  - Se recorren todos los registros del bloque 
  - Si encuentran la clave, se retorna la data 
3. Caso en que no este en el bloque hoja, se procede a buscar en el bloque (overflow):
   - Leemos sucesivamente los bloques overflow
   - Si encontramos se retorna la "data_position"




#### Delete (key)
1. Encontramos el nodo hoja donde deberia estar la clave usando la función _"find_leaf_path"_
2. Se intenta borrar el bloque hoja:
* Usando _Delete_from_leaf_block()_, buscamos la clave, la eliminamos con pop() y se reescribe el bloque con los datos restantes
3. Caso no se encuentre en la cadena hoja, buscamos en la cadena overflow:
* Usando _Delete_from_leaf_block()_, Navegamos por cada bloque enlazado, si se encuentra la clave elimina y se reescribe ese bloque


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

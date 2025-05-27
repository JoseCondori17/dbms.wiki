# Introducción
El presente proyecto tiene como objetivo diseñar un mini gestor de bases de datos que implemente técnicas eficientes de organización de archivos y estructuras de indexación sobre datos estructurados y multidimensionales. Esto incluye la aplicación de métodos como archivos secuenciales, ISAM, hashing extendible, B+ Trees y R-Trees para mejorar el rendimiento en operaciones básicas como inserción, búsqueda y eliminación.

Como aplicación concreta, se plantea un sistema que permita gestionar registros con atributos tanto tabulares como espaciales, por ejemplo...

Se espera como resultado que el sistema optimice el acceso a memoria secundaria, reduzca el tiempo de ejecución de consultas, y demuestre de forma práctica cómo estas estructuras permiten manejar eficientemente datos con múltiples características en un entorno controlado.

# Técnicas utilizadas

## Caso de Datos Estructurados

### B+Tree

#### Estructura General

| Elemento                  | Detalle                                                                                                                                 |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| **Estructura física**    | Archivo binario compuesto por nodos organizados jerárquicamente. Cada nodo puede ser interno (índice) o hoja (datos).                 |
| **Organización**         | Árbol balanceado de orden fijo. Los nodos internos contienen claves y punteros a hijos; las hojas contienen claves y offsets.         |
| **Tamaño de nodo**       | Fijo. Cada nodo tiene un encabezado (`is_leaf`, `num_keys`, `next_leaf`) seguido de pares clave-puntero (interno) o clave-offset (hoja).|
| **Nodos hoja**           | Contienen claves y referencias (`offsets`) a datos en disco. Están enlazadas entre sí mediante `next_leaf`.                           |
| **Nodos internos**       | Contienen claves de separación y punteros a hijos. Se usan para navegar por el árbol hasta las hojas.                                 |
| **Orden del árbol**      | Determinado por el número máximo de claves por nodo. Se define en la creación.                                                        |
| **Acceso aleatorio**     | Mediante `seek()` con offsets físicos calculados por la posición del nodo.                                                            |
| **Empaquetado binario**  | Se usa `struct.pack()` para guardar claves y punteros en binario. La decodificación se realiza con `struct.unpack()`.                 |
| **Enlaces entre hojas**  | Las hojas están enlazadas para permitir recorrido secuencial eficiente.                                                               |
| **Inicialización**       | El árbol comienza con un solo nodo hoja. Se transforma dinámicamente en árbol al alcanzar el límite de claves.                        |

---

### Funciones implementadas

#### **Insert(key, data_position)**

1. **Navegación hasta hoja**  
   - Se recorre desde la raíz usando los nodos internos, comparando claves hasta llegar al nodo hoja adecuado.
2. **Inserción en hoja**  
   - Si hay espacio en el nodo hoja, se inserta la clave ordenadamente junto con el offset.
   - Si no hay espacio:
     - Se divide el nodo hoja en dos (split).
     - Se redistribuyen las claves entre los dos nodos.
     - Se actualiza el puntero `next_leaf`.
     - Se propaga una clave hacia arriba al nodo padre.
3. **Propagación recursiva**  
   - Si el nodo padre también está lleno, se repite el proceso de split hacia arriba hasta llegar (posiblemente) a crear una nueva raíz.

#### **Search(key)**

1. **Navegación desde la raíz**  
   - Se comparan claves en nodos internos para decidir qué hijo visitar.
2. **Llegada al nodo hoja**  
   - Se buscan las claves de forma secuencial en el nodo hoja.
   - Si se encuentra la clave, se retorna el `data_position`.
   - Si no existe, se retorna `None`.

#### **Delete(key)**

1. **Navegación hacia la hoja correcta**  
   - Se recorren los nodos internos hasta llegar al nodo hoja correspondiente.
2. **Eliminación en hoja**  
   - Si la clave existe, se elimina y se reescribe el nodo.
   - No se implementa aún redistribución ni fusión de nodos tras eliminación, por simplicidad.
3. **Resultado**  
   - Si se elimina correctamente, se retorna el `data_position` eliminado.  
   - Si la clave no se encuentra, se retorna `False`.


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

 
#### **Search(key)**

1. Lectura del directorio
2. Calculo del indice del bucket, mediante la función hash y se obtiene los bits mas significativos 
3. Lectura del bucket
* Se accede al bucket correspondiente mediante su posición física
* Se leen los registros del bucket
4. Busqueda
* Se recorre la lista de registros y se compara cada clave.
* Si se encuentra, se retorna su data_position.
* Si no existe, retorna None.

#### **Delete (key) **

1. Leemos el directorio
2. Aplicamos funcion hash a la clave para encontrar el bucket_index
3. Obtenemos el Bucket_id
4. Leemos el bucket con la lista de registros 
5. Procedemos a recorrer los registros:
* Si encontramos la clave, la eliminamos con pop(i)
* Procedemos a sobreescribir el bucket con los registros restantes. (Usando la función write_bucket)
* Se retorna el data_position eliminado
6. Caso no se encuentre la llave solo se retorna un "False"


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


| Elemento                | Detalle                                                                                              |
|------------------------|-----------------------------------------------------------------------------------------------------|
| **Encabezado (Header)**        | Archivo comienza con un encabezado de 12 bytes: `root_ptr` (4 bytes), `node_count` (4 bytes), y `max_key_size` (4 bytes). Guarda información básica del árbol AVL almacenado. |
| **Nodo (Node)**                | Cada nodo tiene tamaño fijo calculado como `max_key_size + 4 * INT_SIZE` (clave + 4 enteros).                            |
| **Clave (Key)**                | Cadena de texto (string) almacenada en bytes con longitud máxima `max_key_size`. Si la clave es menor, se rellena con `\x00`.              |
| **Punteros (Pointers)**        | Tres enteros de 4 bytes cada uno: `left` (ID del hijo izquierdo), `right` (ID del hijo derecho), `height` (altura del nodo para balance).      |
| **Posición (Pos)**             | Entero de 4 bytes adicional que almacena un valor asociado (por ejemplo, posición en archivo heap).                          |
| **Tamaño de nodo (node_size)** | Suma de la longitud máxima de la clave más los 4 enteros (4 bytes * 4 = 16 bytes). Total en bytes: `max_key_size + 16`.                    |
| **Dirección nodo (Offset)**    | El offset de cada nodo se calcula como: `HEADER_SIZE + node_id * node_size`, para lectura y escritura aleatoria en archivo.             |
| **Empaquetado (Packing)**      | Se usa `struct.pack` para convertir clave y enteros en bytes y guardarlos de forma binaria.                                         |
| **Desempaquetado (Unpacking)** | Se extraen bytes y se convierten a los tipos originales (string, enteros) al leer un nodo.                                           |

#### Insert

1. Verificamos la longitud de la clave (key) para que no exceda el maximo
2. Verificamos si el árbol esta vació
* Se crea un nodo raiz con la nueva clave y posicion asociada 
* Se guarda el encabezado actualizado
3. Caso que no este vacio
* Usando el metodo recursivo
* * Recorrer el árbol e insertar si es necesario 
* * Rebalancear en caso alguna subestructura quedara desbalanceada (rotacion izquierda,derecha, doble izquierda-derecha)
4. Se actualiza el puntero raiz
5. Se guarda el encabezado en el archivo
#### Search
1. Se carga el nodo desde el archivo, obtiene la clave almacenada, punteros a hijos, altura y posición asociada
2. Si la clave del nodo es igual, se retorna la posición
3. Si la clave es menor, se busca recursivamente en el subarbol izquierdo
4. Si la clave es mayor, se busca recursivamente en el subarbol derecho
#### Delete
1. Se recorre buscando la clave a eliminar mediante orden lexicografíco
2. Caso en el que el nodo tenga un solo hijo o ningun hijo, se reemplaza con -1
3. Casao en el que tenga dos hijos, se reemplaza la clave y posicion del sucesor inorder, luego se elimina el sucesor recursivamente
4. Actualiza la altura del nodo actual 
5. Calcula el factor de balance y aplicar rotaciones para mantener el balanceado
6. Retorno el nuevo ID con el subarbol modificado

---

## Caso de Datos Multidimensionales

### R-Tree
#### Insert
#### Search
#### Delete
...

## Explicación parse SQL

Parser_sql está construido sobre la librería sqlglot, una herramienta robusta que permite parsear queries SQL en árboles de sintaxis abstracta (AST). Este parser personalizado permite interpretar y extraer componentes estructurales de sentencias SQL, como el nombre de tablas, columnas, tipos de datos, valores, catálogos, esquemas, índices, etc.


### Estructura

| Elemento                     | Descripción técnica                                                                                                                                      |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Librería base**           | Se utiliza `sqlglot` con el dialecto PostgreSQL para generar árboles de sintaxis abstracta a partir de sentencias SQL.                                  |
| **Entrada**                 | Cadenas SQL (`str`) como `"CREATE TABLE..."`, `"INSERT INTO..."`, `"COPY FROM..."`.                                                                     |
| **Salida**                  | Lista de objetos `Expression` que representan el AST. Las funciones auxiliares extraen datos del AST según el tipo de sentencia.                         |
| **Extracción de metadatos** | Las funciones `get_*` utilizan `.find()` y `.find_all()` para recorrer nodos como `Table`, `ColumnDef`, `Literal`, `Identifier`, etc.                    |
| **Transformación de tipos** | Los tipos de datos SQL se convierten a enums internos (`DataTypeTag`, `DataTypeSize`) definidos por el sistema.                                         |
| **Soporte para constraints**| Se detectan restricciones como `NOT NULL` y `DEFAULT` al construir los objetos `Column`.                                                                |
| **Compatibilidad extendida**| El parser reconoce catálogos y esquemas jerárquicos como `ecm.store.employees`, separados por puntos.                                                    |
| **Aplicaciones inmediatas**| Se usa para procesar sentencias antes de crear estructuras físicas en disco (bases de datos, tablas, índices, inserciones, etc.).                        |


### Funcionamiento

1. parser_sql(query) | Parseamos la consulta SQL y devuelve una lista de expresiones 
2. get_table_name(expr) | Extraemos el nombre de la tabla.
3. get_table_schema(expr) | Extraemos el nombre del esquema (si existe).
4. get_table_catalog(expr) | Extraemos el nombre del catálogo o base de datos.
5. get_columns(expr) | Extraemos una lista de columnas definidas en un CREATE TABLE, y crea objetos Column con su nombre, tipo, tamaño, y restricciones.
6. get_values(expr) | Extraemos las tuplas de valores en un INSERT INTO.
7. to_tuple(expr) | Convertimos los valores extraídos en una tupla de Python: (1, 'Juan', 100.0).
8. get_index_type(expr) | Extraemos el tipo de índice (e.g., btree,AVL,etc) en un CREATE INDEX.
9. get_column_name(expr) | Extraemos el nombre de la columna sobre la que se crea el índice.
10. get_copy_info(expr) | Extraemos el catálogo, esquema, tabla y nombre de archivo en una sentencia COPY FROM.


## Resultado Experimentales

*Graficos comparativos*

*Discusión y análisis *

## Pruebas de uso y presentación

*Interfaz grafica*
*creo que es el video*

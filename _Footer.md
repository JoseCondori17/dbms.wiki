# Caso de Datos Estructurados

## B-Tree

## Hashing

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

## ISAM

...

## AVL

...

---

# Caso de Datos Multidimensionales

## R-Tree

...

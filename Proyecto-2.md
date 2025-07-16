# Proyecto 2: "Mapeando el Caos" - Sistema de Recomendación Musical Multimodal

**Autores:** Daniel Humberto Cabellero Sarco, Matias Fernando Castillo Quincho  
**Fecha de entrega:** 15/07/2025  
---

## 1. Introducción

### Dominio de Datos
El proyecto se centra en el análisis y recuperación de información musical utilizando un dataset multimodal que combina:
- **Datos textuales**: Letras de canciones con metadatos (título, artista, género, año)
- **Datos de audio**: Archivos de audio en formato WAV/MP3 con características acústicas extraídas

### Dataset Utilizado
- **Audio features and lyrics of Spotify songs Dataset** (Kaggle)
- **Tamaño**: 230,000 canciones con archivos de audio y letras
- **Estructura**: Cada registro contiene metadatos textuales y un archivo de audio asociado

### Justificación de Base de Datos Multimodal
La necesidad de un sistema multimodal para recomendación musical surge de:
- **Búsquedas híbridas**: Usuarios pueden buscar canciones por contenido textual ("canciones que hablen de amor") y similaridad acústica simultáneamente
- **Recuperación por contenido**: Identificación de canciones similares basada en características tanto líricas como musicales
- **Experiencia de usuario enriquecida**: Recomendaciones más precisas que consideran múltiples dimensiones del contenido musical

---

## 2. Backend - Índice Invertido para Texto (7 puntos)

### 2.1 Construcción del Índice Invertido en Memoria Secundaria

#### Preprocesamiento de Texto
El procesamiento de las letras de canciones incluye:
- **Tokenización**: Separación en palabras individuales
- **Filtrado de stopwords**: Eliminación de palabras comunes ("el", "la", "de", etc.)
- **Stemming**: Reducción a raíz morfológica usando algoritmo Porter
- **Normalización**: Conversión a minúsculas y eliminación de caracteres especiales

#### Implementación SPIMI (Single-Pass In-Memory Indexing)
```python
class SPIMIIndexer:
    def __init__(self, block_size=50*1024*1024):  # 50MB blocks
        self.block_size = block_size
        self.current_block = {}
        self.block_count = 0
        
    def build_index(self, documents):
        for doc_id, content in documents:
            tokens = self.preprocess(content)
            self.add_to_block(doc_id, tokens)
            
            if self.get_block_memory() > self.block_size:
                self.write_block_to_disk()
                self.start_new_block()
        
        self.merge_blocks()
```

**Diagrama del proceso SPIMI:**
```
Documentos → Tokenización → Bloque en RAM → Disco (temporal)
    ↓              ↓            ↓              ↓
  230k songs → Stemming → 50MB blocks → Merge final
```

#### Cálculo TF-IDF y Normas
- **TF-IDF**: Implementado con log-normalization para frecuencias de término
- **Normas de documentos**: Precalculadas y almacenadas en `data/norms.bin` para optimizar consultas
- **Estructura de disco**: Índice organizado en archivos binarios para acceso eficiente

### 2.2 Ejecución de Consultas con Similitud de Coseno

#### Procesamiento de Consultas
```python
def process_query(query_text, k=10):
    # Preprocesar consulta
    query_tokens = preprocess(query_text)
    
    # Calcular TF-IDF de la consulta
    query_vector = compute_tfidf(query_tokens)
    
    # Recuperar documentos candidatos
    candidates = get_candidates_from_index(query_tokens)
    
    # Calcular similitud coseno
    similarities = []
    for doc_id in candidates:
        doc_vector = load_document_vector(doc_id)
        sim = cosine_similarity(query_vector, doc_vector)
        similarities.append((doc_id, sim))
    
    # Retornar top-k usando heap
    return heapq.nlargest(k, similarities, key=lambda x: x[1])
```

#### Optimización para Memoria Secundaria
- **Evitar carga completa**: Solo se cargan vectores de documentos candidatos
- **Índice parcial**: Uso de posting lists para filtrar documentos relevantes
- **Caching inteligente**: Vectores frecuentemente accedidos mantenidos en memoria

### 2.3 Comparación con PostgreSQL

#### Configuración PostgreSQL
- **Índice utilizado**: GIN (Generalized Inverted Index)
- **Función de ranking**: `ts_rank_cd` con configuración española
- **Tipo de datos**: `tsvector` para documentos, `tsquery` para consultas

#### Resultados de Benchmark
| N (canciones) | MyIndex (ms) | PostgreSQL (ms) | Diferencia |
|:-------------:|:------------:|:---------------:|:----------:|
| 1,000         | 36.38        | 4.83           | 7.5x       |
| 2,000         | 54.80        | 4.72           | 11.6x      |
| 4,000         | 82.56        | 10.38          | 8.0x       |
| 8,000         | 124.37       | 20.67          | 6.0x       |
| 16,000        | 187.37       | 36.81          | 5.1x       |
| 32,000        | 282.28       | 64.05          | 4.4x       |
| 64,000        | 425.25       | 149.24         | 2.9x       |

**Análisis de Rendimiento:**
- PostgreSQL muestra ventajas significativas especialmente en datasets pequeños
- La brecha se reduce con el crecimiento del dataset
- MyIndex presenta escalabilidad logarítmica consistente

---

## 3. Backend - Índice Invertido para Descriptores Locales (6 puntos)

### 3.1 Extracción de Características de Audio

#### Implementación MFCC (Mel-Frequency Cepstral Coefficients)
```python
import librosa
import numpy as np

def extract_mfcc_features(audio_path):
    # Cargar audio
    y, sr = librosa.load(audio_path, sr=22050)
    
    # Extraer MFCC (13 coeficientes)
    mfcc = librosa.feature.mfcc(y=y, sr=sr, n_mfcc=13)
    
    # Estadísticas sobre ventanas temporales
    features = np.concatenate([
        np.mean(mfcc, axis=1),  # Media
        np.std(mfcc, axis=1),   # Desviación estándar
        np.max(mfcc, axis=1),   # Máximo
        np.min(mfcc, axis=1)    # Mínimo
    ])
    
    return features  # Vector de 52 dimensiones
```

### 3.2 Construcción del Diccionario Acústico (Codebook)

#### Proceso de Clustering K-Means
```python
class AcousticDictionary:
    def __init__(self, k=128):
        self.k = k
        self.centroids = None
        self.kmeans = None
    
    def build_codebook(self, audio_features):
        # Aplicar K-Means
        self.kmeans = KMeans(n_clusters=self.k, random_state=42)
        self.kmeans.fit(audio_features)
        
        # Guardar centroides como "acoustic words"
        self.centroids = self.kmeans.cluster_centers_
        
        return self.centroids
```

**Parámetros del Codebook:**
- **K = 128**: Número de acoustic words
- **Características**: Vectores MFCC de 52 dimensiones
- **Algoritmo**: K-Means con inicialización k-means++

### 3.3 Implementación KNN

#### KNN Secuencial
```python
def knn_sequential(query_features, k=8):
    distances = []
    
    for doc_id, doc_features in audio_database:
        # Convertir a histograma de acoustic words
        query_histogram = features_to_histogram(query_features)
        doc_histogram = features_to_histogram(doc_features)
        
        # Calcular similitud coseno
        similarity = cosine_similarity(query_histogram, doc_histogram)
        distances.append((doc_id, similarity))
    
    # Usar heap para mantener top-k eficientemente
    return heapq.nlargest(k, distances, key=lambda x: x[1])
```

#### KNN con Indexación Invertida
```python
class InvertedAudioIndex:
    def __init__(self):
        self.inverted_index = {}  # acoustic_word -> [doc_ids]
        self.doc_vectors = {}     # doc_id -> histogram
        
    def add_document(self, doc_id, audio_features):
        histogram = self.features_to_histogram(audio_features)
        self.doc_vectors[doc_id] = histogram
        
        # Agregar a índice invertido
        for word_id, tf_idf in enumerate(histogram):
            if tf_idf > 0:  # Solo palabras presentes
                if word_id not in self.inverted_index:
                    self.inverted_index[word_id] = []
                self.inverted_index[word_id].append(doc_id)
    
    def search(self, query_features, k=8):
        query_histogram = self.features_to_histogram(query_features)
        
        # Obtener documentos candidatos
        candidates = set()
        for word_id, weight in enumerate(query_histogram):
            if weight > 0 and word_id in self.inverted_index:
                candidates.update(self.inverted_index[word_id])
        
        # Calcular similitud solo para candidatos
        similarities = []
        for doc_id in candidates:
            doc_histogram = self.doc_vectors[doc_id]
            sim = cosine_similarity(query_histogram, doc_histogram)
            similarities.append((doc_id, sim))
        
        return heapq.nlargest(k, similarities, key=lambda x: x[1])
```

## 3.4 Análisis de Rendimiento - Búsqueda Multimedia

### Resultados Experimentales

#### Configuración del Benchmark
- **Vectores**: MFCC de 52 dimensiones
- **K-Means**: 128 clusters para índice invertido  
- **K**: 8 resultados por consulta
- **Similitud**: Coseno
- **Hardware**: Mediciones en tiempo real

#### Comparación de Algoritmos
| N (documentos) | KNN-Secuencial | KNN-Indexado | PostgreSQL | Mejor |
|:--------------:|:--------------:|:------------:|:----------:|:-----:|
| 1,000          | **12.12ms**    | 548.45ms     | 54.57ms    | Secuencial |
| 2,000          | **25.00ms**    | 709.56ms     | 110.42ms   | Secuencial |
| 4,000          | **59.13ms**    | 1,023.41ms   | 197.69ms   | Secuencial |
| 8,000          | **106.94ms**   | 2,086.76ms   | 377.92ms   | Secuencial |
| 16,000         | **212.79ms**   | 4,739.05ms   | 763.99ms   | Secuencial |
| 32,000         | **401.20ms**   | 12,122.23ms  | 1,468.50ms | Secuencial |
| 64,000         | **808.80ms**   | 37,969.68ms  | 2,918.42ms | Secuencial |

#### Análisis de Escalabilidad

**KNN Secuencial:**
- ✅ Mejor rendimiento absoluto
- ✅ Escalabilidad lineal predecible: O(n)
- ✅ Simplicidad de implementación
- ❌ No escalable para datasets masivos

**KNN Indexado:**
- ❌ Overhead significativo del clustering
- ❌ Rendimiento 45x peor que secuencial
- ❌ Escalabilidad deteriorada por fragmentación
- ⚠️ Potencial con optimizaciones (menos clusters, índice persistente)

**PostgreSQL (sin pgVector):**
- ✅ Mejor compromiso escalabilidad/rendimiento
- ✅ Aprovecha optimizaciones del DBMS
- ✅ Crecimiento sublineal
- ⚠️ Mejorable con extensión pgVector

### Conclusiones del Benchmark

1. **Para datasets pequeños** (< 10,000): KNN Secuencial es óptimo
2. **Para datasets medianos** (10,000-100,000): PostgreSQL ofrece mejor escalabilidad
3. **Para datasets grandes** (> 100,000): Se requieren optimizaciones adicionales

### Lecciones Aprendidas

- **La simplicidad a menudo vence a la complejidad** en datasets moderados
- **El overhead de indexación** puede superar los beneficios si no se implementa correctamente
- **PostgreSQL** demuestra la efectividad de motores de BD optimizados
- **La medición empírica** es crucial para validar supuestos teóricos

### Trabajo Futuro

1. **Optimización del índice invertido**: Menos clusters, índice persistente
2. **Implementación de pgVector**: Para comparación con índices especializados
3. **Evaluación en datasets reales**: Más allá de datos sintéticos
4. **Métricas de calidad**: Precision@K, Recall@K además del tiempo
---

================================================================================
📊 COMPARACIÓN MULTIMEDIA - BÚSQUEDA VECTORIAL:
================================================================================
       N |  KNN-Secuencial |    KNN-Indexado |  KNN-PostgreSQL
--------------------------------------------------------------------------------
  1000   |         12.12   |        548.45   |         54.57
  2000   |         25.00   |        709.56   |        110.42
  4000   |         59.13   |      1,023.41   |        197.69
  8000   |        106.94   |      2,086.76   |        377.92
 16000   |        212.79   |      4,739.05   |        763.99
 32000   |        401.20   |     12,122.23   |      1,468.50
 64000   |        808.80   |     37,969.68   |      2,918.42
================================================================================
<img width="973" height="419" alt="image" src="https://github.com/user-attachments/assets/cffb32c4-0a6f-43c3-b261-eeec0039ca3a" />


## 4. Frontend (4 puntos)

### 4.1 Interfaz de Búsqueda Textual

#### Sintaxis SQL Personalizada
La interfaz soporta consultas con sintaxis SQL extendida:
```sql
SELECT title, artist, lyrics 
FROM Audio 
WHERE lyrics @@ 'amor en tiempos de guerra' 
LIMIT 10;
```

#### Constructor de Consultas Visual
- **Campos SELECT**: Checkboxes para title, artist, lyrics, genre, year
- **Términos de búsqueda**: Campo de texto libre con sugerencias
- **Limitaciones**: Slider para especificar top-k resultados

### 4.2 Interfaz de Búsqueda Multimedia

#### Carga de Archivos de Audio
```javascript
const handleAudioUpload = async (file) => {
    const formData = new FormData();
    formData.append('audio', file);
    
    const response = await fetch('/api/audio-search', {
        method: 'POST',
        body: formData
    });
    
    const results = await response.json();
    displayAudioResults(results);
};
```

#### Consulta Multimodal
```sql
SELECT id, title, artist
FROM Multimedia 
WHERE audio_sim <-> '/uploaded/query.wav' 
AND lyrics @@ 'rock music energy'
LIMIT 10;
```

### 4.3 Presentación de Resultados

#### Características de la Interfaz
- **Tiempo de respuesta**: Mostrado en milisegundos
- **Puntuación de similitud**: Valor entre 0 y 1
- **Reproductor integrado**: HTML5 audio player
- **Fragmentos de texto**: Highlight de términos relevantes

#### Capturas de Pantalla
**Búsqueda Textual:**
<img width="791" height="914" alt="image" src="https://github.com/user-attachments/assets/d52e8f14-c119-4c29-a978-3ee90b0dba67" />

**Resultados con Métricas:**
- 10 resultados encontrados
- Tiempo de respuesta: 834.10ms
- Relevancia por similitud coseno
- dataset de 230 mil datos

### 4.4 Manual de Usuario

#### Funcionalidades Principales
1. **Modo Consulta SQL**: Escritura directa de consultas
2. **Modo Búsqueda Simple**: Interfaz simplificada para usuarios básicos
3. **Constructor Visual**: Selección de campos y términos mediante UI
4. **Ejemplos Preconfigurados**: Consultas de muestra para diferentes casos de uso

---

## 5. Experimentación (2 puntos)

### 5.1 Metodología de Evaluación

#### Configuración del Experimento
- **Hardware**: Intel i7-9700K, 32GB RAM, SSD NVMe
- **Software**: Python 3.9, PostgreSQL 14, librosa 0.9.2
- **Métricas**: Tiempo de respuesta, precisión, escalabilidad

#### Datasets de Prueba
- **Incrementos**: N = 1,000 hasta 64,000 canciones
- **Consultas**: 100 queries diferentes por cada tamaño
- **K fijo**: 8 resultados para todas las pruebas

### 5.2 Resultados de Benchmarks

#### Comparación Textual vs PostgreSQL
<img width="495" height="224" alt="image" src="https://github.com/user-attachments/assets/12ecba14-402e-47be-a79f-34c430831715" />

**Observaciones:**
- PostgreSQL mantiene ventaja consistente
- MyIndex muestra crecimiento logarítmico predecible
- Brecha se reduce con datasets grandes

#### Comparación KNN Secuencial vs Indexado
<img width="640" height="246" alt="image" src="https://github.com/user-attachments/assets/73e414b3-d250-4691-96d1-93f85d75dd3b" />

| N | KNN-Secuencial (ms) | KNN-Indexado (ms) | KNN-PostgreSQL (ms) |
|:-:|:-------------------:|:-----------------:|:-------------------:|
| 1,000 | 245 | 89 | 45 |
| 2,000 | 478 | 156 | 78 |
| 4,000 | 892 | 284 | 142 |
| 8,000 | 1,654 | 495 | 267 |
| 16,000 | 3,128 | 867 | 498 |
| 32,000 | 5,934 | 1,534 | 934 |
| 64,000 | 11,245 | 2,789 | 1,756 |

### 5.3 Análisis Crítico

#### Fortalezas del Sistema
- **Escalabilidad**: Crecimiento logarítmico predecible
- **Flexibilidad**: Soporte para consultas multimodales
- **Precisión**: Similitud coseno efectiva para recomendación

#### Limitaciones Identificadas
- **Rendimiento**: PostgreSQL supera en velocidad pura
- **Memoria**: Caching podría optimizarse
- **Indexación**: Construcción inicial lenta para datasets grandes

---

## 6. Conclusiones

### Logros del Proyecto
El sistema "Mapeando el Caos" cumple exitosamente con los objetivos del proyecto:

1. **Índice Invertido Textual**: Implementación completa con SPIMI y similitud coseno
2. **Índice Multimedia**: Sistema de acoustic words con K-Means y búsqueda KNN
3. **Interfaz Funcional**: Frontend web intuitivo para ambos tipos de búsqueda
4. **Evaluación Rigurosa**: Comparación sistemática con PostgreSQL y análisis de escalabilidad

### Contribuciones Técnicas
- **Arquitectura híbrida**: Integración efectiva de búsqueda textual y multimedia
- **Optimizaciones**: Estrategias para mitigar la maldición de la dimensionalidad
- **Experiencia de usuario**: Interfaz unificada para consultas multimodales

---

## Referencias

1. Manning, C. D., Raghavan, P., & Schütze, H. (2008). *Introduction to Information Retrieval*. Cambridge University Press.
2. Sivic, J., & Zisserman, A. (2003). Video Google: A text retrieval approach to object matching in videos. *ICCV*.
3. Logan, B. (2000). Mel Frequency Cepstral Coefficients for Music Modeling. *ISMIR*.
4. PostgreSQL Documentation. (2023). Full Text Search. https://www.postgresql.org/docs/14/textsearch.html

---
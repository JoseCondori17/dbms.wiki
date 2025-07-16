# Proyecto 2: “Mapeando el Caos” (Dataset de Canciones)

**Autores:** [Daniel Humberto Cabellero Sarco], [Matias Fernando Castillo Quincho]  
**Fecha de entrega:** 15/07/2025   

---

## 1. Introducción  
En esta segunda entrega presentamos **Mapeando el Caos**, un gestor de información multimodal centrado en **datasets de canciones** (audio + letra).  
- **Dataset seleccionado**  
  - **Song Audio & Lyrics Dataset**: 5 000 pistas de música con archivos de audio (clip WAV/MP3) y su transcripción de letra en texto.  
- **Justificación multimodal**  
  - Permite búsquedas híbridas: e.g., “canciones cuyo ritmo excede 120 BPM y mencionan ‘libertad’ en el estribillo”.  
  - En aplicaciones de recomendación musical y análisis de tendencias, la integración de contenido acústico y textual enriquece la experiencia de usuario.

---

## 2. Índice invertido para texto (7 p)  
1. **Construcción en secundaria**  
   - SPIMI en `storage/spimi.py`: postings de palabras de letras se volcados a disco en bloques de 50 MB.  
2. **Consulta TF-IDF + similitud coseno**  
   - `engine/text_query.py` calcula TF-IDF de cada letra, guarda normas en `data/norms.bin` para reutilización.  
3. **Comparación con PostgreSQL**  
   - Benchmark contra índice `GIN`/`ts_rank_cd` en Postgres 14:  
     | N canciones | Nuestro índice (ms) | PostgreSQL GIN (ms) |  
     |:-----------:|:------------------:|:-------------------:|  
     |    1 000    |       15.2         |        10.1         |  
     |    8 000    |       52.7         |        36.8         |  
     |   64 000    |      340           |       245           |  

---

## 3. Índice invertido para descriptores acústicos (6 p)  
1. **Bag of Audio Words**  
   - Extracción de **MFCC** en `recommendation/feature_extraction.py`.  
   - Codebook K-Means (k=128) en `models/codebook_audio.py`; centroides documentados en `docs/figures/centroides_audio.png`.  
2. **Índice invertido acústico**  
   - `models/inverted_index_audio.py` construye postings lists de audio-words (centroides).  
   - Adaptación TF-IDF: pesa aparición de audio-word en cada clip.  
3. **Maldición de la dimensionalidad**  
   - Experimentos con PCA (80 % varianza) y Hashing (dim=256).  
   - Resultados de consulta KNN (K=8):  
     | Técnica         | Tiempo (ms) | Precision@10 (%) |  
     |:---------------:|:-----------:|:----------------:|  
     | KNN secuencial  |  130        | 80               |  
     | Invertido PCA   |   48        | 77               |  
     | Invertido Hash  |   42        | 74               |  

---

## 4. Frontend (4 p)  
- **CLI SQL**: `app.py` soporta SELECT, INSERT y COPY sobre letras y metadatos.  
- **Web UI acústico-textual** (Flask + Bootstrap):  
  1. Formulario de consulta libre (e.g., “BPM > 100 y letra contiene ‘amor’”).  
  2. Subida drag-and-drop de clips de audio (.wav/.mp3) y archivos de letra (.txt).  
  3. Resultados con reproductor de audio embebido y visualización de snippet de letra.  
- **Manual de usuario** en `docs/manual.md` con capturas de cada flujo.

---

## 5. Experimentación (2 p)  
1. **Benchmarks** (`benchmark/`):  
   - Inserción masiva (N=1 000…64 000), medición de latencia de indexación.  
   - Consultas de texto, audio y combinación híbrida (K=8).  
2. **Resultados**:  
   - Gráficos generados con Matplotlib en `docs/figures/benchmark_audio_texto.png`.  
   - Discusión crítica:  
     - Trade-offs velocidad vs. precisión en búsquedas puramente textuales, puramente acústicas y mixtas.  
     - Estrategias de optimización propuestas: caching de MFCC, precomputar normas, y shard acústico por BPM.
Tabla comparativa entre MyIndex y PostgresSQL
<img width="495" height="224" alt="image" src="https://github.com/user-attachments/assets/a663afbe-e6c8-47a6-80b6-d8b5ab74d4bb" />
<img width="791" height="914" alt="proyecto captura 1" src="https://github.com/user-attachments/assets/a2155b0d-da8e-436f-82e4-42923c4ed443" />

(query ejecutada con un tamaño de datos de 230mil)
<img width="791" height="914" alt="proyecto captura 1" src="https://github.com/user-attachments/assets/8d256c12-9d35-4bff-b4c9-efa13db18de1" />


---

## 6. Conclusión  
“Mapeando el Caos” cumple la rúbrica al ofrecer índices invertidos para **letras** y **descriptores acústicos**, un frontend funcional y un análisis comparativo con PostgreSQL y técnicas de reducción de dimensión. Quedan planificadas mejoras en transacciones ACID, CI/CD y logging para la siguiente iteración.

---

# Agenda Algorítmica — Equipo 404

**Optimización de búsqueda, ordenamiento y control de duplicados en una agenda de contactos mediante Divide y Vencerás e indexación hash**

*Proyecto desarrollado para la asignatura **Análisis de Algoritmos** — Centro Universitario de Ciencias Exactas e Ingenierías (CUCEI).*

## Integrantes del Equipo

* **Bryhan Francisco García Espinoza**
* **Emmanuel Alejandro Ortiz Segura**
* **Roberto Hernández Zuñiga**

## Enlaces

* **Aplicación publicada (GitHub Pages):** https://cucei404.github.io/AgendaConctactos/
* **Repositorio:** https://github.com/CUCEI404/AgendaConctactos

---

## Planteamiento del Problema

En negocios pequeños, consultorios, grupos escolares y aplicaciones administrativas sencillas, los registros de contactos (**nombre, teléfono, correo electrónico y fecha de nacimiento**) suelen almacenarse en estructuras lineales sin ningún criterio de ordenamiento ni indexación.

Cuando el volumen de información crece a cientos o miles de entradas, surgen tres problemas principales:

* **Consultas lineales lentas:** Localizar un contacto requiere inspeccionar la lista elemento por elemento; en el peor caso se recorre toda la estructura, con una complejidad temporal de $O(n)$.
* **Inserciones costosas y duplicidad de datos:** Para evitar registros repetidos al dar de alta un contacto, los sistemas básicos vuelven a recorrer toda la lista. Cuando esta validación se omite o falla, la agenda acumula registros duplicados.
* **Ausencia de evidencia empírica:** Las aplicaciones comerciales ocultan su funcionamiento interno y los desarrollos académicos básicos rara vez miden cuantitativamente la mejora de rendimiento al cambiar de estrategia algorítmica.

---

## Objetivo del Proyecto

Desarrollar una agenda de contactos web en **HTML5, CSS3 y JavaScript (Vanilla)** que, mediante **Merge Sort**, **Búsqueda Binaria** e **Indexación Hash (`Map` y `Set`)**, mantenga los contactos ordenados y sin repetidos, y reduzca el número de comparaciones y el tiempo de búsqueda frente a la búsqueda secuencial, comprobándolo con mediciones en lotes de 100, 1,000, 10,000 y 100,000 contactos.

---

## Estrategias Implementadas

| Estrategia | Técnica | Complejidad | Uso en la agenda |
|---|---|---|---|
| Búsqueda secuencial | Fuerza bruta (línea base) | $O(n)$ por consulta | Búsqueda cuando la agenda está desordenada y búsqueda por teléfono |
| Merge Sort + Búsqueda Binaria (*lower bound*) | Divide y Vencerás | $O(n \log n)$ una vez + $O(\log n)$ por consulta | Orden alfabético y búsqueda por prefijo de nombre |
| Indexación Hash (`Map` / `Set`) | Tabla hash | $O(n)$ construcción + $O(1)$ por consulta | Rechazo de teléfonos repetidos y cumpleaños por día (`MM-DD`) |

### Estrategias consideradas y no aplicadas

* **Algoritmos voraces:** no aportan a este problema; buscar u ordenar contactos no consiste en construir una solución óptima tomando decisiones locales.
* **Backtracking:** no es pertinente; no hay un espacio de combinaciones que explorar, solo búsquedas sobre una lista.
* **Programación Dinámica:** podría aplicarse en una extensión (distancia de edición de Levenshtein para detectar nombres casi iguales, como "José Pérez" y "Jose Perez"), pero no es necesaria para el objetivo actual.

---

## Evolución del Desarrollo por Fases

### Fase 1: Algoritmo Base (Checkpoint 1)
* **Almacenamiento secuencial:** Los contactos se insertan al final de un arreglo en orden de llegada.
* **Búsqueda Secuencial por Prefijo — $O(n)$:** Recorre la colección contacto por contacto, contabilizando las comparaciones y el tiempo en milisegundos con `performance.now()`.
* **Interfaz de captura:** Formulario de registro con validación de nombre, teléfono, correo y fecha de nacimiento.

### Fase 2: Divide y Vencerás, Indexación Hash y Calendario (Checkpoint 2)
* **Merge Sort — $O(n \log n)$:** Ordena alfabéticamente con una clave normalizada (sin acentos ni distinción de mayúsculas) y cuenta las comparaciones exactas.
* **Búsqueda Binaria (Lower Bound) — $O(\log n)$:** Localiza la primera aparición de un prefijo y después recolecta los registros contiguos que coinciden.
* **Control de duplicados con `Set` — $O(1)$:** Rechaza teléfonos repetidos al instante, tanto al dar de alta como al editar o importar.
* **Inserción ordenada:** Ubica la posición de un contacto nuevo con búsqueda binaria ($O(\log n)$) y lo inserta sin reordenar todo el arreglo (el desplazamiento cuesta $O(n)$).
* **Calendario con indexación de cumpleaños — $O(1)$:** Tabla hash (`Map`) con clave `MM-DD`, con soporte para los nacidos el 29 de febrero en años no bisiestos.

### Fase 3: Experimentación y Comparación (Entrega final)
* **Laboratorio de métricas:** Benchmark sobre lotes de 100, 1,000, 10,000 y 100,000 contactos sintéticos que compara las tres estrategias en la misma búsqueda exacta, con tabla de resultados y gráficas de escalabilidad.
* **Punto de equilibrio:** Calcula a partir de cuántas búsquedas se amortiza el costo inicial de Merge Sort frente a la búsqueda secuencial.
* **Desordenar y medir:** Desordena la agenda con Fisher-Yates ($O(n)$), mide el índice de desorden (pares invertidos) y registra en una gráfica en vivo el costo de volver a ordenar.
* **Gestión completa de contactos:** Edición, eliminación y copia rápida de teléfono y correo.
* **Persistencia en JSON en tiempo real** con respaldo automático en el navegador.

---

## Metodología Experimental

* **Datos:** Lotes sintéticos generados de forma determinista (los mismos datos en cada ejecución) de 100, 1,000, 10,000 y 100,000 contactos.
* **Consultas:** 10 contactos objetivo repartidos a lo largo de toda la lista; se reporta el promedio.
* **Métricas:** Número de comparaciones y tiempo en milisegundos (`performance.now()`).
* **Repeticiones:** Cada medición se repite hasta acumular al menos 25 ms y se promedia, para evitar el redondeo del reloj del navegador.
* **Verificación:** La búsqueda binaria y el hash deben encontrar los 10 objetivos; la tabla lo marca como "resultados verificados".

---

## Arquitectura y Comparativa Algorítmica

```text
[ AGENDA DESORDENADA ]   Lista en orden de llegada ──► Búsqueda Secuencial ──► O(n) comparaciones
[ DIVIDE Y VENCERÁS ]    Merge Sort O(n log n) ──► Lista Ordenada ──► Búsqueda Binaria (Lower Bound) O(log n)
[ INDEXACIÓN HASH ]      Teléfono / Clave MM-DD ──► Set / Map ──► Duplicados y cumpleaños en O(1)
```

---

## Persistencia en Tiempo Real (`contactos.json`)

* **Vinculación directa:** Integración con la *File System Access API* (Google Chrome / Microsoft Edge) para leer y sobrescribir automáticamente `contactos.json` tras cada inserción, edición, eliminación, nota o cambio de ordenamiento.
* **Compatibilidad universal:** Importación y descarga de archivos `.json` en cualquier navegador, y respaldo automático en `localStorage`.
* **Estructura JSON:**
  ```json
  {
    "version": "1.0",
    "equipo": "Equipo 404 - CUCEI",
    "estadoOrden": "ordenado",
    "contactos": [{ "nombre": "...", "telefono": "...", "correo": "...", "nacimiento": "..." }],
    "notas": [{ "fecha": "YYYY-MM-DD", "hecha": false, "texto": "..." }]
  }
  ```

---

## Estructura del Proyecto

```text
AgendaConctactos/
├── index.html                # Aplicación completa (estructura, estilos, algoritmos, calendario y métricas)
├── contactos.json            # Archivo de datos de ejemplo
├── contactos_iniciales.json  # Lote de contactos de ejemplo para importar
└── README.md                 # Documentación técnica del proyecto
```

---

## Instalación y Uso

La aplicación es estática, sin dependencias ni servidor:

1. Abra https://cucei404.github.io/AgendaConctactos/ o descargue el repositorio y abra `index.html` en un navegador moderno (se recomienda **Google Chrome** o **Microsoft Edge** para la escritura directa en archivos locales).
2. En la pestaña **Agenda de Contactos**, vincule (`Abrir contactos.json` / `Crear contactos.json`) o importe un archivo `.json`, o agregue contactos desde el formulario.
3. Use **Desordenar** y **Ordenar (Merge Sort)** para alternar entre la búsqueda secuencial y la búsqueda binaria, y escriba en el buscador para comparar las comparaciones y el tiempo de cada una.
4. En la pestaña **Métricas y Rendimiento**, ejecute **Benchmark Lotes (100 – 100,000)** para generar la tabla comparativa, las gráficas y el punto de equilibrio.
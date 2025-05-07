# 🧪 Informe Técnico de Perfilamiento – Aplicación Android `vinilos`

**Fecha de análisis:** 5 de mayo de 2025  
**Dispositivo de prueba:** Pixel 7 (Android API 36)  
**Entorno:** Android Studio Hedgehog | Profiler Tools  
**Tipo de perfilamiento:** CPU (Java/Kotlin) y Memoria Nativa  
**Objetivo:** Identificar cuellos de botella en rendimiento y uso de memoria durante la ejecución de la aplicación.

---

## 1. 🔍 Análisis del Uso de CPU

Se utilizó la herramienta **CPU Profiler** con la opción `Record Java/Kotlin Method Traces` y `Find CPU Hotspots` para identificar funciones críticas en términos de consumo de tiempo.

### 🔧 Observaciones clave

- El hilo principal (`main`) se encuentra altamente cargado, con una ejecución intensiva de tareas.
- El método `loopOnce()` dentro de `Looper` es el más costoso, acumulando `58,813,747 μs` (≈ 58.8 segundos), representando un **cuello de botella severo**.
- El método `dispatchMessage()` ocupa el **51.33% del tiempo hijo de `loopOnce()`**, indicando que los `Handler` o `callbacks` están ejecutando tareas pesadas en el hilo de UI.
- Llamadas a métodos del tipo `nativePollOnce()` y `nextLegacy()` son recurrentes, lo cual podría estar relacionado con procesos bloqueantes o polling innecesario.

### 🛠 Recomendaciones

- ⚠️ **Evitar operaciones pesadas en el hilo principal.**
  - Mover cargas intensivas (por ejemplo, procesamiento de datos, llamadas de red) a hilos secundarios utilizando `Coroutine`, `RxJava`, `ExecutorService` o `WorkManager`.
- ✅ Utilizar `ViewModel` y `LiveData/StateFlow` para gestionar lógica fuera del hilo de UI.
- 📌 Auditar y optimizar callbacks, listeners y `onClickListeners` para evitar cargas innecesarias en la interacción del usuario.
- 🧪 Activar `StrictMode` para detectar operaciones de disco o red ejecutadas en el hilo principal durante el desarrollo.

---

## 2. 🧠 Análisis de Consumo de Memoria Nativa

Se utilizó el `Native Memory Profiler` para rastrear asignaciones y consumo de memoria en tiempo real, con especial atención en el subsistema gráfico.

### 🔧 Observaciones clave

- El hilo `RenderThread` de Android (`android.ui.renderthread.RenderThread`) presenta múltiples llamadas pesadas a funciones como:
  - `CanvasContext::draw()`
  - `GrDirectContext::flushSurfaces()`
  - `SkCanvas`, `SkDrawable`, `SkDevice`, `GrRenderTask`
- Se identificaron asignaciones directas de memoria con `malloc`, `operator new`, `glBufferData`, lo que indica una **carga significativa de renderizado**.
- Llamadas constantes a `updateBufferData()` sugieren que los buffers gráficos están siendo actualizados con demasiada frecuencia.

### 🛠 Recomendaciones

- 🖼 **Reducir el número de redibujos innecesarios.**
  - Auditar el uso de `invalidate()` o animaciones que fuerzan el redibujado constante.
- 🧹 Optimizar recursos gráficos:
  - Evitar crear nuevas instancias de `Bitmap`, `Canvas`, o `Drawable` dentro de métodos que se ejecutan frecuentemente como `onDraw()` o `onBindViewHolder()`.
- 📉 Usar bibliotecas de imágenes eficientes como **Coil** o **Glide** para gestionar la carga y caché de recursos visuales.
- 🧪 Evaluar el uso de herramientas como `LeakCanary` para detectar y prevenir **fugas de memoria nativa**.

---

## 3. 📊 Resumen General

| Categoría | Problema Detectado | Recomendación |
|----------|--------------------|---------------|
| **CPU (UI Thread)** | Uso intensivo del método `loopOnce()` y callbacks pesados en `dispatchMessage()` | Migrar lógica pesada a hilos secundarios con `Coroutines` o `WorkManager` |
| **Renderizado** | Carga gráfica alta en `RenderThread` y uso excesivo de `Skia/OpenGL` | Optimizar redibujado, uso de `Canvas`, y emplear bibliotecas como Glide |
| **Memoria Nativa** | Asignaciones constantes por `malloc`, `operator new`, buffers gráficos | Minimizar creación de objetos gráficos durante la ejecución activa |

---

## 4. ✅ Recomendaciones Generales

- ⚙️ **Implementar `StrictMode`** en modo desarrollo para detectar malas prácticas (I/O o red en UI thread).
- 🔎 **Utilizar `Systrace` o `Perfetto`** para un análisis más granular del comportamiento del sistema.
- 💾 Habilitar `Memory Profiler` con `GC Root Analysis` para identificar fugas de memoria.
- 🧪 Repetir pruebas en diferentes dispositivos/emuladores para comparar el comportamiento.

---

## 5. 📚 Recursos Sugeridos

- [Android Performance Patterns - Google](https://developer.android.com/topic/performance)
- [Guide to Background Processing](https://developer.android.com/guide/background)
- [Memory Profiler Overview](https://developer.android.com/studio/profile/memory-profiler)
- [Jetpack Compose Performance Tips](https://developer.android.com/jetpack/compose/performance)

---



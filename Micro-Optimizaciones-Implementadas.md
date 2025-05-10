# Reporte de Microoptimizaciones - Proyecto Vinilos

## 1. Eliminar los recursos no utilizados
**Explicación**:
Luego de la inspección ejecutada por el Lint de Android, se procede a eliminar recursos no utilizados reportados por la herramienta.
![image](https://github.com/user-attachments/assets/818861e1-1efa-47b6-ae1b-89c33506db3d)

## 2. Eliminar imports no utilizados
**Explicación**:
Se inspeccionan manualmente las clases para identificar imports en color gris que corresponden a los no utilizados.
![image](https://github.com/user-attachments/assets/c681ac73-613f-4497-ad01-7477db9a91be)

## 3. Modificar el ciclo de procesamiento de la respuesta del servidor
**Explicación**:
Se refactoriza la clase adaptadora NetWorkServiceAdapter para evitar la creación de objetos innecesarios dentro de los ciclos for.
![image](https://github.com/user-attachments/assets/fd0dd485-6034-4385-b2a8-5586f9424a2b)

## 4. Estilo de botones  de navegación superiores sin borde
**Explicación**:
El Lint de Android sugiere eliminar el estilo de borde de los botones superiores de navegación.

![image](https://github.com/user-attachments/assets/9d203a42-6b08-4c78-99ab-37ca769810a1)

## 5. Sistema de Caché
**Explicación**: 
Esta microoptimización implementa un sistema de caché local que almacena los datos de las pistas de los álbumes. Esto reduce significativamente las llamadas a la red, mejora el rendimiento de la aplicación y permite un funcionamiento básico sin conexión. El sistema verifica primero si los datos están en caché antes de realizar una llamada a la red.

```kotlin
// AlbumDetailRepository.kt
suspend fun refreshTracksData(albumId: Int): List<Track> {
    val cache = CacheManager.getInstance(application.applicationContext)
    val potentialResp = cache.getTracks(albumId)

    return if (potentialResp.isEmpty()) {
        val tracks = NetworkServiceAdapter.getInstance(application)
            .getTracksForAlbum(albumId)
        cache.addTracks(albumId, tracks)
        tracks
    } else {
        potentialResp
    }
}
```

## 6. Manejo de Estados
**Explicación**: 
Esta microoptimización implementa un sistema robusto de manejo de estados utilizando LiveData. Permite una gestión eficiente de los errores de red y las actualizaciones de la UI. El sistema mantiene un estado consistente de la aplicación y evita problemas comunes como la pérdida de estado durante cambios de configuración.

```kotlin
// AlbumDetailViewModel.kt
private val _eventNetworkError = MutableLiveData(false)
val eventNetworkError: LiveData<Boolean>
    get() = _eventNetworkError

private fun refreshDataFromRepository() {
        try {
            viewModelScope.launch(Dispatchers.Default) {
                withContext(Dispatchers.IO) {
                    val data = albumDetailRepository.refreshData(albumId)
                    _tracks.postValue(data)
                }
                _eventNetworkError.postValue(false)
                _isNetworkErrorShown.postValue(false)
            }
        } catch (e: Exception) {
            _eventNetworkError.value = true
        }
    }
```

## 7. Optimización de UI
**Explicación**: 
Esta microoptimización se centra en la eficiencia de la interfaz de usuario. Implementa una configuración optimizada del RecyclerView y un sistema de observación de datos que reduce las recreaciones innecesarias de vistas. Esto resulta en una UI más fluida y un mejor rendimiento general.

```kotlin
// AlbumDetailFragment.kt
tracksRecyclerView.apply {
    layoutManager = LinearLayoutManager(requireContext(), LinearLayoutManager.HORIZONTAL, false)
    adapter = trackAdapter
}

viewModel.tracks.observe(viewLifecycleOwner) { tracks ->
    trackAdapter.updateTracks(tracks)
}
```

## 8. Modelo de Datos
**Explicación**: 
Esta microoptimización define una estructura de datos clara y eficiente para los álbumes. El modelo está diseñado para facilitar el almacenamiento en caché y la serialización/deserialización de datos. Incluye un identificador único para cada álbum, lo que permite una gestión eficiente de la caché.

```kotlin
// Album.kt
data class Album (
    val albumId:Int,
    val name:String,
    val cover:String,
    val releaseDate:String,
    val description:String,
    val genre:String,
    val recordLabel:String
)
```

## 9. Corrutinas y Asincronía
**Explicación**: 
Esta microoptimización implementa un sistema de corrutinas para manejar operaciones asíncronas. Utiliza Dispatchers específicos para diferentes tipos de operaciones, lo que resulta en un mejor manejo de hilos y un rendimiento optimizado. Las corrutinas permiten operaciones asíncronas más limpias y eficientes.

```kotlin
// AlbumDetailViewModel.kt
viewModelScope.launch(Dispatchers.Default) {
    withContext(Dispatchers.IO) {
        val data = albumDetailRepository.refreshTracksData(albumId)
        _tracks.postValue(data)
    }
}
```

## 10. Gestión de Recursos
**Explicación**: 
Esta microoptimización se centra en la gestión eficiente de recursos de la aplicación. Implementa un inflado optimizado de vistas y un mejor manejo de la memoria. Esto reduce el consumo de recursos y previene problemas comunes como fugas de memoria.

```kotlin
// AlbumDetailFragment.kt
override fun onCreateView(
    inflater: LayoutInflater, container: ViewGroup?,
    savedInstanceState: Bundle?
): View? {
    val view = inflater.inflate(R.layout.fragment_album_detail, container, false)
    return view
}
```
## 10. Estrategia de caché en disco para Glide
**Explicación**: 
Esta microoptimización se centra en la primera estrategia para manejar caché de imágenes proporcionada por Glide. La estrategia consiste tanto en la utilización en sí de la librería Glide como de la estrategia de manejar caché en disco para un pintado más óptimo de imágenes en la interfaz.  

```kotlin
// AlbumAdapter.kt
Glide.with(holder.itemView.context)
            .load(album.cover)
            .apply(RequestOptions()
            .diskCacheStrategy(DiskCacheStrategy.ALL))
            .into(holder.albumImage)
```






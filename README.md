## Hola 👋

Desarrollador **Android** con **Kotlin** y **Jetpack Compose**. Empecé en Java, construí apps multiplataforma en **Flutter** y hoy me enfoco en Android nativo, con experiencia en **SQL Server** y automatización con **PowerShell**.

**Tecnologías:** Kotlin · Jetpack Compose · MVVM · Hilt · Coroutines y Flow · Room · Retrofit · Paging 3 · WorkManager · CameraX · ML Kit · Firebase · Flutter · Riverpod · Ktor · SQL Server · PowerShell · GitHub Actions

### Proyectos

| Proyecto | Qué es | Tecnologías |
| --- | --- | --- |
| [ENFA](https://github.com/Inflexivity/enfa) | Dos apps de reparto (sucursales y repartidores) que estuvieron en uso, reconstruidas | Compose, Firebase, transacciones, push con Cloud Functions |
| [Etiquetas de muestra](https://github.com/Inflexivity/etiquetas-muestra) | Imprime etiquetas de laboratorio con QR en una Brother QL-1110NWB por Bluetooth | Compose, SDK de Brother, Room, ZXing |
| [Escáner de muestras](https://github.com/Inflexivity/escaner-muestras) | Lee el QR de las etiquetas y actualiza el estado de la muestra | CameraX, ML Kit, Retrofit |
| [API de muestras](https://github.com/Inflexivity/api-muestras) | Servidor REST para las muestras, con carga por CSV | Ktor, Exposed, SQL Server, Docker |
| [Panel de muestras](https://github.com/Inflexivity/panel-muestras) · [demo en vivo](https://inflexivity.github.io/panel-muestras/) | Panel web y de escritorio con gráficas | Flutter, Riverpod, fl_chart |
| [Pokédex Compose](https://github.com/Inflexivity/pokedex-compose) | Catálogo con paginación infinita y modo sin conexión | Retrofit, Paging 3, RemoteMediator, Room |
| [Hábitos](https://github.com/Inflexivity/habitos) | Rachas, recordatorios diarios y widget de pantalla de inicio | WorkManager, Glance, notificaciones |
| [Respaldos SQL Server](https://github.com/Inflexivity/respaldos-sqlserver) | Respaldos verificados y programados para SQL Server Express | PowerShell, Pester |

### Cómo se conectan los proyectos de laboratorio

```mermaid
flowchart LR
    E[Etiquetas<br/>Android] -->|imprime QR| Q((Etiqueta))
    Q -->|se escanea| S[Escáner<br/>Android]
    E -->|CSV| API[API<br/>Ktor]
    S -->|consulta y actualiza| API
    P[Panel<br/>Flutter] -->|consulta| API
    API --> DB[(SQL Server)]
    R[Respaldos<br/>PowerShell] -->|respalda| DB
```

Cada repositorio tiene pruebas, y casi todos las corren con GitHub Actions en cada push.

# 🐉 Juego de Dragon Ball Z (GBAPlayer) para Android

Reproductor de juegos de **Game Boy Advance** para Android, desarrollado en **Android Studio** y basado en el núcleo del emulador **mGBA**. Pensado para jugar títulos de Dragon Ball Z en el celular con controles táctiles.

> ⚠️ **Aviso:** este repositorio **no incluye juegos (ROMs)**. Usa únicamente copias legítimas que poseas.
> ✏️ Las secciones marcadas con `TODO` debes ajustarlas a tu app.

---

## 📱 Capturas de pantalla

<p align="center">
  <img src="https://github.com/user-attachments/assets/71f9bc80-b593-4b27-8342-0829d78bfe24" width="220" alt="Captura 1">
  <img src="https://github.com/user-attachments/assets/4133d643-804f-49b6-ab05-c8717ceca990" width="220" alt="Captura 2">
  <img src="https://github.com/user-attachments/assets/07de3054-7320-4005-b01c-18eade4644dc" width="220" alt="Captura 3">
  <img src="https://github.com/user-attachments/assets/09f3f7d1-86a7-4f72-92ec-9be909befa53" width="220" alt="Captura 4">
</p>

---

## ✨ Características

- 🎮 Emulación de Game Boy Advance con el núcleo **mGBA**
- 📱 Controles táctiles en pantalla (TODO: confirmar)
- 💾 Guardado y carga de partidas (TODO: confirmar)
- 🔊 Sonido y opciones de pantalla (TODO: confirmar)

---

## 📦 Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `GBAPlayer.zip` | Proyecto de Android Studio con el código fuente |
| `app-debug.apk` | Instalador de la app (versión debug) listo para probar |
| `README.md` | Este documento |

---

## 🚀 Instalación rápida (APK)

1. Descarga [`app-debug.apk`](./app-debug.apk) en tu celular Android.
2. Ábrelo y, si Android lo solicita, activa **"Instalar apps de origen desconocido"**.
3. Pulsa **Instalar** y abre la app.
4. Carga tu propio archivo de juego desde la app (TODO: indicar formatos, por ejemplo `.gba` o `.zip`).

> ⚠️ Es una versión *debug*, pensada para pruebas.

---

## 🛠️ Compilar desde el código fuente

### Requisitos

- [Android Studio](https://developer.android.com/studio) (TODO: indicar versión usada)
- JDK compatible con el proyecto (TODO: confirmar versión)
- Un celular Android o emulador
- **Conexión a Internet solo la primera vez** (ver nota abajo)

### Pasos

1. Descarga o clona el proyecto y descomprime `GBAPlayer.zip`.
2. Abre Android Studio y ve a **File → Open**; elige la carpeta del proyecto.
3. Espera a que termine la **sincronización de Gradle**.
4. Conecta tu celular (con depuración USB) o inicia un emulador.
5. Pulsa **Run ▶**.

### 🌐 Sobre la conexión a Internet

Necesitas estar conectado a Internet **solo una vez**, al compilar en Android Studio. En ese paso Gradle descarga sus librerías y el núcleo del emulador (**mGBA**), y los guarda en tu PC. Las siguientes compilaciones ya no lo necesitan, salvo que borres la caché.

---

## 🧰 Tecnologías

- Android Studio, Gradle
- Núcleo de emulación: [mGBA](https://mgba.io/)
- Lenguaje de la app: Java / Kotlin (TODO: indicar cuál)

---

## 🧩 Solución de problemas

| Problema | Posible solución |
|---|---|
| Falla la sincronización de Gradle | Verifica tu conexión a Internet en la primera compilación y usa **File → Invalidate Caches / Restart** |
| No se descarga el núcleo mGBA | Reintenta con conexión estable; si borraste la caché, vuelve a sincronizar |
| La app no se instala | Activa orígenes desconocidos o desinstala versiones anteriores |

---

## 👤 Autor

**Aldair** – Desarrollador de Software
GitHub: [@Aldair-Desarrollador-de-Software](https://github.com/Aldair-Desarrollador-de-Software)

---

## ⚖️ Aviso legal y licencia

*Dragon Ball Z* y los juegos de Game Boy Advance pertenecen a sus respectivos propietarios. Este proyecto es independiente, sin fines comerciales y **no distribuye ROMs ni material con derechos de autor**.

Licencia: (TODO: define la licencia de tu proyecto; revisa también la licencia de mGBA, que es de código abierto y tiene sus propias condiciones)

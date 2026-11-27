# Inventory: lectura y actualización con Room

Práctica basada en el codelab [Cómo leer y actualizar datos con Room](https://developer.android.com/codelabs/basic-android-kotlin-compose-update-data-room?hl=es-419). Permite agregar productos, consultar el inventario, registrar una venta, editar los datos y eliminar productos con confirmación. Los cambios se guardan localmente con Room y se reflejan en la pantalla mediante Flow y ViewModel.

## Ejecutar el proyecto

Abre el proyecto en Android Studio, sincroniza Gradle y ejecuta la aplicación en un dispositivo o emulador Android. Las pruebas instrumentadas del DAO comprueban la inserción, consulta, actualización y eliminación de productos; se ejecutan con `connectedDebugAndroidTest` en un dispositivo conectado.

## Origen

El proyecto utiliza el código de solución de [Android Developers](https://github.com/google-developer-training/basic-android-kotlin-compose-training-inventory-app), distribuido bajo la licencia Apache 2.0. Se conservan sus avisos de autoría y licencia.

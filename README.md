# IronVault

IronVault es un gestor de contraseñas para Android desarrollado como proyecto universitario de la materia **Aplicaciones Móviles**. Permite guardar credenciales, organizarlas por categorías, generar contraseñas y trasladar los datos mediante respaldos cifrados.

Con una cuenta, Firebase Authentication valida tu identidad y una **contraseña maestra independiente** desbloquea la bóveda. El modo invitado guarda las credenciales cifradas en el dispositivo y permite probar la aplicación sin crear una cuenta.

- [Primer acceso](#primer-acceso)
- [Uso de la bóveda](#uso-de-la-bóveda)
- [Seguridad y respaldos](#seguridad-y-respaldos)
- [Instalación y configuración](#instalación-y-configuración)
- [Arquitectura](#arquitectura)
- [Pruebas](#pruebas)

## Primer acceso

| Modalidad | Dónde se guardan las credenciales | Cómo se accede |
| --- | --- | --- |
| **Cuenta** | Firestore guarda la bóveda cifrada de la cuenta | Correo y contraseña de Firebase, seguidos de la contraseña maestra o de la biometría configurada en el dispositivo |
| **Invitado** | Almacenamiento local cifrado con una clave de Android Keystore | Desde **Modo invitado**, sin contraseña maestra ni desbloqueo biométrico de IronVault |

### Crear una cuenta y abrir la bóveda

1. En la bienvenida, elige **Crear una cuenta**. Ingresa tu nombre, correo y contraseña de cuenta, confirma la contraseña y acepta los términos.
2. Pulsa **Verificar** e ingresa los seis dígitos recibidos por correo. El código caduca a los diez minutos, admite hasta cinco intentos y se puede reenviar después de un minuto. El reenvío invalida el código anterior.
3. Tras ver la confirmación verde, pulsa **Crear cuenta**. Firebase Authentication registra la cuenta y Apps Script completa la verificación del correo.
4. En **Crear tu bóveda**, define y confirma una contraseña maestra de al menos ocho caracteres, distinta de la contraseña de cuenta. La app pide la contraseña de cuenta para reautenticarte y solicita confirmar que entiendes cómo funciona la recuperación.
5. Pulsa **Crear bóveda cifrada**. Al completarse la escritura, se abre **Inicio**, donde puedes añadir tu primera credencial. Para que funcione este flujo completo, configura tanto la verificación de correo como el servicio de escrituras de la bóveda.

### Volver a entrar o recuperar la cuenta

- **Iniciar sesión** autentica el correo y la contraseña con Firebase. **Recordarme** guarda el correo para rellenar el formulario.
- Si Firebase conserva la sesión, **Continuar** lleva al desbloqueo de la bóveda. Desde la bienvenida también puedes elegir otra cuenta.
- **Olvidé mi contraseña** solicita un enlace oficial de Firebase para restablecer la contraseña de cuenta. Conserva la contraseña maestra por separado. Si la pierdes, un respaldo existente con su propia contraseña te permite recuperar las credenciales que incluía.

### Probar como invitado

Desde la bienvenida, elige **Continuar como invitado** y confirma. Puedes gestionar credenciales y categorías, usar el generador y exportar o importar respaldos con almacenamiento local. Para llevar tus datos a una cuenta, **exporta como invitado, inicia sesión, desbloquea la bóveda de la cuenta e importa el archivo**. El cambio de modalidad conserva la copia local y el traslado se hace mediante el respaldo.

## Uso de la bóveda

La barra inferior da acceso a **Inicio**, **Seguridad**, **Generador de contraseñas** y **Ajustes**. El avatar de Inicio abre el perfil de la cuenta. En la bienvenida, **Acerca de** abre las reglas de uso de la aplicación.

| Función | Cómo usarla |
| --- | --- |
| Crear una credencial | Pulsa **+** en Inicio. Registra el servicio y la contraseña. Puedes añadir un usuario o correo, una URL, notas y una categoría, o generar la contraseña desde el mismo formulario. |
| Buscar y filtrar | Busca por servicio o usuario/correo. Los indicadores de Inicio muestran el recuento de contraseñas seguras, medias, débiles y repetidas y permiten ver los registros de cada estado. |
| Consultar, editar o eliminar | Abre un registro para ver sus datos, mostrar u ocultar la contraseña y copiar el usuario o la contraseña. Desde el detalle puedes guardar cambios o confirmar la eliminación individual. |
| Administrar categorías | En **Ajustes → Administrar categorías** puedes buscar, crear, editar y eliminar categorías. El formulario permite elegir nombre, grupo, ícono y color. El selector al crear una credencial incluye categorías de uso frecuente y permite crear una nueva. **Otras Claves** funciona como categoría de respaldo. |
| Generar contraseñas | Elige una longitud de 4 a 32 caracteres y selecciona mayúsculas, minúsculas, números o símbolos. El generador usa `SecureRandom`, muestra una estimación de fortaleza y permite copiar el resultado o usarlo en una nueva credencial. |
| Consultar y editar el perfil | Revisa el correo, el estado de verificación, el tipo de cuenta, la fecha de alta y el último inicio de sesión. Puedes editar el nombre. El resumen muestra la proporción de contraseñas clasificadas como seguras, el desglose por categoría y avisos sobre contraseñas repetidas o credenciales con más de 90 días desde su última actualización registrada. |

Las categorías predefinidas incluyen **Redes Sociales**, **Correos**, **Videojuegos**, **Bancos**, **Compras**, **Educación** y **Otras Claves**. Los grupos disponibles en el catálogo son **Cuentas personales**, **Finanzas y servicios**, **Trabajo y educación**, **Frecuentes**, **Entretenimiento**, **Salud y bienestar**, **Viajes** y **Hogar**.

## Seguridad y respaldos

### Controles de la cuenta y la bóveda

| Control | Dónde y cómo funciona |
| --- | --- |
| Cambiar contraseña de cuenta | En **Ajustes**, confirma la contraseña actual y escribe la nueva. Firebase actualiza la contraseña de inicio de sesión. |
| Cambiar contraseña maestra | En **Seguridad**, confirma la maestra actual y define la nueva. La aplicación vuelve a cifrar la clave de datos con la nueva maestra y revoca la configuración biométrica local. |
| Acceso biométrico | Actívalo en **Ajustes** con la contraseña maestra y el diálogo del sistema. Requiere biometría fuerte de Android y se configura por dispositivo. Para desactivarlo desde Ajustes se pide la maestra. |
| Bloqueo manual y automático | Usa **Bloquear ahora** en Seguridad. Al pasar a segundo plano, puedes elegir 15 o 30 segundos, 1, 3, 5 o 10 minutos, o desactivar el temporizador. El valor inicial es 5 minutos. Apagar la pantalla también bloquea la bóveda de cuenta. |
| Límite de intentos | Configura una pausa progresiva tras 3, 5 o 7 intentos fallidos de desbloqueo, o desactívala. El valor inicial es 3 intentos y la pausa máxima es de una hora. La política se aplica en este dispositivo. |
| Historial de accesos | En **Seguridad → Historial de accesos**, consulta las autenticaciones de cuenta registradas por la app, con modelo del dispositivo, versión de Android y fecha y hora local. Puedes actualizar la lista y cargar más registros en páginas de hasta 30. Los datos del dispositivo proceden de la aplicación instalada y el registro depende de la conectividad. |
| Cerrar sesión | En **Ajustes**, confirma el cierre de sesión para bloquear la bóveda, revocar el acceso biométrico local y volver a la pantalla de bienvenida. |

### Exportar, importar y borrar credenciales

1. **Exportar bóveda.** En Ajustes, confirma la contraseña maestra si usas una cuenta. Crea y confirma una contraseña de respaldo de al menos 15 caracteres. En una cuenta, debe ser distinta de la maestra. La app genera un archivo cifrado `.vault` que puedes compartir con el selector de Android. Para leerlo después necesitarás la contraseña que elegiste para ese archivo.
2. **Importar bóveda.** En Ajustes, confirma la maestra si usas una cuenta. Selecciona el `.vault`, escribe la contraseña del archivo y elige un modo. La bóveda de destino conserva su propia contraseña maestra.
3. **Eliminar todos los datos.** Confirma la operación en Ajustes. Con una cuenta también se solicita la maestra. La acción vacía la lista activa de credenciales. Los archivos exportados y las copias heredadas se gestionan por separado.

| Modo de importación | Resultado |
| --- | --- |
| **Combinar registros** | Añade registros nuevos y omite IDs ya presentes. Para IDs distintos con el mismo servicio y usuario, usa el registro importado si su fecha es más reciente. |
| **Omitir duplicados** | Añade registros nuevos y conserva los existentes cuando coinciden el ID o la combinación servicio y usuario. |
| **Reemplazar bóveda** | Sustituye la lista actual de credenciales por la del archivo tras pedir confirmación. |

Los respaldos nuevos usan el formato v2 con Argon2id y AES-GCM. La importación admite el formato heredado v1 con PBKDF2. Cada respaldo incluye las credenciales y sus referencias de categoría. El catálogo personalizado de nombres, íconos y colores se conserva localmente por separado.

## Instalación y configuración

### Compilar y ejecutar Android

1. Clona el repositorio y abre la carpeta `IronVault` como proyecto en Android Studio.

   ```bash
   git clone https://github.com/Esteban3-8/IronVault.git
   cd IronVault
   ```

2. Instala **Android SDK 37** y sincroniza Gradle. El proyecto usa **Gradle Wrapper 9.5.0**, **Android Gradle Plugin 9.3.2** y un daemon de Gradle con **JDK 25**. La aplicación admite dispositivos o emuladores desde **Android 7.0 (API 24)**.
3. Usa **Run** sobre el módulo `app` o genera el APK de depuración desde PowerShell.

   ```powershell
   .\gradlew.bat :app:assembleDebug
   ```

   El APK se genera en `app/build/outputs/apk/debug/app-debug.apk`. En macOS o Linux usa `./gradlew` con la misma tarea.
4. Abre la aplicación y elige **Continuar como invitado** para comprobar la navegación, el generador, las credenciales locales y los respaldos. Configura los servicios siguientes para probar una cuenta de principio a fin.

### Configurar un entorno de pruebas con cuenta

1. **Firebase.** Usa un proyecto de pruebas, registra la aplicación Android `com.example.myapplication`, activa el proveedor **Correo electrónico/contraseña** en Authentication y crea la base de Cloud Firestore. Descarga el `google-services.json` para ese proyecto y úsalo en `app/google-services.json`. La configuración de Android, Apps Script y el servidor debe apuntar al mismo proyecto.
2. **Reglas de Firestore.** Revisa y prueba las [reglas versionadas](firestore.rules). Para aplicarlas al proyecto de pruebas, ejecuta `firebase deploy --only firestore:rules --project ID_PROYECTO_PRUEBAS` con Firebase CLI. Las reglas bloquean las escrituras directas de clientes a la bóveda y aíslan el historial por cuenta.
3. **Verificación de correo.** Configura los archivos de `apps-script/verification/`, el proyecto de Google Cloud asociado y el secreto `OTP_SECRET`. Autoriza y publica la aplicación web. Usa su URL `/exec` como `emailScriptUrl`. El script envía y verifica el código y actualiza la verificación en Firebase. Sigue la [guía de Apps Script](apps-script/verification/README.md).
4. **Escrituras de la bóveda.** Instala **Node.js 22 o posterior** y las dependencias con `npm install --prefix server`. Configura Application Default Credentials para que Firebase Admin SDK pueda trabajar con el proyecto de pruebas. Ejecuta `npm start --prefix server` en el entorno del servidor. El proceso escucha en `127.0.0.1:8080`, con puerto configurable mediante `PORT`. Publica el endpoint **`/vault`** detrás de HTTPS y usa su URL completa como `vaultApiUrl`. Consulta la sección de autorización del [documento de seguridad](SECURITY_UPDATE.md#autorización-del-servidor).
5. **Reconstruye la app.** Define ambas propiedades Gradle para la compilación. Puedes pasarlas por línea de comandos para probar un entorno sin cambiar las direcciones del repositorio. Reemplaza las dos URLs de ejemplo por las de tus servicios.

   ```powershell
   .\gradlew.bat :app:assembleDebug '-PemailScriptUrl=https://script.google.com/macros/s/ID_DESPLIEGUE/exec' '-PvaultApiUrl=https://api.ejemplo.invalid/vault'
   ```

   Las URLs se incorporan al APK. Mantén `OTP_SECRET` y las credenciales administrativas en los servicios correspondientes.

**Estado de configuración del repositorio.** `gradle.properties` contiene una URL de verificación de correo y deja `vaultApiUrl` sin definir. En esa configuración, el cliente intenta escribir directamente en Firestore como ruta de desarrollo. Las reglas versionadas rechazan ese intento. Configura el servidor HTTPS para crear la bóveda y guardar cambios con dichas reglas. La existencia de una URL de correo tampoco garantiza que su despliegue remoto esté actualizado o autorizado.

## Arquitectura

| Componente | Responsabilidad |
| --- | --- |
| Android | Kotlin, Views con XML, AndroidX y Material Components. Las actividades presentan la interfaz y `VaultService` administra la sesión criptográfica y las operaciones de la bóveda. |
| Firebase Authentication | Registro e inicio de sesión con correo y contraseña, verificación del estado de la cuenta, tokens de identidad y enlace de recuperación. |
| Google Apps Script | Generación, envío y validación del código de registro. Verifica el token y el correo antes de completar la verificación en Firebase. |
| Cloud Firestore | Perfil en `users/{uid}`, sobre cifrado en `users/{uid}/vault/active` e historial en `users/{uid}/accessEvents`. Las reglas permiten leer los datos propios y añadir eventos válidos al historial. |
| Servidor Node.js | Valida el token de Firebase y las firmas ECDSA P-256 donde corresponde. Comprueba revisiones y realiza escrituras mediante transacciones en Firestore. La autorización de escritura habitual y la de operaciones que requieren la maestra usan claves distintas. |
| Android Keystore y almacenamiento local | Protegen la clave del modo invitado y la clave usada por el desbloqueo biométrico. Las personalizaciones del catálogo viven en el dispositivo. En una cuenta, ese catálogo se cifra con la clave de datos de la bóveda. |

### Cómo se guarda y se abre una bóveda de cuenta

1. Al crearla, Android genera una clave de datos aleatoria de 256 bits (**DEK**). Deriva otra clave (**KEK**) de la contraseña maestra mediante Argon2id y una sal aleatoria.
2. Android cifra la DEK con la KEK y cifra las credenciales con la DEK mediante **AES-256-GCM**. Firestore recibe el sobre cifrado, con identificadores, parámetros criptográficos y revisiones.
3. Para abrirla, Android consulta el sobre en el servidor de Firestore. La contraseña maestra permite recuperar la DEK en el dispositivo. Si está habilitada la biometría, Android Keystore permite recuperar esa clave tras la autenticación del sistema.
4. Una modificación genera una nueva revisión del sobre. Con el endpoint configurado, el servidor comprueba la autorización y la revisión anterior antes de confirmar la escritura. Al bloquear la bóveda, la app descarta la sesión criptográfica y limpia la lista de credenciales en memoria.

**Cuentas heredadas.** Si la aplicación detecta el marcador de la arquitectura anterior, solicita una migración supervisada. La pantalla muestra una clave pública del dispositivo. Tras una aprobación independiente, la app pide una contraseña maestra nueva y cifra los registros antes de activar la bóveda v2. El proceso admite hasta 200 registros heredados y conserva los originales para una retirada supervisada. Consulta el [procedimiento de migración](SECURITY_UPDATE.md#migración-opción-a).

**Límites operativos.** La bóveda de cuenta consulta Firestore para abrirse y usa un solo documento, con un límite de 900 000 bytes por sobre en el protocolo del servidor. El importador admite archivos de hasta 10 MiB y 10 000 registros, sujetos al límite de la bóveda de destino. Apps Script tiene cuotas de envío. La puesta en servicio requiere validar el correo real, las reglas aplicadas, el endpoint y la biometría en los dispositivos previstos.

### Estructura del repositorio

| Ruta | Contenido |
| --- | --- |
| [`app/src/main/java/com/example/myapplication/`](app/src/main/java/com/example/myapplication/) | Pantallas y servicios Kotlin de autenticación, bóveda, categorías, biometría y respaldos. |
| [`app/src/main/res/`](app/src/main/res/) | Pantallas y diálogos XML, íconos, colores, textos y estilos. |
| [`app/src/test/`](app/src/test/) y [`app/src/androidTest/`](app/src/androidTest/) | Pruebas JVM e instrumentadas de Android. |
| [`apps-script/verification/`](apps-script/verification/) | Integración de correo que usa la app Android. |
| [`server/`](server/) | API de autorización de la bóveda y adaptador Node anterior de correo, documentado en [su guía histórica](server/EMAIL_VERIFICATION.md). |
| [`firestore.rules`](firestore.rules), [`firebase.json`](firebase.json) y [`tests/`](tests/) | Reglas, configuración de emuladores y pruebas del historial de accesos. |

El [informe del proyecto](INFORME_PROYECTO.md) documenta la fase inicial de diseño. La [actualización de seguridad](SECURITY_UPDATE.md) conserva el análisis y las notas técnicas de la transición a la bóveda cifrada.

## Pruebas

**Compilación, pruebas JVM y análisis estático de Android**

```powershell
.\gradlew.bat :app:testDebugUnitTest :app:assembleDebug :app:lintDebug
```

**Pruebas instrumentadas de Android**. Requieren un emulador o dispositivo conectado.

```powershell
.\gradlew.bat :app:connectedDebugAndroidTest
```

**Protocolo de bóveda y servicios de correo**. Ejecuta desde la raíz con Node.js. Las pruebas simulan la integración de correo.

```bash
node --test server/protocol.test.js server/email-verification.test.js server/mail-apps-script.test.js apps-script/verification/verification.test.js
```

**Reglas del historial de accesos**. Ejecuta con Firebase CLI y el emulador local de Firestore.

```bash
firebase emulators:exec --only firestore --project demo-ironvault-history "node --test tests/access-history-rules.test.mjs"
```

**Recorrido manual de principio a fin**

1. Con un correo de pruebas, verifica el registro y crea la bóveda. Confirma el estado verificado en Firebase Authentication.
2. Genera y guarda una contraseña de prueba, crea una categoría, busca la credencial, edítala y vuelve a abrirla.
3. Bloquea la bóveda y vuelve a entrar. Comprueba el bloqueo automático y, en un dispositivo compatible, activa y prueba la biometría. Consulta el historial.
4. Exporta un archivo `.vault` y restáuralo en una bóveda de pruebas. Comprueba los modos de importación con credenciales de ejemplo.
5. Cierra sesión, recupera la contraseña de cuenta por correo y comprueba que puedes volver a desbloquear la bóveda con la maestra original. Repite el flujo local en modo invitado.

## Equipo

Proyecto académico desarrollado por **Esteban**, **Juan José** y **Juan David**.

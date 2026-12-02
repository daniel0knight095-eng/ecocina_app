# Ecocina

Aplicación Flutter de recetas con autenticación, perfiles, recetas guardadas e imágenes en Supabase.

## Preparar Supabase

1. En el proyecto Supabase, abre **SQL Editor**, crea una consulta y ejecuta [`supabase/migrations/20261201000000_ecocina.sql`](supabase/migrations/20261201000000_ecocina.sql).
2. En **Authentication → Providers → Email**, configura el acceso por correo y contraseña. Si está activada la confirmación de correo, los usuarios deberán confirmar su cuenta antes de iniciar sesión.
3. La app usa la URL del proyecto y la clave pública `anon`/`publishable`. Nunca pongas una `service_role` o `secret key` en Flutter ni en un APK.

La migración crea perfiles, recetas, recetas guardadas, el bucket `recipe-images` y políticas RLS. Las recetas son públicas; cada usuario solo puede modificar sus recetas y acceder a su propia lista de guardadas.

## Ejecutar

En debug, sin variables Supabase, la app usa una base Hive local para pruebas. Para conectar Supabase:

```powershell
flutter pub get
flutter run `
  --dart-define=SUPABASE_URL=https://gnjdjprdvgbekyrpijdx.supabase.co `
  --dart-define=SUPABASE_ANON_KEY=TU_CLAVE_PUBLICA `
  --dart-define=ECOCINA_USE_LOCAL_DATABASE=false
```

El nombre de usuario se guarda como perfil; el correo y la contraseña los gestiona Supabase Auth.

## Crear el APK

Desde PowerShell, ejecuta en la raíz del proyecto:

```powershell
flutter build apk --release `
  --dart-define=SUPABASE_URL=https://gnjdjprdvgbekyrpijdx.supabase.co `
  --dart-define=SUPABASE_ANON_KEY=TU_CLAVE_PUBLICA `
  --dart-define=ECOCINA_USE_LOCAL_DATABASE=false
```

El APK de salida está en `build/app/outputs/flutter-apk/app-release.apk`. La configuración Android actual firma el APK con la clave debug para instalación y pruebas; no es una firma de distribución para Google Play.

## Validar

```powershell
flutter analyze
flutter test
```

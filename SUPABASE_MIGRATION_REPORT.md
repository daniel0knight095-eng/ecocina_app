# Informe de migracion a Supabase

Este documento describe el estado actual de Ecocina y el esquema objetivo para reemplazar el backend PHP por Supabase.

### Estado provisional para depuración

En modo debug, la aplicación ahora usa Hive CE como base de datos local persistente compatible con Chrome y móvil. Permite crear cuentas, guardar recetas, marcar favoritas y conservar imágenes localmente; incluye recetas de ejemplo. Estos datos no se sincronizan y esta base no reemplaza Supabase para producción. Consulta el [README](README.md) para ejecutar la app en modo local o elegir el backend remoto.

### Estado de integración Supabase

La app ya inicializa `supabase_flutter` con `SUPABASE_URL` y `SUPABASE_ANON_KEY`, y sus operaciones de autenticación, recetas, favoritos e imágenes usan Supabase cuando se compila con esa configuración. El SQL completo está en [`supabase/migrations/20261201000000_ecocina.sql`](supabase/migrations/20261201000000_ecocina.sql). Debe ejecutarse en el SQL Editor del proyecto antes de que las operaciones remotas estén disponibles; no se guarda ninguna clave de servicio en el código.

## 1. Arquitectura objetivo

```text
Flutter
  |
  +--> supabase_flutter
  |      +--> Auth
  |      +--> Postgres / REST
  |      +--> Storage
  |
  +--> Supabase
         +--> auth.users
         +--> public.profiles
         +--> public.recipes
         +--> public.saved_recipes
         +--> storage bucket recipe-images
```

No se necesita `api.php`, un token propio ni un cliente HTTP personalizado. Supabase genera y renueva la sesion mediante su SDK.

## 2. Variables de entorno y compilacion

Variables nuevas:

| Variable | Ejemplo | Secreto | Uso |
| --- | --- | --- | --- |
| `SUPABASE_URL` | `https://xxxxxxxx.supabase.co` | No | URL del proyecto |
| `SUPABASE_ANON_KEY` | `eyJ...` | Publicable, no secreto | Clave anon usada por el SDK; las decisiones reales quedan protegidas por RLS |

Variables locales temporales actuales:

| Variable | Uso |
| --- | --- |
| `ECOCINA_USE_LOCAL_DATABASE` | Activa la base local de depuración; por defecto se activa en modo debug |
| `ECOCINA_LOCAL_USERNAME` | Usuario de prueba heredado en memoria cuando la base local está desactivada |
| `ECOCINA_LOCAL_PASSWORD` | Clave de prueba heredada en memoria cuando la base local está desactivada |

Variables que dejan de usarse al terminar la migracion:

| Variable | Motivo |
| --- | --- |
| `ECOCINA_API_URL` | Sustituida por `SUPABASE_URL` |

Ejemplo de ejecucion web:

```powershell
flutter run -d chrome `
  --dart-define=SUPABASE_URL=https://xxxxxxxx.supabase.co `
  --dart-define=SUPABASE_ANON_KEY=TU_ANON_KEY
```

La service role key nunca debe colocarse en un `dart-define`, en el repositorio ni en una compilacion Flutter.

## 3. Variables y modelos de la aplicacion

### `RecipeCategory`

Valores permitidos:

- `oriental`: Recetas orientales
- `european`: Recetas europeas
- `contemporary`: Recetas contemporaneas
- `drinks`: Algunas bebidas?

### `Recipe`

Campos usados por las pantallas:

| Campo Dart | Campo Supabase recomendado | Tipo |
| --- | --- | --- |
| `id` | `id` | `uuid` |
| `name` | `name` | `text` |
| `category` | `category` | `text` |
| `videoUrl` | `video_url` | `text` |
| `imageUrl` | `image_url` | `text` |
| `background` | `background` | `text` |
| `steps` | `steps` | `text[]` |
| `ingredients` | `ingredients` | `text[]` |
| `creatorId` | `creator_id` | `uuid` |
| `creatorName` | resultado del join `profiles.username` | `text` |

### `UserSession`

Campos actuales:

| Campo | Finalidad |
| --- | --- |
| `username` | Mostrar el nombre del usuario |
| `userId` | Identificar al propietario |
| `token` | Token heredado del backend PHP |
| `isLocalOnly` | Indica una sesion temporal sin backend |

Para Supabase, `token` puede retirarse porque el SDK conserva la sesion en `SupabaseAuth.instance`. `userId` sera el `auth.users.id` (UUID).

## 4. Estado y controles de las pantallas

### `AuthScreen`

Variables:

- `_usernameController`
- `_passwordController`
- `_confirmationController`
- `_view`
- `_loading`
- `_error`
- `_notice`

Funciones actuales:

- `_submit`
- `_buildWelcome`
- `_buildForm`
- validadores de nombre y contrasena

APIs objetivo:

- `Supabase.instance.client.auth.signUp`
- `Supabase.instance.client.auth.signInWithPassword`
- `Supabase.instance.client.auth.signOut`
- `Supabase.instance.client.from('profiles').insert`

Recomendacion: separar el inicio de sesion con correo electronico y el nombre visible. El correo es necesario para el flujo real de `auth.users`; el campo de usuario corresponde a `profiles.username`.

### `HomeShell`

Estado:

- `_tabIndex`
- `_recipes`
- `_savedRecipes`
- `_feedError`
- `_savedError`
- `_loadingFeed`
- `_loadingSaved`
- `_savingIds`

Funciones actuales:

- `_loadFeed`
- `_loadSaved`
- `_openRecipe`
- `_createRecipe`
- `_navigateFromPage`
- `_setTab`
- `_toggleSaved`
- `_showError`

APIs Supabase objetivo:

- consulta de todas las recetas
- consulta de recetas guardadas
- insercion/eliminacion en `saved_recipes`

### `RecipeFormScreen`

Variables:

- `_nameController`
- `_videoController`
- `_stepControllers`
- `_ingredientControllers`
- `_category`
- `_background`
- `_imageBytes`
- `_imageName`
- `_error`
- `_loading`
- `_pickingImage`

Funciones:

- `_pickImage`
- `_create`
- `_clear`
- `_addField`
- `_removeField`

APIs Supabase objetivo:

- `Storage.from('recipe-images').uploadBinary`
- `Storage.from('recipe-images').getPublicUrl`
- `Supabase.instance.client.from('recipes').insert`

### `RecipeDetailScreen`

Variables:

- `_recipeFuture`
- `_isSaved`
- `_saving`

Funciones:

- `_toggleSaved`
- `_openVideo`
- `_showMessage`

APIs Supabase objetivo:

- consulta por `recipes.id`
- insercion/eliminacion en `saved_recipes`
- `url_launcher` para abrir el video

## 5. Esquema de base de datos

La cuenta principal vive en `auth.users`. La tabla `profiles` conserva el nombre visible y evita duplicar datos de autenticacion.

```sql
create extension if not exists pgcrypto;

create table public.profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  username text not null,
  created_at timestamptz not null default timezone('utc', now()),
  constraint profiles_username_length
    check (char_length(btrim(username)) between 3 and 40),
  constraint profiles_username_unique unique (username)
);

create table public.recipes (
  id uuid primary key default gen_random_uuid(),
  creator_id uuid not null references public.profiles(id) on delete cascade,
  name text not null,
  category text not null,
  video_url text not null default '',
  image_url text not null default '',
  background text not null default 'im1',
  steps text[] not null,
  ingredients text[] not null,
  created_at timestamptz not null default timezone('utc', now()),
  updated_at timestamptz not null default timezone('utc', now()),
  constraint recipes_name_length check (char_length(btrim(name)) between 1 and 120),
  constraint recipes_category_check check (
    category in ('oriental', 'european', 'contemporary', 'drinks')
  ),
  constraint recipes_steps_not_empty check (cardinality(steps) > 0),
  constraint recipes_ingredients_not_empty check (cardinality(ingredients) > 0)
);

create table public.saved_recipes (
  user_id uuid not null references public.profiles(id) on delete cascade,
  recipe_id uuid not null references public.recipes(id) on delete cascade,
  created_at timestamptz not null default timezone('utc', now()),
  primary key (user_id, recipe_id)
);

create index recipes_creator_id_idx on public.recipes(creator_id);
create index recipes_category_idx on public.recipes(category);
create index recipes_created_at_idx on public.recipes(created_at desc);
create index saved_recipes_recipe_id_idx on public.saved_recipes(recipe_id);

create or replace function public.set_updated_at()
returns trigger
language plpgsql
as $$
begin
  new.updated_at = timezone('utc', now());
  return new;
end;
$$;

create trigger recipes_set_updated_at
before update on public.recipes
for each row
execute function public.set_updated_at();

create or replace function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = public
as $$
begin
  insert into public.profiles (id, username)
  values (
    new.id,
    coalesce(
      nullif(trim(new.raw_user_meta_data ->> 'username'), ''),
      'user_' || substr(replace(new.id::text, '-', ''), 1, 8)
    )
  );
  return new;
end;
$$;

create trigger on_auth_user_created
after insert on auth.users
for each row
execute function public.handle_new_user();
```

## 6. Seguridad RLS

```sql
alter table public.profiles enable row level security;
alter table public.recipes enable row level security;
alter table public.saved_recipes enable row level security;

create policy "Profiles are public"
on public.profiles
for select
to authenticated, anon
using (true);

create policy "Users can update their profile"
on public.profiles
for update
to authenticated
using ((select auth.uid()) = id)
with check ((select auth.uid()) = id);

create policy "Recipes are public"
on public.recipes
for select
to authenticated, anon
using (true);

create policy "Users can create recipes"
on public.recipes
for insert
to authenticated
with check ((select auth.uid()) = creator_id);

create policy "Users can update their recipes"
on public.recipes
for update
to authenticated
using ((select auth.uid()) = creator_id)
with check ((select auth.uid()) = creator_id);

create policy "Users can delete their recipes"
on public.recipes
for delete
to authenticated
using ((select auth.uid()) = creator_id);

create policy "Saved recipes are private"
on public.saved_recipes
for select
to authenticated
using ((select auth.uid()) = user_id);

create policy "Users can save recipes"
on public.saved_recipes
for insert
to authenticated
with check ((select auth.uid()) = user_id);

create policy "Users can remove saved recipes"
on public.saved_recipes
for delete
to authenticated
using ((select auth.uid()) = user_id);
```

## 7. Storage

Crear un bucket publico llamado `recipe-images`.

```sql
insert into storage.buckets (id, name, public)
values ('recipe-images', 'recipe-images', true)
on conflict (id) do update set public = true;

create policy "Recipe images are public"
on storage.objects
for select
to authenticated, anon
using (bucket_id = 'recipe-images');

create policy "Users can upload recipe images"
on storage.objects
for insert
to authenticated
with check (
  bucket_id = 'recipe-images'
  and (storage.foldername(name))[1] = (select auth.uid())::text
);

create policy "Users can update their recipe images"
on storage.objects
for update
to authenticated
using (
  bucket_id = 'recipe-images'
  and owner_id = (select auth.uid())::text
);

create policy "Users can delete their recipe images"
on storage.objects
for delete
to authenticated
using (
  bucket_id = 'recipe-images'
  and owner_id = (select auth.uid())::text
);
```

Convencion recomendada para archivos:

```text
recipe-images/<user_id>/<recipe_id>/<nombre_archivo>
```

## 8. Consultas y APIs que reemplazan al cliente PHP

### Registro

```dart
await Supabase.instance.client.auth.signUp(
  email: email,
  password: password,
  data: {'username': username},
);
```

### Inicio de sesion

```dart
await Supabase.instance.client.auth.signInWithPassword(
  email: email,
  password: password,
);
```

### Listado

```dart
await Supabase.instance.client
  .from('recipes')
  .select('*, profiles:creator_id(username)')
  .order('created_at', ascending: false);
```

### Detalle

```dart
await Supabase.instance.client
  .from('recipes')
  .select('*, profiles:creator_id(username)')
  .eq('id', recipeId)
  .single();
```

### Guardadas

```dart
await Supabase.instance.client
  .from('saved_recipes')
  .select('recipe_id, recipes(*, profiles:creator_id(username))')
  .eq('user_id', userId);
```

### Guardar

```dart
await Supabase.instance.client
  .from('saved_recipes')
  .insert({'user_id': userId, 'recipe_id': recipeId});
```

### Dejar de guardar

```dart
await Supabase.instance.client
  .from('saved_recipes')
  .delete()
  .eq('user_id', userId)
  .eq('recipe_id', recipeId);
```

### Crear receta

```dart
await Supabase.instance.client.from('recipes').insert({
  'creator_id': userId,
  'name': name,
  'category': category.name,
  'video_url': videoUrl,
  'background': background,
  'steps': steps,
  'ingredients': ingredients,
  'image_url': imageUrl,
});
```

## 9. Dependencias y archivos a modificar

Dependencia objetivo:

```yaml
dependencies:
  supabase_flutter: ^2.x
```

Archivos principales:

- `pubspec.yaml`
- `lib/main.dart`
- `lib/screens/ecocina_app.dart`
- `lib/screens/auth_screen.dart`
- `lib/screens/home_shell.dart`
- `lib/screens/recipe_form_screen.dart`
- `lib/screens/recipe_detail_screen.dart`
- `lib/services/ecocina_api.dart`
- `lib/models/recipe.dart`
- `README.md`

`ecocina_api.dart` debe dejar de usar `http.Client` y convertirse en una capa Supabase; tambien puede eliminarse si las consultas pasan a servicios separados.

## 10. Plan de implementacion

1. Crear proyecto Supabase.
2. Ejecutar el SQL de tablas, indices y triggers.
3. Ejecutar las politicas RLS y crear el bucket.
4. Agregar `SUPABASE_URL` y `SUPABASE_ANON_KEY` al proyecto.
5. Instalar `supabase_flutter`.
6. Inicializar Supabase en `main.dart`.
7. Reemplazar registro, login y logout.
8. Migrar listado, detalle, guardado y creado.
9. Migrar la carga de imagenes a Storage.
10. Eliminar el modo PHP y la cuenta local si ya no se necesita.
11. Ejecutar `flutter pub get`, `flutter analyze` y `flutter test`.

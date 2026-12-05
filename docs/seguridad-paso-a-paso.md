# Mise App: seguridad paso a paso (todo gratis)

Actualizado el 3 de diciembre de 2026. Hacé los pasos en este orden, porque algunos dependen de otros.

Casi todo se hace en el panel de Supabase (https://supabase.com/dashboard/project/qmcwbjqgqvfnppaazmpa), que hoy solo abre la cuenta de Nicolás: se entra con GitHub, y ese GitHub está atado a su Google. El paso 1 resuelve eso.

---

## Paso 0. Subir la versión nueva de la app (antes que todo)

La versión nueva ya está en tu computadora: limpia los textos, fija las piezas externas, pide contraseñas de 8 caracteres, prepara la confirmación de email y agrega el botón "Eliminar mi cuenta".

1. Entrá a https://github.com/mise-app-bar/MiseApp
2. Add file → Upload files.
3. Arrastrá `index.html` y `mise-app.html` desde la carpeta `bar-app`.
4. Commit changes.
5. Esperá 1 o 2 minutos y abrí https://mise-app-bar.github.io/MiseApp/ para comprobar que carga.

Tiene que estar subida **antes** del paso 3. Si no, las invitaciones de quienes se registren con confirmación de email activada no se guardan.

---

## Paso 1. Sumarte como segunda administradora (2 minutos, lo hace Nicolás)

1. En el panel de Supabase, arriba a la izquierda, elegí la organización → **Team** (o Settings → Team).
2. **Invite member** → tu email → rol **Owner** (o Administrator) → Invite.
3. Te llega un mail. Aceptá la invitación en las siguientes 24 horas y creá tu cuenta de Supabase con tu propio email.

Desde ahí podés hacer todos los pasos siguientes vos sola. Además, el servicio de mails de Supabase empieza a mandarte correos a vos también.

---

## Paso 2. Corregir la dirección de la app en Supabase (2 minutos)

La app se mudó de `nicolasperezcortez.github.io/MiseApp` (hoy da error 404) a `mise-app-bar.github.io/MiseApp`. Si Supabase todavía tiene la dirección vieja, los links de "Olvidé mi contraseña" llevan a una página rota.

1. Authentication → **URL Configuration**.
2. **Site URL**: `https://mise-app-bar.github.io/MiseApp/`
3. **Redirect URLs** → Add URL: `https://mise-app-bar.github.io/MiseApp/**`
4. Save. La dirección vieja de `nicolasperezcortez` se puede borrar.

---

## Paso 3. Confirmación de email (el más importante)

### Por qué estaba apagada

No quedó anotado el motivo, pero la causa más probable es esta: **el servicio de mails que trae Supabase solo manda correos a los miembros del equipo del proyecto**, como Nicolás, y como mucho 2 por hora. A un bar cualquiera el mail de confirmación nunca le llega. Con la confirmación prendida, nadie de afuera podía terminar de registrarse, y por eso se apagó.

Esto tiene una consecuencia que hoy está activa: **"Olvidé mi contraseña" no le llega a ningún bar**. Solo funcionó en las pruebas porque se probó con el email de Nicolás. Este paso lo arregla.

La solución gratis es conectar Brevo, un servicio de envío de mails que regala 300 por día.

### 3a. Crear la cuenta de Brevo (10 minutos)

1. Registrate en https://www.brevo.com (plan Free).
2. Elegí el email desde el que van a salir los correos. Lo mejor es uno del dominio, como `hola@frontlineconsultora.com`. Para eso, en Brevo → Senders, Domains & Dedicated IPs → **Domains** → agregá `frontlineconsultora.com` y seguí las instrucciones. Como el dominio está en Cloudflare, Brevo puede configurarlo solo. Así los mails no caen en spam.
3. Brevo → **SMTP & API** → pestaña SMTP → **Generate a new SMTP key**. Copiá la clave (se ve una sola vez) y el **Login** que aparece ahí (algo como `xxxx@smtp-brevo.com`).

### 3b. Conectar Brevo con Supabase (5 minutos)

1. Supabase → Authentication → **Emails** → **SMTP Settings** → activá **Enable custom SMTP**.
2. Completá así:
   - Sender email: el email del punto 3a.2
   - Sender name: `Mise App`
   - Host: `smtp-relay.brevo.com`
   - Port: `587`
   - Username: el Login de Brevo
   - Password: la SMTP key de Brevo
3. Save.

### 3c. Mails en español (5 minutos)

Authentication → Emails → **Templates**:

**Confirm signup**: Subject `Confirmá tu cuenta de Mise App`, Body:
```html
<h2>Bienvenido a Mise App</h2>
<p>Tocá el link para confirmar tu email y entrar a la app:</p>
<p><a href="{{ .ConfirmationURL }}">Confirmar mi cuenta</a></p>
<p>Si no creaste una cuenta, ignorá este mail.</p>
```

**Reset password**: Subject `Elegí una nueva contraseña de Mise App`, Body:
```html
<h2>Nueva contraseña</h2>
<p>Tocá el link para elegir una nueva contraseña:</p>
<p><a href="{{ .ConfirmationURL }}">Elegir nueva contraseña</a></p>
<p>Si no lo pediste, ignorá este mail. Tu contraseña no cambia.</p>
```

### 3d. Avisarle a Claude para probar el envío

Antes de prender la confirmación, Claude prueba que "Olvidé mi contraseña" llegue a un email que no sea del equipo. Usa tu Gmail con un alias (por ejemplo `belen.montalenti+mise1@gmail.com`) y lee el mail con el conector de Gmail.

### 3e. Prender la confirmación (1 minuto)

1. Authentication → **Sign In / Providers** → **Email**.
2. **Confirm email**: ON.
3. En la misma pantalla, **Minimum password length**: `8` (este es el paso 4).
4. Save.

### 3e-bis. Apagar el seguimiento de clics de Brevo (RESUELTO 5 dic 2026)

Brevo no deja apagarlo en su plan gratis, así que el SMTP de Supabase pasó a Resend (`smtp.resend.com`, puerto 465, usuario `resend`, clave "Supabase MiseApp SMTP"). Verificado el 5 dic con un mail de nueva contraseña: el link va directo a `qmcwbjqgqvfnppaazmpa.supabase.co`. Lo de abajo es el registro original.

Verificado el 4 dic: el mail "Confirmá tu cuenta de Mise App" llega, pero Brevo reemplaza el link de Supabase por uno propio de seguimiento (`...sendibt2.com/tr/cl/...`). Eso suele mandar el mail a spam y puede romper el link de confirmación o de nueva contraseña. En Brevo, en la configuración de los mails transaccionales (SMTP), desactivá el seguimiento de clics ("click tracking"). Después, Claude vuelve a pedir un mail de prueba y confirma que el link apunte directo a `qmcwbjqgqvfnppaazmpa.supabase.co`.

### 3f. Cuentas de prueba, para que Claude pueda seguir probando la app

Con la confirmación prendida, Claude ya no puede crear cuentas al instante para probar. Para que pueda seguir haciendo las pruebas:

1. Authentication → **Users** → **Add user** → **Create new user**.
2. Email `belen.montalenti+test1@gmail.com`, una contraseña de 12 caracteres o más, y tildá **Auto Confirm User**.
3. Repetí con `belen.montalenti+test2@gmail.com`. Hacen falta dos cuentas para comprobar que un bar no ve los datos del otro.
4. Pasale las dos contraseñas a Claude. Las guarda en un archivo `.env` dentro de `bar-app`, que no se sube a GitHub (ya está excluido).

Las consultas que hacen ustedes en el panel, como mirar la tabla `referrals` para ver quién invitó a quién, no cambian: la confirmación de email no toca las tablas ni sus permisos.

---

## Paso 4. Contraseñas de 8 caracteres en el servidor

Se hace en el 3e.3. La app ya lo pide, pero esto lo exige también del lado del servidor.

---

## Paso 5. Copias de seguridad y servidor despierto (15 minutos)

Un mismo proceso automático de GitHub hace las dos cosas cada 3 días: despierta el servidor (Supabase gratis se pausa a los 7 días sin uso) y guarda una copia completa de la base. Cada copia se conserva 90 días.

1. En GitHub, creá un repositorio nuevo, **Private** (privado, es obligatorio), por ejemplo `mise-app-bar/MiseApp-backups`.
2. Buscá la dirección de la base: Supabase → botón **Connect** (arriba) → **Session pooler** → copiá el texto que empieza con `postgresql://`. Reemplazá `[YOUR-PASSWORD]` por la contraseña de la base.
   - Si nadie la recuerda: Project Settings → **Database** → **Reset database password**. No afecta a la app, que no usa esa contraseña.
3. En el repo privado: Settings → Secrets and variables → **Actions** → **New repository secret**. Nombre `SUPABASE_DB_URL`, valor el texto del punto 2.
4. En el repo privado: Add file → Create new file → nombre `.github/workflows/backup-supabase.yml` → pegá el contenido de `bar-app/docs/backup-supabase.yml` → Commit.
5. Pestaña **Actions** → Backup Supabase → **Run workflow** para probarlo. Al terminar, la copia aparece abajo en "Artifacts".
6. Avisale a Claude para que revise que la primera copia tenga todo, incluidos los usuarios.

El repo tiene que ser privado: en uno público, cualquier persona con cuenta de GitHub podría descargar las copias.

---

## Paso 6. Botón "Eliminar mi cuenta" (3 minutos)

El botón ya está en la app (Configuración, al final). Le falta la instrucción del lado del servidor. Hasta que la pegues, el botón muestra "No se pudo eliminar la cuenta. Escribinos y lo hacemos a mano" y no borra nada.

Supabase → **SQL Editor** → New query → pegá esto → **Run**:

```sql
create or replace function public.delete_my_account()
returns void
language plpgsql
security definer
set search_path = ''
as $$
declare
  uid uuid := auth.uid();
begin
  if uid is null then
    raise exception 'not authenticated';
  end if;
  delete from public.app_data where user_id = uid;
  delete from public.referrals where referrer_id = uid or referred_id = uid;
  delete from public.referral_codes where user_id = uid;
  delete from auth.users where id = uid;
end;
$$;

revoke all on function public.delete_my_account() from public, anon;
grant execute on function public.delete_my_account() to authenticated;
```

Solo borra la cuenta de quien está conectado; nadie puede borrar la cuenta de otro. Cuando esté hecho, Claude lo prueba con una cuenta de prueba descartable.

---

## Pendiente: política de privacidad y términos de uso

Claude los redacta cuando tenga estos tres datos:
1. A nombre de quién sale la app (Nicolás como persona o una empresa, con su RUT o CUIT).
2. El email de contacto para temas de datos.
3. Dónde se ofrece primero: Chile, Argentina o los dos.

Conviene que un abogado los revise antes de publicarlos.

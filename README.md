# 🚦 Semáforo Virtual

**Votación en vivo desde el celular, con un semáforo en la pantalla grande.**
Hecho para escuelas: sin instalar nada, sin cuentas, gratis.

*[English below](#english)*

Una iniciativa de **[Elyonis](MANIFESTO.md)**.

---

## Qué es

El organizador carga preguntas desde su celular, proyecta la pantalla grande y cada participante entra desde su teléfono con un código de 4 caracteres. Para cada pregunta vota **verde**, **amarillo** o **rojo**, y el semáforo se enciende en vivo según cómo votó la sala.

Ya se usó en los dos turnos de una escuela primaria pública de la Patagonia argentina y en el jardín de infantes vecino.

## Cómo funciona

- **Votantes:** entran a la web, ponen el código de la sala y su nombre, y votan con tres botones grandes.
- **Organizador (celular):** crea la sala, abre y cierra cada votación, pasa de pregunta, ve quién votó, puede cerrar el ingreso y descarga un **informe PDF** al final.
- **Pantalla grande (proyector):** muestra el semáforo, la pregunta, los totales y el progreso. Es de solo lectura y se abre con el PIN y la clave del organizador.
- **Dos modos de pantalla:** *con nombre* (se ve quién eligió cada color) o *anónimo* (solo totales).

## ⚠️ Sobre el anonimato

En modo anónimo, **la pantalla grande no muestra quién votó qué**. Pero la base de datos guarda el vínculo persona-voto, así que **el organizador sí puede verlo** (desde la consola de Firebase). Es una decisión de diseño para poder controlar un voto por persona. Avisale a los participantes.

## Seguridad

- Las reglas de Realtime Database (`database.rules.json`) **niegan todo por defecto** y validan cada escritura.
- Cada persona entra con **autenticación anónima** de Firebase y vota una sola vez por pregunta.
- La clave del organizador se guarda como **hash SHA-256**, nunca en texto plano.
- La pantalla grande entra como **espectador**: puede leer pero no modificar nada.
- Las salas se pueden borrar al terminar y vencen a las **24 horas**.
- No usa cookies de rastreo ni servicios de analítica.

## Instalarlo en tu escuela (15 minutos)

1. **Creá un proyecto** en [Firebase](https://console.firebase.google.com) (el plan gratuito Spark alcanza).
2. **Activá Authentication → Sign-in method → Anónimo.**
3. **Creá una Realtime Database** y, en la pestaña *Reglas*, pegá el contenido de `database.rules.json` y publicá.
4. **Registrá una app web** en el proyecto y copiá su configuración.
5. **Abrí `index.html`** y reemplazá el bloque `FIREBASE_CONFIG` con tus datos.
6. **Publicalo** arrastrando la carpeta a [Netlify Drop](https://app.netlify.com/drop), o con GitHub Pages.
7. *(Recomendado)* En Google Cloud Console → Credenciales, **restringí la API key** a tu dominio.

La config de Firebase de una app web **no es secreta**: identifica el proyecto, y lo que protege los datos son las reglas.

## Tecnología

Un solo archivo HTML con JavaScript puro, Firebase Realtime Database + Auth anónima y jsPDF para el informe. Sin build, sin dependencias para instalar.

## Contribuir

Ideas, errores o mejoras: abrí un *issue* o mandá un *pull request*. Se aceptan especialmente traducciones, mejoras de accesibilidad y experiencias de uso en el aula.

## Licencia

[MIT](LICENSE): usalo, modificalo y compartilo libremente.

---

<a id="english"></a>

## English

**Live voting from phones, with a traffic light on the big screen.** Built for schools: nothing to install, no accounts, free.

The organizer creates a room from their phone and projects the big screen. Participants join from their phones with a 4-character code and vote **green**, **yellow** or **red** on each question. The traffic light lights up live. At the end the organizer downloads a PDF report.

It has been used in both shifts of a public primary school in Argentine Patagonia and at the neighboring kindergarten.

**Anonymity note:** in anonymous mode the big screen shows only totals, but the database keeps the person–vote link, so the organizer can see it in the Firebase console.

**Security:** deny-by-default Realtime Database rules with validation on every write, Firebase anonymous auth, one vote per person per question, SHA-256 hashed organizer key, read-only display role, rooms expire after 24 hours.

**Setup:** create a Firebase project (free Spark plan), enable Anonymous auth, create a Realtime Database and publish `database.rules.json`, paste your web app config into `FIREBASE_CONFIG` in `index.html`, and deploy (Netlify Drop or GitHub Pages). The UI is in Spanish; translations are welcome.

Licensed under [MIT](LICENSE). Part of **[Elyonis](MANIFESTO.md)**.

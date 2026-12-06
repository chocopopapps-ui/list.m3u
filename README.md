# list.m3u — Repo de gestión de ChocoPop TV ARG

Este repo es la **fuente remota** de la app ChocoPop: la lista de canales,
el blob de configuración y el avisador de actualizaciones. Todo se edita
desde acá (web de GitHub) **sin recompilar la APK**.

## Archivos del repo (estructura obligatoria)

```
list.m3u/
├── lista.m3u          <- LA LISTA DE CANALES (raíz, nombre exacto)
├── version.json       <- control del avisador de actualizaciones
└── config/
    └── chocopop.txt   <- blob cifrado con la URL de lista.m3u (no tocar a mano)
```

## Cómo actualizar los canales (lo más frecuente)

1. Abrí `lista.m3u` acá en GitHub → lápiz (editar).
2. Agregá/editá/borrá canales. Formato mínimo por canal:

```
#EXTINF:-1 group-title="🇦🇷 Deportes",Nombre del canal
http://url-del-stream.m3u8
```

3. Commit (botón verde). Listo: la app baja la lista nueva al arrancar
   (raw.githubusercontent tarda ~5 min en refrescar la caché).

> La app pide `lista.m3u?algo=t=...` para saltar la caché, así que el
> cambio entra a los pocos minutos de hacer el commit.

## Cómo avisar una actualización de la APK (version.json)

Solo cuando publiques una APK nueva (Releases de este repo o Google Drive):

1. Subí la APK a **Releases** (o tu host) y copiá la URL directa.
2. Editá `version.json`:

```json
{
  "vc": 43523,
  "ver": "5.23",
  "apk": "URL_DIRECTA_DE_LA_APK",
  "msg": "Texto corto que ve el usuario en el aviso.",
  "date": "2027-01-15"
}
```

3. Commit. Los usuarios con la app abierta ven el cartel
   **"Actualización disponible"** al arrancar (se consulta 1 vez cada 6 h).

### Reglas de version.json

- `vc` SIEMPRE mayor al anterior (es el versionCode interno: 43500 + versión
  minor, ej: 5.23 → 43523).
- Probá la URL de `apk` en una pestaña de incógnito antes del commit.
- Si la nueva versión exige desinstalar la anterior (cambio de firma),
  decilo en `msg`.
- **Nunca** subas a este repo: APKs firmadas en el árbol, archivos `.jks`/
  `.keystore`, contraseñas ni el worker.

## Qué es config/chocopop.txt

Es el blob cifrado (AES-256-GCM, mismo formato que usaba Compunilla) que la
app descarga primero. Adentro (cifrado) tiene la URL de `lista.m3u`. Se
regenera con la herramienta; **no editarlo a mano**: si querés cambiar hacia
dónde apunta la lista, pedime que lo regenere o usá:

```
python3 scripts/tvarg_cfg.py --encrypt "https://NUEVA-URL/lista.m3u" chocopop.txt
```

## Estado actual (07/12/2026)

- `lista.m3u`: **175 canales** curados (Argentina + Cine/Series + Pluto +
  Internacional) desde la fuente viva de Compunilla (tigretv), que reemplaza
  a la lista anterior de 166 cuya fuente original (repo XPV8) fue borrada.
- `version.json`: apunta a la futura **v5.22** (vc 43522) con el avisador.
- `config/chocopop.txt`: apunta a `lista.m3u` en la raíz de este repo.

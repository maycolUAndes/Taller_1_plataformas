# Fase 2: Construcción del Golden Path

El objetivo es investigar la anatomía de los Software Templates de Backstage y construir tu propio Golden Path para crear microservicios NodeJS de forma automatizada.

## ¿Qué es un Golden Path?

En el contexto de Plataforma de Ingeniería, un **Golden Path** es la ruta pre-aprobada que la plataforma ofrece a los equipos de desarrollo para realizar una tarea de forma segura, eficiente y consistente.

Un desarrollador no necesita saber cómo configurar un repositorio, un pipeline de CI/CD, o un manifiesto de Kubernetes: simplemente llena un formulario y obtiene un servicio listo para producción.

En Backstage, los Golden Paths se implementan mediante **Software Templates**, definidas en archivos `template.yaml`.

---

## Investigación

Antes de escribir código, debes investigar la documentación oficial de Backstage. Esta sección contiene **preguntas guía** que debes responder como parte de esta actividad.

### Recursos clave para investigar

| Recurso | URL |
|---|---|
| Documentación de Software Templates | https://backstage.io/docs/features/software-templates/ |
| Referencia de `template.yaml` (fields) | https://backstage.io/docs/features/software-templates/writing-templates |
| Built-in Actions del Scaffolder | https://backstage.io/docs/features/software-templates/builtin-actions |
| Referencia de Nunjucks (motor de plantillas) | https://mozilla.github.io/nunjucks/templating.html |
| Publicar en GitHub con Backstage | https://backstage.io/docs/features/software-templates/builtin-actions#publish-github |

### 1. Anatomía de un `template.yaml`

Un `template.yaml` es un archivo YAML que Backstage interpreta para renderizar un formulario y orquestar acciones.

#### 1.1 Estructura general

Investiga y responde: ¿Cuáles son las **4 secciones principales** de un `template.yaml`? Describe brevemente el propósito de cada una.

Un `template.yaml` es, antes que nada, **una entidad del Software Catalog**. Por eso comparte la misma envoltura que cualquier otro descriptor de Backstage (`apiVersion` / `kind` / `metadata` / `spec`):

| Sección | Propósito |
|---|---|
| `apiVersion` | Versión del esquema que Backstage debe usar para interpretar el archivo. Para templates modernos: `scaffolder.backstage.io/v1beta3`. Fija el contrato de sintaxis (por ejemplo, `${{ ... }}` en lugar del antiguo `${...}` de `v1beta2`). |
| `kind` | Tipo de entidad. Para un Golden Path siempre es `Template`. Es lo que hace que el archivo aparezca en la sección **Create** del portal y no como un componente más del catálogo. |
| `metadata` | Identidad y presentación del template: `name` (identificador único), `title`, `description`, `tags`, `annotations`, `links`. Es lo que el desarrollador ve en la tarjeta del catálogo antes de ejecutarlo. |
| `spec` | El comportamiento del template. Contiene `type` (qué produce: `service`, `website`, `library`…), `owner` (quién mantiene el template), y las tres sub-secciones operativas: **`parameters`** (el formulario), **`steps`** (la orquestación) y **`output`** (el resultado que se muestra al usuario). |

> ⚠️ **Hallazgo importante para el `template.yaml` de este repositorio:** `parameters`, `steps` y `output` **no son secciones de primer nivel** — deben ir anidadas dentro de `spec`. El esqueleto entregado las tiene en la raíz del documento; si se carga así, el catálogo lo rechaza con un error de validación de esquema. La estructura correcta es:
>
> ```yaml
> apiVersion: scaffolder.backstage.io/v1beta3
> kind: Template
> metadata:
>   name: microservicio-nodejs
> spec:
>   type: service
>   owner: group:default/plataforma
>   parameters: [...]
>   steps: [...]
>   output: {...}
> ```

#### 1.2 Metadata del Template

Investiga los campos del bloque `metadata`. ¿Qué es el campo `annotations` y para qué sirve en el contexto de los templates?

Campos del bloque `metadata` (comunes a toda entidad del catálogo):

| Campo | Obligatorio | Descripción |
|---|---|---|
| `name` | ✅ | Identificador único de la entidad. Solo minúsculas, números, `-`, `_` y `.` (máx. 63 caracteres). Es la clave con la que se referencia el template. |
| `title` | ❌ | Nombre legible que se muestra en la UI. Aquí sí se permiten espacios, acentos y mayúsculas. |
| `description` | ❌ | Explicación de qué hace el template. Se muestra en la tarjeta del catálogo. |
| `tags` | ❌ | Etiquetas de texto libre para filtrar y buscar en la vista **Create** (`nodejs`, `golden-path`…). |
| `annotations` | ❌ | Pares clave/valor **no identificativos**, consumidos por plugins e integraciones. |
| `labels` | ❌ | Pares clave/valor identificativos, pensados para selección/filtrado programático. |
| `links` | ❌ | Enlaces externos relacionados (documentación, runbook, dashboard). |

**¿Qué son las `annotations`?** Son metadatos arbitrarios que **no identifican** a la entidad: Backstage no los usa para resolver referencias, sino que los plugins los leen para saber *dónde* buscar información adicional sobre esa entidad. Son el mecanismo de extensión del catálogo: cada plugin declara las anotaciones que entiende y, si están presentes, activa su funcionalidad en la página de la entidad.

En el contexto de los **templates** cumplen dos roles:

1. **Anotaciones del propio template.** La más relevante es `backstage.io/source-location`, que el catálogo inyecta automáticamente al ingerir el archivo y que le indica al scaffolder cuál es la ubicación base del `template.yaml`. Gracias a ella, un paso `fetch:template` puede usar una **URL relativa** (`./skeleton`) en lugar de una URL absoluta a GitHub. También es habitual `backstage.io/techdocs-ref: dir:.` para publicar documentación del propio Golden Path.

2. **Anotaciones que el template *escribe* en el componente generado.** Es el caso del `skeleton/catalog-info.yaml` de este repositorio:

   ```yaml
   annotations:
     github.com/project-slug: ${{ values.owner }}/${{ values.serviceName }}
     backstage.io/techdocs-ref: dir:.
   ```

   `github.com/project-slug` es lo que hace que la página del nuevo servicio muestre pull requests, releases y workflows de GitHub Actions. `backstage.io/techdocs-ref` activa la pestaña de TechDocs. Sin estas anotaciones, el componente se registra pero llega "vacío" de integraciones.

> **Nota sobre el skeleton entregado:** `github.com/project-slug` espera `<owner-de-github>/<repo>`, y `values.owner` es una referencia del catálogo (p. ej. `group:default/plataforma`), no una cuenta de GitHub. Lo correcto es derivarlo del output de `publish:github` o de un parámetro `repoUrl` (`${{ (parameters.repoUrl | parseRepoUrl).owner }}/${{ (parameters.repoUrl | parseRepoUrl).repo }}`).

### 2. Parámetros de Entrada (`parameters`)

La sección `parameters` define el formulario que verá el desarrollador. Es el contrato de tu API de Plataforma.

#### 2.1 Tipos de campos (`ui:widget`)

Backstage usa JSON Schema para definir los campos del formulario. Investiga y lista al menos **5 tipos de campos** disponibles y cuándo usarías cada uno.

Hay que distinguir dos mecanismos, porque se confunden con facilidad:

- **`ui:widget`** → widgets estándar de `react-jsonschema-form` (la librería que renderiza el formulario). Cambian *cómo se pinta* un tipo de dato de JSON Schema.
- **`ui:field`** → **campos personalizados de Backstage**, que además de renderizar *hablan con el backend* (consultan el Software Catalog, validan contra el proveedor de Git, etc.). Son los que convierten el formulario en algo específico de la plataforma.

**Widgets estándar (`ui:widget`):**

| Widget (`ui:widget`) | Tipo de dato | Caso de uso |
|---|---|---|
| `text` (por defecto) | `string` | Entrada de una línea. Nombre del servicio, descripción corta. |
| `textarea` | `string` | Texto multilínea. Descripción larga del componente, notas de despliegue. |
| `password` | `string` | Oculta el valor mientras se escribe. Para secretos usar además `ui:backstage: review: {mask: true}` y `secrets` para que **no** quede en el log de la task. |
| `select` (implícito con `enum`) | `string` | Lista cerrada de opciones. Entorno (`dev`/`stg`/`prd`), lenguaje, tipo de base de datos. Se combina con `enumNames` para mostrar etiquetas legibles. |
| `radio` | `string` | Igual que `select` pero con pocas opciones y todas visibles. Visibilidad del repo: `public` / `private`. |
| `checkbox` | `boolean` | Activar/desactivar una capacidad opcional: "crear pipeline de CI", "proteger rama `main`". |
| `checkboxes` | `array` de `string` | Selección múltiple sobre un `enum`. Add-ons a incluir (Dockerfile, Helm chart, TechDocs). |
| `updown` / `range` | `number` | Valores numéricos acotados. Número de réplicas, límite de memoria. |
| `hidden` | cualquiera | Valor calculado que se pasa a los `steps` sin mostrárselo al usuario. |

**Campos personalizados de Backstage (`ui:field`)** — los realmente importantes en un Golden Path:

| Campo (`ui:field`) | Qué hace | Caso de uso |
|---|---|---|
| `OwnerPicker` | Desplegable poblado en vivo desde el Software Catalog, filtrable por `kind` (`Group`, `User`). Devuelve un *entity ref* válido. | El parámetro `owner` de este taller. Evita que el usuario escriba un owner inexistente y rompa el registro en el catálogo. |
| `RepoUrlPicker` | Compone un `repoUrl` con la forma `host?owner=…&repo=…`. Puede fijar el host y la organización permitidos. | El input de `publish:github`. Es el formato **obligatorio** que espera esa acción. |
| `EntityPicker` | Selecciona cualquier entidad del catálogo, filtrable por `kind`/`spec.type`. | Elegir el `System` o el `Domain` al que pertenecerá el nuevo servicio. |
| `EntityNamePicker` | Input de texto que valida el nombre contra las reglas de nombres del catálogo. | Alternativa al `pattern` manual para `serviceName`. |
| `MultiEntityPicker` | Igual que `EntityPicker` pero de selección múltiple. | Declarar las APIs que consume el servicio (`spec.dependsOn`). |

Ejemplo del `owner` resuelto con `OwnerPicker` (TODO 3 del `template.yaml`):

```yaml
owner:
  title: "Propietario (Owner)"
  type: string
  description: Equipo o usuario responsable de este microservicio.
  ui:field: OwnerPicker
  ui:options:
    catalogFilter:
      kind:
        - Group
        - User
  ui:help: "Selecciona el equipo o usuario propietario del servicio"
```

#### 2.2 Validaciones

¿Cómo puedes hacer que un campo de tipo `string` solo acepte valores en minúsculas sin espacios (útil para nombres de servicios)? Menciona las propiedades de JSON Schema relevantes.

La validación se hace con **JSON Schema puro**, no con extensiones de Backstage. Las propiedades relevantes para un `string`:

| Propiedad | Función |
|---|---|
| `pattern` | Expresión regular que el valor debe cumplir. Es la que impone "minúsculas sin espacios". |
| `minLength` / `maxLength` | Longitud mínima y máxima. `maxLength: 50` para el nombre del servicio. |
| `enum` | Restringe el valor a una lista cerrada. |
| `format` | Formatos predefinidos (`email`, `uri`, `hostname`…). |
| `default` | Valor precargado en el formulario. |
| `required` | Lista, **a nivel de página** (hermana de `properties`), de los campos obligatorios. |

Solución para `serviceName` (TODO 2 del `template.yaml`):

```yaml
serviceName:
  title: "Nombre del Microservicio"
  type: string
  description: >
    Nombre único del microservicio. Debe estar en minúsculas,
    sin espacios ni caracteres especiales. Ejemplo: pagos-service.
  maxLength: 50
  pattern: '^[a-z0-9]+(-[a-z0-9]+)*$'
  ui:autofocus: true
  ui:help: "Usa minúsculas, números y guiones. Ej: mi-nuevo-servicio"
```

Desglose de la regex `^[a-z0-9]+(-[a-z0-9]+)*$`:

- `^` … `$` → ancla toda la cadena; sin ellos la regex haría match parcial y `Mi Servicio!` pasaría.
- `[a-z0-9]+` → solo minúsculas y dígitos; excluye espacios, mayúsculas y símbolos.
- `(-[a-z0-9]+)*` → permite guiones **entre** segmentos, pero nunca al inicio, al final ni duplicados (`-api`, `api-`, `api--v2` quedan rechazados).

Este patrón produce nombres válidos simultáneamente como nombre de repositorio en GitHub, como `metadata.name` del catálogo y como nombre de recurso de Kubernetes (RFC 1123) — que es exactamente lo que buscamos, porque el mismo valor se propaga a los tres sitios.

Complementos útiles:

- `ui:options: { rows: 1 }` y `ui:help` mejoran la usabilidad, pero **no validan**.
- Para reglas que JSON Schema no puede expresar (p. ej. "que el repositorio no exista ya en la organización") se registran validadores personalizados en el frontend del scaffolder mediante `createScaffolderFieldExtension`.

### 3. Pasos de Orquestación (`steps`)

La sección `steps` define la secuencia de acciones que el scaffolder ejecutará automáticamente.

#### 3.1 Actions disponibles

Investiga las **Built-in Actions** del scaffolder de Backstage. Completa la siguiente tabla con las acciones que necesitarás para tu Golden Path:

| Action ID | ¿Qué hace? | Inputs principales | Outputs |
|---|---|---|---|
| `fetch:template` | Descarga un directorio (el `skeleton/`) desde una URL o ruta relativa, procesa **todos** sus archivos con Nunjucks sustituyendo `${{ values.* }}`, y escribe el resultado en el workspace temporal de la task. | `url` (obligatorio), `values` (mapa de variables disponibles como `values.*`), `targetPath`, `copyWithoutTemplating` (archivos a copiar sin procesar), `replace`, `templateFileExtension` | — |
| `fetch:plain` | Igual que el anterior pero **sin** procesar plantillas. Para binarios, imágenes o archivos que ya contienen `{{ }}` (Helm charts, workflows de GitHub Actions). | `url`, `targetPath` | — |
| `publish:github` | Crea un repositorio nuevo en GitHub, hace el commit inicial del contenido del workspace y lo pushea. Opcionalmente configura visibilidad, protección de rama, colaboradores y topics. | `repoUrl` (formato `github.com?owner=X&repo=Y`), `description`, `repoVisibility`, `defaultBranch`, `gitCommitMessage`, `gitAuthorName`, `gitAuthorEmail`, `protectDefaultBranch`, `requiredApprovingReviewCount`, `requireCodeOwnerReviews`, `access`, `topics` | `remoteUrl`, `repoContentsUrl`, `commitHash` |
| `catalog:register` | Registra una **Location** en el Software Catalog apuntando al `catalog-info.yaml` publicado, para que Backstage lo ingiera y el componente aparezca en el portal. | `repoContentsUrl` + `catalogInfoPath`, o bien `catalogInfoUrl` directamente; `optional` | `entityRef`, `catalogInfoUrl` |
| `catalog:write` | Genera un `catalog-info.yaml` en el workspace a partir de un objeto de entidad definido inline en el template. Alternativa a tenerlo en el skeleton. | `entity`, `filePath` | — |
| `debug:log` | Escribe un mensaje en el log de la task. Imprescindible para depurar los valores que realmente llegan a cada paso. | `message`, `listWorkspace` | — |
| `fs:delete` / `fs:rename` | Borra o renombra archivos del workspace antes de publicar. Se usa con pasos condicionales (`if:`) para incluir o excluir piezas opcionales. | `files` / `files[].from,to` | — |

Notas operativas relevantes para este taller:

- Los pasos comparten un **workspace efímero** por task: `fetch:template` escribe en él, `publish:github` publica su contenido. No hay estado entre tasks distintas.
- Todo paso admite `if:` para ejecución condicional y `each:` para iterar sobre una lista.
- Cada `action` es un plugin del backend: si una acción no está registrada en tu instancia, el template falla en tiempo de ejecución, no al cargarse. Las de esta tabla vienen incluidas con `@backstage/plugin-scaffolder-backend` y su módulo de GitHub.
- `publish:github` necesita un **PAT de GitHub con scope `repo`** configurado en `integrations.github` del `app-config` (es el token de la Fase 1). Sin él, el paso falla con un 401.

#### 3.2 Motor de Plantillas (Nunjucks)

El paso `fetch:template` usa **Nunjucks** para reemplazar variables en los archivos del skeleton. ¿Cómo accedes al valor de un parámetro llamado `serviceName` dentro de un archivo del skeleton?

Dentro de un archivo del `skeleton/` se accede así:

```
${{ values.serviceName }}
```

Puntos clave:

- **`values`, no `parameters`.** Dentro del skeleton el ámbito es el objeto `values` que se le pasó al paso `fetch:template`. Solo existen las claves que el template mapeó explícitamente en ese `input.values` — si no lo mapeas, la variable se resuelve como vacío. En cambio, **dentro de `template.yaml`** (en `steps`, `output`, `if`) se usa `${{ parameters.serviceName }}`.
- **La sintaxis es `${{ ... }}`**, con el `$` delante, que es la variante que Backstage introdujo en `scaffolder.backstage.io/v1beta3`. El `{{ ... }}` puro de Nunjucks nativo no se interpola aquí.
- Se dispone de la potencia completa de Nunjucks: filtros (`${{ values.serviceName | upper }}`, `| replace('-', '_') }}`), condicionales (`{% if values.withDocker %}…{% endif %}`) y bucles (`{% for %}`).
- Backstage añade filtros propios, entre ellos `parseRepoUrl` (descompone un `repoUrl` en `host`/`owner`/`repo`), `parseEntityRef` y `projectSlug`.
- **También se parametrizan los nombres de archivo y de directorio**, no solo el contenido: un archivo llamado `${{ values.serviceName }}.config.js` en el skeleton se renombra al renderizar.
- Si un archivo debe conservar literalmente su sintaxis `{{ }}` (un Helm chart, un workflow de Actions), hay que excluirlo con `copyWithoutTemplating` o traerlo con `fetch:plain`; si no, el scaffolder intentará interpolarlo y fallará.

En este repositorio el mecanismo ya está en uso: `skeleton/package.json` contiene `"name": "${{ values.serviceName }}"` y `skeleton/catalog-info.yaml` contiene `name: ${{ values.serviceName }}` y `owner: ${{ values.owner }}`. Por tanto el paso 1 **debe** mapear ambas variables (TODO 6):

```yaml
- id: fetch-base
  name: "Descargar y parametrizar el skeleton"
  action: fetch:template
  input:
    url: ./skeleton
    values:
      serviceName: ${{ parameters.serviceName }}
      owner: ${{ parameters.owner }}
```

> `url: ./skeleton` es una ruta **relativa al `template.yaml`**, resuelta gracias a la anotación `backstage.io/source-location` (ver §1.2). Es preferible a una URL absoluta a GitHub porque el skeleton y el template versionan juntos: la task siempre usa el skeleton de la misma revisión que el template que se está ejecutando. La alternativa absoluta —`https://github.com/maycolUAndes/2026-20_ARTI-4219_S3_Golden-Path/tree/main/golden-path/skeleton`— queda fijada a una rama y hay que editarla en cada fork.

#### 3.3 Output del paso `publish:github`

La acción `publish:github` retorna un output que puedes usar en pasos siguientes. ¿Qué propiedad del output contiene la URL del repositorio recién creado? ¿Cómo se referencia en el siguiente paso?

`publish:github` expone tres outputs:

| Output | Contenido | Uso |
|---|---|---|
| `remoteUrl` | URL del repositorio recién creado, navegable por un humano (`https://github.com/usuario/mi-servicio`). | El link "Ver repositorio en GitHub" de la sección `output`. |
| `repoContentsUrl` | URL base **del contenido** del repo en su rama por defecto (`https://github.com/usuario/mi-servicio/blob/main`). | Input de `catalog:register`; se le concatena `catalogInfoPath`. |
| `commitHash` | SHA del commit inicial. | Trazabilidad, o pasarlo a un paso de CI/CD. |

Sintaxis para referenciar el output de un paso anterior:

```yaml
${{ steps['<id-del-paso>'].output.<propiedad> }}
```

Resolución del TODO 10:

```yaml
- id: register-catalog
  name: "Registrar en el Software Catalog"
  action: catalog:register
  input:
    repoContentsUrl: ${{ steps['publish-github'].output.repoContentsUrl }}
    catalogInfoPath: "/catalog-info.yaml"
```

⚠️ **Trampa habitual:** con la notación de punto, `${{ steps.publish-github.output... }}` **no funciona**, porque Nunjucks interpreta el guion del `id` como una resta. Siempre que el `id` de un paso contenga `-`, hay que usar corchetes y comillas: `steps['publish-github']`. (La alternativa es nombrar los pasos en `camelCase`: `publishGithub`.)

Detalle de los dos outputs de URL: `remoteUrl` apunta al repositorio y `repoContentsUrl` a su contenido en la rama por defecto. Usar `remoteUrl` en `catalog:register` produce una URL malformada (`…/mi-servicio/catalog-info.yaml`, sin `/blob/main`) y el registro falla porque el catálogo no encuentra el descriptor.

### 4. Outputs del Template

La sección `output` del template permite mostrarle al usuario información al final del proceso (links, instrucciones, etc.).

¿Qué tipos de `links` puedes mostrar en el output? Lista al menos 2 ejemplos concretos para nuestro caso de uso (link al repo, link al componente en el catálogo).

Cada entrada de `output.links` admite estas propiedades:

| Propiedad | Descripción |
|---|---|
| `title` | Texto del enlace mostrado al usuario. |
| `url` | URL **externa** absoluta (GitHub, dashboard, pipeline de CI). |
| `entityRef` | Referencia a una entidad del catálogo. Backstage la resuelve a la ruta interna del portal — no hay que construir la URL a mano. |
| `icon` | Icono a mostrar: `github`, `catalog`, `docs`, `dashboard`, `help`… |

Además de `links`, `output` acepta `text` (bloques de contenido, útiles para instrucciones de "siguientes pasos") y cualquier clave arbitraria que otro sistema quiera consumir vía la API de tasks del scaffolder.

Resolución del TODO 11:

```yaml
output:
  links:
    - title: "Ver repositorio en GitHub"
      url: ${{ steps['publish-github'].output.remoteUrl }}
      icon: github

    - title: "Ver en el Software Catalog"
      entityRef: ${{ steps['register-catalog'].output.entityRef }}
      icon: catalog

  text:
    - title: "Siguientes pasos"
      content: |
        Clona el repositorio y arranca el servicio en local:

        ```bash
        git clone ${{ steps['publish-github'].output.remoteUrl }}
        cd ${{ parameters.serviceName }}
        npm install && npm run dev
        ```
```

La diferencia entre las dos entradas es el punto importante: el primer link es **externo** y usa `url`; el segundo es **interno al portal** y usa `entityRef`, que Backstage traduce a la página de la entidad (`/catalog/default/component/mi-servicio`). Escribir esa ruta a mano funciona hoy y se rompe cuando cambia el namespace o el base URL del portal.

### 5. El Skeleton del Microservicio

El directorio `skeleton/` contiene la estructura base del proyecto que se copiará como punto de partida. Investiga:

#### 5.1 Parametrización del skeleton

El archivo `skeleton/catalog-info.yaml` también debe parametrizarse. Investiga la estructura del `catalog-info.yaml` de Backstage y responde: ¿Qué campos mínimos son obligatorios?

Campos **obligatorios** de un `catalog-info.yaml` de `kind: Component`:

| Campo | Valor en nuestro skeleton | Por qué es obligatorio |
|---|---|---|
| `apiVersion` | `backstage.io/v1alpha1` | Versión del esquema de entidad del catálogo. |
| `kind` | `Component` | Tipo de entidad. Un microservicio es un `Component`. |
| `metadata.name` | `${{ values.serviceName }}` | Identificador único dentro del namespace. Debe cumplir las reglas de nombres del catálogo (minúsculas, `-`, `_`, `.`, máx. 63 caracteres) — de ahí la importancia del `pattern` de §2.2. |
| `spec.type` | `service` | Obligatorio **para `kind: Component`**. Valores convencionales: `service`, `website`, `library`. |
| `spec.lifecycle` | `experimental` | Obligatorio para `Component`. Convención: `experimental`, `production`, `deprecated`. |
| `spec.owner` | `${{ values.owner }}` | Obligatorio para `Component`. Entidad `Group` o `User` responsable. Si apunta a una entidad inexistente, el catálogo la ingiere pero marca un error de relación no resuelta — por eso el `OwnerPicker` de §2.1 no es opcional en la práctica. |

Campos **opcionales pero recomendados** (todos presentes ya en el skeleton entregado):

- `metadata.description` — descripción visible en el catálogo.
- `metadata.annotations` — `github.com/project-slug` (integración con GitHub), `backstage.io/techdocs-ref` (TechDocs).
- `metadata.tags` — filtrado y búsqueda.
- `spec.system` — agrupa el componente dentro de un `System` del modelo del catálogo. Con la salvedad de que el `System` referenciado debe existir; si no, queda como relación colgante.
- `spec.dependsOn` / `spec.providesApis` — modelan dependencias y APIs expuestas.

---

## Objetivo: Construir tu Golden Path

Con la investigación completa, tienes todo lo necesario para construir tu Software Template. Tu template debe cumplir los siguientes requisitos:

### Contrato de la API (Parámetros)

El formulario que verá el desarrollador debe pedir **exactamente 2 campos**:

| Campo | Tipo | Descripción |
|---|---|---|
| `serviceName` | `string` | Nombre del microservicio (minúsculas, sin espacios) |
| `owner` | `string` | Propietario del componente (user o group del catálogo) |

### Acciones Orquestadas (Steps)

El template debe ejecutar **exactamente 4 pasos** en este orden:

```
Paso 1: fetch:template
        └── Descarga el skeleton de este repositorio e inyecta los parámetros

Paso 2: publish:github
        └── Crea un nuevo repositorio en tu cuenta personal de GitHub
            y hace push del código generado

Paso 3: catalog:register
        └── Registra el nuevo componente en el Software Catalog de Backstage

(Opcional) Paso 4: Output
        └── Muestra al usuario el link al repo y al componente en el catálogo
```

---

## Cómo cargar tu template en Backstage

Una vez que tengas tu `template.yaml` completo y subido a GitHub:

1. En Backstage, ve a **Settings → Catalog → Add Existing Component**
2. Introduce la URL de tu `template.yaml` en GitHub. **Primero `org.yaml`, después `template.yaml`** — ver la nota de abajo:
   ```
   https://github.com/maycolUAndes/2026-20_ARTI-4219_S3_Golden-Path/blob/main/golden-path/org.yaml
   https://github.com/maycolUAndes/2026-20_ARTI-4219_S3_Golden-Path/blob/main/golden-path/template.yaml
   ```
3. Backstage descargará el template y lo mostrará en la sección **Create** del portal.
4. Prueba tu Golden Path creando un nuevo microservicio de prueba.

> Se usa la URL **`blob`**, no la `raw`. Backstage resuelve internamente la URL de contenido a partir de la de navegación, y es la `blob` la que le permite calcular la anotación `backstage.io/source-location` de la que depende el `url: ./skeleton` del paso 1 (§3.2).

### Por qué hay que registrar `org.yaml` primero

El `backstage-values.yaml` de la Fase 1 arranca con `catalog.locations: []`, es decir, un **catálogo vacío**. El `OwnerPicker` del formulario (§2.1) se puebla consultando el catálogo: sin ninguna entidad `Group` o `User` registrada, el desplegable sale vacío y el campo `owner` —que es obligatorio— no se puede completar. El formulario queda imposible de enviar.

`golden-path/org.yaml` resuelve esto declarando las entidades mínimas: un `Group` (`plataforma`), un `User` (`guest`, el del auth provider de la Fase 1) y el `System` `plataforma-uniandes` que el skeleton referencia en `spec.system`.

### Registro declarativo (recomendado)

El backend de la Fase 1 usa SQLite **en memoria** (`connection: ':memory:'` en `backstage-values.yaml`). Todo lo registrado por la UI se pierde en cada reinicio del pod. Para que el registro sobreviva, declara las ubicaciones en el values de Helm en lugar de usar la UI:

```yaml
    catalog:
      locations:
        - type: url
          target: https://github.com/maycolUAndes/2026-20_ARTI-4219_S3_Golden-Path/blob/main/golden-path/org.yaml
        - type: url
          target: https://github.com/maycolUAndes/2026-20_ARTI-4219_S3_Golden-Path/blob/main/golden-path/template.yaml
```

Y aplica el cambio con:

```bash
helm upgrade backstage backstage/backstage \
  --namespace backstage \
  --values kubernetes/backstage-values.yaml \
  --set "backstage.extraEnvVars[0].name=GITHUB_TOKEN" \
  --set "backstage.extraEnvVars[0].value=$GITHUB_TOKEN"
```

Al arrancar, Backstage re-ingiere ambas ubicaciones automáticamente y en el orden correcto.

---

## Resumen: resolución de los TODOs del `template.yaml`

Tabla de trazabilidad entre los TODOs del esqueleto y la sección de esta investigación que los resuelve.

| TODO | Qué pide | Respuesta | Ver |
|---|---|---|---|
| 1 | `apiVersion` y `kind` | `scaffolder.backstage.io/v1beta3` / `Template` | §1.1 |
| 2 | Validaciones de `serviceName` | `maxLength: 50` + `pattern: '^[a-z0-9]+(-[a-z0-9]+)*$'` | §2.2 |
| 3 | Widget de `owner` | `ui:field: OwnerPicker` con `catalogFilter` por `Group`/`User` | §2.1 |
| 5 | URL del skeleton | `url: ./skeleton` (relativa, vía `source-location`) | §3.2 |
| 6 | Mapeo de parámetros | `values.serviceName` y `values.owner` desde `parameters.*` | §3.2 |
| 7 | `repoUrl` y `description` | `github.com?owner=maycolUAndes&repo=${{ parameters.serviceName }}` — o mejor, un `RepoUrlPicker` | §2.1 |
| 8 | Visibilidad del repo | `repoVisibility: private` para un servicio interno; `public` solo si el código es abierto | §3.1 |
| 9 | Protección de `main` | `protectDefaultBranch: true` + `requiredApprovingReviewCount: 1` (+ `requireCodeOwnerReviews`) | §3.1 |
| 10 | `repoContentsUrl` | `${{ steps['publish-github'].output.repoContentsUrl }}` — **no** `remoteUrl` | §3.3 |
| 11 | Links del output | `url` con `remoteUrl` para GitHub; `entityRef` con `register-catalog.output.entityRef` para el catálogo | §4 |

**Dos correcciones estructurales que el esqueleto no señala como TODO** y que sin embargo impiden que el template cargue o funcione:

1. `parameters`, `steps` y `output` deben anidarse bajo **`spec`**, y `spec` requiere además `type` y `owner` (§1.1).
2. La anotación `github.com/project-slug` del `skeleton/catalog-info.yaml` no debe construirse con `values.owner`, que es un entity ref del catálogo y no una cuenta de GitHub (§1.2).

Sobre el TODO 7, el `repoUrl` hardcodeado (`github.com?owner=mi-usuario&repo=…`) cumple el requisito del taller pero clava el template a una cuenta concreta. Un Golden Path reutilizable expone la elección al usuario con un `RepoUrlPicker` que restrinja los destinos permitidos:

```yaml
repoUrl:
  title: "Repositorio destino"
  type: string
  ui:field: RepoUrlPicker
  ui:options:
    allowedHosts:
      - github.com
    allowedOwners:
      - maycolUAndes
```

Y en el paso: `repoUrl: ${{ parameters.repoUrl }}`. El coste es un tercer campo en el formulario, contra los "exactamente 2" que pide el enunciado — de ahí que la entrega use el `repoUrl` construido a partir de `serviceName` y esta variante quede anotada como mejora.

---

## Configuración de esta entrega

| Parámetro | Valor |
|---|---|
| Cuenta de GitHub destino | `maycolUAndes` |
| Repositorio del taller | https://github.com/maycolUAndes/2026-20_ARTI-4219_S3_Golden-Path |
| Rama por defecto asumida | `main` |
| Entidades de bootstrap | `golden-path/org.yaml` — `Group:plataforma`, `User:guest`, `System:plataforma-uniandes` |
| Owner del template | `group:default/plataforma` |
| Visibilidad de los repos generados | `private` |
| Protección de rama | Desactivada (requiere GitHub Pro en repos privados) |

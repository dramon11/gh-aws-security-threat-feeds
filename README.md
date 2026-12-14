# Github Actions + AWS Cloudfront Security Threat Feeds

Repositorio para la administración, trazabilidad y publicación controlada de **indicadores de compromiso (IoC)** consumidos por conectores *External Threat Feed* de FortiGate.

La publicación se realiza mediante **GitHub Actions + AWS IAM OIDC + Amazon S3**. Los feeds se distribuyen a través de **Amazon CloudFront**, utilizando un origen privado protegido con **Origin Access Control (OAC)** y un mecanismo de **HTTP Basic Authentication** implementado en CloudFront Functions.

> **Alcance:** Este repositorio almacena y publica feeds de seguridad. No constituye, por sí solo, una plataforma de validación de reputación, enriquecimiento o respuesta automática ante incidentes.

## Arquitectura

```mermaid
flowchart LR
    A[Equipo de Seguridad Cibernética] -->|Push / Pull Request| B[GitHub]
    B -->|GitHub Actions| C[Rol IAM mediante OIDC]
    C -->|Comparar y publicar solo si cambia| D[(S3 privado)]
    E[FortiGate] -->|HTTPS + HTTP Basic| F[CloudFront + Function]
    F -->|OAC| D
```

### Componentes

| Componente | Función |
| --- | --- |
| GitHub | Repositorio y control de versiones de los feeds |
| GitHub Actions | Validación inicial, comparación y publicación |
| AWS IAM OIDC | Autenticación federada sin claves AWS estáticas en GitHub |
| Amazon S3 | Almacenamiento de los objetos publicados en la raíz del bucket |
| Amazon CloudFront | Publicación de las URLs HTTPS para FortiGate |
| CloudFront Functions | Validación de HTTP Basic Authentication antes de entregar el feed |
| FortiGate | Descarga periódica e incorporación de los IoC a los conectores correspondientes |

## Estructura del repositorio

```text
gh-aws-security-threat-feeds/
├── Domains/
│   └── <identificador-de-feed-sin-extension>
├── Hash/
│   └── <identificador-de-feed-sin-extension>
├── IPs/
│   └── <identificador-de-feed-sin-extension>
├── .github/
│   └── workflows/
│       ├── diagnostico-oidc.yml
│       └── publicar-threat-feeds.yml
└── README.md
```

Los archivos **no llevan extensión**. Cada uno contiene texto plano en el formato esperado por su respectivo conector FortiGate. Los nombres se conservan exactamente al publicarlos. El hecho de utilizar nombres no descriptivos **no reemplaza los controles de autenticación ni de autorización**.

### Destino de publicación

Las carpetas de GitHub sirven únicamente para organizar el contenido. Los archivos se publican **directamente en la raíz del bucket S3**, sin las carpetas `Domains/`, `Hash/` o `IPs/`.

```text
GitHub                                S3
Domains/<archivo-domains>         ->   s3://<bucket>/<archivo-domains>
Hash/<archivo-hash>               ->   s3://<bucket>/<archivo-hash>
IPs/<archivo-ips>                 ->   s3://<bucket>/<archivo-ips>
```

> Los nombres de archivo deben ser únicos entre las tres categorías para evitar colisiones de objetos en S3.

## Flujo de actualización

1. Un integrante autorizado modifica un feed y registra el cambio en GitHub.
2. Un `push` a `main` que afecte `Domains/`, `Hash/` o `IPs/` activa el workflow. También puede iniciarse manualmente con `workflow_dispatch`.
3. GitHub Actions asume un rol IAM de publicación mediante OIDC.
4. El workflow localiza los archivos de feed, verifica que no estén vacíos y comprueba que no existan nombres duplicados.
5. Para cada archivo, consulta el objeto correspondiente en S3:
   - **No existe:** lo publica como objeto nuevo.
   - **Existe y el contenido es diferente:** publica la nueva versión.
   - **Existe y el contenido es idéntico:** omite la carga.
6. CloudFront sirve los objetos autorizados desde S3. FortiGate obtiene las actualizaciones en su siguiente ciclo de consulta.

### Preservación de `Last Modified`

La comparación del contenido utiliza `GetObject` y una comparación binaria (`cmp`). **Solo se ejecuta `PutObject` cuando es necesario**. Así, una actualización del feed de IPs no modifica artificialmente la fecha `Last Modified` de los feeds de Domains o Hash si su contenido no ha cambiado.

La ejecución manual revisa los archivos existentes igualmente y omite los que sean idénticos. Un cambio en GitHub que no altere el contenido binario tampoco genera una reescritura del objeto correspondiente.

**Limitaciones actuales:**

- No elimina automáticamente de S3 los archivos que se borren del repositorio. Las bajas requieren un procedimiento autorizado.
- La comprobación de contenido no sustituye la revisión de los indicadores ni valida por sí sola el formato de IP, dominio o hash.
- El workflow debe contar con un mecanismo de control de cambios y revisión para evitar publicar indicadores incorrectos.
- Si se administran varios feeds o ejecuciones concurrentes, debe verificarse el orden de publicación y la vigencia de la rama `main`.

## Requisitos de configuración

### GitHub Actions

El workflow requiere permisos mínimos para solicitar tokens OIDC:

```yaml
permissions:
  id-token: write
  contents: read
```

Se recomienda proteger la rama `main` mediante revisiones de Pull Requests y restringir quién puede modificar los archivos de feed y el workflow.

En **Settings → Secrets and variables → Actions → Variables**, configurar estas variables del repositorio antes de ejecutar el workflow de publicación:

| Variable | Valor |
| --- | --- |
| `AWS_ROLE_TO_ASSUME` | ARN del rol IAM de publicación, por ejemplo `arn:aws:iam::<id-de-cuenta>:role/<nombre-del-rol>` |
| `AWS_ACCOUNT_ID` | ID de la cuenta AWS autorizada |
| `AWS_REGION` | Región AWS del bucket, por ejemplo `us-east-1` |
| `S3_BUCKET` | Nombre del bucket S3 de destino |

El workflow falla explícitamente si falta alguna variable. Estos valores dependen del entorno y no deben incorporarse directamente al repositorio.

### AWS IAM

El rol usado por GitHub Actions debe confiar **exclusivamente** en el proveedor OIDC de GitHub con audiencia `sts.amazonaws.com` y una condición `sub` que corresponda exactamente a la organización, repositorio y rama autorizados.

Los permisos del rol deben limitarse al bucket de feeds; para la comparación y publicación se requieren, según el flujo implementado, `s3:GetObject`, `s3:PutObject` y `s3:ListBucket` para detectar objetos inexistentes. No se necesita `s3:DeleteObject` para el workflow descrito.

> No almacenar Access Keys, Secret Access Keys ni contraseñas de FortiGate en el repositorio.

### S3 y CloudFront

- Bucket S3 con **Block Public Access** habilitado.
- Acceso al origen S3 únicamente a través de CloudFront **OAC** y una política de bucket restringida.
- Versionado de objetos S3 recomendado para recuperación y auditoría.
- CloudFront con acceso HTTPS y autenticación HTTP Basic validada antes de servir los objetos.
- Las rutas permitidas por CloudFront Functions deben coincidir con los nombres sin extensión publicados en S3.
- Si se utiliza política de caché, verificar el tiempo de propagación de las actualizaciones; para feeds pequeños puede utilizarse `CachingDisabled`.

## Operación

### Publicar un cambio

1. Modificar únicamente el feed requerido en `Domains/`, `Hash/` o `IPs/`.
2. Crear un Pull Request y obtener la revisión correspondiente, según el procedimiento interno.
3. Integrar los cambios en `main`.
4. Verificar la ejecución en **GitHub → Actions → Publicar Threat Feeds en S3**.
5. Confirmar que los registros indiquen `ACTUALIZADO` solo para los objetos con contenido distinto y `SIN CAMBIOS` para los demás.
6. Verificar en S3 los objetos publicados y en FortiGate la sincronización del conector correspondiente.

### Ejecutar una sincronización manual

En **Actions → Publicar Threat Feeds en S3 → Run workflow**, ejecutar el workflow sobre `main`. La comparación de contenido evita reescrituras innecesarias.

### Verificar un feed por HTTPS

La URL dependerá del dominio de CloudFront y del nombre exacto del objeto:

```text
https://<dominio-cloudfront>/<identificador-de-feed-sin-extension>
```

Prueba de descarga con credenciales introducidas de forma interactiva:

```bash
curl --fail --silent --show-error --basic \
  --user '<usuario-del-feed>' \
  'https://<dominio-cloudfront>/<identificador-de-feed-sin-extension>'
```

No colocar contraseñas en scripts, comandos compartidos, registros o documentación.

## Trazabilidad y auditoría

Cada publicación puede relacionarse con el commit de GitHub y con los registros del workflow. Se recomienda complementar esta trazabilidad con:

- **S3 Versioning** para conservar versiones anteriores de los objetos modificados.
- **CloudTrail Data Events** para registrar las operaciones sobre objetos de S3 (configuración y costos sujetos al entorno AWS).
- Revisión de accesos y cambios a políticas IAM, bucket S3, distribución CloudFront y CloudFront Functions.
- Monitoreo de sincronización y errores de los conectores FortiGate.
- Procedimiento documentado de reversión y retiro de indicadores.

La fecha `Last Modified` de S3 refleja cuándo fue escrito un objeto, **no equivale por sí sola a una evidencia completa de aprobación ni de integridad del cambio**.

## Seguridad

Los feeds pueden revelar decisiones de bloqueo e indicadores investigados por una organización. Antes de hacer público el repositorio, revisar su contenido y su historial, y publicar únicamente indicadores autorizados. Aplicar el principio de mínimo privilegio y revisar las modificaciones antes de publicarlas. HTTP Basic debe utilizarse exclusivamente sobre HTTPS.

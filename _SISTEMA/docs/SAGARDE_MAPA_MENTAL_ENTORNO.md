# 1. Título y metadatos

## Auditoría documental y mapa mental del entorno SAGARDE

> **LECTURA OBLIGATORIA AL EMPEZAR SESIÓN.** Este documento dice dónde vive
> cada cosa del entorno: obras y sus bases de datos, skills, scripts,
> aplicaciones, adaptadores, catálogo de tajos, generador de revisiones,
> portal y BAT de publicación. Antes de buscar un fichero a ciegas o de
> preguntar dónde está algo, mirarlo aquí.
>
> **Y se actualiza cuando cambia el entorno, no cuando alguien se acuerda.**
> Si una sesión añade una obra, una skill, un script o un tipo de fichero
> nuevo, esa misma sesión lo refleja aquí.

**Última actualización: 28/08/2026** — El PDF ejecutivo vigente de cada obra
se publica con su nombre canónico y se sobrescribe en cada actualización; las
revisiones PDF históricas permanecen solo en OneDrive. Los tres orígenes de
revisión (tinta, PDF digital y HTML digital) convergen en un motor común con
validación, aplicación pura en memoria, salvaguarda de doble cálculo y
trazabilidad JSONL. Ver §4, §5.2, §5.4 y §7.

**Actualización 05/11/2026 (tarde):** pestaña **«Calendario»** en `personal_sagarde.html` (qué obras tienen registro cada día, con desplegable de obras y quién estuvo; el cálculo es `calendarioMes` en `personal_calculo.js`; se abre con `#calendario`). Spec: `_SISTEMA/docs/superpowers/specs/2026-11-05-personal-calendario-por-obras-design.md`. Pruebas nuevas: `tests/test_calendario_obras.py` (+ `verificar_personal_calendario.js` y `verificar_calendario_obras.py`). **Tablet** (`generador_personal.html`): dos pestañas de la misma tablet ya no se pisan las jornadas, los nombres nuevos ni los horarios (`cargarDelAparato` / `releerSiOtraPestanaGuardo`, escenas T230–T244), y cada fichero `CONTROL HORARIO` lleva ahora `dispositivo` (nombre del aparato, campo en «Enviar al PC»), que el PC copia a `personal_jornadas.jsonl`. **PC:** el aviso de reemplazo y de anulación enseña ahora la hora de lo guardado y la del fichero y dice si éste es «MÁS ANTIGUO» (`personal_obra.comparar_registro`; solo informa, sigue frenando; `tests/test_personal_aviso_hora_reemplazo.py`).

**Actualización 06/11/2026:** el calendario de `personal_sagarde.html` y la app `generador_personal.html` quedan **interconectados**: al pinchar un día, cada obra tiene «Editar» (si ese día ya tiene registro) o «Generar» (si no), y el botón abre la app en esa obra, zona y día (`generador_personal.html#obra=…&fecha=…&amb=…`); la app tiene su enlace al calendario (`personal_sagarde.html#calendario&dia=AAAA-MM-DD`). El detalle del día sale al lado del calendario. **El calendario propio de la app solo sale con «Varios días»** (decisión de Bixente, «Solo Varios días»): sin él, el día se elige con el campo de la fecha o desde el calendario de Sagarde, y el enlace corto «📅 Calendario ›» va en la fila de la fecha. Pruebas: escenas 11–16 de `tests/verificar_calendario_obras.py` y T246–T257 de `tests/verificar_generador_personal.py`. **`.bat`:** paso nuevo 2b/6 (`_SISTEMA/MOTOR/scripts/auditor_sagarde.py` con la opción «--solo-pendientes») que vuelve a mirar lo que queda sin aplicar en REVISIONES, para que el aviso del portal no se quede atrasado (`_SISTEMA/MOTOR/tests/test_refrescar_pendientes.py`). Ver skill `sagarde-personal`.

**Actualización 05/11/2026:** nuevas piezas `cambios_revision.py`, `viviendas_tajos.py`, `viviendas_calculo.js` y `panel_viviendas.py` (pestañas «Cambios» y «Viviendas», consulta rápida y controles en el informe de obra); el log de revisiones guarda ahora `transiciones`; los totales de materiales ya no se dividen por marca. Memoria: `_SISTEMA/docs/2026-11-05-memoria-estudio-cambios-viviendas-materiales.md`.

**Corrección 04/11/2026** (comprobada contra el repositorio): el catálogo de tajos sí está en git; el portal móvil se regenera en cada pasada (solo le falta un enlace de navegación); los accesos de aplicaciones son seis, no siete; y de los cuatro BAT solo dos están versionados. Las dos tablas automáticas no se han tocado.

**Actualización 04/11/2026 (noche):** el generador de revisiones se ha auditado entero y su PR está fusionada en `main`: 14 fallos corregidos (informe `_SISTEMA/docs/auditorias_nube_2026-11-04/H_generador_revisiones.md`), 87 pruebas nuevas en navegador real y 65 mutaciones detectadas. Decisiones de Bixente 8 y 9 en `_SISTEMA/docs/auditorias_nube_2026-11-04/G_decisiones_bixente.md`; memoria con los hechos de campo, las claves del almacenamiento del aparato y cómo ejecutar las pruebas con navegador en la nube en `_SISTEMA/docs/2026-11-04-memoria-generador-revisiones-y-campo.md`. El recuento de pruebas del mapa («114») estaba desfasado: hay **2.067 definidas** (1.950 + 117). Las dos tablas automáticas siguen sin tocarse.

## Estado de hoy

Las dos tablas que siguen las reescribe
`_SISTEMA/MOTOR/scripts/actualizar_mapa_mental.py` en cada
`Actualizar_Sagarde.bat`. **Todo lo demás de este documento está escrito a
mano y ningún script lo toca**: un generador que rehiciera la prosa borraría
el criterio de quien la escribió.

<!-- AUTO:estado -->
*Lo reescribe `_SISTEMA/MOTOR/scripts/actualizar_mapa_mental.py` en cada `Actualizar_Sagarde.bat`. La fecha es la de la última vez que alguna cifra cambió: 28/12/2026 15:20. No editar a mano.*

**12** carpetas de obra abiertas · **6** en el registro único · **6** con panel · **5** con ficha. En todo el árbol, **407** `.py` y **9** `.bat`.

| Obra | Ubic. | Tajos | Celdas | X | M | / | P | ? | N | % |
|---|---|---|---|---|---|---|---|---|---|---|
| 2025 GERNIKA 32V | 32 | 38 | 1216 | 1144 | 40 | 5 | 19 | – | 8 | 96.8 |
| 2026 BARAKALDO 104V OBRAS ESPECIALES | 120 | 68 | 4140 | 213 | 45 | 48 | 3622 | – | 212 | 6.1 |
| 2026 BOLUETA ACR | 106 | 73 | 3837 | 3048 | 336 | 26 | 234 | – | 193 | 88.1 |
| 2026 MUNGIA ACR NEINOR | 62 | 38 | 2356 | 2083 | 66 | 21 | 186 | – | – | 90.3 |
| 2026 OLABEAGA BILBAO | 49 | 72 | 1519 | 435 | 78 | 17 | 907 | – | 82 | 30.0 |

`X` terminado · `M` mas del 50 % · `/` iniciado · `P` pendiente confirmado · `?` sin mirar · `N` no aplica.
<!-- /AUTO:estado -->

### Salud del propio documento

El mapa envejece por las rutas: el 08/08/2026 el motor bajó a
`_SISTEMA/MOTOR/` y el documento siguió diciendo `_MOTOR_SAGARDE/` **23 veces**
hasta el 12/08, mandando a ciegas a quien lo leía al empezar sesión. Desde
entonces cada publicación comprueba una por una las rutas que este documento
declara y publica aquí las que no llevan a ninguna parte.

<!-- AUTO:rutas_muertas -->
> ⚠️ **2 rutas declaradas en este documento no existen en disco** (detectado el 28/12/2026 15:20). Hasta que se corrijan, este mapa manda a ciegas a quien lo lea:

> - `D:/Nueva carpeta/OneDrive/COPIA SEGURIDAD SAGARDE`
> - `D:/bench_ias/_MA3/iconos`
<!-- /AUTO:rutas_muertas -->

| Campo | Valor |
|---|---|
| Fecha de análisis | 29/07/2026 (auditoría original) · revisado 12/08/2026 |
| Raíz analizada | `D:\Nueva carpeta\OneDrive\COPIA SEGURIDAD SAGARDE` |
| Alcance | Árbol local completo actualizado: 2.199 directorios y 27.139 archivos fuera de `.git`; también se inspeccionaron configuración y hooks de `.git` sin alterar el repositorio. |
| Carpetas raíz examinadas | **11** fuera de `.git` (12/08/2026): `.agents`, `.claude`, `.gemini`, `.superpowers`, `APLICACIONES`, `MANTENIMIENTOS`, `POST-VENTAS`, `SAGARDE (OLD)`, `SAGARDE OBRAS ABIERTAS`, `VARIOS`, `_SISTEMA`. *(La auditoría del 29/07 examinó 14: `docs`, `scratch` y `_MOTOR_SAGARDE` bajaron a `_SISTEMA/` con la norma del 08/08, y `PARA SOBREESCRIBIR` se borró por vacía.)* |
| Limitaciones | No se ejecutaron generadores de obra/informe, BAT de publicación ni lectores que escriben datos. Sí se ejecutaron el sincronizador multi-IA y el validador estructural de skills. `git` no está disponible, por lo que no se pudo obtener `git status`. No existe manifiesto general de dependencias. Los binarios se inventariaron y contrastaron con el código que los consume; no se atribuye contenido no demostrable. |
| Criterio de validación | Prioridad: código ejecutable y datos actuales → configuración → salida generada coherente → documentación. Un plan, handoff o comentario aislado no confirma comportamiento actual. |

> **Abreviatura de rutas:** en las tablas, `_SISTEMA...` equivale exactamente a `SAGARDE OBRAS ABIERTAS/_SISTEMA INFORME SAGARDE IA`; no representa una carpeta diferente.

> **Zona personal (10/08/2026):** al publicar este documento en el repositorio
> —que es público— se sustituyeron 11 rutas de `VARIOS/APPS SAGARDE/…` por
> `[zona personal, excluida del repositorio]`. Los datos de esa zona (vida
> laboral, convenio, nóminas) nunca han estado en git: los excluye el
> `.gitignore`. Lo que se retira aquí son los nombres de esos ficheros, no su
> contenido. En disco siguen donde estaban y el mapa sigue diciendo que la
> zona existe y que es sensible.

### Leyenda de certeza

- **CONFIRMADO POR CÓDIGO**: implementación ejecutable y, cuando procede, salida actual encontrada.
- **CONFIRMADO POR CONFIGURACIÓN**: clave o comando presente en configuración.
- **CONFIRMADO POR DOCUMENTACIÓN**: descrito, pero no necesariamente implementado.
- **INFERIDO CON EVIDENCIA**: relación consistente, no expresada como llamada directa.
- **SIN USO CONFIRMADO**: archivo existente sin importación, llamada ni registro vigente.
- **APARENTEMENTE OBSOLETO**: contradice la implementación actual o está identificado como antiguo.
- **PENDIENTE DE VERIFICAR / SIN EVIDENCIA SUFICIENTE**: el árbol no permite resolverlo.

# 2. Resumen ejecutivo

SAGARDE es actualmente un repositorio local, monousuario y basado en archivos para centralizar obras eléctricas y de telecomunicaciones, revisiones de campo, postventa, mantenimientos y herramientas auxiliares. No es una aplicación cliente-servidor ni contiene una base de datos convencional: el núcleo es Python, las entradas principales son DOCX/PDF/HTML/JSON/XLSX y las salidas son JSON, HTML y PDF. La interfaz se sirve como archivos estáticos, directamente o mediante `python -m http.server`. Evidencia: `CLAUDE.md`, `_SISTEMA/MOTOR/CLAUDE.md`, `.claude/launch.json`, `Actualizar_Sagarde.bat`.

Las capas confirmadas son:

1. **Fuentes documentales**: las carpetas de obras abiertas (cuenta viva en «Estado de hoy»), 128 obras cerradas publicadas, 31 contratos de postventa y 4 contratos de mantenimiento en sus resúmenes actuales.
2. **Normalización**: siete adaptadores de obra y lectores genéricos PDF/HTML/XLSX. Solo cinco adaptadores de obra están registrados; dos apuntan a obras ya cerradas y sus rutas bajo obras abiertas no existen. Desde el 26/08/2026 hay además tres adaptadores de revisión —tinta, PDF digital y HTML digital— que producen el mismo contrato `REVISION_NORMALIZADA`; el HTML sirve para cualquier obra y es la vía digital preferente cuando existe el gemelo del PDF.
3. **Estado persistente**: un `ficha_obra.json` por obra registrada —la base de datos de cada obra—, sidecars, memorias, prioridades, dudas, confirmaciones y resúmenes. Tras cada aplicación real que supera la salvaguarda se intenta añadir además una entrada no bloqueante a `revisiones_aplicadas.jsonl`. Gorliz está registrado pero sin revisión ni base. Olabeaga (alta 24/09/2026: 30 viviendas con garajes y trasteros) entró primero por adaptador y desde el 27/09/2026 es **alta nativa**: tiene `ficha_obra.json` (3 portales, 35 ubicaciones con zonas especiales) y `ficha_garajes.json` (20 zonas), y ya lleva revisiones reales aplicadas (04/10 y 05/10/2026). Su información de proyecto está en `2026 OLABEAGA BILBAO/INFORME_TECNICO_OBRA_OLABEAGA.md` (REBT + ICT, ampliado el 05/10/2026 con el Anexo III de Telecomunicaciones) y los planos y anexos en `DOCUMENTACION INICIAL/`. **Barakaldo** (`2026 BARAKALDO 104V OBRAS ESPECIALES`, alta 05/10/2026: Bloque 1 de la UE-12 Rontegui, 104 VPO en 2 portales y garaje de 3 sótanos) entró en **modo adaptador, sin `ficha_obra.json`**, porque solo existe el proyecto de ejecución y no hay hoja del generador ni estado de obra; su mapa de proyecto es `2026 BARAKALDO 104V OBRAS ESPECIALES/INFORME_TECNICO_OBRA_BARAKALDO.md` (v2 del 06/10/2026, sobre toda la documentación inicial: memoria, anexos, planos rev01, presupuesto BC3 y fichas de vivienda; 78 viviendas tasadas en el Portal 1 y 26 de alquiler en el Portal 2, 3 sótanos con plazas 1–125 numeradas) y lleva propuesta de estructura para la alta nativa cuando llegue la hoja. **Actualización 02/11/2026:** Barakaldo ya es alta nativa (08/10/2026, `ficha_obra.json`) y tiene además `ficha_garajes.json` (alta del garaje el 02/11/2026) y `personal_obra.json`/`personal_jornadas.jsonl` (primer control horario), más su hoja de materiales en `REVISIONES/hoja de entrega de materiales BARAKALDO.xlsx`.

   **Las cifras de cada base están en «Estado de hoy»**, al principio de este
   documento, con su desglose de estados. Aquí había una segunda copia de esa
   tabla escrita a mano; se retiró el 12/08/2026 porque dos tablas con los
   mismos datos acaban divergiendo, y la de aquí ya había llegado a decir tres
   fichas cuando eran cinco.

   Cada base es una **rejilla densa** `ubicaciones × tajos`, y cada celda guarda `{v: estado, f: fecha, r: revisión}`. Los estados son `X` terminado, `M` mínimo 50 %, `/` empezado, `P` pendiente confirmado, `?` nadie lo ha mirado, `N` no aplica.
4. **Cálculo y decisión**: `motor_informes.py`, `priorizador_trabajos.py`, un catálogo de 39 tajos comunes (+18 propios de Orueta) y reglas específicas de obra. **La base es el estado; el catálogo es la regla.** La base dice qué existe y cómo está; el catálogo dice en qué orden va cada tajo y qué exige qué.

   **La cadena de obra está declarada** (12/08/2026): 47 dependencias, y solo
   4 tajos sin ninguna, los cuatro a propósito —`Tabicado` porque es el
   primero de la obra; `Techos de zonas comunes` y `Fachada terminada` porque
   llegan cuando el plan de la constructora los programa; y `Cuarto técnico`
   porque son los recintos de instalaciones (RITI, RITS, RITU, centralización
   de contadores) y *"cuando proceda se realizan y punto"*. La secuencia
   completa está dibujada en `reglas/CRITERIOS_PRIORIZACION_TRABAJOS.md`.

   La evidencia de esa cadena es `2026 MUNGIA ACR NEINOR/COCOPLAN/`: los
   planes **Last Planner System** de la constructora, con 71 actividades
   fechadas y su gremio, más planes semanales, restricciones e indicadores.
   Cocoplan cubre la obra entera y todos los gremios; nosotros solo modelamos
   lo que nos condiciona la entrada, y agrupa varios tajos eléctricos en uno
   solo, así que sus nombres **no mapean uno a uno** con los nuestros.

   **Al añadir un tajo al catálogo hay que preguntar qué debe estar terminado
   antes.** Un tajo sin dependencia sale siempre viable, que es tan falso como
   salir siempre bloqueado.
5. **Presentación**: un panel por obra registrada (cuenta viva en «Estado de hoy»), índices, portal de escritorio, un portal móvil (`_SISTEMA/PORTAL SAGARDE.html`: se regenera en cada pasada, pero ningún índice lo enlaza), generador de revisiones y seis accesos de aplicaciones (3 de obras abiertas y 3 herramientas de `VARIOS`).
6. **Orquestación/publicación**: `generar_todos.py`, `sagarde_portal.py`, scripts especializados y cuatro BAT (en git solo están `Actualizar_Sagarde.bat` y `Abrir_Panel_Local.bat`; los demás no se versionan y no se pueden comprobar desde la nube). `Actualizar_Sagarde.bat` termina en `git add -A`, commit y `push origin main`.
7. **Gobierno**: dos `CLAUDE.md`, cuatro definiciones locales tipo skill/agente, planes, especificaciones, handoffs, memoria vigente y 2.067 pruebas definidas (`def test_`: 1.950 en las del motor de obras y 117 en `_SISTEMA/MOTOR/tests`, medido el 04/11/2026).

Flujo confirmado: los historiales DOCX/PDF/HTML/JSON de los adaptadores de obra y las revisiones individuales de tinta/PDF digital/HTML digital se traducen a `REVISION_NORMALIZADA`; `validar_revision.py` decide reglas comunes y `aplicar_revision.py` calcula una copia de la ficha en memoria. Antes de persistir, el llamador compara ese resultado con el camino histórico: solo con paridad guarda la ficha y añade trazabilidad. La ficha vuelve a producir el snapshot validado; el motor calcula KPI y bloqueos; **el priorizador lee la base de la obra** y produce trabajos, previsión y preguntas; se escriben memoria, panel e informe ejecutivo; después se agregan índices, el registro del generador y el portal.

## Ciclo completo del dato (26/08/2026)

```
reglas/CATALOGO_TAJOS.json ──┐
                             ├→ generar_todos.py → obras_revisiones.js
<obra>/…/ficha_obra.json ────┘                            ↓
        ↑                                    generador_revisiones.html
        │                                      ┌──────────┴──────────┐
        │                                      ↓                     ↓
        │                               PDF digital              HTML digital
        │                                      │ fallback            │ preferente
        │                         ┌────────────┴────────────┐        │
        │                         ↓                         ↓        │
        │                 boli → escaneo             adaptador PDF  adaptador HTML
        │                         ↓                         │        │
        │                  adaptador tinta                  └───┬────┘
        │                         └─────────────────────────────┘
        │                                      ↓
        │                         REVISION_NORMALIZADA
        │                                      ↓
        └──── ficha_obra.json ← guardar tras salvaguarda ← validar ← aplicar en memoria
                    ├→ revisiones_aplicadas.jsonl
                    └→ priorizador_trabajos.py → prioridades_trabajos.json → panel
```

Dos hechos que conviene tener presentes al tocar cualquier eslabón:

- **El generador consume la salida del priorizador, no el catálogo directamente.** `crear_registro_revision(obra, prioridades)` construye la lista de tajos de la hoja desde `detalle_items`. Cambiar el priorizador cambia la hoja impresa.
- **`reglas/CATALOGO_TAJOS.json` sí está en git** (versionado desde el commit `78c0b3a`, 15/10/2026; comprobado el 04/11/2026 con `git ls-files`). Pero la línea 2 del `.gitignore` (`*`) lo sigue cubriendo y no tiene excepción propia: git lo rastrea de hecho, no por una regla. Mientras siga rastreado se puede restaurar con git; si se borrara y se recreara, volvería a quedar fuera sin aviso (haría falta una excepción `!` en el `.gitignore`). El texto anterior de este mapa (11/08/2026) decía que no estaba en git y que su única copia era el historial de OneDrive: ya no es cierto. Aun así, conviene no mutarlo para una prueba sin una copia aparte.

Lo más consolidado es el camino de cinco obras registradas, el contrato común de estados y las salidas JSON/HTML. Las dudas principales son: 16 carpetas abiertas sin automatización; dos adaptadores huérfanos; Gorliz sin revisión ni base; documentación antigua; una skill de alta desactualizada; portal móvil sin enlace desde la navegación; índice de mantenimiento con dos generadores; dependencias sin manifiesto; y cientos de backups sin política ejecutable de vigencia.

Añadido el 15/08/2026: tajo común `fotovoltaica` (sin dependencia, igual
que Cuarto técnico) y un cierre de expediente por obra
(`cierre_expediente.json`: ensayos, OCA, CIE/Boletín, Libro del Edificio),
deliberadamente fuera de la rejilla ubicaciones×tajos y de la hoja de
revisión semanal. Ver
`_SISTEMA/docs/superpowers/specs/2026-08-15-tesis-prioridades-instalacion-electrica-design.md`.

Pendientes concretos al cierre del 13/08/2026:

- **Orueta está cerrada** (13/08/2026). Se archivó con `cerrar_obra.py`:
  su carpeta está en `SAGARDE (OLD)/OBRAS CERRADAS`, con su adaptador y la
  prueba del adaptador dentro de su `_SISTEMA`, y un `cierre.json` que guarda
  cómo terminó (99.7 %, 102 ubicaciones, 4080 celdas, `X=2314 P=8 N=1758`).
  Sus 18 tajos propios **siguen en el catálogo**: no se tocan. Su duplicado
  `placas_tapas` / `placas_tps_cuadro` era el mismo tajo escrito de dos formas
  y se quedó así.
- **Cerrarla dejó 4 pruebas sin ejecutarse**: 3 de
  `test_tajos_propios_de_obra.py` y una de paginación. Se saltan con motivo
  visible, pero los tajos propios de obra se quedan sin ninguna obra que los
  ejercite. OBRA PRUEBA ya no puede ser ese apoyo: **se dio de baja el 04/11/2026** (entrada del registro, `adaptador_prueba.py` y carpeta; su copia está en el historial de git). Habría que apoyarlos en un fixture.
- Sigue abierto de antes: 16 carpetas de obra sin automatización, dos
  adaptadores huérfanos, Gorliz sin revisión ni base, una skill de alta
  desactualizada, el portal móvil, el índice de mantenimiento con dos
  generadores, y las dependencias sin manifiesto.

# 3. Mapa mental principal

```mermaid
mindmap
  root((SAGARDE))
    Obras
      carpetas abiertas
      obras registradas
      fichas vivas
      paneles
      128 cerradas publicadas
    Ingesta
      DOCX por adaptador
      PDF y sidecar
      HTML con data-k y data-st
      JSON estructurado
      XLSX de ficha y materiales
      REVISION_NORMALIZADA común
    Núcleo Python
      registro_obras
      adaptadores
      ficha_obra
      validar_revision
      aplicar_revision
      trazabilidad_revisiones
      motor_informes
      priorizador_trabajos
      generar_todos
    Estado
      ficha_obra.json
      memoria_obra.json
      prioridades_trabajos.json
      dudas_pendientes.json
      confirmaciones
      resúmenes
      localStorage
    Interfaz
      portal de escritorio
      portal móvil (sin enlace)
      índice de obras
      panel de obra
        Panel
        Trabajos
        Materiales
        Personal
        Prioridades
        Riesgos
        Normativa
        Documentos
        Actualizar
      generador de revisiones
      postventa
      mantenimiento
      aplicaciones auxiliares
    Informes
      panel HTML
      informe ejecutivo PDF
      PDF móvil opcional
      vistas Word de postventa
      informes de tierras y baterías
    Automatización
      Actualizar_Sagarde.bat
      Actualizar_Obras.bat
      Actualizar_Postventas.bat
      _SISTEMA/Servidor_Local.bat
      GitHub Pages
    Gobierno
      CLAUDE
      4 skills o agentes locales
      4 planes
      1 handoff
      3 especificaciones
      2067 pruebas definidas
    Histórico y dudas
      SAGARDE OLD
      backups
      scratch
      PARA SOBREESCRIBIR
      adaptadores Egurrola y Zorrozaure
```

```mermaid
flowchart TD
  A[Revisión individual<br/>tinta PDF digital HTML digital] --> B[Adaptador por origen]
  A0[Historial de obra<br/>DOCX PDF HTML JSON] --> B0[Adaptador de obra]
  B --> C[REVISION_NORMALIZADA]
  B0 --> C0[Historial consolidado]
  C0 --> D{¿Existe ficha_obra.json?}
  D -->|sí| C
  C --> V[validar_revision.py]
  V --> E[aplicar_revision.py<br/>copia en memoria]
  E --> SAFE{¿Coincide el doble cálculo?}
  SAFE -->|sí| W[Guardar ficha + trazabilidad JSONL]
  SAFE -->|no| X[Bloquear escritura de ficha]
  W --> F[Snapshot validado desde ficha]
  D -->|no| F0[Usar historial del adaptador]
  F --> G[Motor de informes]
  F0 --> G
  F --> H[Priorizador]
  F0 --> H
  G --> I[KPI bloqueos series]
  H --> J[Prioridades dudas inventario]
  I --> K[Panel HTML e informe PDF]
  J --> K
  K --> L[Índice y resumen de obras]
  F --> M[Registro obras_revisiones.js]
  F0 --> M
  L --> N[Portal de escritorio]
  P[Postventa] --> N
  Q[Mantenimientos] --> N
  R[Archivo y aplicaciones] --> N
  N -->|BAT autorizado| PUB[Git add commit push]
  PUB --> T[GitHub Pages]
```

# 4. Arquitectura por capas

| ID | Capa | Subcapa | Componente | Tipo | Ruta | Función | Entrada | Salida | Depende de | Utilizado por | Estado | Evidencia |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| A01 | Gobierno | Instrucciones | Instrucciones raíz | configuración | `CLAUDE.md` | Reglas globales, estados y continuidad | Sesión | Criterios | Árbol | Agentes | Operativo documental | `CLAUDE.md:1`, `:73-85`, `:195` |
| A02 | Gobierno | Motor | Instrucciones motor | configuración | `_SISTEMA/MOTOR/CLAUDE.md` | Pipeline, comandos, rutas y skills | Tarea | Protocolo | Código | Agentes | Operativo documental | `_SISTEMA/MOTOR/CLAUDE.md:8-41` |
| A03 | Entrada | Obras | Documentación de obra | almacenamiento | `SAGARDE OBRAS ABIERTAS/*` | Revisión, ficha, materiales y planos | Archivos | Datos brutos | OneDrive | Adaptadores | carpetas y automatizadas: ver «Estado de hoy» | `registro_obras.py:10-72`, `resumen_obras.json` |
| A04 | Entrada | Postventa | Contratos/incidencias | almacenamiento | `POST-VENTAS/INCIDENCIAS*` | PDF, Word, fotos e histórico | Documentos | Índice/resumen | python-docx | `postventas_index.py` | Operativo | `postventas_index.py:90-126` |
| A05 | Entrada | Mantenimiento | Contratos | almacenamiento | `MANTENIMIENTOS/MANTENIMIENTO *` | Archivo por contrato | Documentos | Índice/mapas/resumen | filesystem | Dos generadores | Con duplicidad | `mantenimientos_index.py:82-143`; `sagarde_portal.py:147-183` |
| A06 | Normalización | Registro | `OBRAS` | configuración | `registro_obras.py` | Registro único de 5 obras | Nombre/alias | Config resuelta | — | Generadores | Operativo | `registro_obras.py:2-5`, `:10-72` |
| A07 | Normalización | Adaptadores de obra | 7 adaptadores de obra | módulo | `_SISTEMA.../adaptadores/*.py` | Traducción a historial común | DOCX/PDF/HTML/JSON | Historial | lectores | Orquestador | 5 activos; 2 sin uso (Egurrola y Zorrozaure) | `generar_todos.py:1097-1103`; `registro_obras.py:10-72` |
| A08 | Normalización | Lectores | Lectores genéricos | módulo | `lectores.py`, `lector_hoja_tajos_pdf.py`, `lector_hoja_tajos_html.py` | Leer XLSX/PDF/HTML | Archivos | Registros/pares | openpyxl/pdfplumber | Adaptadores de obra y revisión | Operativo | funciones `leer_*`, `parsear_*`; `adaptar_revision_html.py:295-296` |
| A09 | Persistencia | Ficha viva | `ficha_obra.py` | módulo | `_SISTEMA.../ficha_obra.py` | Estructura/estados acumulativos | Snapshot/sidecar | ficha y snapshot | catálogo | orquestador | Operativo en 3 obras | `ficha_obra.py:33-44`, `:368-416` |
| A10 | Persistencia | Corrección | Sidecar PDF | almacenamiento | `*.pdf.correcciones.json` | Fijar marcas, incluido blanco | Clave/estado | Corrección | lector PDF | adaptador/ficha | Operativo | `lector_hoja_tajos_pdf.py:46-66` |
| A11 | Cálculo | KPI | Motor común | módulo | `motor_informes.py` | KPI, cobertura, bloqueos, series | Historial | Métricas | esquema común | Panel/informe | Operativo | `motor_informes.py:37-220` |
| A12 | Decisión | Catálogo | Catálogo tajos | configuración | `reglas/CATALOGO_TAJOS.json` | IDs, alias, fases y dependencias | Tajo/obra | Metadatos | JSON | Priorizador/ficha | Operativo v1.3 | `priorizador_trabajos.py:76-134` |
| A13 | Decisión | Prioridades | Priorizador v4.3 | módulo | `priorizador_trabajos.py` | Clasificar y agrupar | Historial + catálogo | JSON | catálogo | Panel | Operativo | `priorizador_trabajos.py:14-36`, `:560-633` |
| A14 | Orquestación | Obras | Generador total | script | `generar_todos.py` | Coordinar 5 obras y agregados; convertir el último historial a revisión normalizada y aplicar el cutover con salvaguarda aislada por obra | Registro/fuentes | Ficha/JSON/HTML/PDF/JS/JSONL | A06-A13, A26-A31 | BAT | Operativo sobre motor común; una divergencia bloquea solo la ficha afectada | `generar_todos.py:990-1076`, `:1148-1195` |
| A15 | Presentación | Obra | Panel de obra | interfaz | `panel_obra.py` → `*/panel.html` | Nueve vistas | Snapshot/ficha | HTML | Chart.js local | Portal | 5 instancias | `panel_obra.py:476-538` |
| A16 | Presentación | Revisión | Generador | interfaz | `generador_revisiones.html` | Hojas desde fichas; autoguardado en el aparato con aviso y limpieza de copias de más de 30 días | JS/usuario | HTML/localStorage | navegador | Campo | Operativo; auditado el 04/11/2026 (14 fallos corregidos); no probado en tablet real | `worksWithDatabase`, `sc-home`, `sc-wizard`, `escribirHaciendoSitio`; informe `_SISTEMA/docs/auditorias_nube_2026-11-04/H_generador_revisiones.md` |
| A17 | Presentación | Portal | Portal escritorio | interfaz | `sagarde_portal.py` → `index.html` | Centro de mando | Resúmenes/árbol | HTML | otras capas | Usuario | Operativo | `sagarde_portal.py:936-1085` |
| A18 | Presentación | Móvil | 5 pestañas | interfaz | `PORTAL SAGARDE.html` | Portal compacto | Resúmenes | HTML | `generar_portal_movil` | Usuario | CONFIRMADO POR CÓDIGO | se regenera en cada pasada (`sagarde_portal.py:1018`, llamada en `:1676`); salida del 04/11/2026; sin enlace desde `index.html` |
| A19 | Presentación | Postventa | Índice/previews | interfaz | `postventas_index.py` | Filtros, pendientes, Word | Carpetas | HTML/JSON | python-docx | Portal | Operativo | `postventas_index.py:345-765` |
| A20 | Presentación | Mantenimiento | Índice/mapas | interfaz | dos Python | Resumen/árbol | Carpetas | HTML/JSON | filesystem | Portal | Duplicado | BAT + `sagarde_portal.main` |
| A21 | Presentación | Apps | 3 herramientas | interfaz | `APLICACIONES/index.html`, `VARIOS/*` | Tierras, baterías, Buscador Eléctrico, personal | Datos locales y consulta remota | HTML/JSON/PDF | navegador + Cloudflare Worker privado | Portal | Mixto | `sagarde_portal.py:519-565`, `:853-887`; `VARIOS/BUSCADOR ELECTRICO/app_buscador_electrico.html` |
| A22 | Informes | Ejecutivo eléctrico | PDF A4 | script | `generar_informe_ejecutivo.py` | Producción propia Sagarde por obra/portal | Ficha + historial + prioridades | PDF | ReportLab + catálogo + **fuentes en `assets/fonts/`** | Orquestador | Operativo desde base viva; tipografía propia desde 14/08/2026 | `generar_informe_ejecutivo.py` |
| A23 | Automatización | Global | Actualizador | automatización | `Actualizar_Sagarde.bat` | Regenerar y publicar | Árbol | Archivos/commit | Python/Git | Usuario | Riesgoso | BAT completo |
| A24 | Calidad | Pruebas | unittest | prueba | dos carpetas `tests` | 2.067 pruebas definidas (1.950 + 117) | Código/fixtures | Resultado | dependencias | Desarrollo | Las 1.950 del motor de obras se ejecutaron el 04/11/2026 con dependencias: 22 fallos, todos de entorno (ruta `D:\`, clon superficial); las 117 de `_SISTEMA/MOTOR/tests` sin ejecutar | clases `Test*`; memoria `_SISTEMA/docs/2026-11-04-memoria-generador-revisiones-y-campo.md` |
| A25 | Histórico | Archivo | OLD/backups/scratch | almacenamiento | `SAGARDE (OLD)`, `*.bak`, `scratch` | Conservación/restos | Archivos | Consulta | — | Humano/portal | Histórico/duplicado | 128 cerradas; 590 nombres backup |
| A26 | Normalización | Revisión común | Motor de validación | módulo | `_SISTEMA.../validar_revision.py` | Define `REVISION_NORMALIZADA`, genera su ID y centraliza forma, ubicación, catálogo, alfabetos y reglas antes/después | Revisión + ficha + catálogo | Aceptadas/rechazadas/avisos/resumen/aplicable | `ficha_obra.MAPA_ESTADO`, catálogo | Aplicador, tres adaptadores, CLI y orquestador | Operativo; puro respecto a ficha y disco | `validar_revision.py:18-40`, `:43-55`, `:261-427` |
| A27 | Actualización | Revisión común | Motor de aplicación | módulo | `_SISTEMA.../aplicar_revision.py` | Valida y aplica solo acciones `actualizar` sobre una copia profunda; no hace I/O | Revisión + ficha + catálogo + `dry_run` | Resultado y, si procede, `ficha_actualizada` en memoria | A26 | CLI y orquestador | Operativo; puro, `dry_run=True` por defecto | `aplicar_revision.py:2-6`, `:13-46` |
| A28 | Normalización | Adaptador de revisión | Tinta → normalizada | módulo | `_SISTEMA.../adaptar_revision_tinta.py` | Convierte candidatas y clasificación ya resuelta; reutiliza las guardas históricas y respeta `sin_marca` | PDF + `.candidatas.json` + `.clasificacion.json` + ficha + fecha | `REVISION_NORMALIZADA` de origen `tinta` | lector marcado, A26 | `leer_hoja_marcada.py` | Operativo mediante CLI; sin reconocimiento visual ni escritura | `adaptar_revision_tinta.py:2-13`, `:91-198`; `leer_hoja_marcada.py:875-882` |
| A29 | Normalización | Adaptador de revisión | PDF digital → normalizada | módulo | `_SISTEMA.../adaptar_revision_pdf_digital.py` | Envuelve las marcas explícitas recuperadas por geometría; queda como fallback digital | PDF + ficha + obra + fecha | `REVISION_NORMALIZADA` de origen `pdf_digital` | lector marcado, A26 | `leer_hoja_marcada.py` | Operativo mediante CLI cuando falta HTML o se usa `--forzar-pdf` | `adaptar_revision_pdf_digital.py:2-7`, `:23-74`; `leer_hoja_marcada.py:570-595` |
| A30 | Normalización | Adaptador de revisión | HTML digital → normalizada | módulo | `_SISTEMA.../adaptar_revision_html.py` | Lee `data-k/data-st`, resuelve IDs/alias y ambigüedades de forma conservadora para cualquier obra | HTML + ficha + catálogo + mapas opcionales | `REVISION_NORMALIZADA` de origen `html_digital` + avisos | lector HTML, helpers del orquestador, A26 | `leer_hoja_marcada.py` | Operativo y generalizado; vía digital preferente si existe gemelo | `adaptar_revision_html.py:2-16`, `:180-211`, `:261-364`; `leer_hoja_marcada.py:580-584` |
| A31 | Persistencia | Trazabilidad | Log común de revisiones | módulo | `_SISTEMA.../trazabilidad_revisiones.py` | Añade un evento JSONL después de guardar una ficha autorizada; un fallo de traza avisa sin revertirla | Revisión + resultado aplicado + datos de salvaguarda | `revisiones_aplicadas.jsonl` | stdlib | CLI y orquestador | Operativo; aditivo y no bloqueante | `trazabilidad_revisiones.py:13-20`, `:22-83`; `generar_todos.py:1064-1071` |

# 5. Inventario completo de componentes

## 5.1 Skills

Desde el 29/07/2026 existe una Agent Skill canónica CARDIVA con `SKILL.md`.
Se mantiene en `APP_CARDIVA` y se replica de forma verificable en las carpetas
de descubrimiento de Codex, Claude y Gemini. Los cuatro archivos históricos de
`.claude/agents` continúan siendo agentes/protocolos locales y no deben
confundirse con la nueva skill.

| Skill | Ruta | Finalidad | Cómo se invoca | Entradas | Salidas | Scripts relacionados | Documentos relacionados | Referencias encontradas | Estado |
|---|---|---|---|---|---|---|---|---|---|
| `sagarde-actualizar` | `_SISTEMA/MOTOR/.claude/agents/sagarde-actualizar.md` | Actualización en 4 niveles | `/sagarde-actualizar` en `_SISTEMA/MOTOR/CLAUDE.md:12`; comandos Python en el archivo | Obra/alcance/autorización | Ficha, agregados o publicación | `regenerar_obra.py`, `generar_todos.py`, BAT global | `CLAUDE.md` | 1 llamada nominal | Propia; CONFIRMADO POR DOCUMENTACIÓN |
| `sagarde-revision` | `.claude/skills/sagarde-revision/SKILL.md` | Hoja de tinta o exportación PDF+HTML del generador → revisión normalizada → ficha con salvaguarda y trazabilidad | Activación por petición de actualizar una obra; comandos y decisiones dentro de la skill | Obra, fecha, PDF y, según flujo, HTML/candidatas/clasificación | Sidecar, ficha, JSONL y estado regenerado | `leer_hoja_marcada.py`, motor común, `generar_todos.py` | diseño de unificación y guía rápida | Actualizada el 26/08/2026 | Activa; cubre tinta, preferencia HTML y fallback PDF |
| `sagarde-nueva-obra` | `_SISTEMA/MOTOR/.claude/agents/sagarde-nueva-obra.md` | Crear entorno de obra | `/sagarde-nueva-obra` | Nombre, ID, estructura, materiales | Adaptador, JSON, panel | `generar_todos.py`, portal | motor `CLAUDE.md` | 1 llamada nominal | Propia; APARENTEMENTE OBSOLETA: registro/esquemas antiguos |
| `sagarde-parte-incidencia` | `.claude/agents/sagarde-parte-incidencia.md` | PDF postventa/preventivo/correctivo | No se halló sintaxis real | Datos/ruta | PDF | `generar_parte_incidencia.py` | memorias postventa | Ninguna llamada | Propia; SIN USO CONFIRMADO |
| `sagarde-actualizar-obra` | `.claude/skills/sagarde-actualizar-obra/SKILL.md` | Actualizar UNA obra cuando Bixente deja hojas de revisión **o controles horarios** (`CONTROL HORARIO … .json`) en `REVISIONES/`: procedimiento rápido, vista previa en llano, guardas (`--aceptar-estructura`, `--aceptar-hoja-grande N`, `--aceptar-controles N`) e informe de verificación | `/sagarde-actualizar-obra`, o «actualiza la obra X» | id de la obra; hojas y controles horarios de `REVISIONES/` | obra regenerada (ficha, personal, panel, prioridades, PDF, tarjeta) e informe A–H | `actualizar_obra.py`, `regenerar_obra.py`, `lector_control_horario.py` | `_SISTEMA/docs/superpowers/specs/2026-10-25-personal-en-obra-repaso-integracion.md` | Desde el 09/10/2026; el 26/10/2026 (08e) absorbe la entrada de los controles horarios, que antes explicaba `sagarde-personal` | Activa |
| `sagarde-cerrar-obra` | `.claude/skills/sagarde-cerrar-obra/SKILL.md` | Cerrar una obra y archivarla dejando el entorno limpio (el script se niega a cerrar si queda un `CONTROL HORARIO` sin aplicar: después nadie lo aplicaría) | `/sagarde-cerrar-obra`, o al decir que una obra ha terminado | id de la obra y confirmación de Bixente | obra fuera del registro y archivada con su `cierre.json` | `cerrar_obra.py` | esta especificación y su plan | Creada el 13/08/2026 | Activa; 21 pruebas |
| `sagarde-nota-pendiente` | `.claude/skills/sagarde-nota-pendiente/SKILL.md` | Convertir un correo reenviado, wasap o imagen en una nota humana y una tarea trazable de una obra abierta | `/sagarde-nota-pendiente`, o al recibir temas pendientes de una obra abierta | obra, origen, fecha y contenido recibido | nota `.txt` en la raíz de la obra y una fila `Pendiente` en `FICHA DE OBRA.xlsx` | `nota_pendiente.py` | nota fuente y ficha de obra | Creada y probada el 23/08/2026 con `2026 OBRA PRUEBA` | Activa; 3 pruebas e integración manual |
| `sagarde-personal` | `.claude/skills/sagarde-personal/SKILL.md` | Operaciones sobre la **base de trabajadores**: verla (pestaña «Base de trabajadores» del ranking), corregir un nombre, juntar dos fichas de la misma persona, separar la empresa que va dentro de un nombre y la suma por empresa; siempre con vista previa y antes/después. La entrada de los controles horarios va por `sagarde-actualizar-obra` | `/sagarde-personal`, o al hablar de nombres duplicados, de juntar personas o de empresas | id o nombre de la persona | catálogo y estado de la tablet al día | `personal_obra.py`, `personal_integracion.py`, `personal_calculo.js` | `_SISTEMA/docs/superpowers/specs/2026-10-25-personal-en-obra-repaso-integracion.md` | Reescrita el 26/10/2026 (08e) | Sin uso con datos reales hasta el piloto |
| `generate-cardiva-report` | `MANTENIMIENTOS/MANTENIMIENTO CARDIVA/APP_CARDIVA/skills/generate-cardiva-report` | Extraer puntos 01–06, derivar 07–09 y generar el preventivo CARDIVA | Codex: `$generate-cardiva-report`; Claude: `/generate-cardiva-report`; Gemini: activación por descripción y control con `/skills` | Plantilla y partes expresamente autorizados o JSON normalizado | DOCX/PDF A4 y anexos fotográficos | `generate_cardiva_report.ps1`, `render_docx_pages.ps1`, `sync_cardiva_skill_agents.ps1` | `APP_CARDIVA/README.md`, `docs/SAGARDE_ENTORNO_IA_Y_SKILLS.md` | Fuente maestra y seis copias verificables | Activa; Agent Skill multi-IA |
| `superpowers:*` | Menciones en `CLAUDE.md`, planes y `.superpowers/sdd` | Flujos generales de agente | `using-superpowers`, `brainstorming`, `writing-plans`, `subagent-driven-development`, `systematic-debugging`, `verification-before-completion`, `requesting-code-review`, `dispatching-parallel-agents`, `executing-plans` | Tareas de desarrollo | Planes/revisiones | Ninguno demostrado | docs/ledgers | Menciones | Referencias externas; no instaladas en repo |
| `artifact-design` | `.claude/settings.local.json` | Capacidad general | `Skill(artifact-design)` | NO CONFIRMADO | NO CONFIRMADO | — | settings | 1 permiso | Referencia; instalación NO CONFIRMADA |

## 5.2 Scripts

Criterio: **49 archivos Python/BAT** (45 `.py`, incluidos pruebas y `__init__.py`, más 4 `.bat`). Se añaden dos JS clasificados aparte: dato generado y dependencia vendor.

> **Este inventario está incompleto y la cifra de arriba no vale (12/08/2026).**
> La cuenta real de `.py` y `.bat` del árbol está en «Estado de hoy», al
> principio del documento, y se recalcula en cada publicación. Faltan por
> listar aquí al menos los scripts del lector de hojas marcadas (paso 4 del
> ciclo, agosto) y las copias de la skill CARDIVA: la tabla pide una pasada
> completa que no se ha hecho.

| Script | Ruta | Lenguaje | Función | Ejecución | Llamado desde | Lee | Escribe / genera | Dependencias | Estado |
|---|---|---|---|---|---|---|---|---|---|
| `avisos.py` | `_SISTEMA/MOTOR/avisos.py` | Python | Antigüedad/caducidad 400 días + plazos de la última subida del portal (`DIAS_SUBIDA_AMARILLO` 8 / `DIAS_SUBIDA_ROJO` 14, decisión de Bixente 04/11/2026; los únicos sitios donde viven esos números) + los códigos de los avisos de pendientes en `REVISIONES` + `CONTRATOS_SIN_AVISO_INACTIVIDAD` (contratos de mantenimiento sin aviso: hoy OBRAMAT, rescindido 22/10/2026; quitar la entrada para reactivar) | import | portal/auditor/mantenimiento/tests | timestamps | — | stdlib | Activo |
| `sagarde_portal.py` | `_SISTEMA/MOTOR/sagarde_portal.py` | Python | Portal, apps, cerradas, mapas | directo/BAT | BAT global | resúmenes/árbol | índices y mapas HTML | stdlib, avisos | Activo |
| `auditor_sagarde.py` | `_SISTEMA/MOTOR/scripts/auditor_sagarde.py` | Python | Auditoría pre-vuelo; desde 04/11/2026 también avisa de las hojas y controles horarios que esperan sin aplicar en `<obra>/REVISIONES` (reutiliza `detectar_hojas` de `actualizar_obra.py` y `controles_sin_aplicar` de `cerrar_obra.py`; el inicio lo muestra y, si una obra no se puede comprobar, lo dice) | directo/import | BAT/test | obras/mantenimiento/hojas de materiales | `auditoria_diagnostico.json` | stdlib | Activo; falsos duplicados |
| `materiales_xlsx.py` | `_SISTEMA/MOTOR/scripts/materiales_xlsx.py` | Python | Comprueba, repara y genera la hoja de entrega de materiales (`<obra>/MATERIALES/` en Olabeaga; `<obra>/REVISIONES/` en el resto). Rejilla (Mungia, Bolueta): declaración XML que no casa con los bytes, `<v>` en blanco y fórmulas del TOTAL sin valor calculado (`reparar` copia, corrige el XML y recalcula con Excel por COM). Registro de entregas (Olabeaga): filas inválidas de ENTREGAS y hojas generadas desactualizadas (`generar` las rehace; `migrar` convierte una rejilla en registro sin perder cantidad) | `comprobar / reparar / generar / migrar <obra o ruta>` y `comprobar --todas` | agy/Claude al editar materiales; `auditor_sagarde.py` (paso 0 del BAT) | `registro_obras.py`, el `.xlsx` | el `.xlsx` y su copia `.bak` en `MATERIALES/_SISTEMA/` (o `REVISIONES/_SISTEMA/` en rejilla) | openpyxl, Excel | Activo desde el 20/10/2026 (`tests/test_materiales_xlsx.py` y `tests/test_entregas_materiales.py`); `comprobar --todas` hoy marca **Bolueta** (TOTAL sin calcular en todas sus hojas; no se ha tocado) |
| `entregas_materiales.py` | `SAGARDE OBRAS ABIERTAS/_SISTEMA INFORME SAGARDE IA/entregas_materiales.py` | Python | **Registro de entregas** (piloto Olabeaga, 20/10/2026): la hoja ENTREGAS (una fila por línea entregada: fecha, suministrador, albarán, categoría, material, tipo, marca, uni, cantidad) es la única fuente; de ella salen la pestaña Materiales del panel (por meses: lista de entregas con suministrador y albarán como columnas y total por material; cabeceras ordenables al pulsar) y las 5 opciones de Materiales del «Informe de obra» (Total, Por mes, Por albarán, Por suministrador, Todas las entregas) y las hojas de mes y ACUMULADO del Excel, con el mismo cálculo y solo valores (sin fórmulas) | import desde `lectores.leer_materiales` (despacha por la hoja ENTREGAS) y `panel_obra.py` (vista nueva) | `generar_todos.py`, `materiales_xlsx.py` | `2026 OLABEAGA BILBAO/MATERIALES/hoja de entrega de materiales OLABEAGA.xlsx` (carpeta propia desde el 20/10/2026; Mungia y Bolueta siguen en `REVISIONES/`) | datos del panel y Excel | openpyxl | Activo; `refrescar_hojas` (llamado por `generar_todos` antes de leer los materiales) rehace solas las hojas del mes si alguien editó ENTREGAS y no ejecutó `generar`; una fila inválida no se cuenta ni se vuelve cero y se avisa; Mungia y Bolueta siguen con la rejilla antigua |
| `cerrar_obra.py` | `_SISTEMA.../cerrar_obra.py` | Python | Cierra una obra: la saca del registro por AST, archiva su adaptador dentro de ella, mueve la carpeta a Obras cerradas y escribe `cierre.json`; **se niega a cerrar si queda un `CONTROL HORARIO` sin aplicar en su `REVISIONES/`** (o si no puede comprobarlo; la vista previa lo dice y sale con 1) | `<id>` informa; `--ejecutar` lo hace | skill `sagarde-cerrar-obra` | registro, ficha, resumen | registro, carpeta movida, `cierre.json` | stdlib | Activo desde 13/08/2026 |
| `nota_pendiente.py` | `_SISTEMA.../nota_pendiente.py` | Python | Añade una tarea manual trazable; `marcar_tarea_hecha`/`desmarcar_tarea_hecha` cambian Estado en ambos sentidos (Pendiente⇄Hecho) sobre la primera fila cuyos cuatro campos coinciden exactamente, compartiendo la búsqueda vía `_cambiar_estado_tarea`, sin alterar otras hojas o filas | `<xlsx> --tarea --origen --fecha --archivo` para añadir; import para marcar/desmarcar | skill `sagarde-nota-pendiente`, `panel_server.py` | libro XLSX existente | hoja `Tareas` del mismo libro | openpyxl | Activo desde 23/08/2026; toggle bidireccional desde 24/08/2026; 10 pruebas |
| `hilos_notas.py` | `_SISTEMA.../hilos_notas.py` | Python | Lee el bloque `HILO CONDUCTOR` de la nota `.txt` de cada tarea (columna `Archivo` de `Tareas`) y lo sanea para el panel público: oculta correos, teléfonos y URLs, y solo abre el nombre base de una nota dentro de la carpeta de la obra. Una línea borrada de la nota no sale en el panel | import (`leer_hilos_de_tareas`, `parse_hilo_conductor`, `sanear_texto`) | `generar_todos.py`, `panel_obra.py` | notas `TEMAS PENDIENTES*.txt` de la raíz de la obra | desplegable «Ver el hilo conductor» en la tarjeta Tareas manuales (no escribe ficheros) | biblioteca estándar | Activo desde 29/09/2026; 22 pruebas; la cadena de correo se genera fuera del repo (agy lee, Claude verifica) y se pega en la nota |
| `panel_server.py` | `_SISTEMA.../panel_server.py` | Python | Sirve `SAGARDE OBRAS ABIERTAS/` y expone `POST /api/marcar_hecho` (campo `objetivo`: `Hecho` o `Pendiente`) sin admitir acceso de red | `[--puerto N]` (8765 por defecto) | `Abrir_Panel_Local.bat`, usuario, pruebas HTTP | paneles estáticos y `FICHA DE OBRA.xlsx` de la obra indicada | `Estado` de una fila de `Tareas` mediante `marcar_tarea_hecha`/`desmarcar_tarea_hecha` | stdlib + `nota_pendiente`/openpyxl | Activo desde 24/08/2026; ligado solo a `127.0.0.1`; toggle bidireccional; 6 pruebas HTTP reales |
| `test_cerrar_obra.py` | `_SISTEMA.../tests/test_cerrar_obra.py` | Python | 21 casos sobre árbol temporal; 3 guardas comprobadas por mutación | unittest | manual | cerrar_obra | resultado | unittest | En verde el 13/08/2026 |
| `actualizar_mapa_mental.py` | `_SISTEMA/MOTOR/scripts/actualizar_mapa_mental.py` | Python | Reescribe los bloques `AUTO:` de este mapa y audita las rutas que declara | directo o BAT; `--comprobar` no escribe | BAT global, paso 5/6 | este mapa, fichas, `resumen_obras.json` | este mapa | stdlib | Activo desde 12/08/2026 |
| `comprobar_enlaces.py` | `_SISTEMA/MOTOR/scripts/comprobar_enlaces.py` | Python | Enlaces internos rotos del portal publicado | directo o BAT | BAT global, paso 4/6 | páginas fijas + panel.html de cada obra registrada | consola (aviso/error) | stdlib, `registro_obras` | Activo desde 25/08/2026 |
| `generar_informe_ejecutivo.py` | `_SISTEMA/MOTOR/scripts/generar_informe_ejecutivo.py` | Python | PDF A4 eléctrico; una hoja densa por parte (general con cierre integrado, portales, garaje, zonas especiales) con ajuste a la página y recorte visible «+N más» (diseño de 30/09/2026) | `--obra`/import | orquestador | ficha/historial/prioridades + `assets/fonts/*.ttf` | PDF por obra y portal | ReportLab/catálogo | Activo; solo tajos propios Sagarde. Desde 14/08/2026 usa IBM Plex Sans y **falla si falta la fuente o el logo**, en vez de degradarse en silencio |
| `test_informe_ejecutivo_caracter.py` | `_SISTEMA.../tests` | Python | 21 casos: activos publicados, registro de fuente, tipografía dentro del PDF, regla de color y logo | unittest | manual | informe/`.gitignore`/logo | resultado | unittest, pdfplumber, PIL | En verde el 14/08/2026 |
| `generar_parte_incidencia.py` | `_SISTEMA/MOTOR/scripts/generar_parte_incidencia.py` | Python | Partes PDF | `--data --output`/import | skill parte | JSON/logo | PDF | ReportLab | Sin llamada real |
| `actualizar_obra.py` | `_SISTEMA/MOTOR/scripts/actualizar_obra.py` | Python | Actualizar UNA obra de principio a fin (desde el 08b también aplica los `CONTROL HORARIO` de `REVISIONES/`: vista previa, guarda con salida 3 y `--aceptar-controles N`, sección H del informe) | `<id> [--escribir] [--aceptar-estructura] [--aceptar-controles N] [--forzar-fecha] [--solo-vivienda/--solo-garaje]` | skill `sagarde-actualizar-obra` (procedimiento rápido) | hojas HTML y `CONTROL HORARIO*.json` de `REVISIONES/`, fichas | fichas, panel, prioridades, PDF, tarjeta; informe en `_SISTEMA/MOTOR/logs/actualizacion_<id>_*.txt` | `leer_hoja_marcada`, `adaptar_revision_garaje`, `regenerar_obra` | Activo desde 09/10/2026; simula por defecto; guardas con salida 3 (revisión humana); informe de verificación (fichas ajenas por SHA, PDF, tarjetas, retrocesos); prueba real 24 s; 22 pruebas en `tests/test_actualizar_obra.py` |
| `regenerar_obra.py` | `_SISTEMA/MOTOR/scripts/regenerar_obra.py` | Python | Obra aislada/agregados | `<id> [--finalizar]` | skills/planes | fuentes/caché | salidas/caché | motor | Activo; sin finalizar no publica JS; desde el 09/10/2026 `--finalizar` solo cambia la tarjeta y la entrada de `resumen_obras.json` de las obras regeneradas desde el último finalizar (`_pendientes_finalizar` en la caché) y conserva las demás literalmente (6 pruebas en `tests/test_regenerar_obra_finalizar.py`) |
| `validar_revision_pdf.py` | `_SISTEMA/MOTOR/scripts/validar_revision_pdf.py` | Python | Diagnóstico PDF | `<id> <pdf>` | skill revisión | PDF/adaptador | consola | lector PDF | Activo |
| `test_avisos.py` | `_SISTEMA/MOTOR/tests/test_avisos.py` | Python | 28 tests: caducidad, contratos sin aviso, aviso de post-venta solo con pendientes, auditor sin falsos positivos de planos/informes | unittest | manual | módulos | temporales de test | unittest, python-docx | Verde (22/10/2026) |
| `test_mapa_mental.py` | `_SISTEMA/MOTOR/tests/test_mapa_mental.py` | Python | 36 casos: extracción de rutas, bloques generados, estado de obras y trinquete sobre este mapa | unittest | manual | este mapa, actualizador | resultado | unittest | Mecanismo activo; ejecutado en verde el 26/08/2026 |
| `__init__.py` | `_SISTEMA/MOTOR/tests/__init__.py` | Python | Paquete tests | import | unittest | — | — | — | Estructural |
| `mantenimientos_index.py` | `MANTENIMIENTOS/_SISTEMA/mantenimientos_index.py` | Python | Índice/resumen | directo/BAT | BAT global | contratos | JSON + índice | avisos | Activo; índice sobrescrito después |
| `postventas_index.py` | `POST-VENTAS/_SISTEMA/postventas_index.py` | Python | Índice/previews/garantía | directo/BAT | 2 BAT | DOCX/PDF/fotos | índice/resumen/previews | python-docx | Activo |
| `postventas_sync.py` | `POST-VENTAS/_SISTEMA/postventas_sync.py` | Python | PDF→filas Word | CLI/dry-run | manual | PDF/DOCX | DOCX + backup | pdfplumber, python-docx | Manual y mutador |
| `claves_correcciones.py` | `_SISTEMA.../claves_correcciones.py` | Python | Normalizar claves | import | ficha/lector/tests | cadenas | — | stdlib | Activo |
| `ficha_obra.py` | `_SISTEMA.../ficha_obra.py` | Python | Ficha viva/snapshot | import | orquestador/tests | ficha/snapshot/catálogo | ficha/cambios | stdlib | Activo |
| `leer_hoja_marcada.py` | `_SISTEMA.../leer_hoja_marcada.py` | Python | CLI de tinta y revisión digital; elige HTML gemelo antes que PDF, ejecuta motor común y compara el resultado histórico antes de guardar | `--preparar`; `--aplicar`; `--digital`; escritura solo con `--escribir` | skill/usuario | PDF, HTML gemelo, ficha, candidatas y clasificación | sidecar, ficha y JSONL tras paridad | rejilla, tres adaptadores, validador, aplicador y trazabilidad | Activo; salvaguarda obligatoria en escritura; `[ABORTADO]` deja 0 escrituras |
| `validar_revision.py` | `_SISTEMA.../validar_revision.py` | Python | Contrato `REVISION_NORMALIZADA`, ID y reglas comunes por origen | import | adaptadores, aplicador, CLI, orquestador | revisión, ficha y catálogo | resultado de validación en memoria | `ficha_obra.MAPA_ESTADO`, stdlib | Activo; no muta ni escribe |
| `aplicar_revision.py` | `_SISTEMA.../aplicar_revision.py` | Python | Aplica una revisión validada sobre copia profunda | import; `dry_run=True` por defecto | CLI, orquestador, tests | revisión, ficha y catálogo | `ficha_actualizada` en memoria | `validar_revision`, stdlib | Activo; puro, sin I/O |
| `adaptar_revision_tinta.py` | `_SISTEMA.../adaptar_revision_tinta.py` | Python | Candidatas + clasificación → revisión normalizada | import | `leer_hoja_marcada.py` | PDF y sidecars de tinta | revisión en memoria | lector marcado, validador | Activo; no reconoce visión ni escribe |
| `adaptar_revision_pdf_digital.py` | `_SISTEMA.../adaptar_revision_pdf_digital.py` | Python | Marcas de PDF por geometría → revisión normalizada | import | `leer_hoja_marcada.py` | PDF, ficha, fecha | revisión en memoria | lector marcado, validador | Activo como fallback o con `--forzar-pdf` |
| `adaptar_revision_html.py` | `_SISTEMA.../adaptar_revision_html.py` | Python | `data-k/data-st` → revisión normalizada con resolución segura de IDs para cualquier obra | import | `leer_hoja_marcada.py`, tests | HTML, ficha, catálogo, mapas opcionales | revisión y avisos en memoria | lector HTML, helpers de orquestador, validador | Activo; vía digital preferente |
| `ficha_garajes.py` | `_SISTEMA.../ficha_garajes.py` | Python | Ficha viva de garaje, estructura plana garaje→planta→zona (sin bloque/portal); protección más estricta que vivienda: un estado no reconocido nunca baja uno ya guardado | import | `alta_garaje_desde_hoja.py`, `adaptar_revision_garaje.py`, `generar_todos.py`, tests | ficha de garaje | ficha de garaje actualizada + resumen de cambios | reusa el alfabeto de estados de `ficha_obra.py` | Activo desde 24/09/2026 (Fase 2); Gernika real desde 25/09/2026 |
| `alta_garaje_desde_hoja.py` | `_SISTEMA.../alta_garaje_desde_hoja.py` | Python | Extrae el `<script id="garaje-estructura">` que embebe la hoja generada y crea `ficha_garajes.json`; nunca pisa una ficha existente | CLI | usuario, skill `sagarde-revision` | hoja HTML/PDF generada con estructura embebida | `<obra>/INFORME SAGARDE IA/ficha_garajes.json` | `ficha_garajes.py` | Activo desde 25/09/2026 (Fase 5) |
| `adaptar_revision_garaje.py` | `_SISTEMA.../adaptar_revision_garaje.py` | Python | Aplica una hoja de garaje ya rellena vía `ficha_garajes.actualizar_desde_snapshot`; ids ya canónicos, sin la doble numeración sintética de vivienda | import/CLI | skill `sagarde-revision`, `generar_todos.py` | hoja HTML/PDF de garaje | ficha de garaje actualizada | `ficha_garajes.py`, validador | Activo desde 25/09/2026 (Fase 5) |
| `trazabilidad_revisiones.py` | `_SISTEMA.../trazabilidad_revisiones.py` | Python | Log común aditivo de aplicaciones autorizadas; desde el 05/11/2026 guarda también `transiciones` (`[clave, antes, después]` por celda cambiada; `null` = no se sabe; las entradas anteriores no lo llevan) | import | CLI y orquestador | revisión, resultado y salvaguarda | `<obra>/INFORME SAGARDE IA/revisiones_aplicadas.jsonl` | stdlib | Activo; se llama después de guardar y nunca bloquea la ficha |
| `cambios_revision.py` | `_SISTEMA.../cambios_revision.py` | Python | P1 (05/11/2026): lee `transiciones` del log y resume qué cambió entre la revisión de campo anterior y la última (con las dos fechas; subidas, bajadas, por tajo y planta). Solo lectura. Alimenta la pestaña «Cambios» (entre Prioridades y Tareas) y la sección «Cambios» del Informe de obra | `generar_todos._cambios_para_panel` → `panel_obra.generar_panel(cambios=…)` | `panel_obra.py` | `revisiones_aplicadas.jsonl`, `ficha_obra.json` (fechas y nombres), catálogo | pestaña del panel + informe | stdlib | Operativo desde que se aplique la primera revisión nueva: las anteriores dicen «no se guardó el estado anterior»; garajes aún no registran transiciones. Pruebas: `tests/test_cambios_revision.py`, `tests/test_panel_cambios.py` |
| `viviendas_tajos.py` | `_SISTEMA.../viviendas_tajos.py` | Python | Viviendas por tajo eléctrico (05/11/2026): lista `TAJOS_ELECTRICOS` (confirmada por Bixente; sin teleco, portero ni termostatos), `datos_para_panel` (por vivienda y tajo `[estado, fecha ISO, fiable]`; fecha fiable = viene de una revisión de campo, no de una carga de historial) y `contar`/`periodo_natural` de referencia | `generar_todos._viviendas_para_panel` → `panel_obra.generar_panel(viviendas=…)` | `panel_obra.py` | `ficha_obra.json`, catálogo | datos incrustados en `panel.html` | stdlib | Operativo; M y / solo «ahora»; pruebas `tests/test_viviendas_tajos.py` |
| `viviendas_calculo.js` | `_SISTEMA.../viviendas_calculo.js` | JavaScript | El mismo cálculo que `viviendas_tajos.py`, en el navegador (así «hoy» es el día real). Periodos naturales: semana lunes-domingo, mes 1-fin, año 1 ene-31 dic (el en curso, hasta hoy). Una prueba exige paridad Python/JS | `panel_viviendas.py` lo incrusta en cada panel | pestaña «Viviendas» | datos incrustados | HTML | ninguna | Operativo; lleva su línea `!` en `.gitignore` |
| `panel_viviendas.py` | `_SISTEMA.../panel_viviendas.py` | Python | Pestaña «🏠 Viviendas» (después de Trabajos) y casilla «Viviendas» del Informe de obra, que saca exactamente lo que se está viendo. Periodo y tajos que salen se eligen en la pestaña y también dentro del selector del informe (mismo estado compartido: cambiar uno cambia el otro). La pestaña «Cambios» lleva además una **consulta rápida** (un tajo + un periodo → una frase: «N viviendas terminadas de T…»), también con copia en el selector del informe bajo la casilla «🔄 Cambios» | `panel_obra.py` | pestaña + informe | `viviendas_tajos.datos_para_panel` | HTML + JS | ninguna | Operativo; pruebas en Chromium real `tests/test_panel_viviendas.py` |
| `generar_todos.py` | `_SISTEMA.../generar_todos.py` | Python | Orquestador; traduce el historial consolidado y aplica el motor común con salvaguarda aislada por obra | `--no-pdf`, `--solo-revisiones` | BAT/skills | registro/fuentes/fichas | ficha/JSONL/JSON/HTML/PDF/JS | internas, motor común, Playwright opcional | Activo; divergencia bloquea solo la ficha de esa obra y también su guardado posterior |
| `lectores.py` | `_SISTEMA.../lectores.py` | Python | XLSX/documentos | import | orquestador | XLSX/árbol | dict/listas | openpyxl opcional | Activo |
| `lector_hoja_tajos_html.py` | `_SISTEMA.../lector_hoja_tajos_html.py` | Python | HTML `data-k/st` | import | Gernika y `adaptar_revision_html.py` | HTML | historial o pares | stdlib | Activo; la vía normalizada ya no está limitada a Gernika |
| `lector_hoja_tajos_pdf.py` | `_SISTEMA.../lector_hoja_tajos_pdf.py` | Python | Tabla PDF/sidecar | import | 3 adaptadores/validador/tests | PDF/JSON | celdas/dudas | pdfplumber | Activo; desde el 09/10/2026 la extracción cruda (`extract_table` por página) se cachea en `_cache_pdf/` vía `cache_pdf.py` (la interpretación sigue viva) |
| `cache_pdf.py` | `_SISTEMA.../cache_pdf.py` | Python | Caché de extracción cruda de PDFs de revisión | import | `lector_hoja_tajos_pdf.py` | PDF | `_SISTEMA.../_cache_pdf/<sha256>.json` (ignorado por git) | pdfplumber, pdfminer | Activo desde 09/10/2026; clave = sha256 del PDF + versiones + huella del extractor; `SAGARDE_SIN_CACHE_PDF=1` la salta; Bolueta 56 s→18 s por actualización; 6 pruebas en `tests/test_cache_pdf.py` |
| `memoria_obra.py` | `_SISTEMA.../memoria_obra.py` | Python | Memoria histórica | import | orquestador | historial | `memoria_obra.json` | stdlib | Activo |
| `cierre_expediente.py` | `_SISTEMA.../cierre_expediente.py` | Python | Ensayos/OCA/CIE/Libro del Edificio, aparte de la rejilla | import/CLI | orquestador/panel/informe | `cierre_expediente.json` | mismo fichero | stdlib | Activo desde 15/08/2026 |
| `motor_informes.py` | `_SISTEMA.../motor_informes.py` | Python | KPI/bloqueos/series | import | panel/informe/tests | historial | métricas | stdlib | Activo |
| `panel_obra.py` | `_SISTEMA.../panel_obra.py` | Python | Panel 10 vistas; pestaña propia «☑ Tareas» (desde 30/09/2026): tarjeta de tareas manuales con el hilo conductor de correo (`hilos_notas.py`) y control Deshacer/Hecho que mueve la fila en vivo (solo guarda con `Abrir_Panel_Local.bat`) | import | orquestador | métricas/ficha/docs | `panel.html` | Chart.js local | Activo |
| `priorizador_trabajos.py` | `_SISTEMA.../priorizador_trabajos.py` | Python | Prioridades v4.3 | import | orquestador/tests | historial/catálogo | prioridades/dudas | stdlib | Activo |
| `registro_obras.py` | `_SISTEMA.../registro_obras.py` | Python | Registro único | import | orquestador/informe/tests | lista interna | config resuelta | stdlib | Activo |
| `sembrar_ficha_obra.py` | `_SISTEMA.../sembrar_ficha_obra.py` | Python | Siembra hardcoded Mungia | directo | solo plan | confirmaciones/prioridades/sidecars | `ficha_obra_mungia.json` en sistema | internas | Histórico; no runtime |
| `adaptador_bolueta.py` | `_SISTEMA.../adaptadores` | Python | DOCX + PDF | import | registro | REVISIONES | historial | docx/lector PDF | Activo |
| `adaptador_egurrola.py` | idem | Python | 3 DOCX | directo/import potencial | ninguna referencia | ruta abierta inexistente | historial | docx | Huérfano; obra en OLD |
| `adaptador_gernika.py` | idem | Python | JSON + HTML | import | registro | IA/REVISIONES | historial | lector HTML | Activo |
| `adaptador_gorliz.py` | idem | Python | JSON estricto/vacío | import/directo | registro | IA JSON | historial/plantilla | stdlib | Activo sin revisión |
| `adaptador_barakaldo.py` | idem | Python | Revisiones JSON explícitas + HTML gemelo vía `ficha_obra.json` si existe; historial vacío mientras no haya | import/directo | registro (`barakaldo`) | `revision_barakaldo_DDMMAAAA.json`, `REVISIONES/*.html` | historial/plantilla | `adaptar_revision_html`, `ficha_obra` | Activo; alta nativa y primera revisión el 08/10/2026 (con `ficha_obra.json` lee los HTML con los mapas del registro); 11 pruebas en `tests/test_adaptador_barakaldo.py` |
| `adaptador_mungia.py` | idem | Python | DOCX + PDF | import | registro | REVISIONES | historial | docx/lector PDF | Activo |
| `adaptador_obisporueta.py` | `SAGARDE (OLD)/OBRAS CERRADAS/2025 BILBAO OBISPO ORUETA/_SISTEMA/` | Python | DOCX + PDF especial | ya no se importa | — | REVISIONES SAGARDE | historial | docx/lector PDF | **Archivado con su obra el 13/08/2026**; no es un huérfano |
| `adaptador_zorrozaure.py` | idem | Python | 1 DOCX | directo/import potencial | ninguna referencia | ruta abierta inexistente | historial | docx | Huérfano; obra en OLD |
| `fixtures.py` | `_SISTEMA.../tests/fixtures.py` | Python | Fixtures | import | tests | parámetros | dicts | stdlib | Prueba |
| `test_adaptador_bolueta.py` | `_SISTEMA.../tests` | Python | 9 casos | unittest | manual | adaptador | resultado test | unittest | No ejecutado |
| `test_adaptador_obisporueta.py` | `SAGARDE (OLD)/OBRAS CERRADAS/2025 BILBAO OBISPO ORUETA/_SISTEMA/` | Python | 3 casos | unittest | — | adaptador | resultado | unittest | **Archivado con su adaptador el 13/08/2026**: se quedó atrás importando un módulo movido y tumbó la suite |
| `test_catalogo_tajos.py` | idem | Python | 9 casos | unittest | manual | catálogo/priorizador | resultado | unittest | No ejecutado |
| `test_ficha_obra.py` | idem | Python | 48 casos | unittest | manual | ficha/fixtures | resultado | unittest | No ejecutado |
| `test_generar_todos.py` | idem | Python | 17 casos | unittest | manual | generador/informe | temporales | unittest | No ejecutado |
| `test_lector_hoja_tajos_pdf.py` | idem | Python | 7 casos | unittest | manual | lector | resultado | unittest | No ejecutado |
| `test_motor_informes.py` | idem | Python | 9 casos | unittest | manual | motor | resultado | unittest | No ejecutado |
| `test_registro_obras.py` | idem | Python | 4 casos | unittest | manual | registro/generadores | resultado | unittest | No ejecutado |
| `generar_html.py` | `[zona personal, excluida del repositorio]` | Python | Dashboard laboral | directo | scripts personal | XLSX | HTML | openpyxl | Auxiliar activo |
| `actualizar_informe_nominas.py` | `[zona personal, excluida del repositorio]` | Python | Histórico nóminas | CLI | manual | HTML/datos | HTML; llama generador | subprocess | Auxiliar activo |
| `anadir_mes.py` | `[zona personal, excluida del repositorio]` | Python | CSV→mes Excel | directo | manual | CSV/XLSX | XLSX/HTML | openpyxl/subprocess | Auxiliar activo |
| `convertir_pdf.py` | `[zona personal, excluida del repositorio]` | Python | PDF→PNG mejorado | `<pdf> [destino]` | manual | PDF | PNG | PyMuPDF/Pillow | Auxiliar activo |
| `festivos.py` | `[zona personal, excluida del repositorio]` | Python | Festivos | import/directo | generador laboral | año/fecha | fechas | stdlib | Auxiliar activo |
| `Actualizar_Sagarde.bat` | raíz | BAT | Pipeline + publicación | doble clic/CLI | usuario | árbol | salidas + Git | Python/Git | Activo; alcance amplio |
| `Servidor_Local.bat` | `_SISTEMA` | BAT | HTTP LAN 8080 | doble clic | usuario | raíz (`%~dp0..`) | servidor | Python/ipconfig | Manual |
| `Actualizar_Postventas.bat` | `POST-VENTAS` | BAT | Regenerar/abrir postventa | doble clic | usuario | postventa | salidas | Python | Activo |
| `personal_obra.py` | `_SISTEMA.../personal_obra.py` | Python | **Personal en obra** (25/10/2026): ingesta de los lotes de jornadas de la tablet, catálogo de trabajadores, fusión de nombres duplicados, estado para la tablet y comprobaciones de esquema. Esquemas cerrados: un campo fuera del esquema se rechaza | CLI (`ingerir`, `fusionar`, `renombrar`, `separar-empresas`, `exportar-estado`, `comprobar`) / import | `personal_integracion.py`, `panel_personal.py`, `lector_control_horario.py` | lote JSON (con `renombres` y `altas` desde el 08a), catálogo, datos de obra | catálogo (con `nombres_anteriores`), datos de cada obra, traza `.jsonl` (con SHA256 del fichero recibido), estado `.js` (08e: cada persona del catálogo publicado lleva `nombres_anteriores` y `fusionados` —las fichas juntadas con ella— solo si los tiene, así quien nunca cambió de nombre se publica igual que antes) | stdlib | Ampliado el 25/10/2026 (08a): renombres por id, altas sin jornada, estado en memoria para simular cadenas, `texto_aviso` en lenguaje llano · 26/10/2026 (08c2a): **campo Empresa** (una por persona; `empresas` en el fichero; `poner_empresa`; `es_autonomo` = acaba en «@AUT»; `separar_empresas` y CLI `separar-empresas` con vista previa, `--aplicar` solo con el «sí» de Bixente) · 26/10/2026 (08c2b): `aplanar` lleva la `empresa` en cada fila, solo si la persona la tiene |
| `personal_integracion.py` | `_SISTEMA.../personal_integracion.py` | Python | Puente de personal con el entorno real: filas para el panel, estado con TODAS las obras (también las archivadas, marcadas cerradas), los controles horarios de `REVISIONES` en vista previa o aplicados (`controles_horarios`, `lineas_controles`, `aplicar_controles_limpios`), y la auditoría del paso 0 del `.bat` (esquema, DNI/teléfono/correo, ficheros declarados, doble cálculo con node, un aviso por cada control horario sin aplicar). Desde el 08b el estado ofrece TODAS las obras abiertas del registro aunque no tengan jornadas; ya no hay `ingerir` ni `iniciar-obra` | CLI (`exportar-estado`, `auditar`) / import | `generar_todos.py`, `actualizar_obra.py`, `auditor_sagarde.py` | registro de obras, datos de personal, `CONTROL HORARIO*.json` | estado `.js` | `personal_obra.py`, node | Nuevo; un fallo de personal nunca tumba un panel |
| `panel_personal.py` | `_SISTEMA.../panel_personal.py` | Python | HTML de la pestaña «Personal» del panel y de la sección del Informe de obra: selector semana/mes/año/obra, filtro, KPI, tabla y barras de impacto; el cálculo se hace en el navegador con `personal_calculo.js` | import | `panel_obra.py` | filas planas de personal | HTML incrustado en `panel.html` | `personal_calculo.js` | Nuevo; una obra sin jornadas sale exactamente como antes |
| `personal_calculo.js` | `_SISTEMA.../personal_calculo.js` | JS | Cálculo único de periodos, totales, matriz y ranking de personal; lo comparten la pestaña, el informe, la tablet y el ranking | incrustado / `<script src>` / node | `panel_personal.py`, `generador_personal.html`, `personal_sagarde.html` | filas planas | cifras en pantalla | ninguna | Nuevo; probado con node en tres zonas horarias · 26/10/2026 (08c2b): `agregarPorEmpresa` (la suma por empresa: personas, días de persona, horas y %; «Sin empresa» al final; el total de `@AUT` aparte y sin contarse dos veces), `htmlPorEmpresa` (el bloque «Por empresa», escrito una sola vez para los cuatro sitios), `esAutonomo` y `textoAvisoEmpresas`; `agregar` enseña la empresa de cada persona · 26/10/2026 (08e): `baseTrabajadores` (una línea por persona de la base, con o sin jornadas: horas, días, obras con sus días y horas, última jornada y su obra, historial de nombres, y los avisos de lo roto), `ordenarBase` y `claveNombre`; las cifras salen de las mismas filas y reglas que el ranking |
| `lector_control_horario.py` | `_SISTEMA.../lector_control_horario.py` | Python | **Control horario de la tablet** (08a, 25/10/2026): lo que `detectar_hojas` es para las revisiones. `listar` los `CONTROL HORARIO*.json` de `<obra>/REVISIONES/`, `analizar` (vista previa sin escribir: ya aplicado / listo / a revisar / rechazado) y `aplicar` (idempotente por SHA256 anotado en la traza). Para a mirar: nombre parecido, > 12 h, fecha futura, jornada que sustituye o anula otra, cambio de nombre que choca; rechaza: ilegible, esquema roto, obra interna distinta de la carpeta, datos privados | import (sin CLI propia) | `personal_integracion.py` (→ `actualizar_obra.py`, `generar_todos.py`, auditor) | `CONTROL HORARIO*.json`, datos de personal | informe por fichero con textos en llano, datos de personal y traza | `personal_obra.py` | Enganchado en el 08b a «actualiza la obra», al `.bat` y al auditor |
| `Actualizar_Obras.bat` | `_SISTEMA...` | BAT | Instalar y regenerar | doble clic/panel | usuario | obras | salidas | pip/Python | Activo; instala sin versiones |
| `Abrir_Panel_Local.bat` | `_SISTEMA.../Abrir_Panel_Local.bat` | BAT | Arranca el panel local que permite guardar el estado de las tareas manuales | doble clic | usuario | `panel_server.py` | servidor local y log en la ventana | Python | Activo desde 24/08/2026; la ventana permanece abierta |
| `obras_revisiones.js` | `_SISTEMA...` | JS generado | Datos para generador | `<script src>` | HTML generador | 4 obras | objeto `window` | navegador | Activo generado |
| `chart.min.js` | `_SISTEMA.../static` | JS vendor | Gráficos | `<script>` | paneles | series | canvas | Chart.js 4.4.7 | Dependencia |

## 5.3 Documentación, planes y handoffs

Hay 55 Markdown previos a esta auditoría. Se agrupan series repetitivas conservando el recuento.

| Documento | Ruta | Tipo | Finalidad | Vigencia aparente | Referenciado desde | Observaciones |
|---|---|---|---|---|---|---|
| Instrucciones raíz | `CLAUDE.md` | instrucciones | Reglas globales | Vigente | carga de proyecto | Coherente con ficha/riesgos |
| Instrucciones motor | `_SISTEMA/MOTOR/CLAUDE.md` | instrucciones | Pipeline/skills | Vigente con ruta ambigua | raíz/skills | `.claude/agents/...` depende del contexto |
| Memoria vigente | `docs/2026-07-28-memoria-diccionario-tajos-alertas-informes.md` | memoria | Estado y decisiones | Vigente declarada | `CLAUDE.md` | Continuidad principal |
| Memoria del generador y del campo | `_SISTEMA/docs/2026-11-04-memoria-generador-revisiones-y-campo.md` | memoria | Hechos de campo confirmados por Bixente, claves del almacenamiento de la tablet, invariantes del generador, cómo ejecutar las pruebas con navegador en la nube | Vigente desde 04/11/2026 | `CLAUDE.md` | Leer antes de tocar el generador |
| Auditoría de la nube (04/11/2026) | `_SISTEMA/docs/auditorias_nube_2026-11-04/` | informes | A–F auditorías, G decisiones de Bixente, H generador de revisiones | Vigente | memoria anterior | La carpeta está bajo la regla `*` del `.gitignore`: los informes nuevos van con `git add -f` |
| Guía de campo | `_SISTEMA/MOTOR/GUIA_CAMPO_MOBIL.md` | guía | Nomenclatura | Parcial | sin refs | Nombre real “MOBIL” |
| Hoja de ruta | `_SISTEMA/MOTOR/HOJA_DE_RUTA.md` | roadmap | Fases 1-4 | 1-3 completas; 4 en curso | sin ref directa | 16 obras sin automatizar |
| LEEME | `_SISTEMA.../LEEME.md` | documentación | Arquitectura antigua | APARENTEMENTE OBSOLETO | manual | M=75%, niega lector genérico/materiales; código dice otra cosa |
| PROCEDIMIENTO | `_SISTEMA.../PROCEDIMIENTO.md` | procedimiento | Alta por tiers | Histórico/parcial | manual | Lista obras cerradas y pasos antiguos |
| Criterios | `_SISTEMA.../reglas/CRITERIOS_PRIORIZACION_TRABAJOS.md` | reglas | Prioridad v4 | Parcial | por concepto | Contrastar con código v4.3 |
| Plan fase A | `docs/superpowers/plans/2026-07-27-fase-A-inversion-del-flujo.md` | plan | Ficha→motor | Implementado según código/reportes | ledger | Plan no es prueba única |
| Plan ficha viva | `docs/superpowers/plans/2026-07-27-ficha-obra-base-viva.md` | plan | Introducir ficha | Implementado en 3 obras | ledger | Comandos históricos |
| Plan generador | `docs/superpowers/plans/2026-07-28-generador-revisiones-desde-la-base.md` | plan | Generador desde ficha | Implementación hallada | spec | Checklist del plan persiste |
| Diseño unificación de revisiones | `_SISTEMA/docs/superpowers/specs/2026-08-25-unificacion-revisiones-design.md` | especificación y bitácora | Arquitectura objetivo y resultado verificado de las Fases 0–11 | Vigente | skill y guía rápida | Fuente completa de decisiones, paridad, cutovers y trazabilidad |
| Guía rápida del motor de revisiones | `_SISTEMA/docs/SAGARDE_MOTOR_REVISIONES_GUIA_RAPIDA.md` | guía | Explicar en 3–5 minutos el flujo común, piezas, operación y respuesta ante salvaguardas | Vigente desde 26/08/2026 | mapa mental e informe de Fase 12 | Remite a la skill para los comandos y al diseño para el detalle |
| Diseño ampliación garajes | `_SISTEMA/docs/superpowers/specs/2026-09-24-ampliacion-garajes-design.md` | especificación | Estructura de datos, obra civil como columna vertebral, catálogo de tajos y wizard de 4 pantallas para extender revisiones a garajes | **Implementado y verificado** (25/09/2026): las 7 fases cerradas, Gernika 32V con garaje real dado de alta y revisado | plan de reparto, ficha_garajes.py, adaptar_revision_garaje.py, generador_revisiones.html modo Garajes, panel_obra.py | Gernika fue la obra de prueba real elegida (no Mungia) |
| Plan ampliación garajes | `_SISTEMA/docs/superpowers/specs/2026-09-24-ampliacion-garajes-plan.md` | plan | Reparto de 7 fases (catálogo → ficha → integración → wizard → adaptador → `OBRA PRUEBA` → obra real) entre Claude/Codex/agy | **Ejecutado, las 7 fases cerradas** (25/09/2026) | commits de cada fase, suite completa | Todo en local, sin publicar a petición de Bixente |
| Plan integración garaje-obra | `_SISTEMA/scratch/2026-09-25-integracion-garaje-en-obra-plan.md` | plan | El garaje pasa a contar en el % total de la obra, Riesgos, Informe Ejecutivo PDF, Trabajos y Prioridades — no solo en su propia pestaña | **Hecho**: las 5 piezas cerradas (25/09/2026); solo queda sin confirmar si el informe de obra a la carta necesita las piezas de Prioridades de garaje | suite completa, verificación en navegador real contra Gernika | Bixente, textual: "si hay garaje... forma parte del total de la obra" |
| Trabajo restante | `docs/superpowers/plans/2026-07-28-trabajo-restante-y-reparto.md` | plan | Bloques A-F | Histórico/parcialmente superado | handoff/memoria | Cifras anteriores |
| Handoff B | `docs/superpowers/plans/2026-07-28-bloque-b-handoff.md` | handoff | Continuidad | APARENTEMENTE OBSOLETO | memoria posterior | Cabecera declara que dejó de estar vigente |
| 3 diseños | `docs/superpowers/specs/*.md` | especificación | Base/ficha/generador | Diseño | planes | No confirma ejecución |
| SDD | `.superpowers/sdd/*` | artefactos | 2 ledgers, 10 briefs, 10 informes | Histórico | planes | 22 Markdown |
| Memoria postventa | `POST-VENTAS/_SISTEMA/.memory/*.md` | memoria | Reglas/casos/usuario/logo | Parcial | manual/código | 7; dos referencias de la skill no existen |
| Personal | `[zona personal, excluida del repositorio]` | instrucciones/datos | Vida laboral/convenio/nómina | Auxiliar activo | scripts | Datos sensibles; excluido de Git |
| Transcripción Gernika | `SAGARDE OBRAS ABIERTAS/2025 GERNIKA 32V/REVISIÓN/.../*.md` | fuente | Transcripción | Histórica | carpeta obra | No es código |

**Planificación localizada:** 5 planes, 1 handoff, 4 especificaciones y 2 ledgers de ejecución.

## 5.4 Configuraciones

| Archivo | Finalidad/opciones | Afecta a | Precedencia o riesgo |
|---|---|---|---|
| `.gitignore` | Whitelist de HTML, Python, JSON/documentos seleccionados y el PDF ejecutivo canónico vigente de cada obra; excepción estrecha para el log `revisiones_aplicadas.jsonl`; excluye revisiones PDF históricas, personal, `.superpowers`, `.claude`, pyc/backups | Git/Pages/trazabilidad | El nombre `INFORME_EJECUTIVO_*.pdf` se sobrescribe al regenerar y publica solo el último informe; el árbol local sigue siendo mucho mayor que lo publicable | `.gitignore` |
| `.claudeignore` | Oculta paneles, OLD, previews, apps/históricos/backups | Herramienta Claude | No desactiva componentes |
| `.claude/launch.json` | 4 servidores: portal/generador 8765; personal 8743 | Interfaces | Dos procesos comparten 8765 |
| `[zona personal, excluida del repositorio]` | servidor 8743 | Personal | Duplica raíz |
| `VARIOS/TIERRAS/.claude/launch.json` | 8080/8081, rutas absolutas | Tierras | No portable |
| 4 `settings.local.json` | Permisos e historial de comandos/WebFetch | Agentes | No prueba ejecución ni instalación |
| `registro_obras.py` | 5 obras, aliases, adaptadores, materiales | Pipeline | Registro actual; contradice skill antigua |
| `reglas/CATALOGO_TAJOS.json` | v1.3, 39 tajos comunes + 18 propios de Orueta; alias, orden, propiedad, ámbito, fase y dependencias | Priorizador/ficha/generador | **Es la base de tajos del entorno y es SIEMPRE AMPLIABLE.** Manda sobre orden y dependencias; se siembra en cada base en cada regeneración. Lo que no conoce sale como pregunta, nunca recibe orden inventado. **No está en git** (decisión del 11/08/2026): única copia, el historial de OneDrive |
| `confirmaciones_*.json` | Estructuras confirmadas | Fichas | Evidencia publicada selectivamente |
| `obras_revisiones.js` | 5 registros con base + aviso de Gorliz | Generador | Lo escribe `generar_todos.py` desde la salida del priorizador, no desde el catálogo |

No se localizaron `AGENTS.md`, `README`/`README.md`, `requirements.txt`, `pyproject.toml`, `package.json`, YAML/TOML de CI, Dockerfile, Makefile ni hooks Git activos. `.git/hooks` contiene solo 14 `*.sample`.

## 5.5 Interfaz, pestañas y vistas

Criterio: **136 vistas/estados navegables**: 126 pestañas/pasos/filtros (5 móvil + 9 panel + 6 generador + 6 filtros postventa + 5 tierras + 3 baterías + 7 años nóminas + 85 meses 2019-2026) y 10 páginas únicas. No se multiplican las 9 vistas del panel por sus 5 instancias.

| Pestaña o vista | Identificador | Ruta | Finalidad | Datos | Acciones | Relacionados | Estado |
|---|---|---|---|---|---|---|---|
| Centro de mando | página raíz | `index.html` / portal Python | KPI/alertas/áreas/búsqueda | resúmenes/árbol | buscar/abrir | todo | Operativo |
| Inicio, Obras, Post-ventas, Mantenimientos, Cerradas | `tab0`…`tab4` | `PORTAL SAGARDE.html` | Móvil | resúmenes | cambiar/buscar | portal | Vigente (se regenera; sin enlace) |
| Índice obras | página | `SAGARDE OBRAS ABIERTAS/index.html` | todas las obras; panel solo las registradas | resumen | abrir panel/PDF | generar_todos | Operativo |
| Panel | `v-panel` | `panel_obra.py` | KPI/resumen | snapshot/ficha | ver | motor | Operativo |
| Trabajos | `v-trabajos` | idem | bloqueos/avance | motor | tabla | motor | Operativo |
| Materiales | `v-materiales` | idem | materiales XLSX | lector | ver | lectores | Condicional |
| Personal | `v-personal` | idem | Con `personal_obra.json` y jornadas: vista nueva (periodo, filtro, KPI, tabla con la empresa junto al nombre, suma «Por empresa», barras de impacto). Sin ellas: la hoja Personal de la ficha, como siempre | filas de personal / personal XLSX | cambiar periodo y filtro | `panel_personal.py`, lectores | Operativo |
| Prioridades | `v-prioridades` | idem | listas/dudas/inventario | prioridades | filtrar/abrir JSON | priorizador | Operativo |
| Riesgos | `v-riesgos` | idem | bloqueos, calidad del dato y registro manual | base/catálogo/prioridades/historial/XLSX | ver | panel/portal | Operativo; se regenera al actualizar |
| Normativa | `v-normativa` | idem | referencias estáticas | código | ver | panel | No valida vigencia |
| Documentos | `v-docs` | idem | inventario | árbol | abrir | lectores | Operativo |
| Actualizar | `v-actualizar` | idem | BAT | ruta | abrir/copiar | BAT obras | Operativo |
| Inicio generador | `sc-home` | `generador_revisiones.html` | obras/recientes | JS/localStorage | seleccionar/eliminar | registro JS | 3 obras |
| Asistente | `sc-wizard`, `step-1`…`step-4` | idem | Obra/Estructura/Tajos/Generar | ficha/usuario | editar/descargar/preview | navegador | Operativo |
| Hoja generada | HTML descargado | plantilla del generador | Revisión | celdas | vacío→`/`→`M`→`X`, imprimir/guardar/limpiar | localStorage | Operativo |
| Red de seguridad de la tablet | claves `sgd_rev_*` | `generador_revisiones.html` (`autoSave`, `escribirHaciendoSitio`, `saveConfig`, `podarConfigs`) | La hoja guarda sus marcas en el aparato al pulsar cada celda y las recupera al reabrir; con el aparato lleno avisa y borra solo copias de hojas de más de 30 días | `localStorage`: `sgd_rev_<obra>_<fecha>` (una hoja grande de Bolueta ≈ 224.000 caracteres), `sgd_rev_cfg_*`, `sgd_rev_recents`; cuota ≈ 5,2 millones de caracteres por origen `file://` | pulsar celda; «Guardar revisión» descarga el HTML y no depende del almacenamiento | decisiones 8 y 9 de `_SISTEMA/docs/auditorias_nube_2026-11-04/G_decisiones_bixente.md` | Operativo; probado en Chromium, no en tablet real |
| Postventa | página + `all/recent/vencido/pdf/word/images` | `POST-VENTAS/index.html` | contratos/pendientes | Word/resumen | buscar/filtrar/abrir | postventas | Operativo |
| Preview Word | página repetida | `_PREVIEWS_WORD/*.html` | tablas/pendientes | DOCX | Panel/Abrir Word | postventas | 88 generadas |
| Mantenimientos | página | `MANTENIMIENTOS/index.html` | 4 contratos | escaneo | buscar/abrir | portal | Segundo generador prevalece |
| Mapa contrato | página repetida | `MANTENIMIENTOS/*/index.html` | árbol profundidad 8 | archivos | expandir/abrir | portal | 4 instancias |
| Cerradas | página | `SAGARDE (OLD)/OBRAS CERRADAS/index.html` | 128 obras | árbol | buscar/abrir | portal | Histórico |
| Informe de obra · Personal | sección `personal` | `panel_obra.py` (ventana de vista previa) | Matriz trabajador × columnas del periodo (con la empresa junto al nombre), suma «Por empresa» y barras de impacto, imprimible en A4 | filas de personal | elegir periodo y ámbito dentro de la vista previa | `panel_personal.py` | Operativo; sin Personal marcado el informe sale igual |
| Ranking Personal Sagarde | página | `_SISTEMA.../personal_sagarde.html` | Ranking de todas las obras (también las cerradas) por semana/mes/año/todo, con la empresa junto al nombre y la suma «Por empresa» de todas las obras. **Pestaña «Calendario»** (05/11/2026, solo lectura; `#calendario`): mes en grande con las obras que tienen registro cada día (`n/m`, verde/ámbar/discontinuo), desplegable de obras al pinchar un día y quién estuvo en cada una; las obras abiertas que faltan en un día laborable pasado salen en ámbar. **Pestaña «Base de trabajadores»** (08e, solo lectura; se abre también con `#base`): todas las personas de la base —hayan trabajado ya o no— con sus obras, días, horas, última jornada y nombres de antes («Antes se llamaba…», «Se juntó con otra ficha…»), buscador y orden; avisa de todo dato roto | `personal_estado.js` | cambiar periodo; pestañas; buscar y ordenar | portal («Aplicaciones y paneles») | Operativo; sin datos dice que no hay |
| App de jornada (tablet) | página | `_SISTEMA.../generador_personal.html` | Anotar quién trabaja cada día en cada obra, horarios propios, corregir jornadas, corregir el nombre de una persona (lápiz ✎ → `renombres` en el fichero), ver toda la base en el desplegable, añadir varios nombres sin jornada (→ `altas`); **cada persona tiene una empresa** (08c2a: desplegable al crear, en el lápiz y «Nombre, Empresa» en varios → `empresas` en el fichero; se ve debajo del nombre); **pinchar un día del calendario enseña lo que tenga guardado** (rótulo «✓ Guardado el lunes 19/10: 2 personas.»; sin nada: «Este día no tiene nada guardado.»: así una casilla sin marcar quiere decir «no vino» y no «nadie lo ha anotado»); **un día nuevo sale sin marcar y el botón «Copiar el último día (vie 30/10)» marca a la gente de la última jornada anterior** (mismo ámbito y obra, cuentan las sin enviar y no las anuladas; solo se ofrece si ese día aún no tiene gente; rótulo «Marcados según la jornada del jueves 22/10…»; 01/11/2026, antes se marcaba sola); «Varios días» enciende el marcado de varios días del calendario (sin él, pinchar un día cambia de día); ya no hay botones Hoy / Ayer / Anteayer / Solo hoy; **«Guardar jornada» sin nadie marcado deja el día sin nadie** si ya tenía gente (aviso «Dejar sin nadie»: un día que ya está en el PC se anota como jornada anulada, uno que solo estaba en la tablet se borra; con el día vacío sigue diciendo «No hay ninguna persona presente»); la pestaña **«Enviar al PC»** explica para qué sirve, lista lo que hay sin enviar por obra y descarga **`CONTROL HORARIO <OBRA> <DDMMAAAA>.json`** (misma limpieza del nombre que `safeRevisionWorkName` del generador de revisiones; fecha = día en que se prepara) | `personal_estado.js` + copia local | anotar/enviar | «actualiza la obra» (el fichero va a `REVISIONES`) | Probada en Chromium; no en un iPad real. Todo lo que lee Bixente va en lenguaje de electricista: lo vigila `tests/test_lenguaje_electricista.py` (app y avisos del PC) |
| Tablet sin cobertura (MA3) | página | `_SISTEMA.../personal_sw.js` | Service worker de la tablet (alcance solo `generador_personal.html`, no el resto de la carpeta): guarda la página, `personal_calculo.js` y la última copia buena de `personal_estado.js`; red primero (sin la caché HTTP de 10 min de GitHub Pages) con tope de 4 s si hay copia; el estado servido desde la caché lleva al final `window.__sgdOrigen = "copia"` y la tablet pinta la etiqueta de la barra (Con cobertura / Sin cobertura: usando la lista del DD/MM / Sin datos todavía); si el registro falla, aviso a la vista. Lo acompañan `personal_manifest.json` y `personal_icono_192.png` / `personal_icono_512.png` / `personal_icono_apple.png` (casco ámbar sobre azul marino; los genera un script en `D:/bench_ias/_MA3/iconos/`, no versionado) para «Añadir a pantalla de inicio». **Sube `const VERSION` de `personal_sw.js` cuando cambie ese fichero** | `generador_personal.html` (lo registra), `personal_estado.js` | caché del navegador de la tablet | el navegador, al abrir la tablet | Probado en Chromium con un servidor local con la misma estructura de carpetas (espacios, `%20`) y cortando la red de verdad; **falta la prueba real en la tablet Android (MA8)**. Los cinco ficheros tienen su línea en `.gitignore` y su prueba en `tests/test_publicacion_personal.py` |
| Dos personas con el mismo nombre (MA4c) | pantallas | `_SISTEMA.../generador_personal.html` (`clasificarNombreEscrito`, `crearOtraPersona`, `homonimoHTML`, `avisoDosIgualesHTML`) y `personal_sagarde.html` (`clasificarCandidatoGenerar`, `preguntaGenerarHTML`) | Opción B reforzada (provisional hasta el campo): el nombre sigue siendo único. Al teclear un nombre que ya existe con OTRA empresa, o de baja, la tablet y «Generar personal» preguntan «¿es el mismo o es otra persona?» antes de crear o mover nada; «No» pide un apellido o una inicial («Rafa B.», sin paréntesis). «Nombre B.» (mismo nombre + una inicial) ya no cuenta como errata ni en las pantallas ni en el PC (`_mas_una_inicial` de `personal_obra.py`); con empresas distintas, que un nombre contenga al otro tampoco. El lápiz dice la empresa de cada uno, «Añadir varios nombres» deja en el cuadro las líneas con otra empresa y la tablet enseña un recuadro si el PC publica dos personas con el mismo nombre | `personal_obra.py` (`empresa_cambiada`, `alta_de_baja`, `alta_ya_existia`: MA4b) | el fichero que sale es el de siempre (sin cambio de contrato) | el PC frena lo que cambie una empresa o reactive una baja | `tests/test_personal_mismo_nombre_pantallas.py` (función pura, 70 casos en Node), escenas T170+ de `tests/verificar_generador_personal.py` (`P3_SOLO_MA4C=1`), `tests/test_orden_empresas_y_generar_personal.py` (Generar) y `tests/test_lenguaje_electricista.py`. **Falta la prueba en el campo** (¿molesta la pregunta?, ¿dos de la misma empresa y el mismo nombre?) |
| «Generar personal»: guarda lo preparado, quitar oficio u horario y móvil (MA5) | pantalla | `_SISTEMA.../personal_sagarde.html` (`guardarBorradorGenerar` / `restaurarBorradorGenerar` entre las marcas «BORRADOR DE GENERAR», `prepararQuitar`, `datosEfectivos`, `HORARIOS_FIJOS`, `bannerBorradorHTML`; tablas con clase `tarjetas`) y `_SISTEMA.../lector_control_horario.py` (`_resumen_texto`) | Lo preparado en la pestaña (cambios y bajas) se guarda en este aparato (`localStorage`, clave `sagarde_personal_generar_v1`) y vuelve al recargar; lo que el PC ya aplicó se quita solo; «Empezar de cero» pregunta antes. «Quitar oficio» y «Volver a horario normal» son órdenes aparte (un oficio en blanco o el horario «normal» del formulario quieren decir «no lo toques»). Al guardar el fichero enseña su nombre exacto y los tres pasos (fichero → carpeta REVISIONES de cualquier obra → «actualiza la obra»). Los horarios fijos salen de una sola lista y la jornada base de `jornada_base_h` del estado publicado. En el móvil las tablas de Empresas y de Generar se vuelven tarjetas y los botones miden 44 px | `personal_estado.js` (`jornada_base_h`, catálogo) | el fichero de siempre (`categorias` con oficio vacío y `horarios_preferidos` con horario vacío = quitar; P1 ya lo aplicaba) | el PC cuenta «oficio quitado» y «horario preferido quitado» | `tests/test_generar_personal_ma5.py` (+ `tests/ayudante_generar.py`), `tests/test_lenguaje_electricista.py` (`TestLenguajeDeGenerarPersonal`: recorre cada estado de «Generar» y exige un mínimo de textos), `tests/test_base_trabajadores_08e.py` (el único `localStorage` permitido). **Falta la prueba en la tablet y el móvil reales (MA8)** |
| Aplicaciones | página | `APLICACIONES/index.html` | 7 accesos | discovery | buscar/abrir | portal | Operativo |
| La tablet en el móvil y en la tablet (MA6) | pantalla | `_SISTEMA.../generador_personal.html` (cabecera `.tabs` de una fila, `calToggleHTML`, `.cols` / `.col-izq` / `.col-der`, `.barra-guardar`, `obrasAbiertas`, `obraPorDefecto`, `esObraDePrueba`) y `_SISTEMA.../personal_sagarde.html` (tabla «Por empresa» del Ranking en el móvil) | En el móvil (< 768 px) la cabecera es UNA fila (flecha de volver + las cuatro pestañas, ≈ 59 px), el calendario va plegado tras el botón «Hoy · viernes 23/10 ▾» y «Guardar jornada» vive en una barra fija abajo (zona segura del aparato con `viewport-fit=cover` y `env(safe-area-inset-*)`; `interactive-widget=resizes-content` para que el teclado de Android no la tape; `scroll-padding` para que no tape el último nombre). A partir de 768 px hay dos columnas (obra, fecha y calendario a la izquierda, fija y con su propio scroll si la pantalla es baja; la gente a la derecha) con ancho útil de hasta 1100 px. Campos de 16 px (sin zoom), botones de 44 px y teclado adecuado (`inputmode`, `enterkeyhint`, `autocomplete="off"`). «OBRA PRUEBA» no sale en los desplegables salvo con `?pruebas=1` (o si ya se usa). La tablet se abre en la última obra usada en este aparato (`sgd_personal_ultima_obra`); si no hay (primera vez), en la que tiene la jornada más reciente; si ninguna tiene, en la primera. Sin cambio de datos ni de fichero | `personal_estado.js` (obras, `ultima`) | el fichero de siempre (idéntico: comprobado con el mismo recorrido en la versión de antes y la de ahora) | — | `tests/test_personal_pantallas_ma6.py` (20 pruebas en Chromium: seis anchos, cabecera, lista al abrir, «Guardar» con el teclado puesto, dos columnas, obra por defecto y de prueba, teclado, tabla «Por empresa»). **Falta la prueba en el móvil y la tablet reales (MA8)** |
| «Enviar con…» en «Enviar al PC» (MA7) | pantalla | `_SISTEMA.../generador_personal.html` (`ficheroParaEnviar`, `textoDelFichero`, el bloque `COMPARTIR` con `archivoParaCompartir` / `sabeCompartir` / `compartirFichero`, `compartirObra`, `const COMP`, botón `data-compartir`) | Segundo botón bajo «Preparar el fichero para el PC»: abre la hoja de compartir del aparato (`navigator.share`) con EL MISMO fichero (`CONTROL HORARIO <OBRA> <DDMMAAAA>.json`; la descarga y «Enviar con…» sacan el texto de la misma función, así que son idénticos byte a byte). No cambia el circuito: el fichero sigue yendo a la carpeta REVISIONES de la obra y luego «actualiza la obra». Solo sale si `canShare` dice que sí y el aparato no lo ha rechazado en los últimos 30 días (`sgd_personal_sin_compartir`); cancelar la hoja no es un fallo y no marca nada como enviado; si el aparato rechaza el fichero (`NotAllowedError`) avisa en llano y esconde el botón 30 días. **OJO: la lista de Chromium (`FILE_TYPES.md`) NO admite `.json`/`application/json` en la hoja de compartir, así que en Chrome de Android lo normal es que se rechace** (inferencia del código fuente, no probada en un Chrome real) | `personal_estado.js` | el fichero de siempre (idéntico: comprobado con el mismo recorrido en la versión de antes y la de ahora) | — | `tests/test_personal_enviar_con_ma7.py` (24 pruebas, con `share` simulado) y `TestLenguajeEnviarCon` en `tests/test_lenguaje_electricista.py`. **Falta la prueba en la tablet real (MA8)** |
| Pruebas de las zonas de agy que nadie vigilaba (MA8) | pruebas | `SAGARDE OBRAS ABIERTAS/_SISTEMA INFORME SAGARDE IA/tests/test_personal_agy_cobertura_ma8.py` | Salió de romper a propósito, una a una y sobre copias, 80 trozos de `save`, `addName`, `ultimoHorarioDe`, `buscarCoincidenciasOtrasObras`, `armarFichero`, `descargarFicheroControlHorario` e `intentarAnadirTrabajadores`: 20 sobrevivían a TODAS las pruebas de entonces. Ahora cubre: de dónde sale el horario que la tablet recuerda (y la búsqueda «Por horas»), las últimas horas que escribe `save`, `addName` con alguien que ya estaba en la lista, el fichero de la tablet campo a campo y en su orden, y en «Generar personal» los avisos antes de preparar, «Añadir igualmente» y el fichero `BASE TRABAJADORES SAGARDE <DDMMAAAA>.json` exacto. Tres mutantes quedan sin cazar a propósito porque son equivalentes (código inalcanzable): ver el Registro de MA8 en `ESTADO_MEJORAS.md`. `P3_APP` apunta a una copia rota para repetir las mutaciones. |
| Tierras | `datos`, `metodos`, `equipo`, `sugerencias`, `preview` | `VARIOS/TIERRAS/app_informe_tierras.html` | Informe tierra | formulario/storage | JSON/fotos/cálculo/PDF | navegador | Auxiliar operativo |
| Baterías | `tab-nueva`, `tab-historial`, `tab-perfiles` | `VARIOS/BATERIAS DE CONDENSADORES/app_informes.html` | Condensadores | formulario/storage | JSON/imprimir | navegador | Auxiliar operativo |
| Buscador Eléctrico | hilo de conversación | `VARIOS/BUSCADOR ELECTRICO/app_buscador_electrico.html` | Preguntas técnicas de electricidad con IA sobre la biblioteca personal de Bixente | contraseña en localStorage; conversación en memoria de la pestaña (no persiste) | preguntar/continuar hilo/imprimir A4 | Cloudflare Worker privado (fuera de este repo, sin secretos aquí) | Auxiliar operativo |
| Nóminas | Todos + 2021…2026 | `[zona personal, excluida del repositorio]` | Histórico salarial | HTML | filtro/gráfico | CDN Chart.js | Sensible |
| Registros | 85 pestañas mensuales | `[zona personal, excluida del repositorio]` | Producción | HTML | cambiar mes | generar_html | Histórico/activo |
| Vida laboral | página | `[zona personal, excluida del repositorio]` | Resumen laboral | HTML | consulta | personal | Sensible |

# 6. Relaciones entre componentes

| Origen | Relación | Destino | Mecanismo | Evidencia | Certeza |
|---|---|---|---|---|---|
| BAT global | llamada | auditor, obras, postventa, mantenimiento, portal | Python secuencial | BAT líneas 13-50 | Confirmado |
| BAT global | publicación | GitHub Pages | add/commit/push | BAT 55-83 | Confirmado |
| `generar_todos` | importa | `registro_obras.OBRAS` | import | línea 37 | Confirmado |
| `generar_todos` | importa dinámicamente | adaptador | importlib | `generar_todos.py:1097-1103` | Confirmado |
| Adaptadores Mungia/Bolueta/Obispo | llama | lector PDF | funciones | imports | Confirmado |
| Gernika | llama | lector HTML | función | adaptador | Confirmado |
| `leer_hoja_marcada` | elige y llama | adaptador tinta/PDF/HTML | clasificación o preferencia automática por HTML gemelo | `leer_hoja_marcada.py:570-617`, `:875-882` | Confirmado |
| Tres adaptadores de revisión | producen | `REVISION_NORMALIZADA` | constructores comunes | `adaptar_revision_tinta.py:190-198`; `adaptar_revision_pdf_digital.py:66-74`; `adaptar_revision_html.py:356-364` | Confirmado |
| CLI y `generar_todos` | llaman | validador + aplicador común | cálculo en memoria | `leer_hoja_marcada.py:598-617`; `generar_todos.py:990-1027` | Confirmado |
| Orquestador | lee | XLSX/documentos | lectores | bloque principal | Confirmado |
| CLI | compara y escribe | ficha | salvaguarda global del comando; guarda solo el resultado común | `leer_hoja_marcada.py:642-671`, `:772-809`, `:905-954` | Confirmado |
| Orquestador | compara y escribe | ficha | salvaguarda aislada por obra y doble bloqueo de guardado | `generar_todos.py:1031-1076`, `:1162-1195` | Confirmado |
| CLI y orquestador | añaden | trazabilidad JSONL | append posterior al guardado de ficha | `leer_hoja_marcada.py:802-809`, `:947-954`; `generar_todos.py:1064-1071` | Confirmado |
| Ficha | transforma | snapshot | `snapshot_desde_ficha` | `ficha_obra.py:238-278` | Confirmado |
| Historial | llama | memoria/motor/priorizador | funciones | `generar_todos.py:886-912` | Confirmado |
| Métricas/prioridades | escribe | panel/PDF | generadores | `:907-934` | Confirmado |
| Prioridades/ficha | escribe | JS | publicación registro | `:439-490` | Confirmado |
| JS | lectura | generador HTML | script src | generador | Confirmado |
| Generador | escritura | localStorage/HTML | Web Storage/Blob | funciones JS | Confirmado |
| Postventa index | lee/escribe | DOCX→HTML | python-docx | `write_preview` | Confirmado |
| Postventa sync | muta | DOCX | backup + save | `:244-270` | Confirmado |
| Mantenimiento Python | escribe | índice | write | fuente | Confirmado |
| Portal Python | sobrescribe | mismo índice | `generar_index_mantenimientos` | main 1079 | Confirmado |
| Portal Python | llamada parcial | portal móvil | llamada + cuerpo operativo | `sagarde_portal.py:1018`, `:1676` | Corregido: ya no está roto (comprobado el 04/11/2026) |
| Skill revisión | referencia | scripts | comandos | skill | Documental |
| Skill nueva obra | referencia antigua | `generar_todos.py.OBRAS` | instrucción | skill paso 5 | Contradicha |

```mermaid
flowchart LR
  BAT[Actualizar_Sagarde.bat] -->|llama| AUD[auditor_sagarde.py]
  BAT -->|llama| GT[generar_todos.py]
  BAT -->|llama| PV[postventas_index.py]
  BAT -->|llama| MI[mantenimientos_index.py]
  BAT -->|llama| PORT[sagarde_portal.py]
  BAT -->|commit y push| GH[GitHub Pages]
  GT -->|importa| REG[registro_obras.py]
  REG -->|configura| AD[adaptadores]
  AD -->|lee| RAW[DOCX PDF HTML JSON]
  AD -->|historial| GT
  GT -->|historial_consolidado| RN[REVISION_NORMALIZADA]
  GT -->|lee| XLS[XLSX y documentos]
  GEN[generador_revisiones.html] -->|exporta| PDF[PDF digital]
  GEN -->|exporta| HTML[HTML digital]
  PDF -->|directo o tinta escaneada| CLI[leer_hoja_marcada.py]
  HTML -->|gemelo preferente| CLI
  CLI -->|adaptador por origen| RN
  RN --> VAL[validar_revision.py]
  VAL --> APP[aplicar_revision.py<br/>en memoria]
  APP --> SAFE{salvaguarda coincide}
  SAFE -->|sí| SAVE[llamador guarda]
  SAFE -->|no| BLOCK[bloquear ficha]
  SAVE --> FICHA[ficha_obra.py]
  SAVE --> TRACE[revisiones_aplicadas.jsonl]
  FICHA -->|escribe| FJSON[ficha_obra.json]
  FICHA -->|snapshot| MOTOR[motor_informes.py]
  FICHA -->|snapshot| PRIO[priorizador_trabajos.py]
  MOTOR --> PANEL[panel_obra.py]
  PRIO --> PANEL
  GT -->|escribe| JS[obras_revisiones.js]
  JS -->|script src| GEN
  PV -->|escribe| PVR[postventas_resumen.json]
  MI -->|escribe| MIR[mantenimientos_resumen.json]
  MIR -->|lee| PORT
  PVR -->|lee| PORT
  PORT -.->|cuerpo inalcanzable| MOB[PORTAL SAGARDE.html]
```

# 7. Flujos de funcionamiento

## 7.1 Actualización completa y publicación

1. **Disparador:** `Actualizar_Sagarde.bat`.
2. **Entrada:** árbol local.
3. **Validación:** auditor pre-vuelo; los generadores capturan ciertos errores y conservan salida anterior.
4. **Procesamiento:** auditor → obras `--no-pdf` → postventa → mantenimiento → portal → **comprobar enlaces** → **mapa mental**. El paso de enlaces comprueba que el HTML publicado resuelva de verdad; el último paso reescribe los bloques `AUTO:` de este documento y comprueba sus rutas; si alguna ya no existe, el BAT avisa y las deja escritas aquí, pero no aborta la publicación.
5. **Componentes:** BAT, siete Python y Git.
6. **Salida:** JSON/HTML/JS, un PDF ejecutivo canónico vigente por obra con datos y commit/push si hay cambios. Las revisiones PDF históricas no se publican.
7. **Almacenamiento:** repositorio local y `origin main`.
8. **Errores:** Python/Git/dependencias ausentes, salida parcial; `git add -A` incluye cambios ajenos. El BAT de obras instala paquetes, el global no.

```mermaid
sequenceDiagram
  actor U as Usuario
  participant B as Actualizar_Sagarde.bat
  participant A as Auditor
  participant O as Obras
  participant P as Postventa/Mantenimiento
  participant R as Portal
  participant C as Comprobador de enlaces
  participant M as Mapa mental
  participant G as Git
  U->>B: Ejecutar
  B->>A: auditor_sagarde.py
  A-->>B: auditoria_diagnostico.json
  B->>O: generar_todos.py --no-pdf
  O-->>B: paneles, JSON, PDF, JS
  B->>P: dos generadores
  P-->>B: índices y resúmenes
  B->>R: sagarde_portal.py
  R-->>B: index y subíndices
  B->>C: comprobar_enlaces.py
  C-->>B: enlaces internos rotos (aviso)
  B->>M: actualizar_mapa_mental.py
  M-->>B: mapa al día + rutas muertas
  B->>G: add -A / commit / push main
```

## 7.2 Revisión de campo a memoria

1. **Disparador:** hoja marcada con tinta, exportación PDF+HTML del generador o publicación del historial consolidado por `generar_todos.py`.
2. **Entrada:** obra y fecha explícita; para tinta, PDF + candidatas + clasificación; para digital, PDF y preferentemente su HTML gemelo.
3. **Normalización:** `adaptar_revision_tinta.py`, `adaptar_revision_pdf_digital.py` o `adaptar_revision_html.py` producen el mismo `REVISION_NORMALIZADA`. `generar_todos.py` hace lo propio con el último snapshot del adaptador usando el origen honesto `historial_consolidado`.
4. **Motor común:** `validar_revision.py` aplica las reglas compartidas y `aplicar_revision.py` calcula el resultado sobre una copia, con simulación por defecto en el CLI.
5. **Salvaguarda:** al escribir, se calcula también el camino histórico y se comparan todas las claves y su valor `v`. El CLI aborta con `[ABORTADO]` ante una diferencia; el orquestador bloquea solo la ficha de esa obra y evita su segundo guardado, mientras las demás continúan.
6. **Persistencia autorizada:** con paridad se guarda exclusivamente la ficha del motor común; después se conservan los sidecars/registro anteriores y se añade `<obra>/INFORME SAGARDE IA/revisiones_aplicadas.jsonl`. Un fallo del JSONL avisa pero no revierte la ficha ya guardada.
7. **Operación y errores:** seguir `.claude/skills/sagarde-revision/SKILL.md`; no forzar una discrepancia. Revisar claves `antiguo=…; nuevo=…`, fecha, origen, HTML gemelo y avisos del adaptador antes de reintentar.

## 7.3 Generación de hoja

1. **Disparador:** abrir generador y seleccionar obra.
2. **Entrada:** `obras_revisiones.js` y usuario.
3. **Validación:** solo `fuente_estructura=ficha_obra.json`; aviso sobre más de 38 tajos.
4. **Procesamiento:** 4 pasos, precarga y ciclo de estados.
5. **Salida:** HTML descargable/imprimible.
6. **Almacenamiento:** `sgd_rev_cfg_*`, `sgd_rev_recents`, `sgd_rev_*` en localStorage.
7. **Errores:** Gorliz sin detalle, Obispo oculto por no tener ficha, pérdida de storage; no hay importación funcional.

## 7.4 Postventa

1. **Disparador:** BAT o `postventas_index.py`.
2. **Entrada:** carpetas `INCIDENCIAS*`, Word/PDF/fotos.
3. **Validación:** tabla ≥9 columnas; “Resuelta” penúltima; fecha de aviso; override Garellano.
4. **Procesamiento:** preview, pendientes, recencia 45 días, vencimiento 2 años.
5. **Salida:** índice, 88 previews y resumen.
6. **Errores:** esquema no estándar usa fallback; Word inválido.
7. **Mutador separado:** `postventas_sync.py` añade filas y crea backup sin `--dry-run`; ningún BAT lo llama.

## 7.5 Mantenimiento y portal

El pipeline ejecuta primero `mantenimientos_index.py`, que crea JSON e índice; luego `sagarde_portal.py` vuelve a escanear, sobrescribe el índice y crea cuatro mapas. La segunda implementación define el HTML final del flujo global.

## 7.6 Aplicaciones auxiliares

- **Tierras:** formulario → cálculo/validación → fotos → informe/impresión; importa/exporta JSON y usa cuatro claves localStorage.
- **Baterías:** revisión/perfiles/historial → validación → informe; importa/exporta JSON y usa `sgd_perfiles`/`sgd_historial`.
- **Buscador Eléctrico:** pregunta/seguimiento → Cloudflare Worker privado fuera de este repo → respuesta con fuentes o conocimiento general → informe/impresión A4; guarda la contraseña en localStorage y mantiene la conversación solo en memoria de la pestaña.
- **Personal:** CSV/PDF/XLSX → Excel → HTML anual, vida laboral y nóminas; algunos scripts encadenan `subprocess`.
- **Personal en obra:** tablet (`generador_personal.html`) → `CONTROL HORARIO … .json` a mano en `<obra>/REVISIONES` → «actualiza la obra» (o el `.bat`) → datos de la obra y catálogo → estado `.js` → pestaña Personal, sección del Informe de obra y ranking de Sagarde (con sus pestañas «Calendario» —qué obras tienen registro cada día— y «Base de trabajadores»). No tiene nada que ver con la zona «Personal» de arriba (nóminas, excluida del repositorio).

# 8. Estructura de directorios comentada

```text
SAGARDE/
(Actualizado el 08/08/2026, tras aplicar la norma `_SISTEMA`. Lo oculto va
marcado: sigue ahí, sólo no se ve en el explorador.)

├── APLICACIONES/index.html          [generado] 6 herramientas
├── MANTENIMIENTOS/                  [activo] 4 contratos, 7.812 archivos
│   └── _SISTEMA/                    mantenimientos_index.py + resumen JSON
├── POST-VENTAS/                     [activo] 31 contratos
│   └── _SISTEMA/                    2 scripts, .bat, resumen, .memory, 88 previews
├── SAGARDE (OLD)/OBRAS CERRADAS/    [histórico] 128 obras publicadas
├── SAGARDE OBRAS ABIERTAS/
│   ├── carpetas de obra/            [activo] cuentas en «Estado de hoy»
│   │   ├── INFORME SAGARDE IA/      [generado/estado] alias histórico
│   │   └── REVISIONES*/_SISTEMA/    sidecars del lector y .recortes
│   ├── index.html                   [generado]
│   └── _SISTEMA INFORME SAGARDE IA/ alias histórico: el motor de obras
│       ├── adaptadores/             [código] 7; 5 registrados
│       ├── reglas/                  [configuración]
│       ├── static/                  [vendor]
│       ├── tests/                   [200 casos]
│       ├── generar_todos.py         [núcleo]
│       ├── leer_hoja_marcada.py     [CLI tinta/PDF/HTML + salvaguarda]
│       ├── adaptar_revision_*.py    [normalización] 3 orígenes
│       ├── validar_revision.py      [reglas comunes]
│       ├── aplicar_revision.py      [aplicación pura en memoria]
│       ├── trazabilidad_revisiones.py [log común JSONL]
│       ├── ficha_obra.py            [persistencia]
│       ├── motor_informes.py        [cálculo]
│       ├── priorizador_trabajos.py  [decisión]
│       ├── registro_obras.py        [registro]
│       ├── generador_revisiones.html
│       └── obras_revisiones.js
├── VARIOS/                          [fuera de la norma] subproyectos propios
├── _SISTEMA/                        LA CARPETA TÉCNICA DE LA RAÍZ
│   ├── MOTOR/                       portal, scripts, assets, tests, agentes
│   ├── docs/                        memoria/planes/handoff/specs
│   ├── scratch/                     temporal: QA Obispo/imágenes
│   ├── capturas/                    7 PNG de depuración
│   ├── Servidor_Local.bat           hace cd a %~dp0.. para operar en la raíz
│   └── ABRIR_CLAUDE_SAGARDE.cmd · ABRIR_GEMINI_SAGARDE.cmd
├── Actualizar_Sagarde.bat           [excepción declarada] el botón de Bixente
├── index.html                       [generado] portada
└── (ocultos, anclados: .gitignore .nojekyll CLAUDE.md GEMINI.md
    .claudeignore .claude/ .gemini/ .agents/ .superpowers/)
```

`PARA SOBREESCRIBIR/` ya no existe: estaba vacía. `PORTAL SAGARDE.html`
tampoco: su generador nunca llegó a escribirlo — ver la nota en
`sagarde_portal.py`.

# 9. Convenciones internas

| Convención | Evidencia/alcance |
|---|---|
| Obra `AAAA LOCALIDAD ...` | todas las carpetas de obra; sufijos no uniformes |
| ID corto minúsculo | 5 IDs en `registro_obras.py` |
| Revisión `REVISION ... DDMMAAAA` | Adaptadores/skill; hay excepciones históricas |
| ID `rev_DDMMAAAA` | `ficha_obra.py` |
| ID normalizado `{obra}__{fecha}__{origen}__{hash8}` | motor común; determinista sobre la fuente efectiva |
| Clave `portal__planta__tajo__unidad` | Sidecars/generador |
| Salida `INFORME SAGARDE IA` | un panel y sus estados por obra registrada |
| Trazabilidad `revisiones_aplicadas.jsonl` | una línea UTF-8 por aplicación que guardó ficha tras paridad |
| Ficha `X M / P ? N` | `ficha_obra.py:33-44` |
| Snapshot `X M / vacío` | `motor_informes.py:18,37` |
| Categorías derivadas | `VIABLE`, `BLOQUEADO`, `OTROS_GREMIOS`, `DUDAS`, `TERMINADO` |
| Situación visible | `LISTO`, `VERIFICAR` |
| Backups | `ANTES_*`, `BACKUP`, `.bak`, fecha; 590 nombres |
| Plan fechado | `AAAA-MM-DD-descripción.md`, 8 casos en plans/specs |
| Handoff por bloque | Un solo caso; no se generaliza sin advertencia |
| Ruta relativa/publicación y absoluta/local | HTML vs botón BAT/launch Tierras |
| ZZCC/SSCC | Nombres del catálogo; expansión formal no localizada |

# 10. Estado de madurez

| Bloque | Clasificación | Evidencia |
|---|---|---|
| Registro de 5 obras | Operativo | imports y test de registro |
| Gernika/Mungia/Bolueta/PRUEBA | Operativo con ficha | ver «Estado de hoy» |
| Obispo Orueta | **Cerrada el 13/08/2026** | archivada con su `cierre.json`; sus 18 tajos propios siguen en el catálogo |
| Gorliz | En desarrollo | registro/panel 0%; sin revisión |
| Barakaldo 104V | Operativa con ficha | alta 05/10/2026 en modo adaptador; **alta nativa 08/10/2026** desde su primera hoja (2 portales, 106 viviendas, 14 zonas especiales, 68 tajos, 4.140 celdas; sin garaje todavía); primera revisión aplicada el 08/10/2026 (10 celdas iniciadas, 0,1 % ponderado); PDF ejecutivo de 4 páginas; **hoja de entrega de materiales en formato registro (hoja `ENTREGAS`) creada el 02/11/2026** en `REVISIONES/hoja de entrega de materiales BARAKALDO.xlsx` (ruta declarada en `registro_obras.py`, `materiales_rel`; primer albarán Suelbat 474019, 15 líneas) |
| Olabeaga | Operativa con ficha | alta nativa 27/09/2026; `ficha_obra.json` + `ficha_garajes.json`; revisiones aplicadas 04/10 y 05/10/2026; PDF ejecutivo de 6 páginas |
| Otras 16 abiertas | Sin uso confirmado | resumen sin panel |
| Motor/priorizador | Operativo | salidas/tests/memoria |
| Motor común de revisiones | Operativo con salvaguarda | tinta/PDF/HTML e historial consolidado convergen en validación/aplicación; 0 discrepancias en los casos reales verificados el 26/08/2026 |
| Generador | Operativo parcial | solo fichas |
| Portal escritorio | Operativo | salida 29/07 |
| Portal móvil | Vigente: se regenera en cada pasada; sin enlace de navegación | salida 04/11/2026 |
| Postventa | Operativo | 31 contratos/resumen |
| Sync postventa | Experimental/manual | mutador sin llamada BAT |
| Mantenimiento | Operativo duplicado | dos escritores |
| Tierras/Baterías/Buscador Eléctrico | Auxiliar operativo | UI/storage; consulta al Worker privado externo y conversación no persistente |
| Personal | Auxiliar sensible | scripts/8 años/exclusión Git |
| Skills revisión/actualizar | Documentadas | comandos coherentes |
| Skill nueva obra | Obsoleta aparente | registro/esquema antiguos |
| Skill parte | Sin uso confirmado | sin llamada |
| Tests | Ejecutados el 04/11/2026 | 2.067 definidas; 1.950 ejecutadas (22 fallos de entorno) y 117 sin ejecutar |
| Backups/scratch/staging | Duplicado/temporal | sin refs |

# 11. Problemas, riesgos y contradicciones

1. **Portal móvil (resuelto):** el 29/07 `generar_portal_movil` tenía el cuerpo inalcanzable tras los retornos de `_render_variacion_badge`. Hoy se regenera en cada pasada (llamada en `sagarde_portal.py:1676`; salida del 04/11/2026 16:31). Sigue sin enlace desde `index.html`, el índice de obras abiertas ni el de aplicaciones (comprobado el 04/11/2026).
2. **Skill nueva obra antigua:** edita `generar_todos.py.OBRAS`, pero el registro está en `registro_obras.py`; JSON propuestos no son v4.3. CONFIRMADO.
3. **Solo 3 obras en generador:** JS contiene 4, interfaz filtra fichas; Gorliz da error. CONFIRMADO.
4. **16 obras abiertas sin automatizar:** 22 carpetas menos 6 registradas (12/08/2026; las dos cifras salen de «Estado de hoy»). CONFIRMADO.
5. **2 adaptadores huérfanos:** Egurrola/Zorrozaure no registrados y sus rutas abiertas no existen; obras en OLD. CONFIRMADO/SIN USO.
6. **Doble generador de mantenimiento:** el segundo sobrescribe `index.html`. CONFIRMADO.
7. **Áreas genéricas sin índice/publicación:** Docs/Para/Scratch pueden dar 404 en Pages. INFERIDO CON EVIDENCIA.
8. **Auditor confunde sidecars:** JSON se incluye como revisión; 4 de 9 duplicados son PDF+sidecar. CONFIRMADO.
9. **LEEME desactualizado:** M=75%, sin parser/materiales; código=60%, lectores PDF/HTML/XLSX. CONFIRMADO.
10. **PROCEDIMIENTO desactualizado:** registros y obras cerradas anteriores. CONFIRMADO.
11. **Handoff obsoleto por cabecera propia.** CONFIRMADO DOCUMENTAL.
12. **Dependencias implícitas:** sin manifiesto; docx/openpyxl/pdfplumber/ReportLab/Playwright/PyMuPDF/Pillow. CONFIRMADO.
13. **BAT instala dependencias sin versiones:** `pip install --quiet`. CONFIRMADO.
14. **Publicación amplia:** `git add -A` puede capturar cambios. CONFIRMADO.
15. **Estado Git no verificable:** `.git` existe, ejecutable ausente. PENDIENTE.
16. **Launch en colisión:** portal/generador comparten 8765. CONFIGURACIÓN.
17. **Rutas absolutas/datos sensibles:** launch Tierras, botón BAT y apps personal locales. CONFIRMADO.
18. **Web externa auxiliar:** nóminas usa Chart.js CDN; Tierras/Baterías Google Fonts. CONFIRMADO.
19. **Importación muerta en generador:** `saveKey()`/`#api-key` sin elemento ni llamada. APARENTEMENTE OBSOLETO.
20. **590 nombres de backup/copia y 451 `.bak`:** sin política global. CONFIRMADO.
21. **Claves JSON solo distintas por mayúsculas:** memorias como `telemecanizado`/`Telemecanizado`. Riesgo case-insensitive. CONFIRMADO.
22. **Normativa estática:** el panel exige comprobar vigencia; no hay integración oficial. CONFIRMADO.
23. **Docstring del panel:** corregido a 9 pestañas al rehacer Riesgos el 12/08/2026. CERRADO.
24. **Sin propietario formal:** no CODEOWNERS; Bixente figura como usuario único. SIN EVIDENCIA SUFICIENTE.
25. **Tres métodos de revisión y dos escritores de ficha:** tinta, PDF digital y HTML tenían validación/trazabilidad dispersas; el HTML general solo se consumía en Gernika y una misma ficha podía recibir cálculos independientes. **RESUELTO el 26/08/2026:** los tres orígenes y el historial consolidado pasan por `REVISION_NORMALIZADA` → validador → aplicador común, con HTML gemelo preferente, salvaguarda de doble cálculo antes de guardar y log JSONL posterior. La lógica histórica se conserva únicamente como cálculo independiente de seguridad durante el cutover, no como resultado persistido. Detalle completo en `_SISTEMA/docs/superpowers/specs/2026-08-25-unificacion-revisiones-design.md`.

# 12. Preguntas pendientes

| Pregunta | Motivo | Revisado | Falta | Impacto |
|---|---|---|---|---|
| ¿Automatizar las otras 16 obras? | No registradas | registro/resumen/roadmap | decisión por obra | alcance real |
| ¿Crear ficha para Obispo? | panel/JS sin ficha | adaptador/prioridades/memoria/JS | estructura definitiva | generador/KPI |
| ¿Primera revisión de Gorliz? | historial vacío | adaptador/registro/JS | archivo oficial | hoja/KPI |
| ¿Alta nativa de Barakaldo 104V? | **Resuelta** (08/10/2026): ficha nativa desde la hoja; el Portal 2 trae 13 plantas (28 viviendas) frente a las 12 (26) del proyecto — Bixente: manda la hoja, la próxima revisión lo corrige sola | `INFORME_TECNICO_OBRA_BARAKALDO.md` (apartado 13), `alta_obra_desde_hoja.py` (lector HTML genérico), `registro_obras.py` | garaje dado de alta el 02/11/2026 desde su hoja (`ficha_garajes.json`: 1 garaje, S-1/S-2/S-3, 42 tajos); primer control horario aplicado el 02/11/2026 (`personal_obra.json`, 120 h en 5 días, 3 personas) | – |
| ¿Ampliación del generador para garajes? | **Resuelta** (26-27/09/2026): garajes con `ficha_garajes.json`, hoja propia y alta nativa de Olabeaga | `ficha_garajes.json`, hojas `_garaje.html` | – | – |
| ¿Conservar adaptadores OLD? | rutas rotas | adaptadores/árbol | intención | deuda técnica |
| ¿Qué índice de mantenimiento manda? | 2 escritores | BAT/Python/HTML | decisión | salida variable |
| ¿Mantener portal móvil? | se regenera, pero ningún índice lo enlaza | launch/portal/HTML | intención | interfaz huérfana |
| ¿Publicar Docs/Para/Scratch? | portal vs whitelist | portal/gitignore | política | 404/exposición |
| ¿Versiones admitidas? | sin manifiesto | imports/BAT/skills | versiones probadas | reproducibilidad |
| ¿Otras skills externas instaladas? | CARDIVA ya está confirmada; `superpowers:*` y `artifact-design` siguen siendo solo referencias. Auditoría del 25/08/2026: confirmadas además `postventas-sagarde`, `sagarde-parte-postventa` y `sagarde-revision-obra` operando sobre Sagarde sin `SKILL.md` ni mención en ningún archivo del repositorio — viven instaladas a nivel de host, no versionadas | CLAUDE/planes/settings, registro multi-IA y sesión del 25/08 | decidir si sustituyen a `sagarde-parte-incidencia`/`sagarde-revision` del repo o son un camino paralelo, y dejarlo escrito | repetibilidad; quien retome el proyecto sin esta sesión no sabe que existen |
| ¿Vigencia de backups? | sin selector | árbol/gitignore | retención | confusión/tamaño |

# 13. Fuentes y evidencias

- `CLAUDE.md`; `_SISTEMA/MOTOR/CLAUDE.md`; `.gitignore`; `.claudeignore`; `.claude/*.json`.
- `.claude/agents/sagarde-parte-incidencia.md`; `_SISTEMA/MOTOR/.claude/agents/*.md`.
- `docs/SAGARDE_ENTORNO_IA_Y_SKILLS.md`; `APP_CARDIVA/skills/generate-cardiva-report`; copias bajo `.agents/skills`, `.claude/skills` y `.gemini/skills`.
- Los 4 BAT; `_SISTEMA/MOTOR/avisos.py`; `_SISTEMA/MOTOR/sagarde_portal.py`; `_SISTEMA/MOTOR/scripts/*.py`; ambos árboles `tests`.
- `_SISTEMA/MOTOR/auditoria_diagnostico.json`; resúmenes de obras, postventa y mantenimiento.
- `_SISTEMA.../registro_obras.py`; `_SISTEMA.../generar_todos.py`; `_SISTEMA.../ficha_obra.py`; `_SISTEMA.../validar_revision.py`; `_SISTEMA.../aplicar_revision.py`; `_SISTEMA.../adaptar_revision_tinta.py`; `_SISTEMA.../adaptar_revision_pdf_digital.py`; `_SISTEMA.../adaptar_revision_html.py`; `_SISTEMA.../trazabilidad_revisiones.py`; `_SISTEMA.../leer_hoja_marcada.py`; `_SISTEMA.../motor_informes.py`; `_SISTEMA.../priorizador_trabajos.py`; `_SISTEMA.../panel_obra.py`; `_SISTEMA.../lectores.py`; `_SISTEMA.../lector_hoja_tajos_pdf.py`; `_SISTEMA.../lector_hoja_tajos_html.py`; `_SISTEMA.../memoria_obra.py`.
- `_SISTEMA.../adaptadores/*.py`; `reglas/CATALOGO_TAJOS.json`; `generador_revisiones.html`; `obras_revisiones.js`.
- Las tres fichas y los conjuntos actuales de `memoria_obra.json`, `prioridades_trabajos.json`, `dudas_pendientes.json`, confirmaciones y sidecars.
- `POST-VENTAS/_SISTEMA/postventas_index.py`; `POST-VENTAS/_SISTEMA/postventas_sync.py`; `MANTENIMIENTOS/_SISTEMA/mantenimientos_index.py`.
- `index.html`; `PORTAL SAGARDE.html`; `APLICACIONES/index.html`; índices/paneles/previews generados.
- `docs/2026-07-28-memoria-diccionario-tajos-alertas-informes.md`; `docs/superpowers/{plans,specs}/*.md`; `.superpowers/sdd/**/*.md`.
- `_SISTEMA/docs/superpowers/specs/2026-08-25-unificacion-revisiones-design.md`; informes de Fases 0 y 2–9; `_SISTEMA/docs/SAGARDE_MOTOR_REVISIONES_GUIA_RAPIDA.md`; `.claude/skills/sagarde-revision/SKILL.md`.
- `_SISTEMA/MOTOR/GUIA_CAMPO_MOBIL.md`; `_SISTEMA/MOTOR/HOJA_DE_RUTA.md`; `_SISTEMA.../LEEME.md`; `_SISTEMA.../PROCEDIMIENTO.md`.
- `VARIOS/TIERRAS/app_informe_tierras.html`; `VARIOS/BATERIAS DE CONDENSADORES/app_informes.html`; `VARIOS/BUSCADOR ELECTRICO/app_buscador_electrico.html`; proyecto personal Python/HTML 2019-2026.




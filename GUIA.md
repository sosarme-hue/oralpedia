# Guía de redacción de Oralpedia

Oralpedia (oralpedia.org) es una enciclopedia de **odontología y salud oral** en castellano y en inglés, con el mismo protagonismo para las dos: cómo es la boca y la salud oral, la **higiene bucodental como sección propia** (higiene en casa y prevención profesional), los síntomas, las enfermedades de la boca (caries, pulpa, encías, mucosa oral, glándulas salivales, cáncer oral y patología de los maxilares, cirugía oral y maxilofacial, implantes, ortodoncia y desarrollo, odontopediatría, prótesis, ATM y dolor orofacial), **la boca y la salud general** (diabetes, corazón, anticoagulantes, antirresortivos, embarazo, cáncer, personas mayores, discapacidad…), las urgencias dentales, pruebas, tratamientos, fármacos, guías, novedades, historia y personajes. Es gemela de Oculopedia, Pediatripedia, Gynecolopedia, Neurolopedia y Cardiolopedia. Autor: **Alejandro Rosàs, médico de familia** con más de 38 años en atención primaria (escribe con la voz de un clínico de primaria que conoce bien la boca y sabe cuándo derivar; nunca se presenta como dentista, higienista ni cirujano maxilofacial). Público: **pacientes y familias**, estudiantes de odontología, de higiene bucodental, de medicina y de enfermería, residentes (MIR de cirugía oral y maxilofacial y de medicina familiar) y profesionales de atención primaria. Lenguaje claro pero riguroso, sin alarmar. Castellano de España. Hoy es **6 de diciembre de 2026**.

Lema: «Conocer la boca. Cuidar la salud.» Principios que la web repite: la web **no diagnostica** ni sustituye una exploración dental (una foto o un cuestionario no sustituyen la exploración ni la radiografía indicada); distingue **cribado** de **diagnóstico**; distingue lo que hace el **dentista u odontólogo** (diagnóstico y tratamiento de dientes, encías y boca), el **higienista dental** (prevención, educación, tartrectomía, sellados, fluoraciones, bajo la supervisión que marque cada país), el **protésico dental** (fabricación de prótesis), el **cirujano oral y maxilofacial** (médico especialista: patología quirúrgica de boca, maxilares y cara, tumores, traumatismos graves, deformidades) y el **médico, el pediatra y la enfermera de familia** (detección de lesiones orales, infecciones con afectación general, factores de riesgo, fármacos que afectan a la boca, derivación); explica **indicaciones, alternativas, riesgos, coste-mantenimiento y seguimiento**, pero **sin pautas ni dosis individualizadas** (remite a la ficha técnica y al profesional); **conservar antes que sustituir**; **antibióticos solo cuando están indicados** (el dolor dental por sí solo no los justifica); cada cifra lleva su **año y su fuente**. La web es independiente: no recomienda clínicas, marcas ni tratamientos comerciales.

Alex pide **máxima calidad científica**: contenidos **muy completos y extensos**, con **fuentes vigentes, pertinentes, fiables y contrastadas**.

**Textos propios.** Redacta de cero; no copies ni parafrasees textos de ninguna web.

El catálogo completo (sección, número, slugs, títulos, grupos e imagen) está en `/home/user/oralpedia/CATALOGO.txt`. **Solo enlaza a fichas del catálogo.**

Modelos del formato (de la gemela Pulmonopedia; léelos antes de empezar: tono, densidad de datos y estructura son el modelo, el contenido debe ser nuevo):
- Enfermedad: `/home/user/oralpedia/tools/EJEMPLO-pulmo-enfermedad.md` (y su versión inglesa `EJEMPLO-pulmo-enfermedad-EN.md`)
- Prueba: `tools/EJEMPLO-pulmo-prueba.md` · Fármaco: `tools/EJEMPLO-pulmo-farmaco.md` · Guía: `tools/EJEMPLO-pulmo-guia.md` · Novedad: `tools/EJEMPLO-pulmo-novedad.md` · Personaje: `tools/EJEMPLO-pulmo-personaje.md`

## Enfoque de atención primaria y de equipo (lo pide Alex)

En cada ficha de problema de salud incluye, cuando aplique:
- **Qué se hace en atención primaria** (anamnesis, inspección de la boca con buena luz y depresor, palpación de cuello y ganglios, valorar fiebre, trismo, disfagia o afectación general, revisar fármacos) y **cuándo derivar**: al **dentista** (normal o preferente), a **cirugía oral y maxilofacial** o a **urgencias hospitalarias** (tabla breve de criterios de derivación). Recuerda la vía de **sospecha de cáncer oral**: toda úlcera, mancha blanca o roja o bulto que no cura en **3 semanas** se deriva para valorar biopsia.
- **El papel del higienista dental** (prevención, educación, mantenimiento) y de **enfermería** (educación, cuidado de la boca en personas dependientes, embarazadas, pacientes oncológicos, residencias).
- **Qué no hacer** (p. ej. no tomar antibióticos «por si acaso» sin drenar ni tratar el foco; no poner aspirina sobre la encía; no aplicar calor en un flemón; no guardar un diente avulsionado en seco ni frotar su raíz; no suspender un anticoagulante por una extracción sin indicación).

## Secciones

| ES | EN | Qué contiene |
|---|---|---|
| boca-y-salud | mouth-and-health | Cómo es la boca (anatomía, dentición, saliva, oclusión) y salud oral y prevención |
| higiene-bucodental | oral-hygiene | Higiene en casa y prevención profesional; la profesión de higienista |
| sintomas | symptoms | Del síntoma al contexto: dolor de muelas, encías que sangran, mal aliento, boca seca, llagas… (orienta, no diagnostica) |
| enfermedades | conditions | Enfermedades de la boca por áreas |
| boca-y-salud-general | mouth-and-body | La boca y el resto del cuerpo; etapas y situaciones especiales |
| urgencias | emergencies | Urgencias dentales, infecciones graves y traumatismos |
| pruebas | tests | Exploración, imagen y otras pruebas |
| tratamientos | treatments | Conservadora, endodoncia, periodoncia, cirugía e implantes, prótesis, ortodoncia, estética y otros |
| farmacos | drugs | Fármacos en odontología |
| guias | guidelines | Sociedades científicas, guías y programas |
| novedades | advances | Avances recientes con sus estudios |
| historia | history | Historia de la odontología |
| personajes | people | Personas que marcaron la odontología |
| preguntas-frecuentes | faq | Dudas habituales |

## Dónde se guarda cada ficha

- Castellano: `/home/user/oralpedia/src/es/<sección ES>/<nº>-<slug ES>.md`
- Inglés: `/home/user/oralpedia/src/en/<sección EN>/<nº>-<slug EN>.md` (mismo número que la española).

Ejemplo: `src/es/enfermedades/01-caries-dental.md` y `src/en/conditions/01-dental-caries.md` (con el número y slug que dé el catálogo).

Crea las carpetas si no existen. No toques ningún otro archivo. No ejecutes el generador (`build.py`) ni uses `/mnt/project-files`.

## Cabecera (front matter)

Exactamente así, una clave por línea, sin comillas, sin líneas en blanco dentro:

```
---
title: Periodontitis
desc: Una o dos frases (máx. ~260 caracteres) que resumen la ficha; salen en las tarjetas, en Google y en el buscador.
img: enferm-periodontitis
img_alt: Texto alternativo breve de la imagen
img_pie: Pie de foto de una frase, genérico.
health: si
grupo: Encías y periodonto
rel: pruebas/sondaje-periodontal-y-periodontograma, tratamientos/raspado-y-alisado-radicular, enfermedades/periodontitis-y-diabetes, guias/guia-s3-de-la-efp-para-la-periodontitis
---
```

- `title`: el del catálogo (puedes acortarlo ligeramente). `img`: la clave del catálogo, tal cual. `img_alt` e `img_pie`: genéricos y prudentes.
- `health: si` en todas las fichas salvo personajes e historia.
- `grupo`: el del catálogo, en el idioma de la ficha.
- `rel`: 3 a 6 fichas relacionadas, siempre con la **ruta española** `sección-es/slug-es`, también en las fichas inglesas.
- No pongas `revisor`, `especialidad` ni `revision` (la revisión clínica independiente queda «pendiente» hasta que se haga de verdad).
- Personajes: en vez de `img_alt`/`img_pie`/`health`, usan `vida` (p. ej. `1678–1761`), `pais`, `campo`, `aporte` (una frase corta), `premio` (o `—`) e `img`. Mira el ejemplo de personaje.

## Recuadro «En resumen» (obligatorio en boca y salud, higiene bucodental, síntomas, enfermedades, boca y salud general, urgencias y novedades; recomendable en el resto)

Justo después de la cabecera, antes del primer `##`:

```
**En resumen**

- **Qué es:** …
- **Cuánto afecta:** … (cifra clave con año y fuente)
- **Síntomas o cómo se detecta:** …
- **Tratamiento y seguimiento:** …
- **Cuándo consultar o ir a urgencias:** …
```

En inglés: `**In brief**` con `What it is`, `How common it is`, `Symptoms or how it is found`, `Treatment and follow-up`, `When to get help`. En síntomas: Qué puede significar · Causas más frecuentes · Signos de alarma · Quién lo valora. En urgencias: Qué es · Qué hacer ya · Qué no hacer · Cuándo ir a urgencias o llamar al 112. En boca y salud y en higiene bucodental: Qué es · Por qué importa · Qué recomiendan las guías · Cuándo consultar. En boca y salud general: Qué relación hay · Qué riesgos tiene · Qué hacer antes del tratamiento dental · Cuándo consultar. En pruebas: Para qué sirve · Cómo se hace · Qué significa el resultado · Limitaciones. En tratamientos y fármacos: Qué es · Para qué se usa · Beneficios y riesgos · Alternativas. En novedades: Qué es · Qué ha demostrado · Estado actual · Qué falta por saber. En historia: Qué pasó · Cuándo y dónde · Quiénes · Qué cambió.

## Enlaces internos

- En el cuerpo, rutas relativas a la **versión española**, también en las fichas inglesas (el generador las convierte):
  - misma sección: `[gingivitis](../gingivitis/)`
  - otra sección: `[sondaje periodontal](../../pruebas/sondaje-periodontal-y-periodontograma/)`
- Entre 8 y 18 enlaces internos por ficha, donde ayuden. Nunca a fichas que no estén en el catálogo (comprueba el slug exacto en CATALOGO.txt).
- Conecta siempre: **síntoma ↔ enfermedad ↔ prueba ↔ tratamiento ↔ fármaco ↔ guía ↔ historia/personaje ↔ pregunta frecuente**, y **odontología ↔ higiene ↔ salud general** cuando proceda (periodontitis y diabetes, anticoagulantes y extracción, antirresortivos y osteonecrosis, embarazo y encías, radioterapia y caries, reflujo y erosión).
- **No** enlaces a Medicapedia, Farmacos.ai ni otras pedias: el generador añade esos recuadros solo.
- Enlaces externos solo a fuentes fiables: Consejo General de Dentistas de España, SEPA (periodoncia), SEOP (odontopediatría), SEDO (ortodoncia), AEDE (endodoncia), SECIB (cirugía bucal), SECOM (cirugía oral y maxilofacial), SEMO (medicina oral), SESPO (salud pública oral), SEPES (prótesis), SEGER (gerodontología), SEDCYDO (dolor orofacial), HIDES (higienistas), FDI World Dental Federation, OMS/WHO (Global Oral Health Status Report 2022, Global Strategy and Action Plan on Oral Health 2023-2030), EFP, AAP, ADA (Center for Evidence-Based Dentistry), AAPD, EAPD, IADT, ICDAS Foundation, IADR, NICE, SDCEP, Delivering Better Oral Health (OHID, Reino Unido), NHS, CDC, NIDCR, Cochrane Oral Health, Ministerio de Sanidad, AEMPS (CIMA), EMA, FDA, PubMed, DOI, revistas (Journal of Dental Research, Journal of Clinical Periodontology, Journal of Periodontology, Periodontology 2000, International Endodontic Journal, Journal of Endodontics, Caries Research, Community Dentistry and Oral Epidemiology, British Dental Journal, JADA, Oral Oncology, Oral Diseases, Dental Traumatology, Clinical Oral Implants Research, Lancet, BMJ, NEJM).

## Estructura y extensión

`##` para secciones y `###` para subsecciones. Tablas en Markdown cuando ayuden (cifras, diagnóstico diferencial, clasificaciones, criterios de derivación, comparaciones de tratamientos, cronologías). Negritas para las ideas clave. La última sección es siempre `## Fuentes` (en inglés `## Sources`), lista numerada.

Cajas destacadas: un párrafo que empiece por `**Señales de alarma**`, `**Acude a urgencias**`, `**Importante**` (en inglés `**Warning signs**`, `**Act immediately**`, `**Important**`) se muestra como recuadro. En problemas de salud y urgencias incluye siempre cuándo consultar y cuándo ir a urgencias. **De inmediato** (urgencias hospitalarias o 112, nunca «el mismo día»): hinchazón que se extiende a ojo, cuello, suelo de la boca o bajo la lengua; dificultad para tragar, respirar o abrir la boca; fiebre alta con mal estado general; diente permanente avulsionado (reimplante en minutos); traumatismo facial con pérdida de conocimiento. **El mismo día**: hemorragia que no cede con presión, traumatismo con mordida que no encaja, absceso localizado sin esos signos. En inglés, si se da un teléfono: «112 in Europe, 999 in the UK, or your local emergency number».

Extensión de la ficha española (la inglesa, equivalente y completa, no un resumen). Alex pide fichas **muy completas**:

- **Enfermedades y urgencias: 1.700-2.500 palabras.** En resumen · Qué es (con la anatomía y la fisiopatología necesarias) · Cuánto afecta (mundo, Europa y España, con año y fuente) · Causas y factores de riesgo · Síntomas · Diagnóstico (exploración y pruebas, enlazadas; clasificación si la hay) y diagnóstico diferencial (tabla) · Tratamiento (opciones con su eficacia según los estudios y sus riesgos, sin dosis) · Qué se hace en atención primaria y cuándo derivar (tabla) · Prevención · Seguimiento y pronóstico · Señales de alarma · Mitos y realidades · Preguntas para la consulta · Fuentes. En urgencias, pon arriba «Qué hacer ya» con pasos claros.
- **Síntomas: 1.300-2.000 palabras.** En resumen · Qué es y cómo describirlo · Causas por frecuencia y gravedad (tabla) · Signos de alarma · Qué preguntará y explorará el profesional · Quién lo valora (dentista, higienista, médico de familia, maxilofacial, urgencias) · Qué puedes hacer mientras · Fuentes.
- **Boca y salud, higiene bucodental, boca y salud general: 1.300-2.100 palabras**, con tablas cuando proceda (cronología de erupción, numeración FDI, cantidad de flúor del dentífrico por edad, intervalos de revisión, qué hacer antes de un tratamiento dental).
- **Pruebas: 1.100-1.800 palabras.** Para qué sirve · Cribado o diagnóstico · Cómo se prepara y cómo se hace · Qué se siente · Resultados y su interpretación general (tabla) · Sensibilidad, especificidad y limitaciones · Riesgos (dosis de radiación comparadas cuando proceda) · Fuentes.
- **Tratamientos y fármacos: 1.200-2.000 palabras.** Qué es · Indicaciones · Cómo actúa o cómo se hace · Eficacia y supervivencia (con estudios y cifras) · Efectos adversos, complicaciones y contraindicaciones · Antes y después · Errores frecuentes · Alternativas (incluida la de no tratar o vigilar) · Situación en España (cobertura pública, AEMPS) cuando la sepas con seguridad · Fuentes.
- **Guías: 900-1.500 palabras.** Quién la publica, edición vigente y año, recomendaciones clave (tabla), cómo usarla, diferencias entre sociedades, enlaces oficiales.
- **Novedades: 1.000-1.600 palabras.** Estudios clave (nombre, año, revista, población, resultado con cifras) · Estado actual (aprobación FDA/EMA, disponibilidad en España) **solo con lo que sepas con seguridad**, con mes y año · Límites · Qué falta por saber.
- **Historia: 1.200-1.900 palabras.** En resumen · Contexto · Cronología (tabla) · Protagonistas · Qué cambió para los pacientes · Sombras (cuando las haya) · Legado hoy · Fuentes (historia de la medicina contrastada: revistas, libros, museos, Wellcome Collection, British Dental Association Museum, Museo de la Odontología del Colegio de Dentistas).
- **Personajes: 700-1.100 palabras.** Quién fue · Su gran aportación · Otras aportaciones · Anécdotas verificadas y mitos desmontados · Controversias si las hubo · Su legado hoy · Fuentes.
- **Preguntas frecuentes: 600-1.000 palabras**, empezando por la respuesta corta.

## Rigor: fuentes vigentes y pertinentes

**Cada ficha cita fuentes vigentes y pertinentes**: la edición en vigor de las guías y documentos de consenso, y los estudios que sostienen lo que se afirma (por ejemplo: GBD 2021 oral disorders, WHO Global Oral Health Status Report 2022, Encuesta de Salud Oral en España 2020 del Consejo General de Dentistas, clasificación AAP/EFP 2017 y guía S3 de la EFP 2020, guías IADT 2020, guía ADA 2019 de antibióticos para dolor e hinchazón dental, AAOMS 2022 sobre osteonecrosis, DC/TMD 2014, revisiones Cochrane Oral Health, ensayos de flúor, selladores, SDF, implantes, etc.), sea cual sea su año. Si existe una actualización, cita la actualización. Usa la búsqueda web con moderación (como máximo 2 búsquedas por ficha: el cupo es compartido) para comprobar cifras recientes y lo que dudes. Si no puedes comprobar algo, no lo inventes: cítalo de forma menos detallada o quítalo.

Referencias de partida (comprueba la edición vigente):
- **España:** Consejo General de Dentistas (Encuesta de Salud Oral en España 2020; Observatorio), SEPA, SEOP, SESPO, Ministerio de Sanidad (cartera común de servicios de salud bucodental y su ampliación desde 2022, Plan de Salud Bucodental), AEMPS (CIMA), INE (Encuesta Europea de Salud), semFYC y SEMERGEN (patología oral en atención primaria), PrevInfad (prevención de la caries en la infancia).
- **Internacional:** OMS (Global Oral Health Status Report 2022; resolución WHA74.5; estrategia y plan de acción 2023-2030), FDI, GBD, EFP/AAP, ADA, AAPD, EAPD (flúor 2019, MIH), IADT 2020, AAOMS 2022, AHA 2021 y ESC 2023 sobre endocarditis, NICE (NG201/CG19 recall interval, PH55 y otras), SDCEP, Delivering Better Oral Health (4.ª ed., 2021, actualizaciones), Convenio de Minamata y Reglamento (UE) 2024/1849 sobre la amalgama, Cochrane Oral Health.
- **Libros:** Lindhe's Clinical Periodontology and Implant Dentistry, Cohen's Pathways of the Pulp, Neville's Oral and Maxillofacial Pathology, Burket's Oral Medicine, Proffit's Contemporary Orthodontics, McDonald and Avery's Dentistry for the Child and Adolescent, Fejerskov and Kidd's Dental Caries.
- Cifras con su fuente y año en el propio texto. No inventes cifras, estudios, DOI ni URL. Si no estás seguro del DOI, cita sin DOI.
- Distingue lo establecido, lo que está en investigación y la desinformación («el embarazo quita un diente», «el flúor es tóxico a las dosis del dentífrico», carbón activado, oil pulling, «los dientes de leche no hay que tratarlos», «la amalgama envenena», «el antibiótico cura el flemón», aspirina sobre la encía, ortodoncia por internet sin control, «la endodoncia causa enfermedades», «hay que quitar siempre las muelas del juicio», «los empastes negros hay que cambiarlos todos»).
- Nunca des consejo médico individual ni dosis personalizadas. Emergencias: **112** en España (en inglés: «112 in Europe, 999 in the UK, or your local emergency number»). Toxicología (ingesta de flúor u otros productos): **Servicio de Información Toxicológica, 91 562 04 20**.
- Lenguaje respetuoso con las personas mayores, con discapacidad o con ansiedad dental; sin culpabilizar; sin promesas imposibles.
- Inglés británico (paediatric, haemorrhage, anaesthesia, tumour, colour, dentine, oedema, GP, A&E, NHS dentist, dental therapist/hygienist), mismo contenido y profundidad que la española, adaptando lo que sea solo de España (menciona la cifra española y añade, si la sabes, la del Reino Unido, con NHS/NICE/SDCEP/Delivering Better Oral Health/Adult Dental Health Survey).

## Imágenes

No hace falta buscar imágenes. Deja `img_alt` e `img_pie` genéricos.

## Al terminar

Ejecuta `python3 /home/user/oralpedia/tools/check.py <tus archivos .md>`: comprueba la pareja ES/EN, la cabecera, que los enlaces `../` apuntan a slugs del catálogo, el recuadro «En resumen» y que la ficha termina con `## Fuentes` / `## Sources`, y cuenta las palabras. Corrige lo que señale.

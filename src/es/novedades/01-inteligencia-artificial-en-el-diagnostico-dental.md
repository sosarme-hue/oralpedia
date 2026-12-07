---
title: Inteligencia artificial en el diagnóstico dental
desc: Programas de aprendizaje profundo que señalan caries, pérdida de hueso o lesiones apicales en las radiografías dentales. Qué han demostrado los estudios y los ensayos, qué está autorizado, sus límites (sesgos, sobretratamiento, privacidad) y por qué la decisión sigue siendo del profesional.
img: noveda-inteligencia-artificial-en-
img_alt: Ilustración de una radiografía dental con zonas resaltadas por un programa informático
img_pie: Los programas de inteligencia artificial marcan en la imagen las zonas sospechosas para que el profesional las revise.
health: si
grupo: Avances recientes
rel: pruebas/radiografia-de-aleta-de-mordida, pruebas/deteccion-de-caries-visual-icdas-y-dispositivos, pruebas/ortopantomografia, pruebas/tomografia-de-haz-conico, enfermedades/caries-dental, novedades/cribado-del-cancer-oral-con-nuevas-tecnologias
---
**En resumen**

- **Qué es:** Programas informáticos basados en **aprendizaje profundo** (redes neuronales entrenadas con miles de imágenes) que analizan radiografías, fotografías o tomografías de la boca y **marcan zonas sospechosas** de caries, pérdida de hueso periodontal, lesiones en la punta de la raíz u otros hallazgos. Funcionan como un **segundo lector**: no diagnostican por sí solos.
- **Qué ha demostrado:** En estudios de laboratorio, su exactitud para detectar caries en radiografías de aleta de mordida es comparable o superior a la media de los dentistas (por ejemplo, sensibilidad del **75 %** frente al **36 %** en el estudio de Cantu y colaboradores, *Journal of Dentistry*, 2020). En el primer ensayo aleatorizado (Mertens y colaboradores, 2021), los dentistas que usaban la ayuda detectaron **más caries incipientes**, pero también propusieron **más tratamientos**.
- **Estado actual:** Desde 2021-2022 la FDA de Estados Unidos ha autorizado varios programas como **productos sanitarios** de ayuda al diagnóstico, y en la Unión Europea existen programas con marcado CE. El **Reglamento europeo de inteligencia artificial** (Reglamento (UE) 2024/1689) los considera de **alto riesgo**, con obligaciones que se aplicarán por fases hasta **agosto de 2027**. Su uso en España es todavía minoritario y privado.
- **Qué falta por saber:** Si mejoran resultados que importan al paciente (menos dientes perdidos, menos dolor, menos coste) y no solo la detección; cómo evitar el **sobrediagnóstico** y los **sesgos** de los datos de entrenamiento; y cómo se reparte la responsabilidad cuando el programa se equivoca.

## Qué es y cómo funciona

La **inteligencia artificial (IA)** en odontología es, en la práctica, sobre todo **visión por ordenador**. Una **red neuronal convolucional** se «entrena» mostrándole miles de radiografías en las que varios dentistas expertos han marcado dónde hay caries, dónde se ha perdido hueso alrededor de los dientes o dónde hay una lesión inflamatoria en la punta de la raíz. El programa aprende patrones de gris, forma y textura y, ante una radiografía nueva, devuelve un **mapa con zonas resaltadas** y, a menudo, una medida (por ejemplo, el porcentaje de hueso perdido).

Conviene distinguir tres cosas:

- **Detección**: señalar algo que puede ser patológico (una sombra compatible con caries entre dos muelas).
- **Clasificación o cuantificación**: decir hasta dónde llega (esmalte o dentina) o cuánto hueso falta.
- **Decisión**: qué hacer con ello. Esta parte **no** la toma el programa; la toma el profesional con el paciente, teniendo en cuenta la exploración, el riesgo de caries y las preferencias de la persona (ver [valoración del riesgo de caries](../../higiene-bucodental/valoracion-del-riesgo-de-caries/)).

Las aplicaciones más estudiadas son:

| Imagen | Qué busca la IA | Grado de desarrollo |
|---|---|---|
| [Radiografía de aleta de mordida](../../pruebas/radiografia-de-aleta-de-mordida/) | Caries interproximales, restauraciones defectuosas, sarro | El más maduro; productos autorizados |
| [Ortopantomografía](../../pruebas/ortopantomografia/) | Pérdida de hueso periodontal, dientes ausentes o incluidos, lesiones apicales, numeración automática | Avanzado; productos autorizados |
| [Radiografía periapical](../../pruebas/radiografia-periapical/) | Lesiones apicales, calidad de la endodoncia | Intermedio |
| [Tomografía de haz cónico (CBCT)](../../pruebas/tomografia-de-haz-conico/) | Lesiones apicales, conducto dentario, segmentación de maxilares para planificar implantes | Intermedio; útil en planificación |
| Telerradiografía lateral | Puntos cefalométricos para ortodoncia | Avanzado (ver [cefalometría](../../pruebas/telerradiografia-lateral-y-cefalometria/)) |
| Fotografía intraoral o del móvil | Caries visibles, gingivitis, lesiones de la mucosa | Experimental |

## Los estudios clave

### Caries en radiografías

- **Cantu y colaboradores** (*Journal of Dentistry*, 2020) compararon una red neuronal con siete dentistas sobre radiografías de aleta de mordida. La red tuvo una exactitud global del **80 %** frente al **71 %** de los dentistas y, sobre todo, una **sensibilidad** muy superior (**75 %** frente a **36 %** de media), a costa de una especificidad algo menor (83 % frente a 91 %). La diferencia era mayor en las **lesiones iniciales del esmalte**, las que más se escapan a simple vista.
- **Mertens y colaboradores** (*Journal of Dentistry*, 2021) hicieron el **primer ensayo aleatorizado**: 22 dentistas valoraron las mismas radiografías con o sin ayuda de la IA. Con la ayuda, el área bajo la curva subió de forma moderada y la sensibilidad mejoró, sobre todo en lesiones de esmalte, sin perder especificidad de forma relevante. Pero los dentistas con IA también **indicaron más tratamientos**, incluidos algunos invasivos en lesiones que podrían haberse vigilado o remineralizado.
- Las **revisiones sistemáticas** (por ejemplo, Mohammad-Rahimi y colaboradores, *Journal of Dentistry*, 2022) recogen exactitudes muy variables según el tipo de imagen y el estudio, y advierten de que la mayoría tiene **riesgo de sesgo** alto o incierto: muestras pequeñas, un solo centro, «patrón de referencia» basado en la opinión de dentistas y no en la histología o la evolución, y poca validación externa.

### Hueso periodontal y lesiones apicales

- **Krois y colaboradores** (*Scientific Reports*, 2019) entrenaron una red para medir la **pérdida de hueso periodontal** en ortopantomografías; su exactitud (en torno al **81 %**) fue similar a la de los examinadores. Puede ayudar a no pasar por alto una [periodontitis](../../enfermedades/periodontitis/), pero **no sustituye** al [sondaje periodontal](../../pruebas/sondaje-periodontal-y-periodontograma/), que sigue siendo la prueba de diagnóstico.
- Varios estudios en **CBCT** han mostrado detección elevada de [periodontitis apical](../../enfermedades/periodontitis-apical/), aunque casi siempre con imágenes de un solo aparato y en condiciones controladas.

### Cáncer oral y lesiones de la mucosa

Se investiga el análisis automático de **fotografías de la mucosa** y de **citologías** para priorizar lesiones sospechosas. Es una línea prometedora para zonas con pocos especialistas, pero hoy **no** sustituye a la [exploración de la mucosa](../../pruebas/exploracion-de-la-mucosa-oral-y-autoexploracion/) ni a la [biopsia](../../pruebas/biopsia-oral/). La regla de las **3 semanas** sigue vigente: toda úlcera, mancha blanca o roja o bulto que no cura en ese plazo se deriva para valorar biopsia (ver [cribado del cáncer oral con nuevas tecnologías](../cribado-del-cancer-oral-con-nuevas-tecnologias/)).

### Modelos de lenguaje

Los **chatbots generales** (modelos de lenguaje) responden preguntas de odontología con soltura, pero los estudios publicados desde 2023 muestran respuestas a veces incorrectas, incompletas o con referencias inventadas. **No** son una herramienta de diagnóstico ni deben usarse para decidir un tratamiento.

## Estado actual

- **Estados Unidos**: desde **2021-2022** la FDA ha autorizado, por la vía 510(k) y como productos sanitarios de ayuda a la detección, varios programas que señalan caries, pérdida de hueso o cálculo en radiografías. Su uso se ha extendido sobre todo en cadenas de clínicas y también lo emplean algunas aseguradoras para revisar reclamaciones, lo que ha generado debate.
- **Unión Europea**: los programas que ayudan al diagnóstico son **productos sanitarios** sujetos al **Reglamento (UE) 2017/745** y necesitan marcado CE. Además, el **Reglamento de inteligencia artificial** (Reglamento (UE) 2024/1689), en vigor desde agosto de 2024, clasifica como **de alto riesgo** los sistemas de IA que forman parte de productos sanitarios; sus requisitos (calidad de los datos, transparencia, supervisión humana, registro) se aplican por fases, y para estos productos hasta **agosto de 2027**.
- **España**: hay programas con marcado CE disponibles en clínicas privadas, normalmente integrados en el software de radiología. No consta su uso sistemático en la atención dental pública. El tratamiento de radiografías y datos de salud está sujeto al Reglamento General de Protección de Datos.
- **Guías**: no hay todavía recomendaciones de sociedades científicas que indiquen usar la IA en la práctica habitual. Existen listas de comprobación para evaluar estudios de IA en odontología (Schwendicke y colaboradores, *Journal of Dentistry*, 2021) y la FDI y la OMS han publicado documentos generales sobre ética y gobernanza de la IA en salud.

**Importante**: un programa que marca una «caries» en la radiografía no significa que haya que empastar. Muchas lesiones iniciales se detienen con [flúor](../../higiene-bucodental/barniz-de-fluor-y-otros-fluoruros-profesionales/), higiene y dieta (ver [remineralización y tratamiento no invasivo de la caries](../../tratamientos/remineralizacion-y-tratamiento-no-invasivo-de-la-caries/)). Si te proponen un tratamiento basado en un hallazgo de la IA, pregunta si la lesión es activa, si llega a la dentina y qué pasaría si se vigila.

## Ventajas posibles

- **Detectar antes** lesiones pequeñas que se escapan al ojo cansado, sobre todo al final de una jornada larga.
- **Coherencia**: el programa da el mismo resultado ante la misma imagen; los dentistas discrepan entre sí y consigo mismos.
- **Comunicación**: las imágenes coloreadas ayudan a explicar al paciente lo que se ve.
- **Formación**: útil para estudiantes y para comparar el propio criterio con el del programa.
- **Medidas objetivas** de hueso periodontal para seguir la evolución.
- **Tareas repetitivas**: numerar dientes, rellenar el [odontograma](../../pruebas/odontograma-y-registro-dental/), segmentar una tomografía para planificar un implante.

## Límites y riesgos

- **Sobrediagnóstico y sobretratamiento**: más sensibilidad significa también más falsos positivos y más lesiones detectadas que nunca habrían progresado. En caries, eso puede traducirse en empastes innecesarios, que inician el ciclo de reposiciones.
- **Sesgos**: un programa entrenado con radiografías de un tipo de aparato o de población puede funcionar peor con otros (niños, personas mayores, restauraciones abundantes, otros sensores).
- **Caja negra**: cuesta saber por qué el programa marca una zona; los mapas de calor ayudan pero no lo explican todo.
- **Sesgo de automatización**: el riesgo de que el profesional confíe demasiado y deje de mirar por sí mismo, o descarte lo que el programa no marca.
- **Responsabilidad**: la decisión clínica y su responsabilidad siguen siendo del dentista.
- **Privacidad y uso comercial de los datos**: las imágenes de salud son datos especialmente protegidos.
- **No mide lo que importa**: casi ningún estudio ha demostrado aún menos dolor, menos extracciones o menos coste para el paciente.
- **Radiación**: la IA no justifica hacer más radiografías; la indicación sigue los criterios de [protección radiológica](../../pruebas/radiacion-en-odontologia-dosis-y-proteccion/).

## Qué significa para pacientes y para atención primaria

- La **exploración clínica** sigue siendo la base: inspección con buena luz, secado del diente, sonda periodontal y, cuando procede, radiografías (ver [detección de caries: visual, ICDAS y dispositivos](../../pruebas/deteccion-de-caries-visual-icdas-y-dispositivos/)).
- El **médico y la enfermera de familia** no necesitan estas herramientas para su papel: detectar lesiones de la mucosa que no curan, encías que sangran en personas con diabetes, boca seca por fármacos, y derivar.
- El **higienista dental** puede usar las imágenes señaladas como apoyo educativo, siempre dentro de sus competencias.
- Tienes derecho a saber si se ha usado un programa de IA en tu diagnóstico y a pedir una explicación del hallazgo.

## Qué falta por saber

- **Ensayos con resultados clínicos**: si el uso de IA reduce la progresión de la caries, la pérdida de dientes o el coste, y no solo aumenta las detecciones.
- **Validación externa** en poblaciones y aparatos distintos, incluidos niños y personas mayores.
- **Umbrales**: cómo ajustar la sensibilidad para no convertir cada sombra en un empaste.
- **Impacto en la equidad**: si mejora el acceso en zonas con pocos dentistas o si solo encarece la atención privada.
- **Marco regulador**: cómo se aplicará en la práctica el Reglamento europeo de IA a los programas dentales y cómo se vigilarán una vez en el mercado.

## Fuentes

1. Schwendicke F, Samek W, Krois J. Artificial intelligence in dentistry: chances and challenges. *Journal of Dental Research*. 2020;99:769-74. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Artificial+intelligence+in+dentistry%3A+chances+and+challenges+Schwendicke+2020)
2. Cantu AG, Gehrung S, Krois J, et al. Detecting caries lesions of different radiographic extension on bitewings using deep learning. *Journal of Dentistry*. 2020;100:103425. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Detecting+caries+lesions+of+different+radiographic+extension+on+bitewings+using+deep+learning+Cantu+2020)
3. Mertens S, Krois J, Cantu AG, Arsiwala LT, Schwendicke F. Artificial intelligence for caries detection: randomized trial. *Journal of Dentistry*. 2021;115:103849. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Artificial+intelligence+for+caries+detection%3A+randomized+trial+Mertens+2021)
4. Mohammad-Rahimi H, Motamedian SR, Rohban MH, et al. Deep learning for caries detection: a systematic review. *Journal of Dentistry*. 2022;122:104115. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Deep+learning+for+caries+detection%3A+a+systematic+review+Mohammad-Rahimi+2022)
5. Krois J, Ekert T, Meinhold L, et al. Deep learning for the radiographic detection of periodontal bone loss. *Scientific Reports*. 2019;9:8495. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Deep+learning+for+the+radiographic+detection+of+periodontal+bone+loss+Krois+2019)
6. Schwendicke F, Singh T, Lee JH, et al. Artificial intelligence in dental research: checklist for authors, reviewers, readers. *Journal of Dentistry*. 2021;107:103610. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Artificial+intelligence+in+dental+research%3A+checklist+for+authors%2C+reviewers%2C+readers+Schwendicke+2021)
7. Reglamento (UE) 2024/1689 del Parlamento Europeo y del Consejo, de 13 de junio de 2024, por el que se establecen normas armonizadas en materia de inteligencia artificial. *Diario Oficial de la Unión Europea*. 2024. [Documento](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
8. Reglamento (UE) 2017/745 del Parlamento Europeo y del Consejo, sobre los productos sanitarios. *Diario Oficial de la Unión Europea*. 2017. [Documento](https://eur-lex.europa.eu/eli/reg/2017/745/oj)
9. World Health Organization. *Ethics and governance of artificial intelligence for health: WHO guidance*. Ginebra: OMS; 2021. [Documento](https://www.who.int/publications/i/item/9789240029200)
10. U.S. Food and Drug Administration. [Artificial Intelligence-Enabled Medical Devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices) (listado actualizado).

*Fuentes revisadas en diciembre de 2026.*

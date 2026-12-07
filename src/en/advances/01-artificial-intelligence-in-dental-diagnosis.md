---
title: Artificial intelligence in dental diagnosis
desc: Deep-learning software that flags caries, periodontal bone loss or periapical lesions on dental radiographs. What the studies and trials have shown, what is authorised, its limits (bias, overtreatment, privacy) and why the decision still rests with the clinician.
img: noveda-inteligencia-artificial-en-
img_alt: Illustration of a dental radiograph with areas highlighted by software
img_pie: Artificial intelligence programs mark suspicious areas on the image for the clinician to review.
health: si
grupo: Recent advances
rel: pruebas/radiografia-de-aleta-de-mordida, pruebas/deteccion-de-caries-visual-icdas-y-dispositivos, pruebas/ortopantomografia, pruebas/tomografia-de-haz-conico, enfermedades/caries-dental, novedades/cribado-del-cancer-oral-con-nuevas-tecnologias
---
**In brief**

- **What it is:** Software based on **deep learning** (neural networks trained on thousands of images) that analyses radiographs, photographs or scans of the mouth and **marks suspicious areas** of caries, periodontal bone loss, lesions at the root tip or other findings. It works as a **second reader**: it does not diagnose on its own.
- **What it has shown:** In laboratory studies, its accuracy for detecting caries on bitewing radiographs is comparable to or better than the average dentist (for example, sensitivity of **75%** versus **36%** in the study by Cantu and colleagues, *Journal of Dentistry*, 2020). In the first randomised trial (Mertens and colleagues, 2021), dentists using the tool found **more early caries**, but also proposed **more treatment**.
- **Current status:** Since 2021-2022 the US FDA has cleared several programs as **medical devices** that assist diagnosis, and CE-marked programs are available in the European Union. The **EU Artificial Intelligence Act** (Regulation (EU) 2024/1689) treats them as **high-risk**, with obligations phasing in until **August 2027**. In Spain and the UK their use is still limited and mostly private.
- **What we still need to know:** Whether they improve outcomes that matter to patients (fewer teeth lost, less pain, lower cost) and not just detection; how to avoid **overdiagnosis** and **bias** from training data; and how responsibility is shared when the software gets it wrong.

## What it is and how it works

**Artificial intelligence (AI)** in dentistry is, in practice, mostly **computer vision**. A **convolutional neural network** is "trained" by showing it thousands of radiographs on which several expert dentists have marked where there is caries, where bone has been lost around the teeth or where there is an inflammatory lesion at the root tip. The program learns patterns of grey level, shape and texture and, faced with a new radiograph, returns a **map with highlighted areas** and often a measurement (for example, the percentage of bone lost).

Three things should be kept apart:

- **Detection**: flagging something that may be abnormal (a shadow consistent with caries between two molars).
- **Classification or quantification**: saying how far it goes (enamel or dentine) or how much bone is missing.
- **Decision**: what to do about it. This part is **not** made by the software; it is made by the clinician with the patient, taking into account the examination, caries risk and the person's preferences (see [caries risk assessment](../../higiene-bucodental/valoracion-del-riesgo-de-caries/)).

The most studied applications are:

| Image | What the AI looks for | Stage of development |
|---|---|---|
| [Bitewing radiograph](../../pruebas/radiografia-de-aleta-de-mordida/) | Interproximal caries, defective restorations, calculus | Most mature; authorised products |
| [Panoramic radiograph](../../pruebas/ortopantomografia/) | Periodontal bone loss, missing or impacted teeth, apical lesions, automatic tooth numbering | Advanced; authorised products |
| [Periapical radiograph](../../pruebas/radiografia-periapical/) | Apical lesions, quality of root canal treatment | Intermediate |
| [Cone beam CT (CBCT)](../../pruebas/tomografia-de-haz-conico/) | Apical lesions, inferior alveolar canal, segmentation of the jaws for implant planning | Intermediate; useful in planning |
| Lateral cephalogram | Cephalometric landmarks for orthodontics | Advanced (see [cephalometry](../../pruebas/telerradiografia-lateral-y-cefalometria/)) |
| Intraoral or smartphone photograph | Visible caries, gingivitis, mucosal lesions | Experimental |

## The key studies

### Caries on radiographs

- **Cantu and colleagues** (*Journal of Dentistry*, 2020) compared a neural network with seven dentists on bitewing radiographs. The network had an overall accuracy of **80%** against **71%** for the dentists and, above all, a much higher **sensitivity** (**75%** versus a mean of **36%**), at the cost of slightly lower specificity (83% versus 91%). The gap was widest for **early enamel lesions**, the ones most easily missed by eye.
- **Mertens and colleagues** (*Journal of Dentistry*, 2021) ran the **first randomised trial**: 22 dentists assessed the same radiographs with or without AI support. With support, the area under the curve rose moderately and sensitivity improved, especially for enamel lesions, without a relevant loss of specificity. But dentists using AI also **recommended more treatment**, including some invasive treatment for lesions that could have been monitored or remineralised.
- **Systematic reviews** (for example, Mohammad-Rahimi and colleagues, *Journal of Dentistry*, 2022) report very variable accuracy depending on the type of image and the study, and warn that most studies have a high or unclear **risk of bias**: small samples, a single centre, a "reference standard" based on dentists' opinion rather than histology or follow-up, and little external validation.

### Periodontal bone and apical lesions

- **Krois and colleagues** (*Scientific Reports*, 2019) trained a network to measure **periodontal bone loss** on panoramic radiographs; its accuracy (around **81%**) was similar to that of the examiners. It may help avoid missing [periodontitis](../../enfermedades/periodontitis/), but it does **not replace** [periodontal probing](../../pruebas/sondaje-periodontal-y-periodontograma/), which remains the diagnostic test.
- Several **CBCT** studies have shown high detection of [apical periodontitis](../../enfermedades/periodontitis-apical/), though almost always with images from a single machine under controlled conditions.

### Oral cancer and mucosal lesions

Automated analysis of **photographs of the mucosa** and of **cytology** is being researched to prioritise suspicious lesions. This is a promising line for areas with few specialists, but today it does **not** replace [examination of the oral mucosa](../../pruebas/exploracion-de-la-mucosa-oral-y-autoexploracion/) or [biopsy](../../pruebas/biopsia-oral/). The **3-week** rule still applies: any ulcer, white or red patch or lump that has not healed within that time should be referred for assessment and possible biopsy (see [new technologies for oral cancer screening](../cribado-del-cancer-oral-con-nuevas-tecnologias/)).

### Language models

**General chatbots** (large language models) answer dental questions fluently, but studies published since 2023 show answers that are sometimes wrong, incomplete or supported by invented references. They are **not** a diagnostic tool and should not be used to decide on treatment.

## Current status

- **United States**: since **2021-2022** the FDA has cleared, through the 510(k) route and as medical devices that assist detection, several programs that flag caries, bone loss or calculus on radiographs. Their use has spread mainly in dental chains, and some insurers also use them to review claims, which has caused debate.
- **European Union**: programs that assist diagnosis are **medical devices** subject to the **Medical Device Regulation (EU) 2017/745** and need a CE mark. In addition, the **Artificial Intelligence Act** (Regulation (EU) 2024/1689), in force since August 2024, classes AI systems that form part of medical devices as **high-risk**; its requirements (data quality, transparency, human oversight, registration) apply in phases, for these products by **August 2027**.
- **Spain**: CE-marked programs are available in private clinics, usually built into radiography software. There is no record of systematic use in public dental care. Handling of radiographs and health data falls under the General Data Protection Regulation.
- **United Kingdom**: AI software as a medical device is regulated by the MHRA (UKCA or CE marking under transitional arrangements). Use in NHS dentistry is still limited.
- **Guidelines**: no scientific society yet recommends routine use of AI in everyday practice. There are checklists for assessing AI studies in dentistry (Schwendicke and colleagues, *Journal of Dentistry*, 2021), and the FDI and WHO have published general documents on the ethics and governance of AI in health.

**Important**: software marking "caries" on a radiograph does not mean the tooth needs a filling. Many early lesions can be arrested with [fluoride](../../higiene-bucodental/barniz-de-fluor-y-otros-fluoruros-profesionales/), oral hygiene and diet (see [remineralisation and non-invasive caries management](../../tratamientos/remineralizacion-y-tratamiento-no-invasivo-de-la-caries/)). If you are offered treatment based on an AI finding, ask whether the lesion is active, whether it reaches the dentine and what would happen if it were monitored.

## Possible advantages

- **Earlier detection** of small lesions that a tired eye misses, especially at the end of a long session.
- **Consistency**: the software gives the same result for the same image; dentists disagree with each other and with themselves.
- **Communication**: coloured images help explain to patients what can be seen.
- **Training**: useful for students and for comparing one's own judgement with the software's.
- **Objective measurements** of periodontal bone to follow progress.
- **Repetitive tasks**: numbering teeth, filling in the [dental chart](../../pruebas/odontograma-y-registro-dental/), segmenting a scan to plan an implant.

## Limits and risks

- **Overdiagnosis and overtreatment**: higher sensitivity also means more false positives and more lesions detected that would never have progressed. In caries, this can lead to unnecessary fillings, which start the cycle of replacements.
- **Bias**: software trained on radiographs from one type of machine or population may perform worse with others (children, older people, many restorations, other sensors).
- **Black box**: it is hard to know why the software marks an area; heat maps help but do not explain everything.
- **Automation bias**: the risk that clinicians trust it too much and stop looking for themselves, or dismiss what the software does not mark.
- **Responsibility**: the clinical decision and its responsibility remain with the dentist.
- **Privacy and commercial use of data**: health images are specially protected data.
- **It does not measure what matters**: almost no study has yet shown less pain, fewer extractions or lower cost for patients.
- **Radiation**: AI does not justify taking more radiographs; indications follow [radiation protection](../../pruebas/radiacion-en-odontologia-dosis-y-proteccion/) criteria.

## What it means for patients and primary care

- **Clinical examination** remains the foundation: inspection with good light, drying the tooth, a periodontal probe and, when indicated, radiographs (see [caries detection: visual, ICDAS and devices](../../pruebas/deteccion-de-caries-visual-icdas-y-dispositivos/)).
- **GPs and practice nurses** do not need these tools for their role: spotting mucosal lesions that do not heal, bleeding gums in people with diabetes, dry mouth caused by medicines, and referring.
- The **dental hygienist or dental therapist** can use flagged images as an educational aid, always within their scope of practice.
- You have the right to know whether AI software has been used in your diagnosis and to ask for an explanation of the finding.

## What we still need to know

- **Trials with clinical outcomes**: whether using AI reduces caries progression, tooth loss or cost, rather than just increasing detections.
- **External validation** in different populations and machines, including children and older people.
- **Thresholds**: how to tune sensitivity so that every shadow does not become a filling.
- **Impact on equity**: whether it improves access in areas with few dentists or merely makes private care more expensive.
- **Regulatory framework**: how the EU AI Act will apply in practice to dental software and how products will be monitored once on the market.

## Sources

1. Schwendicke F, Samek W, Krois J. Artificial intelligence in dentistry: chances and challenges. *Journal of Dental Research*. 2020;99:769-74. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Artificial+intelligence+in+dentistry%3A+chances+and+challenges+Schwendicke+2020)
2. Cantu AG, Gehrung S, Krois J, et al. Detecting caries lesions of different radiographic extension on bitewings using deep learning. *Journal of Dentistry*. 2020;100:103425. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Detecting+caries+lesions+of+different+radiographic+extension+on+bitewings+using+deep+learning+Cantu+2020)
3. Mertens S, Krois J, Cantu AG, Arsiwala LT, Schwendicke F. Artificial intelligence for caries detection: randomized trial. *Journal of Dentistry*. 2021;115:103849. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Artificial+intelligence+for+caries+detection%3A+randomized+trial+Mertens+2021)
4. Mohammad-Rahimi H, Motamedian SR, Rohban MH, et al. Deep learning for caries detection: a systematic review. *Journal of Dentistry*. 2022;122:104115. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Deep+learning+for+caries+detection%3A+a+systematic+review+Mohammad-Rahimi+2022)
5. Krois J, Ekert T, Meinhold L, et al. Deep learning for the radiographic detection of periodontal bone loss. *Scientific Reports*. 2019;9:8495. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Deep+learning+for+the+radiographic+detection+of+periodontal+bone+loss+Krois+2019)
6. Schwendicke F, Singh T, Lee JH, et al. Artificial intelligence in dental research: checklist for authors, reviewers, readers. *Journal of Dentistry*. 2021;107:103610. [PubMed](https://pubmed.ncbi.nlm.nih.gov/?term=Artificial+intelligence+in+dental+research%3A+checklist+for+authors%2C+reviewers%2C+readers+Schwendicke+2021)
7. Regulation (EU) 2024/1689 of the European Parliament and of the Council of 13 June 2024 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act). *Official Journal of the European Union*. 2024. [Document](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
8. Regulation (EU) 2017/745 of the European Parliament and of the Council on medical devices. *Official Journal of the European Union*. 2017. [Document](https://eur-lex.europa.eu/eli/reg/2017/745/oj)
9. World Health Organization. *Ethics and governance of artificial intelligence for health: WHO guidance*. Geneva: WHO; 2021. [Document](https://www.who.int/publications/i/item/9789240029200)
10. U.S. Food and Drug Administration. [Artificial Intelligence-Enabled Medical Devices](https://www.fda.gov/medical-devices/software-medical-device-samd/artificial-intelligence-and-machine-learning-aiml-enabled-medical-devices) (updated list).

*Sources reviewed in December 2026.*

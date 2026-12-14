# PreCheck

**Catch scholarship document errors before you submit.**

> Status: idea stage, for iQOO Builders Cup India 2026. No app code yet.
> Track: FinTech and Commerce (financial inclusion).

## The problem

Scholarship applications can be delayed or rejected when details don't match
across documents. Students often find out only after submitting.

Name or detail mismatches have been [reported as the most common cause of
rejection](https://news.careers360.com/bihar-post-matric-nmms-sholarship-late-medhasoft-online-application-portal-verification-students-school-documents-required)
on Bihar's scholarship portals.

## Who it's for

Students preparing a scholarship application on their own phone.

## What PreCheck does

1. **Scan** each document with the camera.
2. **Read** the key fields on the device.
3. **Compare** names, parents' names, dates and certificate validity.
4. **Explain** what to fix, in text and voice.

Every field gets one of three results: **Match**, **Mismatch** or **Unclear**.

## The hard part: Indian names

Plain string comparison is not enough. Examples (made up):

| Document A | Document B | Challenge |
|---|---|---|
| K. Arun | Arun Kumaresan | Initial may stand for a father's name |
| Priya Lakshmi S | S. Priyalakshmi | Word order and spacing |
| Mohammed Irfan | Mohamed Irfan | Spelling variation |

A likely variation is not proof of a match. When PreCheck can't be sure,
it says **Unclear** and asks the student to verify.

## Architecture

```mermaid
flowchart LR
  A[Camera] --> B[On-device OCR]
  B --> C{Reading reliable?}
  C -- No --> D[Unclear: rescan or verify]
  C -- Yes --> E[Matching rules]
  E --> F[Match or Mismatch]
  F --> G[Next step in text and voice]
```

The rules make the match decision. The AI reads the documents.

## Screen sketches

```text
+------------------+  +------------------+  +------------------+
|  SCAN            |  |  RESULTS         |  |  HOW TO FIX      |
|                  |  |                  |  |                  |
|  [camera view]   |  |  Name   MISMATCH |  |  Names differ on |
|                  |  |  DOB    MATCH    |  |  two documents.  |
|  Marksheet 1/3   |  |  Income UNCLEAR  |  |  Check with the  |
|      ( O )       |  |  [view source]   |  |  issuing office. |
+------------------+  +------------------+  +------------------+
```

## Why on the phone

- Identity and income documents are sensitive, so they are processed offline.
- No upload or internet connection is needed for checks.

## Planned stack

| Part | Choice |
|---|---|
| App | Kotlin, Jetpack Compose |
| Camera | CameraX |
| OCR | MiniCPM-OCR (to be tested on Android) |
| Reading check | MiniCPM-OCR Jev (to be tested) |
| Fallback OCR | ML Kit |
| Voice | Android Text-to-Speech |

## Prototype plan

| Date | Goal |
|---|---|
| 16 December | Test OCR options on a phone |
| 17 December | Camera capture and field extraction |
| 18 December | Name and date matching rules |
| 19 December | Results screen and voice guidance |
| 20 December | Testing and demo video |

**Scope:** one scholarship, three English-language document types,
dummy documents only.

## How we'll measure it

- Fields read correctly
- Real mismatches caught
- False alarms and false matches
- Time per document

## Limits and risks

- PreCheck does not guarantee that an application will be accepted.
- It does not verify whether a document is genuine.
- MiniCPM-OCR and Jev may be too slow or large for some phones.

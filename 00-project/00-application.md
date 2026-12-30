---
name: "Abdellatif Rabah Gherbi"
neptun: "AM0MKL"
project_id: "2026-LG-01"
project_title: "Multitrack Podcast Video Editor"
supervisor: "Gergely Laborci"
---

# Project Application

## Project

**2026-LG-01 — Multitrack Podcast Video Editor**

**Supervisor:** Gergely Laborci

## Motivation

I would like to work on this project because I am interested in practical software development and building applications that combine modern desktop technologies with audio and video processing.

Podcast production often involves independent audio and video recordings captured by multiple devices. These recordings may have different starting times, technical properties, and durations, making synchronisation and editing unnecessarily complicated.

This project particularly interests me because it addresses a real-world challenge and involves developing a complete software solution, from user interaction and persistent data management to media synchronisation, timeline editing, preview, and local rendering.

I am especially interested in designing a non-destructive multitrack editing workflow that allows users to organise recordings by participant, synchronise sources using a shared project timeline, and manage editing decisions consistently throughout the application.

I would also like to explore how JavaScript or TypeScript, desktop application frameworks, database technologies, and media-processing tools can be combined to create an efficient, accessible, and reproducible editing experience.

Where feasible, I would like to investigate signal-based automatic synchronisation and editing assistance as potential extensions to the required functionality.

Through this project, I aim to strengthen my knowledge of:

- Application architecture, by keeping the timeline rules separate from the interface, storage, and media processing.
- Audio and video processing, including media inspection, mixing, framing, and encoding.
- Multimedia synchronisation, by relating independent recordings to one shared project clock.
- Persistent data management, so that a saved project can be restored with all its editing decisions.
- User-interface design for timeline editing by users with limited video-editing experience.
- Software validation and testing, using recordings for which the correct result is known in advance.

## Project Objectives

The main objective is to develop a desktop application that enables users to:

- Register, authenticate, and manage their podcast editing projects.
- Import audio and video recordings from multiple sources.
- Access usable audio streams embedded in video recordings.
- Assign media sources to individual participants.
- Synchronise recordings manually using a common zero point and a shared project timeline.
- Remove unwanted sections of recorded conversations non-destructively.
- Select visible video tracks and audible audio tracks.
- Mix multiple audio tracks with adjustable gain.
- Configure default video pan–zoom transformations and timeline-specific overrides.
- Preview the edited composition.
- Render and export the final video or voice-only audio locally.
- Save and reopen projects without losing synchronisation data or editing decisions.
- Identify invalid editing decisions and provide meaningful error messages.

An additional objective is to investigate suitable client-side media-processing approaches and justify the selected technologies, data model, preview pipeline, and rendering strategy.

## Expected Outcome

The expected outcome is a functional, version-controlled desktop application that simplifies the preparation of multitrack podcast recordings and produces a synchronised, edited video or voice-only composition.

The application should preserve original source recordings and store editing decisions persistently, allowing users to reopen projects and reproduce their intended compositions.

Media preview and rendering will take place on the client device.

The proposed implementation will be evaluated through controlled testing of synchronisation, editing accuracy, project persistence, rendering behaviour, and error handling.

The project will focus on podcast content editing rather than general-purpose video post-production. Intro and outro production, advanced visual effects, and professional post-production workflows are outside the central scope.

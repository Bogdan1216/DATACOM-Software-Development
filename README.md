# Datacom Software Development Job Simulation

This repository contains my completed work for the **Datacom Software Development Job Simulation** on [Forage](https://www.theforage.com/), completed on **3 August 2026**.

The simulation provided experience with the way a software development team reviews an existing application, investigates defects, communicates findings, and plans improvements. I worked with a React-based Cinema Finder application that displays cinema locations across Australia and New Zealand.

## My contribution

The application was provided as an existing codebase. My task was to understand its structure, reproduce the reported problems, identify their root causes, and implement targeted corrections.

During the simulation, I:

- reviewed the application and its existing implementation;
- investigated and fixed **three bugs** in the codebase;
- used root cause analysis to correct the underlying logic rather than only treating visible symptoms;
- checked data-processing and application behaviour after the changes;
- used the existing automated tests to validate cinema totals and franchise breakdowns; and
- considered possible future improvements to the application.

This work strengthened my ability to enter an unfamiliar codebase, trace behaviour across components and data modules, make focused changes, and communicate the outcome clearly.

## Application overview

Cinema Finder allows users to:

- browse cinemas located in Australia and New Zealand;
- filter cinemas by country and franchise;
- view cinema locations on an interactive map;
- switch between MapLibre and Leaflet map implementations;
- locate the nearest cinemas using browser geolocation; and
- select a cinema from the list and navigate to its position on the map.

## Technologies used

- React 18
- JavaScript and JSX
- Material UI
- React Router
- MapLibre GL and Leaflet
- Turf.js
- Lodash
- Jest and React Testing Library
- Git and GitHub

## Skills demonstrated

- Root cause analysis
- Debugging and defect resolution
- Software evaluation
- Critical thinking
- Working with an existing codebase
- Development tools and version control
- Automated testing
- Written communication

## Run the project locally

### Prerequisites

- [Node.js](https://nodejs.org/)
- npm or [Yarn](https://yarnpkg.com/)

### Installation

```bash
npm install
npm start
```

The development server will start the application and reload it when source files change.

### Tests

```bash
npm test -- --watchAll=false
```

## Certificate of completion

The original certificate is also available as [completion_certificate.pdf](completion_certificate.pdf).

![Datacom Software Development Job Simulation certificate](public/datacom-forage-certificate.png)

## About the programme

The Datacom virtual job simulation gave me practical insight into software review and debugging in a professional development context. Completing it confirmed my interest in solving complex software problems and contributing within a collaborative software development team.

> This repository documents an educational job simulation completed through Forage. It is not an official Datacom product.

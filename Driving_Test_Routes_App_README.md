
# Driving Test Routes App (US Edition)

Fixed, highway-free DMV test routes with turn-by-turn playback and Mapbox rendering.

---

## Project Overview

This application provides structured driving test practice routes for all 50 US states and approximately 2,600 DMV test centres.

Each test centre includes:
- 8 fixed routes
- Approx. 4 miles each
- Balanced left/right turn density
- No highway segments
- Static geometry (routes do NOT change with traffic)

Routes are pre-generated and stored, ensuring consistency and cost control.

---

## Core Architecture

Route Generation (Offline)
    ↓
OSM / OSRM Filtering (Highway Removal + Turn Density Validation)
    ↓
Static Polyline Storage
    ↓
Mapbox Rendering (Mobile App)
    ↓
Turn-by-Turn Playback Engine

---

## Key Features

- Google / Apple Sign-In
- State Selection (50 States)
- DMV Test Centre Selection (~2,600 locations)
- 8 Fixed Routes Per Centre
- Mapbox Route Rendering
- Turn-by-Turn Navigation Simulation
- Left/Right Turn Counts
- Highway-Free Validation
- Offline-Friendly Map Tiles (Optional)
- Scalable Route Data Model

---

## Technology Stack

Mobile: Flutter (iOS + Android single codebase)
Maps: Mapbox SDK
Routing Engine (Preprocessing Only): OSRM / OSM
Backend (Optional): Firebase or Node.js
Database: PostgreSQL / Firestore
Auth: Google + Apple Sign-In

---

## Route Data Model

State
- id
- name

TestCentre
- id
- state_id
- name
- latitude
- longitude

Route
- id
- centre_id
- route_number (1–8)
- polyline_geometry
- distance_miles
- left_turn_count
- right_turn_count
- highway_flag (always false)
- created_at

---

## Route Generation Logic

1. Select DMV centre coordinates
2. Generate radial directional seeds (8 compass directions)
3. Construct looped paths (~4 miles)
4. Filter out highway-class roads
5. Validate:
   - Distance 3.8–4.2 miles
   - Minimum turn threshold
   - Balanced direction coverage
6. Store encoded polyline permanently

Routes remain fixed after approval.

---

## Scalability Plan

- Batch generation per state
- Admin validation before publishing
- Modular data structure
- No live routing recalculation
- Cost-controlled Mapbox usage

---

## Deployment Roadmap

Phase 1 – Core Data Architecture  
Phase 2 – Mobile App Development  
Phase 3 – Route Expansion (All States)  
Phase 4 – Store Submission  

Estimated Timeline: 10–12 Weeks

---

## Demo

Interactive demo includes:
- Welcome screen
- State picker
- Test centre selection
- Route viewer
- Navigation simulation

---

## Cost Control Strategy

- No Google Maps dependency
- No live traffic routing
- Pre-generated static routes
- Mapbox rendering only

---

## Repository Structure

lib/
  ├── main.dart
  ├── screens/
  ├── services/
  ├── models/
  ├── route_engine/
android/
ios/

---

## Production Notes

- Routes are deterministic and fixed
- Navigation is playback-based, not live recalculation
- Designed for long-term scalability across ~20,800 total routes


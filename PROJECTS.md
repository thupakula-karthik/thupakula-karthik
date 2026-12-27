# Engineering Projects — Thupakula Karthik

> A documentation-first overview of selected engineering projects. This page describes the problem, concept, major features, technologies and engineering learning behind each project. It is not a source-code distribution page, and live deployment availability is not required to understand the work.

## Project Index

| Project | Domain | Main focus |
|---|---|---|
| [AgriMitra](./projects/agrimitra/README.md) | Agriculture / Web / AI | [Visual project case study](./projects/agrimitra/README.md) · Farmer-focused digital services |
| [Telangana Bus Tracker](#2-telangana-bus-tracker) | Transport / Data / Web | Route, stop and journey exploration |
| [DriveGuard](#3-driveguard--vehicle-safety-and-telemetry) | Embedded / Automotive IoT | Vehicle safety and telemetry |
| [Smart Network Navigator](#4-smart-network-navigator) | Embedded / GPS / Cellular | Location-aware connectivity |
| [Smart Meter](#5-smart-meter) | Embedded / Energy IoT | Electrical energy monitoring |
| [Smart Agriculture System](#6-smart-agriculture-system) | Agriculture / IoT / Solar | Field monitoring and automation |
| [Student Attendance & Risk Analysis](#7-student-attendance-and-risk-analysis) | Computer Vision / Data | Attendance tracking and risk insights |

---

## 1. AgriMitra — Smart Agriculture Platform

**Project idea:** A farmer-focused platform designed around the needs of Telangana farmers.  \n**Visual case study:** [Open the AgriMitra project README](./projects/agrimitra/README.md) for architecture diagrams, user workflows and a structured feature overview.

**Problem being addressed:** Farmers may need to consult multiple sources for crop-health guidance, weather information, market prices and peer support. AgriMitra brings these services together in one accessible platform.

**Planned/current feature areas:**
- AI CropDoctor: upload a crop image to receive possible disease suggestions.
- Weather updates: current conditions and a five-day forecast.
- Mandi market prices: crop prices from available market data.
- AgriConnect: community space for farmer questions, experiences and tips.
- Diagnosis history and farmer dashboard.

**Technology focus:** Next.js, React, TypeScript, FastAPI, Supabase and AI/API integration.

**Engineering concepts:** Full-stack application design, authentication, database-backed features, image handling, API integration and farmer-centred product design.

**Status note:** This documentation describes the project concept and implemented feature areas. Availability of a live deployment may vary.

## 2. Telangana Bus Tracker

**Project idea:** A Telangana-focused public-transport exploration and journey-planning application.

**Problem being addressed:** Passengers need a convenient way to explore bus routes and stops and understand possible journeys using transport data.

**Feature areas:**
- Search for routes and stops.
- Explore bus services and stop information.
- Find nearby stops using location features.
- Explore journey options using available transport datasets.

**Technology focus:** Next.js, TypeScript, Tailwind CSS, GTFS data and route-planning logic.

**Engineering concepts:** Working with structured transport datasets, search, geolocation, data processing and journey-planning logic.

**Status note:** Route coverage and journey results depend on the availability and quality of source transport data. This page is a project explanation, not a live-service guarantee.

## 3. DriveGuard — Vehicle Safety and Telemetry

**Project idea:** An ESP32-based vehicle safety concept with connected telemetry monitoring.

**Problem being addressed:** Vehicle-related sensor and status information can be collected by an embedded device and presented through a connected monitoring interface.

**Feature areas:**
- Embedded data collection.
- Vehicle-related telemetry monitoring.
- Connectivity between the device and a web dashboard.

**Technology focus:** ESP32, IoT, sensor data and web-dashboard integration.

**Engineering concepts:** Microcontroller programming, sensor interfacing, communication, telemetry and hardware–software integration.

## 4. Smart Network Navigator

**Project idea:** An embedded system combining positioning and cellular communication for location-aware monitoring.

**Main components:** ESP32-S, NEO-M8N GPS module, A7670C cellular module and SD-card storage, with Blynk and WhatsApp-based connectivity.

**Feature areas:**
- Obtain location information through GPS.
- Use cellular connectivity for remote communication.
- Store relevant data locally.
- Provide connected monitoring and notifications.

**Technology focus:** ESP32, GPS, cellular communication, SD storage and IoT connectivity.

**Engineering concepts:** Serial communication, GPS data handling, cellular modem integration, embedded data logging and connected-device design.

## 5. Smart Meter

**Project idea:** An IoT-based energy-monitoring system using an ESP32 and energy-measurement hardware.

**Feature areas:**
- Read electrical measurements from a metering module.
- Process readings using an embedded controller.
- Present energy-related information through a monitoring interface.

**Technology focus:** ESP32, PZEM-004T, embedded programming and monitoring-dashboard concepts.

**Engineering concepts:** Electrical measurement, serial communication, sensor/module interfacing and IoT monitoring.

## 6. Smart Agriculture System

**Project idea:** A smart agriculture concept combining field sensing, automation and solar power.

**Feature areas:**
- Sensor-based field monitoring.
- Irrigation or other agriculture-related automation.
- Solar-powered operation as part of the system concept.

**Technology focus:** IoT, microcontrollers, sensors, automation and solar power.

**Engineering concepts:** Sensor integration, control logic, power considerations and practical agricultural automation.

## 7. Student Attendance and Risk Analysis

**Project idea:** A student attendance system using facial-recognition concepts, with analysis intended to help identify attendance-related risk patterns.

**Feature areas:**
- Facial-recognition-based attendance workflow.
- Student attendance record management.
- Analysis of attendance patterns to support early identification of potential concerns.

**Technology focus:** Python, Flask, PostgreSQL and computer vision.

**Engineering concepts:** Computer vision, database design, web application workflows and data analysis.

---

## Engineering Approach

Across these projects, my focus is on:
- Understanding the real-world problem before selecting technologies.
- Learning the fundamentals of electronics, embedded systems and software.
- Connecting hardware, communication modules, APIs and user interfaces.
- Testing individual components and improving the system step by step.
- Documenting design decisions, limitations and lessons learned honestly.

## Note on Demonstrations and Source Code

This page is intended as a public project portfolio and documentation index. It does not distribute project source code. Some projects may not have a continuously available public demo; deployment availability is separate from the project design and engineering work.

For project-specific questions or collaboration, connect through [LinkedIn](https://www.linkedin.com/in/karthikkucet/).

# DiapasonDesk
> Because your 1847 Cavaillé-Coll deserves better than a sticky note on the console

DiapasonDesk is the only SaaS platform built from the ground up for pipe organ lifecycle management. It tracks every tuning session, pressure variance, and voicing appointment across your entire instrument fleet and tells you what's going wrong before you get the emergency call. Churches, conservatories, and concert halls lose tens of thousands of dollars a year on reactive maintenance that this software eliminates entirely.

## Features
- Full tuning log history with per-rank deviation tracking and humidity correlation overlays
- Wind chest pressure monitoring across up to 847 discrete toe board zones per instrument
- Native sync with organ builder scheduling platforms so nothing falls through the cracks
- Predictive alert engine that flags principal chorus drift 90+ days before it becomes a crisis
- Concert hall multi-instrument fleet view — every pipe organ in your portfolio, one dashboard

## Supported Integrations
Salesforce, ChurchTrac, PipeBuilder Pro, Stripe, VoiceLog API, OrganoSync, Twilio, Google Calendar, HumidityCore, BuilderNet, PresSync, Calendly

## Architecture
DiapasonDesk runs on a distributed microservices architecture deployed across containerized nodes on AWS, with each instrument's telemetry stream handled by an isolated ingestion service that feeds into a central MongoDB cluster optimized for high-frequency transactional pressure writes. The alert engine runs as a standalone service on a sub-50ms polling loop, pulling from Redis as the long-term historical store for all voicing and tuning records going back to instrument commissioning. Every layer is stateless. Every layer is independently scalable. I designed it this way because the data deserves it.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
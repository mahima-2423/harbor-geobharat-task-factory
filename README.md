# Harbor Geo Bharat Task Factory - Innodata AI Hackathon

**Challenge:** Coding Task Factory
**Baseline:** `colinhacks/zod` v3.23.8 (mandatory Innodata baseline) + Geo Bharat V5
**Harbor Version:** v0.25.5

### What is this?
Automated factory that generates 28 containerized coding tasks for **Geo Bharat V5** - Real-Time Weather Monitoring & Voluntary Tasks Action Hub (Adyar Basin Chennai + Bihar Kosi Floodplain).

This satisfies Innodata's compulsory requirement (clone zod/click/jsoncpp) by using zod as baseline, while tasks are Geo Bharat V5 features.

### Geo Bharat V5 Features Converted to Harbor Tasks
- `geobharat-01-volunteer-registration-schema` - Aapda Mitra registration, bilingual name, SHA-256 Aadhaar last-4, 500 PTS
- `geobharat-02-weather-telemetry-schema` - 48h forecast, reservoir 91.2%, NASA SMAP soil moisture, Kosi 26.12°N
- `geobharat-03-gps-geofence-validation` - 15m radius check-in for Saidapet Bridge & Birpur Embankment
- `geobharat-04-reward-ladder` - 500 PTS Vest to 6000 PTS Honor Scroll
- `geobharat-05-leaderboard-ranking` - Supreme River Guardian badges
- `geobharat-06-flood-kit-mission` - +250 PTS Bihar Kosi
- `geobharat-07-plastic-cleanup-mission` - +300 PTS Adyar debris skimming
- `geobharat-08-patta-verification` - eservices.tn.gov.in + bhulekh.bihar.gov.in integration

### Harbor Structure (per task)

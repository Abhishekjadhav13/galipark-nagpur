# GaliPark — Zero-App Side-Lane Parking Network for Nagpur

**Junction 2027 (Advantage Vidarbha) — Problem Statement 1: Hidden Parking in Nagpur's Side Lanes**  
**Team:** CLARIONS  
**Live Demo:** 
https://sites.google.com/view/galipark-nagpur-side-lane-park/full-page-embed

---

## The Problem
On Nagpur's busiest commercial stretches (Sitabuldi, Dharampeth, and Sadar), vehicles pile up along main-street kerbs during peak hours, narrowing the carriageway and choking traffic. Meanwhile, legal and safe parking sits empty just metres away in connected side lanes. Drivers avoid these lanes because the spaces are invisible, lack live availability updates, and feel risky due to fear of towing or disputes with residents.

## The Solution
**GaliPark** unlocks Nagpur's hidden side-lane parking without requiring complex app downloads or expensive street sensors:

1. **Physical Visibility & Trust:** NMC-verified green directional signage at main-street junctions and colour-coded kerbs (**Green** for legal bays, **Red** for residential gates/no-parking).
2. **Zero-App Discovery:** Drivers scan a junction QR code or message a WhatsApp bot to view the nearest verified side lanes, live status (**Open / Filling Fast / Full**), walking distance, and 1-tap Google Maps navigation.
3. **Zero-Hardware Live Updates:** Nearby side-lane shopkeepers and guards act as **Parking Partners**, updating lane occupancy with a single tap, backed by quick crowdsourced driver check-ins.

## Prototype Features (`index.html`)
- **Find Parking (Driver View):** Filter by area (Sitabuldi, Dharampeth, Sadar) and vehicle type (2W / 4W), open Google Maps directions, and submit crowdsourced availability confirmations.
- **WhatsApp Bot Simulator:** Interactive 2-tap zero-app chat synced with live lane status.
- **Partner Update Portal:** 1-tap **Open / Filling / Full** controls for side-lane shopkeepers that update the entire app in real time.
- **Pilot Impact & Junction Sign Preview:** 4-week Sitabuldi micro-pilot KPIs, phased rollout plan, and a physical street sign + QR preview.

## Rollout & Impact Measurement
- **Phase 1 (Weeks 1–4):** Micro-pilot on a 500m Sitabuldi stretch + 5 connected side lanes.
- **Phase 2 (Months 2–4):** Expand across Sitabuldi, Dharampeth, and Sadar with Google Maps integration.
- **Phase 3 (Months 5+):** Plug lightweight AI computer vision into existing Smart City/shopfront CCTV cameras for automated occupancy counts.
- **Success Metrics:** Reduction in peak-hour main-street kerbside parking (via weekly photo audits), shorter average parking search time, and improved main-road traffic flow.

## Tech Stack
- Single-file **HTML5, CSS3, and Vanilla JavaScript** (zero build step, mobile-first, fast load on low-bandwidth connections).

## How to Run Locally
1. Clone or download this repository.
2. Open `index.html` in any web browser.

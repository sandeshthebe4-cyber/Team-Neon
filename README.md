# Team Neon: SAFABIN Waste Management

**Less waste. Cleaner communities.**

SAFABIN is a community website for reducing waste in homes and streets. It helps people identify their waste, learn how to reuse it, and arrange for scrap to be sold or picked up. It is all in one HTML file and works on phones and PCs.

## Problem

1. **Everything gets mixed together at home.** Mixed waste is dirty and harder to recover.
2. **Weak infrastructure and mixed pickup.** Waste separated at home may be mixed again during collection.
3. **Overwhelmed landfills and environmental damage.** Mixed waste fills landfills and pollutes soil, water and air.
4. **Health, social conflict and high costs.** Poorly managed waste can spread disease, cause disputes and cost more to handle.

## What's On It

| Page | What it does |
|---|---|
| Front page and About us | Introduce the initiative and lead into the app |
| Home | Shows the main message |
| Scan it | AI looks at the live camera or a photo, sorts items into Compost, Plastic, Paper, Glass, Metal or Other, and suggests ways to reuse them |
| Reports | Turns your scans into a pie chart, summary, 7-day view, most scanned items and a downloadable log |
| Pickup | Take a location-stamped photo, list scrap with estimated prices in rupees, pin your location on a map, and message a scrap buyer or request a truck |
| Messages | A sample chat only. Nothing is actually sent |
| Profile and accounts | Sign up or log in with a phone number and password, one account per number |

## How It Works

1. Sign up or log in with your phone number.
2. Open **Scan it** and use the camera or choose a photo.
3. The AI sorts the item and suggests how to reuse it.
4. Check **Reports** to see what you have scanned.
5. Open **Pickup** to list your scrap, pin your location and contact a buyer or request a truck.

## How to Run It

1. Download this repository.
2. Open a terminal in the folder that contains `index.html`.
3. Run `python -m http.server 8000`
4. Open `http://localhost:8000` and allow camera and location access.

## Built With

- HTML, CSS and JavaScript
- AI tools used during development: ChatGPT, Claude, Gemini and Antigravity

## Limitations

- AI sorting can be wrong, so check the result.
- Prices are estimates. Confirm them with your buyer.
- The Messages page is a demonstration.
- Figures marked as samples on the site are not real measurements.

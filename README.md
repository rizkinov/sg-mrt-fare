# Singapore MRT Fare Calculator

A web application that calculates MRT fares between stations in Singapore's Mass Rapid Transit system. Users can select starting and destination stations on an interactive map to calculate the fare for their journey.

## Features

- Interactive map of Singapore's MRT network
- Station selection by clicking on the map or using dropdown menus
- Filter stations by MRT line
- Automatic fare calculation based on distance between stations
- Card (SimplyGo) fares effective 27 December 2025 — standard/cash single-trip tickets were discontinued in March 2022
- Fares from 26 December 2026 (official data.gov.sg table, from the PTC Fare Review Exercise 2026), switched in the browser at 00:00 Singapore time, with a toggle to view either period
- Station network as of 12 July 2026, including Circle Line Stage 6, the East-West Line to Tuas Link, the Changi Airport branch and Punggol Coast, plus Bedok South, Sungei Bedok and Xilin from 26 December 2026
- Responsive design for mobile and desktop

## Technologies Used

- Next.js
- React
- TypeScript
- Leaflet for interactive maps
- Tailwind CSS for styling

## Getting Started

### Prerequisites

- Node.js 14.x or later
- npm or yarn

### Installation

1. Clone the repository
   ```
   git clone https://github.com/rizkinov/sg-mrt-fare.git
   cd sg-mrt-fare
   ```

2. Install dependencies
   ```
   npm install
   # or
   yarn install
   ```

3. Run the development server
   ```
   npm run dev
   # or
   yarn dev
   ```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Data

- `public/data/lta_fare_data*.json` are generated from the CSVs beside them: `node scripts/gen_fares.js`
- `public/data/station_distances.json` is generated from the station data: `node scripts/gen_distances.js`
- Check the fare logic against the official tables: `npx tsx scripts/check-fares.ts`

## Deployment

This project is deployed on Vercel. Any changes pushed to the main branch will automatically trigger a new deployment.

## License

MIT 
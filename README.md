# TerraTrends

A map that ranks Georgia counties as locations for a business. Given a sector, revenue, employee count, founding year, and forecast horizon, it scores each county from employment, wage, and income data, combined with national business survival rates from the Bureau of Labor Statistics.

The scores are computed in the browser by `src/lib/scoreEngine.ts`, a TypeScript port of the Python model in the [`analysis`](https://github.com/Gustavo-Galvao-e-Silva/TerraTrends) submodule. The interface is built with React, Leaflet, and Recharts, and is deployed at [terratrends.vercel.app](https://terratrends.vercel.app).

## Run

The county data is read from the submodule, so clone it as well.

```sh
git clone --recurse-submodules https://github.com/satvikprasad/terratrends
cd terratrends
npm install
npm run dev
```

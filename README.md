<p align="center">
  <img src="assets/readme/logo.svg" width="56" height="56" alt="Trapar Waves">
</p>

# @trapar-waves/react-three-maplibre

![npm version](https://img.shields.io/npm/v/@trapar-waves/react-three-maplibre)
![npm dm](https://img.shields.io/npm/dm/@trapar-waves/react-three-maplibre)
![License](https://img.shields.io/github/license/Trapar-waves/react-three-maplibre)
![GitHub last commit](https://img.shields.io/github/last-commit/Trapar-waves/react-three-maplibre)
![GitHub Actions Workflow Status](https://img.shields.io/github/actions/workflow/status/Trapar-waves/react-three-maplibre/release.yml)
![Renovate](https://img.shields.io/badge/renovate-enabled-blue)

[中文](./readme/README-CN.md) | [日本語](./readme/README-JP.md) | [Русский язык](./readme/README-RU.md)

> 3D map template combining React Three Fiber, MapLibre, and AntV L7.

![React Three MapLibre](assets/readme/hero.svg)


## 🚀 Live demo

[trapar-waves.github.io/react-three-maplibre](https://trapar-waves.github.io/react-three-maplibre/)

![Features](assets/readme/headers/features.svg)

- **Geospatial Visualization:** Combines `@antv/l7` and `maplibre-gl` for powerful geospatial data rendering with custom map layers.
- **3D Rendering with React:** Leverages `@react-three/fiber` and `@react-three/drei` to integrate Three.js into a React-based workflow for declarative 3D scene management.
- **Customizable UI Integration:** Offers seamless integration with React (`react`, `react-dom`) for building interactive geospatial applications.
- **Utility-First Styling:** Employs `tailwindcss` for flexible and rapid styling of components and layouts.
- **Type Safety:** Uses TypeScript to ensure type safety and improve developer experience during development.
- **Fast Development Workflow:** Utilizes `rsbuild` for optimized builds and efficient development server performance.
- **Rich Component Library:** Integrates with `three-stdlib` and `@react-three/drei` for reusable Three.js utilities and components.
- **Map Interactivity:** Implements `react-map-gl` for interactive map controls and client-side navigation in geospatial contexts.
- **AntV Enhancements:** Uses `@antv/l7` 3.0 with the MapLibre instance and config-driven `point` layers; builds the layer `DataTable` with `apache-arrow`.

![Tech Stack](assets/readme/headers/tech-stack.svg)

- **Framework/Library:** `React`
- **UI Toolkit/Styling:** `Tailwind CSS`
- **3D Rendering:** `Three.js` (`@react-three/fiber`, `@react-three/drei`)
- **Geospatial Libraries:** `MapLibre GL`, `AntV L7`
- **Build Tool:** `Rsbuild`
- **Language:** `TypeScript`

See the [package.json](./package.json) for a full list of dependencies.

![Getting Started](assets/readme/headers/getting-started.svg)

### Prerequisites

- Node.js >= 24
- pnpm, npm, or bun

### Installation

```bash
pnpm create trapar-waves
```

Alternative package managers:

```bash
npm create trapar-waves
pnpm dlx create-trapar-waves
bunx create-trapar-waves
```

Then pick the `react-three-maplibre` template, install dependencies with `pnpm install`, and start with `pnpm dev`.

![Project Structure](assets/readme/headers/project-structure.svg)

```
├── public/             # Static assets
├── src/                # Source code
│   ├── App.tsx         # Main application component
│   └── index.tsx       # Entry point
├── rsbuild.config.ts   # Rsbuild configuration
├── tsconfig.json       # TypeScript configuration
├── eslint.config.js    # ESLint configuration
└── package.json        # Project dependencies and scripts
```

![Usage](assets/readme/headers/usage.svg)

This library is designed to be used as a template for creating geospatial 3D visualization applications. It provides a foundational setup with React, Three.js, MapLibre GL, and AntV L7.

### Basic Example

Here's a simple example of how to use the components provided by this template:

```tsx
// App.tsx
import type { DataTable } from "@antv/l7";
import type { ReactNode } from "react";
import type { MapRef } from "react-map-gl/maplibre";
import { Map as L7Map } from "@antv/l7";
import { Box, Stats } from "@react-three/drei";
import { extend } from "@react-three/fiber";
import { Field, FixedSizeList, Float64, Table, vectorFromArray } from "apache-arrow";
import { setWorkerUrl } from "maplibre-gl";
import { useEffect, useRef } from "react";
import Map from "react-map-gl/maplibre";
import { Canvas } from "react-three-map/maplibre";
import { LineMaterial, LineSegments2, LineSegmentsGeometry } from "three-stdlib";

extend({ LineSegmentsGeometry, LineMaterial, LineSegments2 });

declare module "@react-three/fiber" {
  interface ThreeElements {
    lineSegmentsGeometry: ThreeElements["bufferGeometry"];
    lineMaterial: ThreeElements["material"] & Partial<LineMaterial>;
    lineSegments2: ThreeElements["object3D"] & { children?: ReactNode };
  }
}

const latLon = {
  latitude: 31.215175,
  longitude: 121.417463,
};
const MAP_STYLE_URL = "https://basemaps.cartocdn.com/gl/dark-matter-gl-style/style.json";
const POINT_GEOMETRY_TYPE = new FixedSizeList(2, new Field("xy", new Float64()));

setWorkerUrl("/maplibre-gl-worker.mjs");

function csvToPointTable(csv: string): DataTable {
  const coordinates: [number, number][] = [];
  for (const line of csv.trim().split(/\r?\n/).slice(1)) {
    const [latitude, longitude] = line.split(",").map(Number);
    if (Number.isFinite(latitude) && Number.isFinite(longitude)) {
      coordinates.push([longitude, latitude]);
    }
  }
  const geometry = vectorFromArray(coordinates, POINT_GEOMETRY_TYPE);
  const arrow = new Table({ geometry });
  return { arrow, geometryColumn: "geometry", length: arrow.numRows };
}

function App() {
  const ref = useRef<HTMLDivElement>(null!);
  const mapRef = useRef<MapRef>(null!);
  const l7MapRef = useRef<L7Map | null>(null);

  useEffect(() => {
    return () => {
      l7MapRef.current?.destroy();
      l7MapRef.current = null;
    };
  }, []);

  function initL7() {
    if (!mapRef.current) {
      return;
    }
    const l7Map = new L7Map({
      map: mapRef.current.getMap(),
    });
    l7MapRef.current = l7Map;
    void (async () => {
      await l7Map.ready;
      const response = await fetch("/BElVQFEFvpAKzddxFZxJ.txt");
      if (!response.ok) {
        return;
      }
      await l7Map.addLayer({
        data: csvToPointTable(await response.text()),
        fill: "#080298",
        id: "points",
        radius: 0.5,
        type: "point",
      });
    })();
  }
  return (
    <div className="h-screen w-screen relative overflow-hidden" ref={ref}>
      <Map
        id="map"
        ref={mapRef}
        initialViewState={{
          ...latLon,
          zoom: 11,
          pitch: 64.88,
        }}
        mapStyle={MAP_STYLE_URL}
        onLoad={initL7}
      >
        <Stats className="stats" parent={ref} />

        <Canvas {...latLon} overlay>
          <hemisphereLight
            args={["#ffffff", "#60666C"]}
            position={[1, 4.5, 3]}
          />
          <object3D scale={500}>
            <Box position={[-1.2, 1, 0]} />
            <Box position={[1.2, 1, 0]} />
          </object3D>
        </Canvas>
      </Map>
    </div>
  );
}

export default App;
```

This example demonstrates:

- Creating a MapLibre GL map with `react-map-gl`
- Integrating AntV L7 3.0 point layers through an existing MapLibre instance
- Using React Three Fiber and Drei for 3D rendering
- Positioning 3D objects relative to the map using `react-three-map`

> MapLibre GL v6 loads `maplibre-gl-worker.mjs` relative to the bundled script. This template copies `node_modules/maplibre-gl/dist/maplibre-gl-worker.mjs` to the build root via `output.copy` in `rsbuild.config.ts` and calls `setWorkerUrl(publicAssetUrl("maplibre-gl-worker.mjs"))` so subpath deployments keep working.

### Map Styles

The default Carto Basemaps GL style requires no API key. To use another provider, update `MAP_STYLE_URL` in `src/app.tsx` and add any required variable to `environments/.env`; public variables are injected at build time through `loadEnv` in `rsbuild.config.ts`.

## 🧹 Checklist

- [ ] Update `name` and `description` in `package.json`
- [ ] Replace the page title and favicon
- [ ] Change the copyright holder in `LICENSE`
- [ ] Delete `release.yml` (it publishes to npm) and any `pages.yml` you do not need
- [ ] Set `BASE_PATH` when deploying under a sub-path
- [ ] Remove the demo data

## 🧭 Which template?

| Template | Choose it when you need |
|---|---|
| React Tailwind | the smallest React + Tailwind base |
| React Mantine Tailwind | ready-made Mantine components plus Tailwind utilities |
| React TanStack | type-safe routing and server-state caching |
| React Ant Design Pro | an enterprise admin or dashboard shell |
| React Three MapLibre | 3D maps on MapLibre |
| React VisGL MapLibre | large-scale geospatial visualisation with Deck.gl |
| Vue Tailwind | a minimal Vue 3 base |
| CLI Template | a Node CLI with bundling and colored logs |
| LLM Template | a typed AI app with tests |

![Contributing](assets/readme/headers/contributing.svg)

Contributions are welcome and greatly appreciated! Please follow these steps to contribute:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

![License](assets/readme/headers/license.svg)

MIT License © 2025 Trapar Waves

## 👤 Author

- **Rikka:** [admin@rikka.cc](mailto:admin@rikka.cc)
- **GitHub Profile:** [Muromi-Rikka](https://github.com/Muromi-Rikka)

## 🔗 Links

- **Repository:** https://github.com/Trapar-waves/react-three-maplibre
- **Issues:** https://github.com/Trapar-waves/react-three-maplibre/issues
- **Website:** https://trapar-waves.github.io/website/
- **Docs:** https://trapar-waves.github.io/website/docs/

---

Named after the trapar waves of Eureka Seven — we just build templates that ride them.

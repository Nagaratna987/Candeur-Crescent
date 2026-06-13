# Candeur Crescent — React + Tailwind Landing Page

## Step-by-step setup

1. **Extract the project** to a folder (e.g. `candeur-crescent`).

2. **Install Node.js** (v18+) if not already installed: https://nodejs.org

3. **Install dependencies** — open a terminal in the project folder and run:
   ```
   npm install
   ```

4. **Run the dev server**:
   ```
   npm run dev
   ```
   Open the printed URL (usually http://localhost:5173) in your browser.

5. **Build for production**:
   ```
   npm run build
   ```
   Output goes to the `dist/` folder — upload this to any static host (Netlify, Vercel, etc.)

## Project structure

```
candeur-crescent/
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── src/
    ├── main.jsx
    ├── App.jsx
    ├── index.css
    ├── assets/              ← all images/icons from the zip
    │   ├── logo.png, logo2.png, mainhed.png, hed.png, bk.png ...
    │   ├── icons/           ← amenity icons (1.png - 52.png)
    │   └── floorplans/      ← tower plan images
    └── components/
        ├── Header.jsx       ← top nav bar with logos
        ├── Hero.jsx         ← banner "Skyscraper" + stats bar
        ├── Welcome.jsx      ← "Leap into the sky" intro section
        ├── Plans.jsx        ← Tower A-E floor plans with tabs
        ├── Amenities.jsx    ← amenities grid with tab switcher
        ├── Gallery.jsx       ← video/image gallery section
        ├── Neighbourhood.jsx ← location/neighbourhood lists
        └── CTAFooter.jsx    ← bottom "Make an Appointment" bar
```

## Customizing

- **Text content**: edit directly inside each component file in `src/components/`.
- **Colors**: edit `tailwind.config.js` → `theme.extend.colors` (dark, cream, gold).
- **Images**: replace files in `src/assets/` with your own (keep the same filenames, or update the `import` paths in the components).
- **Navigation links**: edit the `navItems` array in `Header.jsx`.
- **Amenities list**: edit the `outdoorAmenities` / `clubhouseAmenities` arrays in `Amenities.jsx`.
- **Neighbourhood data**: edit the `categories` array in `Neighbourhood.jsx`.

## Notes
- Built with **React 18 + Vite + Tailwind CSS**.
- Fully responsive (mobile, tablet, desktop) using Tailwind's `md:` / `lg:` breakpoints.
- Some icons/placeholders (phone, whatsapp, video play buttons) use emoji — replace with `lucide-react` icons or your own SVGs if desired.

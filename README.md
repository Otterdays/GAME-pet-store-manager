# Pet Store Manager

**Pet Store Manager** is a small, browser-based 3D shop management game. Build and run a pet shop: lay out fixtures, stock shelves, care for animals, hire and assign staff, and keep the business profitable as customers visit.

## What you can do

- Design a shop on a tile grid with shelves, animal habitats, registers, a storeroom, a manager's office, and signs.
- Stock pet food, toys, beds, leashes, goldfish, hamsters, and puppies; manage deliveries and animal care.
- Hire cashiers, stockers, caretakers, and managers. Assign staff, train them, offer benefits, or promote them.
- Serve simulated shoppers, build reputation through reviews, and follow daily sales, costs, and finances.
- Expand with additional stores, manage loans, and switch between orthographic and perspective cameras.

Pet Store is the playable shop type. Bakery and hardware appear in the code as unavailable types and are not currently playable.

## Install and play

### Requirements

- A modern desktop browser with WebGL support.
- An internet connection to load Three.js from unpkg.com.
- Python 3 for the simple local-server option below, or another static HTTP server.

### Run locally

1. Download or clone this project.
2. Open a terminal in the project folder.
3. Start a local web server:

   ```powershell
   python -m http.server 8000
   ```

   On some systems, use `python3 -m http.server 8000` instead.

4. Open [http://localhost:8000](http://localhost:8000) in your browser.

The game is a single HTML file, but serving it over HTTP avoids browser restrictions on JavaScript modules. No build step or package installation is required. Keep the server running while you play; press `Ctrl+C` in the terminal to stop it.

### First day

1. Place a **Register**, **Storeroom**, and **Manager Office** from the Build panel. Customers cannot check out without a staffed register.
2. Post jobs in **Hiring**, then assign employees by selecting a staff member and clicking a matching fixture.
3. Place shelves, choose products, and order stock in **Supply**. Use habitats for animals and assign a caretaker to help care for them.
4. Use the tabs on the right to manage staff, stores, finances, and customer reviews.
5. Advance time with the speed buttons. A manager can auto-assign idle staff and order low stock; a manager's office is required to hire one.

### Controls

- **Build:** choose a fixture or Select / Inspect in the left panel, then click a tile.
- **Inspect or assign:** click a fixture or staff member. With a staff member selected, click a fixture to assign them.
- **Demolish:** choose the demolish tool or press `X`. Press `Escape` to return to Select / Inspect.
- **Time:** `Space` pauses or resumes; `1`, `2`, and `3` select 1x, 2x, and 4x speed.
- **Camera:** `C` toggles camera mode; middle-drag or `WASD` moves the view; right-drag rotates; the wheel zooms; `Q`, `E`, and `R` select zoom levels.

## Technical details

- The app is implemented in one file: [`index.html`](index.html), with HTML, CSS, and JavaScript together.
- Rendering and the 3D scene use [Three.js 0.160.0](https://unpkg.com/three@0.160.0/build/three.module.js), loaded as an ES module from unpkg.
- There is no build system, package manifest, or backend. Serve the project as static files over HTTP.
- Game state is held in memory; reloading the page starts a new game.

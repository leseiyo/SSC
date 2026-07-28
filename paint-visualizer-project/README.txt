Paint Job Visualizer v1.0
==========================
Built: 2026-07-28

FILE:
  index.html  — Complete single-file application

FEATURES (MVP Phase 1):
  ✅ 6 room templates (Living Room, Bedroom, Kitchen, Bathroom, Office, Hallway)
  ✅ Upload your own room photo (PNG, JPG, WEBP up to 25 MB)
  ✅ Live wall recoloring using canvas multiply blend
  ✅ Colour wheel picker + hex input + preset swatches
  ✅ Recent colour history palette
  ✅ Paint opacity control (0–100%)
  ✅ Warmth adjustment (-30 to +30)
  ✅ Brightness adjustment (-40 to +40)
  ✅ 3 paint finishes: Matte, Satin, Gloss (with realistic sheen simulation)
  ✅ Before/After compare slider (drag to compare)
  ✅ Undo / Redo (full history stack)
  ✅ Reset to original
  ✅ Export as PNG
  ✅ Save / Load project (localStorage JSON)
  ✅ 3-layer architecture: Room Photo → Wall Colour → Furniture
  ✅ Keyboard shortcuts: Ctrl+Z, Ctrl+Y, Ctrl+S, Ctrl+E

HOW COLORING WORKS:
  Room Photo → Wall Mask (perspective clip) → Paint Colour
  → Canvas Multiply Blend → Realistic recolored wall

USAGE:
  1. Open index.html in Chrome, Firefox, or Edge
  2. Pick a room template OR click "Upload photo"
  3. Choose a wall colour from the wheel, hex input, or presets
  4. Adjust opacity, warmth, brightness
  5. Try different finishes (Matte/Satin/Gloss)
  6. Use Compare slider to see before/after
  7. Export as PNG when satisfied

PHASE 2 ROADMAP:
  • AI wall detection from uploaded photos
  • Official paint catalogs (Dulux, Crown, Duracoat, Kansai, Basco)
  • Paint coverage calculator (litres needed per m²)
  • Cost estimator
  • Client profiles + project history
  • Quote & invoice generation
  • Cloud storage & sync

PHASE 3 ROADMAP:
  • AI automatic wall masking (irregular shapes)
  • Mobile-first editing
  • AR preview (phone camera)

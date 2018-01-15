# Alpha Prototype

- Datatable list of items
- Items sorted into arbitrary categories (first: defined by us, eventually: custom categories defined by users. first categories: household items, board games, video games, electronic items, for sale - everything is a mixin that adds fields to the data table)
   - CRUD interface for adding items in each of these categories
   - Auto-link to relevant information (BGG for board games, for example)
- Share a list publicly for viewing (not editable, but is viewable - should allow for filtering down to displaying specific fields, and specific records where applicable)

# Wishlist (non-priority sorted)
- Locations
   - Item Locating (Give it a home)
      - Manual Entry
      - QR Locations where you can scan in an item using a device camera
      - NFC scanning
      - Import from CSV, JSON, etc
   - Can be limited to specific item types and reject other types with error
      - Collection restriction?
   - Heirachy
      - Can be nested (Example : Room 103 -> Shelf A -> Area 1)
      - Should not allow for a graph (acyclic or otherwise).
      - Should probably have a limit to depth (4 or so)
   - Location Types
   - Reports
      - d3.js or similar for showing an advanced tree view of location structure
   - Log changes in a transaction log for auditing (The who, what, when, where, why)
      - Use UTC, trust me
- Items
   - Serial number / identifier (can't be a quantity item if unique identification)
   - Can be grouped into bundles with other items
   - Can be associated with NFC or QR codes for quicker scanning
   - Can be borrowed out to a 'member' with time based return
      - Should be able to furnish a report
      - Maybe a configurable reservation system
   - Can be tagged with meta-data (type of item, etc)
   - Freeform item notes for note reasons
   - Data analysis reports (D3)
   - Real Time Tag tracking
      - BLE? RFID readers hoping to catch a read?
   - Log movements and modifications in transaction log  for auditing (The who, what, when, where, why)
      - Use UTC, trust me
- Features
   - CSV Import
  
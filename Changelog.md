# Changelog

All notable changes to PrUnderground.

---

## v1.1.2

### Added

- **Managing Director name** — Set your in-game MD name in Account Settings. Displayed as the seller name on browse, bundles, and profile pages with a copy button for quick contract creation. Falls back to FIO username if not set.
- **Discord username** — Optional field in Account Settings. Displayed on your public profile page with a copy button.
- **Copy-to-clipboard buttons** — One-click copy on material tickers, prices, locations, and seller names across all listing tables. Green flash confirms the copy.
- **Stock status sorting** — Status column on the browse page is now sortable. Click the header to sort by availability.

### Improved

- **Browse page default sort** — Now shows available items first (In Stock, Low Stock) above unavailable (Out of Stock), with most recently updated as tiebreaker. Previously sorted by updated date only.

### Fixed

- **Copy buttons hidden on narrowest viewport** — Copy-to-clipboard buttons on listing tables are hidden at 450px and below to prevent layout overflow.

### Upgrade Notes

- Run migration script after updating:
  ```bash
  python scripts/add_contact_columns.py
  ```

---

## v1.1.1

### Fixed

- **Discord timestamp accuracy** — The `{date}` variable now shows when you copied the text, not when you last synced with FIO

### Improved

- **Theme preferences persist to account** — Color palette and tile style are now saved to your account instead of browser localStorage. Preferences sync across devices and survive browser data clears. Existing localStorage settings migrate automatically on first login.

### Added

- **Embed navigation protocol** — When loaded with `?embed=1`, PrUnderground sends postMessage events to the parent frame instead of navigating directly. This enables integration with a future native rPrUn command.
  - `pru:ready` — Sent on page load with current path
  - `pru:navigate` — Sent on link clicks with destination path/URL

### Upgrade Notes

- Run migration script after updating:
  ```bash
  python scripts/add_theme_columns.py
  ```

---

## v1.1.0

### New Features

**Theme Customization**
- 4 color palettes: Refined PrUn, PrUn Default, High Contrast, Monochrome
- 2 tile styles: Filled (gradient backgrounds) or Lite (underline only)
- Live preview in Account Settings
- Quick Add chips match tile style selection

**Bundle Status Column**
- New STATUS column on bundle tables shows stock state at a glance
- Badges: IN STOCK (green), LOW (orange), OUT (red), MTO (purple), ∞ (cyan)
- Responsive display: badge at wide → dot at medium → colored qty at narrow
- Clean handoff ensures only one indicator visible at each breakpoint
- MTO bundles show ready count in parentheses with tooltip

**Browse Page Improvements**
- Collapsible filter section (hidden by default for cleaner embeds)
- Active filters shown as removable pills above the table
- Material search triggers on Tab/Enter only (no more premature searches)
- Input clears after search - active filters shown as pills only
- Sort indicator hidden when using default sort (updated:desc)
- Unified filter UI between Listings and Bundles browse pages

### UI Polish

**Responsive Breakpoint Fixes**
- Fixed 450-540px gap where colored qty appeared alongside status dot
- Fixed wide-medium tier (724-986px) table overflow with horizontal scroll
- Fixed QTY column expanding due to 180px min-width constraint
- Row borders moved from cells to rows at narrow for consistent alignment

**Dashboard Improvements**
- Bundle column order corrected (Status before Items)
- Fixed Edit/Delete button spacing in action columns
- Added hover tooltips on truncated bundle names

---

## v1.0.5

### New Features

**Low Stock Thresholds**
- Set custom low stock threshold per listing or bundle (default: 10)

**Discord Templates**
- Customize your Discord copy format in Account Settings
- Live preview updates as you type
- `{date}` uses Discord's relative timestamp format (e.g., "2 hours ago")
- Available variables: `{company_code}`, `{username}`, `{date}`, `{profile_url}`, `{listings_by_location}`

**CX Price Display** *(suggested by @kaij)*
- Real-time calculated prices for CX-relative listings (e.g., "CX.AI1-25% (112/u)")
- Automatic price sync every 30 minutes via FIO
- Freshness indicator shows when prices were last updated

**Admin Dashboard**
- Usage telemetry with daily/weekly/monthly metrics
- Admin-only access via `ADMIN_USERNAMES` environment variable
- Force CX Update button for immediate price sync
- Restart Container button for quick deployments

### Technical
- Background scheduler (APScheduler) for periodic tasks
- New database tables: `exchanges`, `usage_stats`

### Upgrade Notes
- Run migration scripts before starting:
  ```bash
  python scripts/add_low_stock_threshold.py
  python scripts/add_discord_template.py
  python scripts/add_exchange_table.py
  python scripts/add_usage_stats.py
  ```

---

## v1.0.4

### New Features

**Bundle Stock Modes**
- **Manual Quantity**: Set a specific quantity available (existing behavior)
- **Unlimited**: Display as unlimited stock with ∞ symbol
- **Made to Order**: Show "Made to Order" badge with optional ready quantity
- **FIO Sync**: Automatically calculate available bundles from FIO inventory
  - Live inventory preview shows stock levels for each material
  - Displays how many complete bundles can be made from current inventory

### UI Improvements

**Form Button Layout**
- Submit and Cancel buttons now appear side-by-side on the first row
- Delete button moved to a separate second row with visual separation
- Maintains side-by-side layout on mobile for primary actions

**Listing Edit Form**
- Added missing Delete button (now consistent with bundle edit form)

**Dashboard Table (Narrow Viewports)**
- Long bundle names are now truncated with ellipsis to prevent horizontal overflow
- "(X ready)" text hidden on narrow screens - badge provides sufficient context
- All columns (Name, Qty, Price, Location) remain visible without scrolling

### Upgrade Notes

- Run `python scripts/migrate_bundle_stock_mode.py` to migrate existing bundles to use the new stock mode field

---

## v1.0.3

### New Features

**APEX Embed Mode**
- Embed PrUnderground in Refined PrUn's XIT WEB tiles with full authentication support
- Debug URL parameters: `?embed=1`, `?narrow=1`, `?chrome=0` for testing and embedding

**Four-Tier Responsive Design**
- Optimized layouts for narrow (≤540px), medium (541-723px), wide-medium (724-986px), and desktop (>986px) screens
- Hamburger menu for narrow viewports
- Stock dots replace text badges on narrow screens
- CX locations abbreviate on narrow screens (e.g., "Moria Station" → "MOR")
- Large numbers condense on narrow screens (e.g., "1,500,000" → "1.5m")
- Condensed table layouts hide less critical columns at smaller widths

### Security

- FIO API keys now encrypted at rest using Fernet
- Removed legacy unsigned cookie authentication bypass
- Fixed potential XSS vulnerability in import error display
- Tightened CSP frame-ancestors to specific Prosperous Universe domains

### Bug Fixes

- Fixed container max-width not applying on wide screens (>986px)
- Fixed mixed content errors when embedded behind Cloudflare tunnel (added ProxyHeadersMiddleware)
- Added automatic cache-busting for static assets using file modification timestamps

### Upgrade Notes

- Run `python scripts/encrypt_existing_keys.py` to encrypt existing API keys in your database

---

## v1.0.2

### New Features

**CX Absolute Offset** *(suggested by @Appletree23)*
- Set CX offset as fixed amount (e.g., "CX-50") instead of just percentage
- Toggle between Percentage and Absolute modes when creating/editing listings
- Displays as `CX.NC1-50` for absolute or `CX.NC1-10%` for percentage

**Bundles** *(suggested by @survivorbob)*
- Sell multiple items together as a single bundle at one price
- Create bundles with any combination of materials and quantities
- Browse bundles separately from individual listings
- Bundles appear on your dashboard and public profile
- Full JSON export/import support for bundles

**Multi-Column Sorting** *(suggested by @jcheung)*
- Click column headers to sort the browse table
- Build multi-level sorts (e.g., sort by Location, then by Material)
- Visual sort chips show current sort state above the table
- Click a chip to toggle direction, click × to remove
- Bookmarkable URLs preserve your sort preferences

### Improvements
- CX Relative tooltip explains Ask price pricing
- Alternating row colors (zebra striping) on all tables for better readability
- Materials and planets now cached locally from FIO (faster load times)
- Location autocomplete on listing form
- Improved materials dropdown format (shows ticker + name)
- Shorter "Browse" label in navigation
- Clearer form labels: "Inventory" and "Pickup Location"

---

## v1.0.1

### New Features

**JSON Import/Export**
- Export your listings as JSON for backup
- Import listings from JSON files
- Versioned schema for forward compatibility

**FIO Sync Architecture**
- Background sync of FIO data to local database
- Staleness indicators when data is >24h old
- Graceful handling of FIO API failures

### Improvements
- Discord export now groups listings by location
- Added favicon
- Stock status badges on browse page

### Bug Fixes
- Fix available_quantity clearing when storage not found (stale data preserved)

---

## v1.0.0

### New Features

**Security Hardening**
- Signed session cookies (30-day expiry)
- Rate limiting (auth: 10/min, FIO refresh: 5/min)
- CSRF protection on all forms
- Audit logging (login, logout, listing CRUD, FIO refresh)

**Stock Status Indicators**
- Dashboard shows color-coded quantities (green/orange/red)
- LOW STOCK and OUT OF STOCK badges
- Public profile shows status without revealing inventory numbers

**About Page**
- Project description and credits
- Dynamic version in footer

**Mobile Responsive Design**
- Full responsive layout for 768px and below
- Horizontal scrolling tables
- Stacked buttons and form elements

**APEX-Inspired UI**
- Dark industrial theme
- Triple-ring spinner animations
- HTMX loading states

**FIO Caching**
- 10-minute TTL cache for FIO API data
- Manual "Refresh FIO Data" button

### Improvements
- Two-step login flow
- Account settings page
- Optional expiry dates for Special listings
- Material autocomplete on browse page
- Notes column with truncation and hover tooltip

---

## v0.x (Pre-release)

**Live Inventory Tracking**
- Storage selection with reserve quantity
- Live inventory from FIO /storage endpoint
- CX Stations grouped first in dropdowns
- Company code/name fetched on login

**MVP Features**
- FIO authentication
- Listings CRUD
- Public profiles
- Browse with filters

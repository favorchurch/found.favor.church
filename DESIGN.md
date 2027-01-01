---
name: Lost & Found
description: Internal lost-and-found registry for Favor Church staff. White pages, one orange brand colour, an orange side rail, small uppercase labels.
colors:
  bg: "#ffffff"
  surface: "#f9f9f9"
  surface-hover: "#f3f3f3"
  surface-active: "#eeeeee"
  brand: "#ff6a00"
  brand-deep: "#e65f00"
  brand-dim: "#cc5500"
  brand-bg: "rgba(255, 106, 0, 0.08)"
  brand-border: "rgba(255, 106, 0, 0.25)"
  text-main: "#1a1a1a"
  text-muted: "#4b5563"
  text-dim: "#6b7280"
  border-main: "#e5e7eb"
  border-hover: "#d1d5db"
  status-unclaimed: "tailwind yellow-500"
  status-claimed: "tailwind emerald-500"
  status-disposed: "tailwind red-500"
typography:
  font-family: "Inter, -apple-system, 'Helvetica Neue', Arial, sans-serif"
  hero-title:
    fontSize: "36px"
    fontSizeFromSm: "48px"
    fontWeight: 900
    letterSpacing: "-0.025em"
  page-title:
    fontSize: "24px"
    fontWeight: 700
    letterSpacing: "-0.025em"
  section-heading:
    fontSize: "18px"
    fontWeight: 900
  body:
    fontSize: "14px"
    fontWeight: 400
  meta:
    fontSize: "12px"
  label:
    fontSize: "10px"
    fontWeight: 700
    letterSpacing: "0.1em"
    textTransform: "uppercase"
  micro:
    fontSize: "9px"
    textTransform: "uppercase"
rounded:
  badge: "4px"
  control: "8px"
  button: "12px"
  card: "12px"
  panel: "16px"
  filter-panel: "24px"
  chip: "9999px"
spacing:
  page-pad: "32px"
  section-gap: "32px"
  card-grid-gap: "24px"
  card-body-pad: "16px"
  table-cell-pad: "24px 16px"
  sidebar-width: "256px"
  sidebar-width-collapsed: "80px"
  mobile-header-height: "64px"
  date-rail-width: "320px"
  content-max-width: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.brand}"
    textColor: "#ffffff"
    rounded: "{rounded.button}"
    padding: "10px 24px"
  button-primary-hover:
    backgroundColor: "{colors.brand-dim}"
  button-secondary:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.text-muted}"
    rounded: "{rounded.control}"
  button-danger:
    backgroundColor: "tailwind red-500"
    textColor: "#ffffff"
  input:
    backgroundColor: "{colors.bg}"
    borderColor: "{colors.border-hover}"
    rounded: "{rounded.control}"
    padding: "10px 16px"
  card:
    backgroundColor: "{colors.surface}"
    borderColor: "{colors.border-main}"
    rounded: "{rounded.card}"
  chip-active:
    backgroundColor: "brand at 10%"
    borderColor: "brand at 40%"
    textColor: "{colors.brand}"
    rounded: "{rounded.chip}"
  side-rail:
    backgroundColor: "{colors.brand-deep}"
    borderColor: "{colors.brand-dim}"
    textColor: "#ffffff"
---

# Design System: Lost & Found

This file describes the look that is live on `main` as of 2 January 2027. It is a record, not a redesign. Sizes in the block above are the pixel values of the Tailwind classes the code uses (at a 16px root). `.scratch/design-system-0102/check_tokens.py` was run against the code when this file was written. Its result is in the pull request that added this file.

## Overview

A small staff tool with two faces. The public face is one landing page that tells visitors how to ask about a lost item. Everything else sits behind staff sign-in under `/admin`: a list of items, an item form, and settings. The look is white pages with light grey panels, one orange brand colour, an orange side rail, and small uppercase grey labels. There is no dark mode.

No design for this app has been stamped by Rico. No prototypes, design docs or "[Design]" issues exist for it, and `rico-design/preferences.md` has no line scoped to it. Every rule below comes from the code.

## Colors

Source: `src/app/globals.css`.

- The `@theme` block defines the `--color-*` tokens that Tailwind classes use (`bg-brand`, `text-text-muted`, `border-border-main`). Components use these classes. Use the class, not a hex value.
- A second `:root` block repeats most values under short names (`--bg`, `--orange`, `--text`). Only `body` and the scrollbar rules read them. It has no twin for `brand-deep`.
- `brand` is the accent: primary buttons, links, active chips, page titles, focus borders. `brand-dim` is the hover colour of a primary button and the border of the side rail. `brand-deep` fills the side rail, the mobile header, the landing footer and the `html` background behind the page.
- Tints are written as opacity on a token: `bg-brand/10`, `border-brand/40`, `shadow-brand/20`, `bg-surface-active/50`.
- Status colours come from the default Tailwind palette, not from tokens: unclaimed is `yellow-500`, claimed is `emerald-500`, disposed is `red-500`. Each is used as text, as a 5% or 10% fill, and as a 20% border. Sources: `src/components/ui/StatusBadge.tsx`, `src/components/ui/ItemCard.tsx`.
- `red-500` is also the danger colour (delete buttons, warning notices). `blue-500` appears once, on the image storage icon in `src/app/admin/cleanup/page.tsx`.
- The app manifest uses `brand` for both theme and background colour (`src/app/manifest.ts`). Toasts are white with a `border-main` border and `text-main` text, set as hex values in `src/app/layout.tsx`.

## Typography

Source: `src/app/layout.tsx` (Inter from `next/font/google`, set as `--font-sans`) and `src/app/globals.css`.

- One family, Inter, for everything. One `font-mono` use: the slug code in the settings tables.
- Labels are the signature: 10px, uppercase, bold, `tracking-widest`, in `text-dim`. Field labels, table headers, chips, counts and filter headings all use it. Some are 9px or 11px.
- Page titles are 24px bold with `tracking-tight`. Section headings in settings are 18px, weight 900, uppercase.
- Body text is 14px (`text-sm`). Secondary text is 12px (`text-xs`) in `text-muted`.
- The landing page is the only screen with large type: 36px, 48px from `sm`, weight 900.

## Layout and breakpoints

Default Tailwind breakpoints: `sm` 640px, `md` 768px, `lg` 1024px, `xl` 1280px.

- **Admin shell** (`src/components/admin/AdminShell.tsx`, `AdminSidebar.tsx`): from `lg`, a sticky orange side rail, 256px wide or 80px collapsed. The collapsed state is saved in the browser. Below `lg` the rail is off screen, a 64px orange sticky header shows the wordmark and a menu button, and the rail slides in over a 60% black backdrop.
- **Admin pages**: 32px padding, 32px between sections, centred. Maximum width is 1280px on the items page, 1152px on settings and 1024px on cleanup.
- **Items page** (`src/app/admin/dashboard/page.tsx`): header row with title left and actions right, stacked below `md`. From `lg`, a 320px sticky date rail sits left of the results. Below `lg` the calendar opens from a round button in the search row.
- **Item grid**: 1 column, 2 from `sm`, 3 from `lg`, 4 from `xl`, 24px gap. The table view scrolls sideways inside its own frame.
- **Item form** (`src/components/ui/ItemForm.tsx`): two columns from `md`, fields left and a square photo box right. The action row sticks to the bottom. Hovering the photo shows a trash button. The photo is only marked for removal and is deleted when the form is saved.
- **Landing** (`src/app/page.tsx`): centred, maximum 1024px. From `lg`, text on the left and a 360px staff card on the right. The orange footer stays at the bottom.

## Shape and depth

- Radius by role: 4px for badges and inline edit fields, 8px for inputs and small buttons, 12px for primary buttons, item cards and the items table, 16px for panels and dialogs, 24px for the filter panel, the date rail and the landing staff card. Chips are full pills.
- Borders carry the structure: 1px `border-main` on cards and panels, `border-hover` on inputs. Item cards add a 4px left border in the status colour.
- Shadows are light: `shadow-sm` on panels and cards, `shadow-xl` on the side rail and open editor forms, `shadow-2xl` on dialogs and popovers. Primary buttons have a small orange shadow (`shadow-sm shadow-brand/20`).
- Dialog backdrops are black with `backdrop-blur-md`.

## Components

| Component | Source | Look and states |
|---|---|---|
| Primary button | items page, `ItemForm.tsx`, `LoginForm.tsx` | `brand` fill, white 14px semibold text, 12px radius, icon on the left. Hover `brand-dim`. Disabled 50% opacity. Loading shows a small spinner in place of the icon. |
| Secondary button | `ExportCSV.tsx` | `surface` fill, `border-main` border, 12px uppercase label. Hover `surface-hover`. |
| Text button | `ItemForm.tsx`, `ConfirmModal.tsx` | No fill, uppercase `text-dim`. Hover `text-main`. The danger form is `red-500` text with a 10% red hover fill. |
| Icon button | `Pagination.tsx`, settings rows, `ItemCard.tsx` | Square, 8px radius, 16px lucide icon. Hover turns the icon `brand`, or `red-500` for delete. Row and card actions show only on hover. |
| Input, select, textarea | `ItemForm.tsx`, settings page | White, `border-hover` border, 8px radius (12px in settings), 14px text. Focus turns the border `brand`. No focus ring. Label above in the label style. |
| Search field | `AdminCatalogControls.tsx` | Large: 16px text, 16px radius, search icon inside left, clear button inside right. Focus: `brand` border and a 4px `brand` 10% ring. |
| Chip | `AdminCatalogControls.tsx` | Pill, label style. A suggested-search chip toggles: a second click clears the search. Inactive: white or `surface`, `border-main`. Active: `brand` text, 10% `brand` fill, 40% `brand` border. Child venue chips are smaller (9px). |
| Segmented control | `LayoutToggle.tsx`, settings tabs, `ItemForm.tsx` status | Track with 4px padding. Active segment is `brand` with white text in the view toggle and settings tabs. In the item form status control the active segment is `surface-active` with text in the status colour. |
| Status badge | `StatusBadge.tsx`, `ItemCard.tsx` | Label style, status colour text, 10% fill, 20% border, emoji in front (🟡 ✅ ❌). On a card photo it is white at 80% with blur, bottom right. |
| Item card | `ItemCard.tsx` | 12px radius, 4px left border and 5% fill in the status colour. Photo at 16:10, or a camera-off icon with "No photo attached". Name 14px semibold, description two lines, then date and place with 12px icons above a hairline. Editing in place raises the card with a `brand` ring. |
| Items table | `AdminItemsTable.tsx` | `surface` frame, header row on `surface-active` at 50% with label-style headers, 24px by 16px cells, 48px thumbnail, hairline row dividers. Row hover tints the row and turns the name `brand`. |
| Date calendar | `RangeCalendar` in `PublicCatalogControls.tsx`, `CatalogSidebar.tsx` | Seven-column grid of square days. Range is a 10% `brand` fill. Endpoints are solid `brand` with white text. Days that have items show `brand` weight 900 text and a small dot. The dots count items of every status. |
| Route dialog | `ModalOverlay.tsx` | `surface`, 16px radius, maximum 896px wide and 90% of screen height, 60% black backdrop. Closes on Escape, backdrop click, or the round close button. |
| Confirm dialog | `ConfirmModal.tsx` | Maximum 448px. Icon tile top left, uppercase title, footer with Cancel and a filled confirm button. Danger is `red-500`, warning is `yellow-500` with black text. |
| Empty state | `AdminItemsView.tsx` | Dashed border box, faint inbox icon, "No entries found", and a "Clear Filters" link. |
| Loading | `loading.tsx` files | Grey `surface-active` blocks with `animate-pulse`. Spinners are a 2px ring with a transparent top. |
| Pagination | `Pagination.tsx` | Two icon buttons around "Page X of Y". Hidden when everything fits on one page (24 items). |
| Toast | `src/app/layout.tsx` | sonner, bottom right, light. Saves use `toast.promise` with loading, success and error text. |
| Side rail | `AdminSidebar.tsx` | `brand-deep`. Nav links are 12px uppercase weight 900 in white at 70%. Active: full white on a 20% white fill. User block and Sign Out at the bottom. |

## Motion

- Colour and opacity changes use Tailwind `transition-colors` or `transition-all` at the default duration.
- The side rail slides and changes width over 300ms ease-in-out. Card photos zoom to 105% over 500ms on hover.
- `animate-pulse` and `animate-spin` are the only keyframe animations in use.
- Classes `animate-in`, `fade-in`, `zoom-in-95`, `slide-in-from-top-*`, `no-scrollbar` and `hide-scrollbar` are written on several elements. No plugin or CSS in this repo defines them, so they have no effect.

## Dark mode

None. Toasts are set to the light theme.

## Words and labels

- Name: "Lost & Found". The wordmark is "LOST&FOUND" in uppercase, with the second half in a second tone. The mark next to it is a person glyph in a small rounded tile.
- If the Favor logo is ever added, it keeps its own proportions (Rico, 26 December 2026: "This is forbidden for our logo").
- Navigation: "Items", "Settings", "Public Catalog", "Sign Out". Role line: "Admin Staff".
- Items page: title "Items Management", actions "Export CSV" and "New Entry". Status filters "Everything", "Unclaimed", "Claimed", "Disposed". Date shortcut "Last Sunday". Venue filter starts with "All venues".
- Sort options: "Newest Logged", "Oldest Logged", "Recently Found", "Found Long Ago", "Name A-Z", "Name Z-A".
- Item form: "Save Item", "Update Item", "Cancel", "Delete Entry", "Click to Upload".
- Statuses are always the three words unclaimed, claimed, disposed.
- Dates read "MMM dd, yyyy" on items and "MMM d" in the results line.
- Landing: small line "Favor Church Lost & Found", title "Lost something at church?", cards "Email us" and "Visit the info booth", staff card "Staff access" with "Login as Staff".
- Login: "Sign in", "Authorized personnel only".

## Known differences

No look for this app is stamped, so no row has a stamped rule. The last column is the form most screens use today. Treat it as the default for new work until Rico decides. Nothing here is scheduled to be fixed.

| Code | Where | What it shows | Most-used form today |
|---|---|---|---|
| KD1 | Settings page buttons; landing and search buttons | Primary buttons in uppercase bold `tracking-widest` (settings), or 16px radius with 11px weight 900 text (landing, search) | 12px radius, 14px semibold, sentence case (items page, item form, login) |
| KD2 | Cleanup page scan button; confirm dialog "info" variant | Black text on `brand` | White text on `brand` |
| KD3 | `LoginForm.tsx` | Mark is a `brand` tile with a black glyph | White tile with a `brand` glyph (side rail, mobile header) |
| KD4 | Settings and "Add New Item" titles | Title in `text-main`, weight 900 uppercase (settings) or sentence case (new item) | `brand`, bold, uppercase, with a 10px uppercase subtitle (items page, cleanup) |
| KD5 | Mobile header wordmark | `tracking-widest` | `tracking-normal` (side rail, login) |
| KD6 | Side rail dividers | Light grey `border-main` lines on the orange rail | Rail edge uses `brand-dim` |
| KD7 | Dialog backdrops | 60% black (route dialog) and 80% black (confirm dialog) | No majority |
| KD8 | Landing staff card | Google "G" icon on the tile and button | Sign-in goes through the shared Favor login (see README), and the login page shows a generic sign-in icon |
| KD9 | Items page loading skeleton | Four stat tiles that the loaded page does not have | Loaded page: header, filter panel, grid |
| KD10 | Side rail "Public Catalog" link | Opens `/catalog`, which redirects to the landing page | The public catalog is off. The components `PublicCatalogResults`, `PublicItemCard`, `PublicItemDetails` and `PublicCatalogControls` are not rendered by any route. `RangeCalendar`, exported from the same file as `PublicCatalogControls`, is live |
| KD11 | Landing copy | "catalogue" | "Catalog" everywhere else |

## Do and don't

These are guidance for keeping new screens in line with the patterns above. They are written from what the code does today. Rico has not stamped them, and nothing in the code enforces them.

- Do use the token classes from `globals.css`. Today the only hex values in components are the toast colours in `src/app/layout.tsx`, the manifest colours, and the Google icon on the landing page.
- Do keep one accent. Orange marks actions and the active state. Yellow, green and red mark item status and danger.
- Do use the 10px uppercase label style for field labels, table headers and chips.
- Do follow the save and delete pattern in use: item saves and deletes (`ItemForm.tsx`, `ItemCard.tsx`) and category and venue saves and deletes (settings page) report through `toast.promise`, and deletes in the item form, item card and settings page, plus the archive action on the cleanup page, first open the confirm dialog.
- Do keep the orange rail for admin navigation, and the 64px orange header below `lg`.
- The app has one light theme and one font. A dark theme or a second font would be a change to the look, which `AGENTS.md` says updates this file in the same pull request.
- Public pages show no item details today. README records that the public cannot browse the catalog.
- Don't copy the rows in "Known differences" into new screens.

## Not verified

- The admin screens were not opened in a browser for this file. Their description comes from the code on `main`. The public landing and login pages were fetched from production on 2 January 2027 and their markup matches the code.
- Exact colour values of the Tailwind palette colours (`yellow-500`, `emerald-500`, `red-500`, `red-600`, `yellow-600`, `blue-500`). They come from the installed Tailwind version and were not read.
- Rendered look at 390px and 1280px wide, including whether the item grid's view toggle crowds the cards on a phone.
- Text contrast of the status colours and of `text-dim` on the light fills.
- Content of toasts and error messages beyond the ones named above.

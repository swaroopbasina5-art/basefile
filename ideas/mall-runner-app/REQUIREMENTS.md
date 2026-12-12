# Mall Runner App: Requirements (Draft 2)

## What it does
A shopper orders items from stores inside a mall. A runner (picker) walks through the
mall, collects the items, and places them in a locked compartment of a **smart pickup
rack** at the kiosk. The shopper unlocks that compartment with a one-time password
(OTP) and collects the order.

The app works out the **best route** for the runner, using a 3D map of the mall and
the walkways a runner is allowed to use.

## Key principle: modular product
The app is built as separate building blocks (modules) that can be switched on, swapped,
or reused for a different mall without rebuilding everything. A new mall should be added
by uploading its layout and settings, not by writing new code.

---

## The core functions

### Function 1: Mall Setup (Layout Module)
Lets an admin describe the mall once, so the system knows where everything is.

- Upload the full mall layout in **3D** (all floors).
- Mark every **store** on the map.
- Mark the **pickup kiosk(s)** using latitude/longitude (lat/long) coordinates.
- Draw the **walkable paths** a runner may use: corridors, escalators, lifts, stairs.
- Mark paths that are **blocked or off-limits** (for example staff-only areas or
  areas under repair).
- Edit or update the layout at any time.

### Function 2: Orders & Runner Picking (Order Module)
Turns a shopper's order into a picking job for a runner.

- Shopper places an order with items from one or more stores.
- The system assigns the order to an available runner.
- Runner sees a **pick list**: which store, which items, and in what order.
- Runner marks each item as picked.
- At the kiosk, the order is handed over to the smart pickup rack (see Function 4).

### Function 3: Route Calculation & Optimisation (Routing Module)
Works out the fastest way for the runner to collect everything.

- Calculate the **shortest walking route** through the mall, using only the allowed paths.
- Handle **multiple floors**: the route can include escalators, lifts or stairs.
- Decide the **best order to visit stores** so the total walk is as short as possible,
  always ending at the pickup kiosk.
- **Optimisation:** where it helps, combine several orders into one trip (batching).
- Recalculate the route if a path becomes blocked.

### Function 4: Smart Pickup Rack (IoT Rack Module)
An internet-connected rack at each kiosk, made up of lockable compartments (slots).
Every slot is controlled by the system and opened only with the right OTP.

**Slot assignment**
- When an order is ready, the system assigns it a free slot of the right size.
- Each rack and slot has a unique tag (ID) linked to its kiosk.

**Runner drop-off**
- The runner arrives and gets a drop-off OTP on their app (or scans the order).
- Only the assigned slot unlocks. The runner places the order and closes the door.
- The slot locks automatically, and the system records the order as "In rack".

**Shopper collection**
- The shopper gets a collection OTP by SMS or in the app.
- They enter it on the kiosk screen (or scan a QR code). Only their slot opens.
- When the door closes, the order is marked "Collected" and the slot becomes free.

**Security and control**
- Each OTP works only once, for one slot, and expires after a set time.
- Wrong OTP attempts are limited, then the slot is blocked for a short time.
- Every open and close is logged: who, which slot, and when.
- Mall staff can open a slot remotely from an admin screen (for example, if a shopper
  has a problem).
- Each slot reports its status live: empty, occupied, door open, or fault.

**Exceptions**
- Uncollected orders: send reminders, then return the order to the store after a set time.
- Power or internet failure: the rack needs a backup (for example a battery and a staff
  master key or override code).

---

## Open questions (to decide together)
1. **3D file format:** What format will the mall layout come in (for example a CAD file,
   an architect's drawing, or a 3D scan)? Or should the app include a simple tool to
   draw it?
2. **Locations:** Will every store and kiosk use lat/long, or only the kiosk? Indoors,
   lat/long alone doesn't say which floor, so we'll also need a floor number.
3. **Number of kiosks:** One kiosk or several? If several, the app should pick the
   nearest one.
4. **Who the runners are:** Mall staff, store staff, or independent runners?
5. **How runners find their way:** Do runners just follow the route shown on screen, or
   should their live position be tracked inside the mall? Live tracking needs extra
   indoor hardware such as Wi-Fi or Bluetooth beacons.
6. **Batching:** Can one runner carry several orders at once? Is there a limit on
   weight or number of bags?
7. **Payment:** Is it handled in this app, or by each store?
8. **First version:** Which device comes first: a phone app for runners, a website for
   shoppers, or both?
9. **Rack hardware:** Should the rack be bought from a smart-locker supplier, or custom-built
   (for example with electronic locks and a small controller board)? Buying is usually
   faster to start with.
10. **Slot sizes:** How many slots, and what sizes? Are any chilled for food or groceries?
11. **OTP delivery:** Should OTPs be sent by SMS, inside the app, or both?
12. **Time limits:** How long can an order stay in the rack before it goes back to the store?

# Product Requirements Document: Mall Runner App

| | |
|---|---|
| **Product** | Mall Runner App (working name) |
| **Version** | PRD v1.0 (draft) |
| **Date** | 12 December 2026 |
| **Status** | For review |

---

## 1. Summary
Shoppers order items from several stores in a mall in one go. A runner walks through the
mall on the fastest route, collects the items, and places the order in a locked slot of a
smart (IoT) pickup rack at the kiosk. The shopper opens that slot with a one-time password
(OTP) and collects the order.

The product is **modular**: a new mall is added by uploading its 3D layout and settings,
with no new code.

## 2. Problem
- Shoppers lose time walking between stores, queuing, and carrying bags.
- Stores lose sales when shoppers are short of time.
- Handing orders over at a counter needs staff, causes queues, and orders can go to the
  wrong person.

## 3. Goals and success measures
| Goal | Measure | Target (first 6 months) |
|---|---|---|
| Fast fulfilment | Time from order placed to order in rack | Under 30 minutes on average |
| Efficient runners | Walking distance per order compared with an unplanned route | 25% shorter |
| Secure handover | Orders collected by the wrong person | Zero |
| Reliable rack | Rack available (online and working) | 99.5% of mall opening hours |
| Shopper satisfaction | App rating | 4.3 or higher |
| Collection | Orders collected within the time limit | 95% |

## 4. Users
| User | What they need |
|---|---|
| **Shopper** | Order from many stores at once, know when it's ready, collect it quickly and safely. |
| **Runner (picker)** | A clear pick list, the fastest route, and an easy drop-off at the rack. |
| **Store staff** | See incoming orders, prepare items, and hand them to runners. |
| **Mall admin** | Set up the mall layout, kiosks and racks, manage runners, see reports, solve problems. |

## 5. Scope

### In the first version (MVP)
- One mall, one or more kiosks, each with one smart rack.
- Shopper ordering (app or website), runner app, store screen, and admin portal.
- Shortest-route calculation across floors, and the best order in which to visit stores.
- OTP-controlled rack slots for runner drop-off and shopper collection.

### Later versions
- Live indoor tracking of runners (needs Bluetooth or Wi-Fi beacons).
- Combining several orders into one trip (batching), at full scale.
- Chilled slots for food and groceries.
- Many malls in one system, with each mall's settings and data kept separate.
- Home delivery from the mall.

## 6. User journeys

**Shopper**
1. Opens the app, browses stores, and adds items from several stores to one basket.
2. Picks a pickup kiosk and pays.
3. Gets live updates: Order accepted → Being picked → Ready in rack.
4. Gets a collection OTP by SMS and in the app.
5. At the kiosk, enters the OTP or scans the QR code. Their slot opens, they take the order
   and close the door.

**Runner**
1. Receives a new job with its pick list and route.
2. Follows the route store by store and marks each item as picked.
3. At the kiosk, gets a drop-off OTP. Only the assigned slot opens.
4. Places the order, closes the door, and the job is complete.

**Store staff**
1. Sees a new order line on the store screen.
2. Prepares the items and marks them "Ready for runner".
3. Hands them over when the runner arrives.

## 7. Functional requirements
Priority: **P0** = must have for launch, **P1** = should have, **P2** = later.

### Module 1: Mall Setup (Layout)
| ID | Requirement | Priority |
|---|---|---|
| L-1 | Admin uploads the mall layout in 3D, floor by floor. Supported formats: glTF/GLB, IFC (building model) and DXF (CAD). | P0 |
| L-2 | Admin places stores, kiosks and racks on the map. Each has a lat/long plus a floor number. | P0 |
| L-3 | Admin draws walkable paths (corridors, escalators, lifts, stairs). Each connection is a fixed point and has a walking time. | P0 |
| L-4 | Admin marks paths as one-way, staff-only, or temporarily blocked. | P0 |
| L-5 | The system checks the layout for mistakes, such as a store that can't be reached or a gap between floors. | P1 |
| L-6 | Layout changes are saved as versions and can be undone. | P1 |
| L-7 | A built-in drawing tool for malls that have no 3D file. | P2 |

### Module 2: Orders and Picking
| ID | Requirement | Priority |
|---|---|---|
| O-1 | Shopper browses stores and items, and orders from several stores in one basket. | P0 |
| O-2 | Shopper pays once in the app. | P0 |
| O-3 | The system assigns each order to the best available runner, based on distance, current workload and shift. | P0 |
| O-4 | Runner app shows the pick list in route order. | P0 |
| O-5 | Runner marks items as picked, missing, or substituted. The shopper is asked to approve any substitution. | P1 |
| O-6 | Order status is shared with shopper, store and admin in real time. | P0 |
| O-7 | Cancellations and refunds for missing items. | P1 |

### Module 3: Route Calculation and Optimisation
| ID | Requirement | Priority |
|---|---|---|
| R-1 | Calculate the shortest walking route between any two points, using only allowed paths. | P0 |
| R-2 | Routes can cross floors using escalators, lifts or stairs, each with its own time cost. | P0 |
| R-3 | Find the best order to visit all stores in a job, ending at the chosen kiosk. | P0 |
| R-4 | Recalculate the route within 2 seconds when a path is blocked. | P1 |
| R-5 | Combine compatible orders into one trip (batching), within bag and weight limits. | P1 |
| R-6 | Show the route to the runner as a 2D floor map with turn-by-turn steps. | P0 |
| R-7 | Route options for a 3D view. | P2 |

### Module 4: Smart Pickup Rack (IoT)
| ID | Requirement | Priority |
|---|---|---|
| K-1 | Each rack and slot has a unique ID tag, linked to its kiosk. | P0 |
| K-2 | When picking is complete, the system reserves a free slot of the right size for the order. | P0 |
| K-3 | The runner gets a drop-off OTP. It opens only the assigned slot. | P0 |
| K-4 | When the door closes, the slot locks and the order status changes to "In rack". | P0 |
| K-5 | The shopper gets a collection OTP (SMS and app). A QR code is also accepted. | P0 |
| K-6 | Each OTP works once, for one slot only, and expires (default: 24 hours for collection, 15 minutes for drop-off). | P0 |
| K-7 | After 5 wrong attempts, entry is blocked for 10 minutes. | P0 |
| K-8 | Every door open and close is logged with user, slot and time. | P0 |
| K-9 | Each slot reports live status: empty, reserved, occupied, door open, fault. | P0 |
| K-10 | Admin can open a slot remotely. Every remote opening is logged with a reason. | P0 |
| K-11 | Reminders for uncollected orders after 4 hours, then return to store after the time limit. | P1 |
| K-12 | Offline mode: the rack checks OTPs on its own for up to 1 hour without internet, and has battery backup. | P1 |
| K-13 | Chilled slots. | P2 |

### Notifications
| ID | Requirement | Priority |
|---|---|---|
| N-1 | Shopper notified at each status change (push, and SMS for the OTP). | P0 |
| N-2 | Runner notified of new jobs and route changes. | P0 |
| N-3 | Admin alerted to rack faults, blocked paths and late orders. | P0 |

### Admin and reports
| ID | Requirement | Priority |
|---|---|---|
| A-1 | Manage runners, stores, kiosks and racks. | P0 |
| A-2 | Live dashboard: open orders, runner positions (from the last scan), rack slot usage. | P1 |
| A-3 | Reports: fulfilment time, distance walked, collection rate, rack faults. | P1 |

## 8. Non-functional requirements
| Area | Requirement |
|---|---|
| **Modularity** | Each module is a separate service with its own API, so modules can be swapped or reused. A new mall needs only setup data. |
| **Speed** | Route for a job with up to 10 stores calculated in under 1 second. Slot opens within 2 seconds of a correct OTP. |
| **Scale** | At least 500 orders an hour and 50 runners per mall. |
| **Security** | OTPs are stored only in scrambled (hashed) form. All traffic is encrypted. Every rack has its own device certificate. Access depends on the user's role. |
| **Privacy** | Only the shopper data needed is collected, and local data-protection law is followed. |
| **Reliability** | 99.5% uptime during mall opening hours. The rack keeps working through short internet cuts. |
| **Usability** | The runner app can be used with one hand. Large text and buttons on the kiosk screen. |

## 9. How it works (technical approach)

### 9.1 Building blocks
```
 Shopper app ─┐                                   ┌─ Store screen
 Runner app  ─┼──► API Gateway ──► Order Service ─┼─ Admin portal
              │                    Routing Service│
              │                    Layout Service │
              │                    Rack Service ◄─┼──► IoT Hub (MQTT) ◄──► Smart racks
              │                    Notification   │
              └────────────────────────────────── ┘
```
Each service matches one module. They talk to each other through clear APIs and events,
which is what makes the product modular.

### 9.2 Route algorithm
1. **Mall becomes a map of points and links:** the uploaded 3D layout and drawn paths are
   turned into a network ("graph"). Points are store doors, junctions, escalator ends and
   kiosks. Links are walkable paths, each with a walking time. Escalators, lifts and stairs
   connect the floors.
2. **Shortest path between two points:** A* search, a standard fast method for finding the
   shortest path on a map. Distances between all stores are calculated in advance and
   updated when the layout changes.
3. **Best order to visit stores:** this is a "travelling salesman" type problem. With up to
   about 10 stores, the system checks every possible order and picks the best. With more
   stores, it uses quick approximation methods (nearest neighbour, then 2-opt improvement).
4. **Batching (P1):** orders whose stores are close together and that go to the same kiosk
   are combined, as long as the total delivery time for each order does not exceed its
   promise.

### 9.3 Rack control
- Each rack has a small controller connected to the cloud over Wi-Fi or 4G using **MQTT**,
  a lightweight messaging standard for IoT devices.
- Flow: OTP entered → cloud checks it → sends an "open slot X" command → controller
  releases the lock → door sensor confirms open and closed → status sent back.
- In offline mode, the controller checks OTPs itself against a securely stored list.

### 9.4 Main data
Mall, Floor, Location (lat, long, floor), Path segment, Store, Item, Order, Order line,
Runner, Job, Kiosk, Rack, Slot, OTP (hashed), Event log.

## 10. Assumptions
These are our working answers to the open questions until we decide otherwise.
1. The mall can supply its layout as a CAD or 3D building file.
2. Every store, kiosk and rack is located by lat/long **plus** floor number.
3. Runners are employed by the mall operator.
4. Runners follow the on-screen route. There is no live indoor tracking in the MVP.
5. Payment is taken once by the app, and the money is passed on to the stores.
6. Racks are bought from a smart-locker supplier that offers an open API.
7. Slots come in 3 sizes (S, M, L) and there are no chilled slots in the MVP.
8. OTPs are sent by both SMS and in the app.
9. Uncollected orders go back to the store after 48 hours.

## 11. Risks
| Risk | Impact | How we reduce it |
|---|---|---|
| Mall has no usable 3D file | Setup is delayed | Accept 2D floor plans and add the drawing tool (L-7) |
| Indoor GPS is inaccurate | Wrong positions | Use the mapped network, not live GPS, for routing |
| Rack loses internet | Shoppers can't collect | Offline OTP checks and battery backup (K-12) |
| Stores are slow to prepare items | Late orders | Store screens with timers, and track store performance |
| OTP shared or stolen | Wrong person collects | One-time use, expiry, attempt limits, full log |

## 12. Milestones
| Phase | Duration | Output |
|---|---|---|
| 1. Design | 3 weeks | Screen designs, final data model, rack supplier chosen |
| 2. Layout and Routing | 5 weeks | Layout upload and editor, route engine, tested on a sample mall |
| 3. Orders and apps | 6 weeks | Shopper, runner and store apps, payments |
| 4. Rack integration | 4 weeks (alongside phase 3) | OTP flow working with a real rack |
| 5. Pilot | 4 weeks | One mall, one kiosk, limited group of shoppers |
| 6. Launch | — | Full launch at the pilot mall |

## 13. Open questions
1. Which mall will run the pilot, and what layout files does it have?
2. One kiosk or several in the pilot?
3. Who employs the runners: the mall, the stores, or freelancers?
4. Rack: which supplier, or custom-built?
5. Are chilled slots needed from day one (food court, groceries)?
6. Who pays the delivery or service fee: the shopper, the store, or the mall?

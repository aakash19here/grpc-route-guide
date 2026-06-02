# RouteGuide proto, explained simply

Forget the syntax for a second. This file is the **contract** for a maps/GPS-style
service: it lists what you can ask a maps server, and the shape of the data that
flows back and forth.

## The mental model: a navigation app

A **phone (client)** talks to a **maps server**. The `.proto` file defines two things:

1. **The service** — the list of actions you can ask for (the verbs).
2. **The messages** — the data shapes (the nouns).

---

## The data shapes (messages = nouns)

These are the "objects" passed around.

```
Point         📍  a single dot on the map (latitude, longitude)
Rectangle     ▭   a box on the map, defined by two corners (lo, hi)
Feature       🏛️   "there's something here" → a name + the Point it sits on
RouteNote     💬  a chat message pinned to a location → text + Point
RouteSummary  📊  a trip report → how many points, features, distance, time
```

Visually:

```
Point:        ( lat , lng )                    one pin

Rectangle:    lo •-----------+
                 |           |                 a search area
                 +-----------• hi

Feature:      "Statue of Liberty" @ 📍         a named place

RouteNote:    "Traffic ahead!" @ 📍            a sticky note on the map

RouteSummary: { 50 points, 8 places,          end-of-trip stats
                12000 m, 600 s }
```

> Note: a `Point` stores lat/long as integers in "E7" format — real degrees
> multiplied by 10,000,000 — just to avoid decimals. Pure storage trick; ignore
> it conceptually.

---

## The service (the 4 things you can ask)

The interesting part is **streaming** — whether data comes as *one package* or a
*flowing pipe of many packages*. There are exactly 4 combinations, and this file
demonstrates all 4 on purpose. That's the whole point of the example.

```
                        CLIENT sends        SERVER sends
                        ─────────────       ─────────────
1. GetFeature           one  ──────►        ◄──── one
2. ListFeatures         one  ──────►        ◄═══ many (stream)
3. RecordRoute          many ═══►           ◄──── one
4. RouteChat            many ═══►           ◄═══ many (stream)
```

### 1. `GetFeature(Point) → Feature` — Unary (the normal function call)

> "What's at this exact pin?" → "That's the Statue of Liberty."
> One question, one answer. Like any ordinary API call.

### 2. `ListFeatures(Rectangle) → stream Feature` — Server streaming

> "Show me everything inside this box on the map."
> The server might find thousands of places. Instead of one giant response, it
> **dribbles them out one at a time** as it finds them — like search results
> loading as you scroll.

```
   you: "what's in this box?"  ▭
   server: here's one... here's another... here's another... done.
```

### 3. `RecordRoute(stream Point) → RouteSummary` — Client streaming

> You're driving. Your phone **keeps sending your GPS location** every few
> seconds: pin, pin, pin... When you stop, the server replies **once** with the
> trip summary (distance, time, places passed).

```
   you: 📍 📍 📍 📍 📍 ... (whole trip)
   server: "Here's your trip report 📊"  (one reply at the end)
```

### 4. `RouteChat(stream RouteNote) → stream RouteNote` — Bidirectional streaming

> Like a live group chat tied to the map. You **post notes** ("accident here!")
> while at the same time **receiving notes** others posted. Both directions flow
> freely and independently.

```
   you   →  💬 ... 💬 ...... 💬   →  server
   you   ←     💬 .. 💬 . 💬      ←  server   (at the same time)
```

---

## One-sentence summary

> This file describes a **map service** with 4 endpoints, each chosen to showcase
> a different gRPC streaming style — single-shot, server-firehose,
> client-firehose, and full two-way — using simple map data types (pins, boxes,
> named places, notes, trip reports).

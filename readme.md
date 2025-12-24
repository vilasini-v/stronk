# Gym App – Architecture & Firestore Data Model

This document is a **reference guide** for your gym app. It explains **navigation structure**, **Firestore collections**, and **how data flows** between screens (Home → Workout → Calendar → Exercises).

---

## 1. App Goals (What the app should do)

Your app supports:

1. Selecting **body parts** to train today
2. Viewing and logging **exercises** for selected body parts
3. Tracking **daily workout completion** (for calendar view)
4. Viewing **past workouts** by day (calendar → details)
5. Adding/editing exercises per body part

The design prioritizes:

* Fast calendar loading
* Clean separation of workout logs vs exercise definitions
* Easy future expansion (stats, streaks, PRs)

---

## 2. Navigation Structure (Expo Router)

```
app/
├── (tabs)/
│   ├── index.tsx        # Home
│   ├── about.tsx
│
├── pages/
│   ├── workout.tsx     # Select body parts & exercises
│   ├── weigh_in.tsx    # Weight logs
│   ├── exercises.tsx   # Manage exercise library
│   ├── calendar.tsx    # Workout history
```

### Navigation Rules

* Buttons navigate using:

```ts
router.push('/pages/workout')
```

* Screen titles are controlled **only by the Stack**, not file names
* `(tabs)` should not appear as a visible heading

---

## 3. Firestore High-Level Design

You will use **multiple collections**, each with a single responsibility.

### Collections Overview

| Collection        | Purpose                               |
| ----------------- | ------------------------------------- |
| `bodyParts`       | Master list of body parts & exercises |
| `exerciseLibrary` | Optional reusable exercises           |
| `workoutDays`     | Calendar summary (fast load)          |
| `workoutSessions` | Full workout details per day          |
| `weighIns`        | Body weight logs                      |

---

## 4. Body Parts & Exercises (Master Data)

### Collection: `bodyParts`

Each document represents **one body part**.

```js
bodyParts (collection)
 └── chest (doc)
     └── exercises: [
          {
            id: "bench_press",
            name: "Bench Press",
            defaultSets: 3,
            defaultReps: 10,
            info: "Flat barbell press"
          },
          {
            id: "incline_db",
            name: "Incline Dumbbell Press",
            defaultSets: 3,
            defaultReps: 12
          }
        ]
```

### Why this works

* Loads once
* Reused across workouts
* Exercises can be added per body part

---

## 5. Workout Day Summary (Calendar Fast Load)

### Collection: `workoutDays`

This collection is **ONLY for calendar display**.

```js
workoutDays (collection)
 └── 2025-01-10 (doc)
     {
       completed: true,
       bodyPartsHit: ["chest", "triceps"],
       exerciseCount: 6,
       timestamp: serverTimestamp()
     }
```

### Used for:

* GitHub-style activity calendar
* Green / gray day indicators
* Fast monthly queries

❗ Does NOT store exercise details

---

## 6. Workout Session Details (Heavy Data)

### Collection: `workoutSessions`

Each document stores **everything done on a specific day**.

```js
workoutSessions (collection)
 └── 2025-01-10 (doc)
     {
       bodyParts: {
         chest: [
           {
             name: "Bench Press",
             sets: 3,
             reps: 10,
             weight: 60,
             completed: true
           }
         ],
         triceps: [
           {
             name: "Tricep Pushdown",
             sets: 3,
             reps: 12,
             weight: 40
           }
         ]
       },
       notes: "Felt strong",
       durationMinutes: 75
     }
```

### Loaded only when:

* User taps a specific calendar day
* User views workout details

---

## 7. Why Two Collections for Workouts?

### ✅ YES — This is the correct approach

| Calendar Needs      | Workout Detail Needs |
| ------------------- | -------------------- |
| Very fast           | Can be heavy         |
| Minimal data        | Full exercise data   |
| Month-level queries | Single-day load      |

This avoids loading **all exercises for the entire month**.

---

## 8. Adding Exercises

### Screen: `pages/exercises.tsx`

Flow:

1. Select body part (dropdown)
2. Add exercise
3. Save to `bodyParts/{bodyPart}` document

```js
{
  name: "Cable Fly",
  defaultSets: 3,
  defaultReps: 15,
  info: "Keep elbows slightly bent"
}
```

---

## 9. Weigh-In Logs

### Collection: `weighIns`

```js
weighIns (collection)
 └── autoId
     {
       weight: 72.4,
       date: "2025-01-10",
       timestamp: serverTimestamp()
     }
```

Used for:

* Weight tracking charts
* Historical logs

---

## 10. Button Architecture (UI)

### Reusable Button Props

```ts
type ButtonProps = {
  label: string
  onPress: () => void
  variant?: 'primary' | 'secondary'
}
```

Use **navigation functions** as props:

```ts
<Button
  label="Start Workout"
  onPress={() => router.push('/pages/workout')}
/>
```

---

## 11. Future Extensions (Easy to Add)

* Workout streaks
* Personal records (PRs)
* Volume per body part
* Rest day detection
* AI workout suggestions

---

## 12. Design Principles (Remember This)

✅ Separate **definition data** from **activity data**

✅ Calendar = summary only

✅ Details loaded on demand

✅ One document per workout day

---


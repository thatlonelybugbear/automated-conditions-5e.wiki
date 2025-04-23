# 🎯 Automated Conditions 5e: Roll Flags Guide

Automated Conditions 5e (AC5e) processes Active Effects with relevant module flags. If the effect's condition evaluates to `true`, it alters the relevant roll accordingly.

---

## 📦 Flag Types

### `flags.automated-conditions-5e.ACTIONTYPE.MODE`

Affects **rolls made by the actor** who has this flag.

---

### `flags.automated-conditions-5e.aura.ACTIONTYPE.MODE`

Affects **rolls made by other actors** whose token is within range of the source token.

#### Required:
- `radius=10;` — Sets the aura range in grid units.

#### Optional:
- `singleAura;` – Only one aura of the same name applies (strongest or closest).
- `includeSelf;` – Affects the aura source as well.
- `allies;` – Affects only allies of the aura source.
- `enemies;` – Affects only enemies of the aura source.

If neither `allies` nor `enemies` is used, the aura affects all tokens in range.

---

### `flags.automated-conditions-5e.grants.ACTIONTYPE.MODE`

Affects **rolls made against the actor** (i.e., when the actor is the *target* of the roll).

---

## 🛠 How to Use

### Step 1: Choose `ACTIONTYPE`

Replace `ACTIONTYPE` with a roll type to affect:

#### General Types:
- `all`
- `attack`
- `check`
- `damage`
- `save`

#### Specific Types:
- `concentration`
- `death`
- `initiative`
- `skill`
- `tool`

---

### Step 2: Choose `MODE`

Replace `MODE` with one of the following:

- `advantage` — Grants advantage  
- `disadvantage` — Imposes disadvantage  
- `bonus` — Adds a numeric or calculated bonus  
- `critical` — Forces a critical success  
- `fumble` — Forces a critical failure  
- `success` — Treats the roll as a success  
- `fail` — Treats the roll as a failure  

---

### Step 3: Add Conditions in the Effect's `value` Field

Conditions are **semicolon-separated** expressions evaluated against a sandbox.

> ✅ If **any condition is true**, the roll is affected.

---

## ➕ Bonus-Specific Keywords

When using `MODE = bonus`, include: 
```text
bonus=XXX;
```

Where XXX is:

- A fixed number (e.g., bonus=2;)

- A formula, referencing actors via:

  - `@` or `rollingActor` — e.g., `@abilities.cha.mod` or `rollingActor.cha.mod`

  - `#` or `targetActor` — e.g., `##attributes.spell.dc` or `targetActor.concentration.effects.size`

  - `auraActor` — e.g., `auraActor.attributes.ac.value` for any aura related ones.

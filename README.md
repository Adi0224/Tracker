# Meal log

A calorie and protein tracker that runs as a [Claude](https://claude.ai) artifact. You describe what you ate, Claude estimates the nutrition, and you approve it before it counts toward your day.

## Features

- **Daily totals:** calories and protein against your goals, plus carbs, fat, fiber, sugar, sodium and saturated fat. Over-limit values turn red.
- **Estimate with Claude:** type a food in plain English ("2 eggs, toast with butter"). A review window shows the breakdown and how much of your remaining calories it uses. Then you log it, save it as a preset, or both.
- **Presets:** one-tap logging for meals you eat often, sorted into Meals, Snacks, Ingredients or your own categories. Search, edit, rename and move them between categories.
- **Portions:** log any preset at ½×, 1×, 1½× or 2×, and change a logged meal's portion later.
- **Ingredients and meal builder:** keep single ingredients with serving sizes, combine them into a new meal, and save it as a preset.
- **Plan:** plan days ahead. Drag items between and within breakfast, lunch, dinner and snacks, log them as you eat, or unlog them.
- **Suggestions:** Claude suggests 3 options that fit what you have left today, based on your kitchen list and the preferences you write in "About me".
- **Misc calories:** a quick-add box for extras like cooking oil or a bite of something.
- **Week strip:** the last 7 days at a glance, with planned days shown in grey.
- Light and dark mode, and works on phones.

## Set up your own copy

Each person publishes their **own** copy. Your copy has its own private data, and every estimate and suggestion runs on **your** Claude account, not anyone else's.

1. Download `index.html` from this repo.
2. In a chat on [claude.ai](https://claude.ai), attach the file and send:

   > Publish this file as an artifact. Declare these capabilities: `db` with the rule `{ path: "", read: "owner", write: "owner" }`, `user`, and `sample`.

3. Open the artifact. On first load, set your daily calorie and protein goals.
4. Optional: open **My kitchen and food preferences** and fill in what you usually have and any diet notes (vegetarian, allergies, foods you avoid). Suggestions use both.

The first time you tap **Estimate** or **Suggest**, Claude asks permission to run.

### What the capabilities do

| Capability | Used for |
|---|---|
| `db` | Stores your log, presets, plans, goals and kitchen list with the artifact. The rule above makes all of it readable and writable only by you, the owner. |
| `user` | Identifies the viewer, so the `db` rules can tell whether it's you. |
| `sample` | Calls Claude for estimates and suggestions. It runs as whoever is using the page. |

Without `sample`, the page still works, but you enter numbers by hand. Without `db`, nothing is saved.

### Sharing

With the `read: "owner"` rule, anyone you share your artifact link with sees an empty tracker and can't change anything. To give someone a tracker, send them this repo so they can publish their own copy.

## Data model

Everything lives in the artifact's `db`:

| Path | Contents |
|---|---|
| `meals/<id>` | One logged item: `date` (YYYY-MM-DD), `type` (Breakfast, Lunch, Dinner or Snack), `name`, `items[]`, nutrient totals, optional `q` (portion) and `planKey` |
| `recipes/<id>` | One preset or ingredient: `name`, `category`, optional `serving`, `items[]` and nutrient totals |
| `plans/<YYYY-MM-DD>` | `{ slots: [{ id, type, r: <recipe id>, q? }] }` |
| `settings/goals` | `{ cal, protein }` |
| `settings/pantry` | `{ text }`, your kitchen list |
| `settings/profile` | `{ notes }`, your "About me" text |
| `settings/categories` | `{ list }`, preset categories |

Nutrient fields are `cal`, `protein`, `carbs`, `fat`, `fiber`, `sugar`, `sodium` (mg) and `satfat`. Every other value is in grams.

## Accuracy

Estimates come from Claude using typical nutrition values, so they can be off, especially for restaurant food and anything without a stated amount. Open any logged item to see what was assumed and correct the numbers.

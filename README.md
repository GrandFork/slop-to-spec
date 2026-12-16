# Slop to Spec

**Free · v1.1.0** &nbsp; [Get the skill](./SKILL.md) · [Open on Agensi](https://agensi.io/skills/slop-to-spec-turn-messy-prompts-into-clear-requirements) · [Seven examples](#seven-industry-examples)

Describe what you want in everyday language. Slop to Spec writes a **plain-language brief** you can check and a **copy-ready prompt** that uses the vocabulary of the person doing the work.

![Slop to Spec before and after. A request to move a fence, trees and mountains at different speeds becomes a prompt for horizontal parallax scrolling with a camera reversal check.](./assets/slop-to-spec-game-development.png)

> “Make the music dip whenever the announcer speaks” describes **audio ducking**.
>
> “Flag the clothes that are just sitting there” needs a question. **What counts as a slow seller in your store?**

## Get started

**On Agensi** — Select [Slop to Spec](https://agensi.io/skills/slop-to-spec-turn-messy-prompts-into-clear-requirements) and send your request. No scripts, API keys or extra tools are required.

**From GitHub** — Open [SKILL.md](./SKILL.md) and copy the instructions starting at the Slop to Spec heading into a fresh chat. Add your request below them.

1. **Describe the work.** Paste a rough idea, transcript, existing prompt or brief. Include any wording, measurements or limits that have to stay exact.
2. **Review the brief.** If your meaning is clear, you get both outputs right away. If something could mean more than one thing, the skill asks you one direct question at a time. It uses your answers in both outputs.
3. **Copy the prompt.** Paste it into the chat that will do the work. Supply any files it needs there. The prompt includes a practical way to check the result.

## How it interprets your request

The skill infers the field and the role from the work you describe. A developer asking how to prevent duplicate shipments gets a prompt about **idempotency**. A dispatcher asking about empty trips gets a prompt for reporting **deadhead miles**.

| What you give it | What happens |
| --- | --- |
| A clear description of a technique | It names the technique and describes the behavior you expect. |
| An outcome that several methods could achieve | It specifies the outcome and leaves the method open. |
| An ambiguous word or edit | It asks you what you mean and keeps unresolved points visible. |
| An exact label, number or exclusion | It carries that constraint into both outputs, including after edits. |
| A choice you leave to the person doing the work | It passes the choice along without making a recommendation. |

## Seven industry examples

Jump to [game development](#game-development) · [construction](#commercial-construction) · [software](#software-engineering) · [freight](#freight-and-logistics) · [audio](#audio-production) · [printing](#graphic-design-and-printing) · [retail](#retail-and-inventory-management)

The first six examples pair a rough request with its copy-ready prompt. The [retail example](#retail-and-inventory-management) shows the full exchange, including the question and the customer's answer. Brackets identify materials to supply in the destination chat.

### Game development

**Gameplay programmer** · Horizontal parallax scrolling

> In my side scrolling game I want the fence close to you to slide by fast, the trees to move slower and the mountains way back to barely move at all. It should work going either way.

**Copy-ready prompt**

```text
In [game project], implement horizontal parallax scrolling driven
by camera movement. Make the foreground fence scroll past quickly,
the midground trees move more slowly and the distant mountains
shift only slightly.

Move the camera left and right. Verify that all three layers
reverse direction and retain the same relative speeds.
```

### Commercial construction

**Construction estimator** · Quantity takeoff

> Go through these building plans and figure out how many square feet of wall we need to paint in each office. Take out the doors and windows. Just the walls, no ceilings. Give me a total too.

**Copy-ready prompt**

```text
Use [building plans] to perform a quantity takeoff for interior
wall painting. Calculate each office's gross wall area, deduct
door and window openings and exclude ceilings.

Report net paintable wall area in square feet for each office
and for the project as a whole. Check dimensions and deductions
against the plans. Verify that the office totals add up to the
project total.
```

### Software engineering

**Backend developer** · Idempotent shipment creation

> If our warehouse app sends the same shipment request twice because the first one timed out, don't make a second shipment. Give back the original shipment number. Every request has its own ID and retries use the same one.

**Copy-ready prompt**

```text
Make shipment creation idempotent in [warehouse app]. Use the
existing request ID as the idempotency key. Each new shipment
request has a unique ID. Retries reuse that ID.

If the app retries after a timeout, return the original shipment
number without creating another shipment. Simulate a timeout and
retry with the same ID. Verify that only one shipment exists for
that ID and the response contains its original shipment number.
```

### Freight and logistics

**Transportation operations analyst** · Deadhead and loaded miles

> Go through my driver logs and show me how many miles each truck drove empty to pick up each load and how many miles they drove with the load. Show both for every load. Don't include the drive back to the yard.

**Copy-ready prompt**

```text
Use [driver logs] to report two mileage figures for each load
and its assigned truck.

- Deadhead miles are the empty miles driven to the pickup.
- Loaded miles are the miles driven while carrying that load.

Exclude the return trip to the yard from both figures. Reconcile
each load, truck assignment and mileage figure against the logs.
```

### Audio production

**Audio mixing engineer** · Automatic music ducking

> Mix my radio ad so the music drops down on its own when the announcer starts talking and comes back up when she stops. Don't change how loud her voice is.

**Copy-ready prompt**

```text
Apply automatic music ducking to [radio ad audio]. Use the
announcer's voice to trigger attenuation of the music during
speech. Restore the music to its previous level when she stops.
Keep the announcer's vocal level unchanged.

Listen through each transition to verify that the music drops
and recovers. Compare the voice level with the original mix.
```

### Graphic design and printing

**Prepress specialist** · Full bleed and trim size

> I'm printing postcards. Make the background picture go all the way to the edges even if the printer cuts a little off. They want an extra eighth of an inch on all four sides. The finished cards should be 6 by 4 inches.

**Copy-ready prompt**

```text
Prepare [background image] for full-bleed postcard printing.

- Finished trim size — 6 × 4 inches
- Bleed — 0.125 inches on all four sides
- Artwork size including bleed — 6.25 × 4.25 inches

Extend the image through the entire bleed area. Verify the trim
size and check that a slight shift within the bleed allowance
will not expose a white edge.
```

### Retail and inventory management

**Inventory analyst** · Defining slow-moving stock

**You**

> I run a clothing store. Go through my sales export and flag the items that are just sitting there. I need it by size and color.

**First brief**

Review the sales export and flag slow-moving inventory for each product, size and color combination. The sales threshold and time period are still open.

**Slop to Spec asks**

> What counts as an item that's “just sitting there” in your store?

**You**

> Anything in stock that's sold fewer than three units in the last 30 days. Include zero sales. My export has current stock and 30-day units sold for every size and color.

**Revised brief**

Use the sales export to flag each in-stock product, size and color combination that sold zero, one or two units in the last 30 days. Check that the results include items with zero sales and exclude out-of-stock items and variants with three or more units sold.

**Copy-ready prompt**

```text
Use [sales export] to identify slow-moving inventory in my
clothing store. The export contains current stock and units sold
in the last 30 days for every product, size and color combination.

Evaluate each variant separately. Flag a variant only when its
stock on hand is greater than zero and it sold fewer than three
units in the last 30 days.

Verify that in-stock variants with zero sales are flagged. Check
that out-of-stock variants and variants with three or more units
sold are excluded.
```

The owner supplied the threshold. At two units sold, an in-stock variant is flagged. At three, it drops off the list.

## If you’re missing details

If a missing source determines what you want, the skill asks for it. If you already know what to ask for, you can supply the source later in the chat that will do the work.

Say **“No more questions. Give me what you have.”** to stop early. If a decision is still open, the provisional brief and prompt flag it and explain which work must wait.

Slop to Spec prepares the brief and prompt only. It works with the information you supply in chat. Keep passwords and private credentials out of your notes. Review placeholders and exact wording before using the prompt.

## More from GrandFork

[Explore GrandFork on Agensi](https://agensi.io/creators/grandfork) · [Back to top](#slop-to-spec)

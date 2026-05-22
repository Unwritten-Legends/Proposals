# Forging, Materials, and Gear Weight Implementation Plan

Status: Draft 1

This plan covers two related pieces of work:

- make the current forging process safer, clearer, and less punishing to use
- standardize gear weights and material requirements so forging can move away from rigid `IngotSize` buckets

The intended first implementation should be conservative: use the finished weight of a weapon, shield, or armor piece as the primary material requirement, then add a future-ready recipe model for secondary materials such as grips, hafts, straps, lining, wire wrap, bone fittings, and similar craft details.

## Current Model

Existing important conventions:

- `OreAmount` is the best available canonical quantity for metal.
- One `OreAmount` unit represents 2 ounces of metal.
- Eight `OreAmount` units represent 1 pound of metal.
- Current fixed ingot sizes map as:

| IngotSize | OreAmount | Metal weight |
| --- | ---: | ---: |
| `SLIVER` | 1 | 2 oz |
| `SMALL` | 8 | 1 lb |
| `MEDIUM` | 64 | 8 lb |
| `LARGE` | 512 | 64 lb |

Current relevant files:

- `Lib/Interfaces/Forging/IMeltable.cs`
- `Lib/Data/Enums/Crafting/IngotSizes.cs`
- `Lib/BaseObject/Forging/Ingot.cs`
- `Lib/BaseObject/Forging/Ore.cs`
- `Lib/BaseObject/Forging/OreLiquid.cs`
- `Lib/BaseObject/Forging/OreLiquidContainer.cs`
- `Lib/BaseObject/Forging/Furnace.cs`
- `Lib/BaseObject/Forging/Bellows.cs`
- `Lib/BaseObject/Forging/Crucible.cs`
- `Lib/BaseObject/Forging/Anvil.cs`
- `Lib/BaseObject/Forging/Hammer.cs`
- `Lib/BaseObject/Forging/Grinder.cs`
- `Lib/BaseObject/Forging/Blade.cs`
- `Lib/BaseObject/Forging/Hilt.cs`
- `Lib/BaseObject/Forging/ForgableObject.cs`
- `Lib/BaseObject/Forging/IngotMold.cs`
- `Lib/BaseObject/Forging/Tongs.cs`
- `Lib/BaseObject/Forging/OilTrough.cs`
- `Lib/BaseObject/Mechanisms/ComponentMold.cs`
- `Lib/BaseObject/Mechanisms/MechanismComponent.cs`
- `Lib/BaseObject/Mechanisms/Tool.cs`
- `Lib/BaseObject/Mechanisms/WorkBench.cs`
- `Lib/BaseObject/Firearms/BulletMold.cs`
- `Lib/BaseObject/Liquid/LiquidContainer.cs`
- `Lib/Effects/ItemEffects/TemperatureEffect.cs`
- `Daemons/CraftDaemon.cs`
- `Daemons/MaterialsDaemon.cs`
- `Lib/Data/Daemons/Material/Material.cs`
- `Lib/Data/Daemons/Craft/CraftData.cs`
- `Lib/Data/Daemons/Craft/CraftRecipes.cs`
- `Lib/Command/Recipes.cs`
- `Lib/BaseObject/Weapons/Weapon.cs`
- `Lib/BaseObject/Armor/Armor.cs`
- `Lib/BaseObject/Armor/Shield.cs`
- `Lib/Data/Enums/SpecificWeaponTypes.cs`
- `Lib/Data/Enums/ArmorTypes.cs`
- `Lib/Data/Enums/ShieldTypes.cs`

Important quantity caveat:

- Ingots and molten metal use `OreAmount` as direct metal yield.
- Raw ore also uses `OreAmount`, but its object weight is intentionally larger than its smelted yield. A small ore/nugget currently weighs about 4 pounds and refines to 1 pound of metal. Do not accidentally make raw ore weight equal finished metal yield unless that economy change is intentional.

Existing crafting infrastructure:

- `CraftDaemon` already loads recipe tables from `xml/tables/crafting/*.xml`.
- The `recipes` command already displays known recipe categories.
- New material requirement data should be a staff-facing accounting/profile layer first. It may cross-reference this infrastructure, but it should not turn unavailable smithing work into player-visible recipes.

## Design Goals

- Players should not lose molten metal because of unclear syntax, failed actions, or transaction bugs.
- Forge state should be legible: heat, contents, capacity, and next useful action should be reasonably discoverable.
- Ingots should be friendly by weight, not constrained by fixed size categories.
- Gear requirements should be predictable and staff-visible.
- Existing XML and player saves should load safely.
- The first pass should avoid requiring every item to have a handcrafted multi-material recipe.
- The data model should support richer recipes later without another redesign.

## Non-Goals For First Pass

- Do not build the entire future crafting system.
- Do not require density simulation for every material yet.
- Do not attempt perfect historical realism at the cost of playability.
- Do not force all old item XML to be updated before the game can boot.
- Do not make leather, wood, cloth, bone, or gemstone forging behave like molten metal unless a later crafting flow explicitly supports that.

## Phase 0: Baseline Tests And Staff Audit

Before changing behavior, add tests or repeatable staff scripts for the current flows.

Checklist:

- [ ] Test heating a forge with a burning fuel object.
- [ ] Test pumping bellows before and after the forge is hot.
- [ ] Test refining a valid metal ingot in a crucible.
- [ ] Test refining with a mixed valid/invalid crucible inventory.
- [ ] Test refining an alloy recipe.
- [ ] Test pouring molten metal from crucible to mold.
- [ ] Test accidental hot-object contact damage.
- [ ] Test cooling a full mold.
- [ ] Test cooling a partial mold.
- [ ] Test component mold casting and recycling.
- [ ] Test bullet mold casting and ammunition output.
- [ ] Test pouring molten metal into an invalid container.
- [ ] Test old hammer/anvil/grinder behavior with a legacy `Blade`, if any are reachable.
- [ ] Test workbench recipes that consume forged mechanism components.
- [ ] Test appraise output for ore, ingot, crucible, mold, weapon, armor, and shield.
- [ ] Generate a current reference dump of ore, ingot, component, tool, weapon, armor, and shield template weights and `OreAmount` values.

Recommended staff/report command or script:

`Scripts/Reports/forging_material_audit`

Report fields:

- object path
- object class
- ids/nouns/adjectives
- item type, such as `SpecificWeaponType`, `ArmorType`, or `ShieldType`
- material
- material class
- current weight
- current `IngotSize`
- current `OreSize`, for raw ore
- current `OreAmount`
- computed expected `OreAmount`
- raw item weight vs smelted yield, for ore
- mismatch notes

## Phase 1: Fix Forge Heat And Fuel Usability

Problems to fix:

- New temperature effects appear to apply their initial amount twice.
- Furnace heat can exceed the intended pump cap when heat is created by receiving a burning object.
- Players naturally try `put log in forge` then `light log`, but lighting an object inside a container is currently blocked before the furnace can react.
- Bellows feedback is opaque and can consume roundtime even when no meaningful heating occurs.
- Temperature effect duration is also being used as the actual temperature value, which is fragile.

Implementation plan:

- [ ] Fix `TemperatureEffect.ModifyTemperature(BaseObject, int)` so a newly created effect does not double-apply `amount`.
- [ ] Add a single furnace temperature clamp helper, for example `Furnace.ClampTemperature()`, and use it for both burning fuel and bellows pumping.
- [ ] Decide the desired maximum normal forge temperature. Current bellows logic implies `2500`.
- [ ] Allow fuel to be lit inside a furnace, either by relaxing `FlammableObject.IndirectLight` for `Furnace` or by giving `Furnace` a specific light interaction.
- [ ] Improve bellows messages:
  - too cold: "The forge is not hot enough for the bellows to catch."
  - useful pump: "The coals flare hotter as you pump the bellows."
  - capped heat: "The forge is already roaring as hot as the bellows can make it."
- [ ] Avoid charging full roundtime when pumping cannot do anything useful.
- [ ] Add `look forge` or appraise details showing a readable heat band:
  - cold
  - warm
  - hot
  - forging hot
  - white hot
  - dangerously hot

Acceptance criteria:

- A player can light fuel after placing it in the forge.
- Initial fuel heat is not doubled.
- Furnace heat is capped consistently.
- Bellows feedback explains whether the pump helped.

## Phase 1A: Cap Accidental Hot-Object Contact Damage

Problems to fix:

- Accidentally interacting with a very hot forging object can inflict extreme fire damage.
- `OreLiquid.Consume` currently uses `DoCrit(CritTypes.FIRE, 9000, ...)`, which is appropriate only for intentionally drinking molten metal, not for accidental handling mistakes.
- Players can confuse crucibles, molds, liquids, and hot workpieces while learning the system, so the penalty for a bad interaction should be clear but not wildly punitive.

Decision for this pass:

- Cap accidental hot-object contact damage at about 50 fire damage per action.
- Target accidental handling burns to the relevant hand/arm when possible, rather than the whole body.
- Preserve meaningful danger and messaging: the player should immediately understand they touched something dangerously hot.
- Do not apply the accidental-contact cap to explicitly suicidal actions such as drinking, gulping, or guzzling molten metal unless staff decides those should also be softened.
- Prefer refusing unsafe handling before damage when the command intent is clear, for example "That is too hot to handle without tongs."

Recommended helper:

```csharp
public static class ForgingSafety
{
    public const int AccidentalHotContactDamageCap = 50;

    public static void ApplyHotContactDamage(Body body, BaseObject item, Limb limb = null)
    {
        // Calculate severity from item/liquid temperature, then cap accidental contact.
    }
}
```

Implementation plan:

- [ ] Audit all hot-object and molten-metal interaction paths:
  - grabbing/holding hot items
  - moving hot molds or crucibles
  - pouring/filling molten metal into invalid destinations
  - dropping, spilling, or touching `OreLiquid`
  - explicit consume actions on `OreLiquid`
- [ ] Replace accidental hot-contact crits with the shared capped helper.
- [ ] Keep deliberate molten-metal consumption separate from accidental contact.
- [ ] Add clear feedback:
  - "The metal is far too hot to handle barehanded."
  - "You burn your hand as you brush against the heated metal."
  - "Use tongs or quench it first."
- [ ] Ensure tongs and quenching commands provide the safe path immediately after warning/damage.

Acceptance criteria:

- A mistaken hot-object interaction cannot deal more than the accidental-contact cap in one action.
- Very hot objects still feel dangerous and require tongs/quenching.
- Accidentally touching a hot object gives actionable next-step feedback.
- Explicitly drinking molten metal remains separately defined and tested.

## Phase 2: Make Crucible Refining Transactional

Problems to fix:

- `Crucible.DoRefine` can move existing `OreLiquid` to null, then return early without restoring it if an invalid item is found.
- `IsRefining` exists, but does not appear to block pour/fill/refine/move interactions during the delayed refine callout.
- During the delayed callout, liquid may temporarily exist as generic `METAL`.
- Crucible capacity is weight-heavy but drink-light, making appraise/capacity behavior inconsistent.
- Alloy failures provide too little actionable feedback.
- Alloy ratios currently appear to be all-or-nothing exact integer matches; a missed ratio can turn an entire batch into generic `METAL`.

Decision for this pass:

- Preserve 100% of material on successful refining, casting, cooling, trimming, and reclaiming unless a recipe explicitly documents loss.
- Bad alloy ratios should be refused by default during preflight rather than creating generic unusable metal.
- Intentional generic mixed metal should require an explicit confirmation command.
- Pending alloy attempts should preserve component metal identity until a valid alloy result is produced.
- Larger alloy batches may produce the largest valid whole-batch amount and leave original-material leftovers behind.

Implementation plan:

- [ ] Treat refining as a transaction:
  - inspect all contents first
  - validate all meltables
  - validate forge temperature
  - validate material compatibility
  - only then remove or combine objects
- [ ] Ensure every early return restores any temporarily moved liquid.
- [ ] Make `IsRefining` enforce a lock on:
  - `refine`
  - `pour`
  - `fill`
  - receiving new contents
  - removing contents
  - moving the crucible, if needed for safety
- [ ] Keep pending alloy/refine state in a dedicated object rather than mutating live liquid to generic `METAL`.
- [ ] Set crucible ore-liquid capacity explicitly in `MaxHeldDrinks`, or derive it from `MaxHeldWeight` for `OreLiquidContainer`.
- [ ] Add clear capacity output:
  - "The crucible can hold up to 16 pounds of molten metal."
  - "It currently contains 5 pounds and 4 ounces of molten bronze."
- [ ] Improve alloy feedback:
  - exact success: name the alloy produced
  - failed ratio: refuse by default and explain what is missing/excessive
  - insufficient heat: name the highest-temperature ingredient that is blocking refinement
- [ ] Add an alloy preflight step before any destructive merge:
  - identify whether the ingredient set matches a known alloy family
  - compute the closest valid ratio
  - tell the player what is missing or excessive
  - do not consume or merge the metals when the ratio is invalid unless the player explicitly confirms
- [ ] Prefer partial-batch alloying over total failure:
  - convert the largest valid whole batch into the intended alloy
  - leave leftover metal as its original material
  - report the leftovers clearly
- [ ] Add explicit generic-mix confirmation:
  - `refine crucible` should avoid creating generic `METAL` from a known-but-bad alloy ratio
  - `refine crucible confirm` or `mix crucible` can intentionally create generic mixed metal if staff wants that behavior preserved
- [ ] Keep pending alloy state as "copper and tin ready to become bronze" or equivalent, not temporary generic `METAL`.
- [ ] Consider Metallurgy skill as a safety net:
  - low skill: "The proportions look wrong, but you cannot tell why."
  - moderate skill: "The mixture needs more tin."
  - high skill: "Add 4 ounces of tin or remove 1 pound 12 ounces of copper."
  - very high skill: allow tiny tolerance or automatic leftover separation.

Acceptance criteria:

- Failed refining never loses existing molten metal.
- A crucible cannot be meaningfully changed while a refine callout is pending.
- Crucible capacity uses the same unit model as ore liquid.
- Alloy output is predictable and explainable.
- Bad alloy ratios do not silently ruin the full batch.
- Large alloy batches can succeed even when the crucible contains extra source metal, as long as a valid whole-batch amount exists.

## Phase 2A: Normalize Crafting Quality Progression

Problems to fix:

- Successful crafting/refining/mixing can still reduce high-quality input because output quality is clamped by a roll-derived maximum.
- The current `CalculateMaximumCraftingQuality` behavior makes high-quality results depend heavily on repeat attempts and lucky rolls.
- High-quality prepared material often acts mostly as an offense/difficulty aid instead of establishing a meaningful floor for the finished product.
- Repeating the same refinement on the same ingot can feel like gambling until the quality roll finally cooperates.

Decision for this pass:

- A successful crafting/refining/mixing action should not lower input quality unless the recipe explicitly says it consumes quality or causes loss.
- Failure or partial failure may lower quality, damage the material, or destroy the output, but that must be messaged clearly.
- Input material quality should establish the baseline/floor for the output.
- Crafter skill, roll margin, tool quality, and material difficulty should determine how much the crafter can improve the output above that input baseline.
- A roll-derived maximum should limit improvement above the input baseline, not clamp the finished result below the prepared material.
- Repeated refinement should not be the best path to quality. Once the material is at the crafter's practical cap, further successful refinement should preserve it or give clear "no meaningful improvement" feedback.

Recommended helper:

```csharp
public class CraftingQualityResult
{
    public int InputQuality;
    public int OutputQuality;
    public int Improvement;
    public bool Damaged;
    public bool Destroyed;
    public string Message;
}
```

Recommended quality rule:

```text
inputBaseline = weighted average of consumed material qualities
personalCap = skill/stat/tool/material-cap calculation
successImprovement = function of success margin, capped by personalCap - inputBaseline
outputQuality = inputBaseline + max(0, successImprovement)
```

If `personalCap` is below `inputBaseline`, a successful action should preserve `inputBaseline` but not improve it. A failed action may reduce quality according to failure severity.

Implementation plan:

- [ ] Add a shared crafting quality helper instead of duplicating quality math in each tool.
- [ ] Audit all current crafting/refining/mixing paths that call `CalculateMaximumCraftingQuality`.
- [ ] Update `MortarAndPestle`, `Retort`, crucible refining, component casting, bullet casting, and future workbench output to use consistent quality rules.
- [ ] Separate three concepts in code and messaging:
  - input material quality
  - crafter/tool improvement potential
  - failure damage
- [ ] Ensure high-quality material preparation creates a meaningful advantage in finished products.
- [ ] Add output explaining quality preservation, improvement, or damage.

Acceptance criteria:

- A successful refine/craft/mix does not reduce high-quality inputs merely because the roll-derived cap was lower.
- A low-skilled crafter using excellent material can preserve that material on success, but cannot easily improve it.
- A high-skilled crafter can improve material or product quality without needing excessive repeated attempts.
- Failed actions still carry risk, with clear quality-loss or destruction messaging.
- Material quality matters to final products, not only to the chance of making them.

## Phase 3: Replace Fixed Ingot Sizes With Weight-Based Ingots

Problems to fix:

- `IngotSize` forces awkward sizes and makes crafting requirements difficult to tune.
- `SLIVER` currently represents 2 ounces but has no weight in `Ingot.Weight`.
- Molds require exactly fixed-size fills.
- Players need to trim or split metal for recipes.

Decision for this pass:

- Use the same underlying material object/accounting for all small refined metal amounts.
- Display sub-1-pound refined metal as "scrap" or "piece" where that reads better than "ingot."
- Do not create a separate scrap economy yet; this is presentation and usability only.

Implementation plan:

- [ ] Add a serialized `OreAmount` field to `Ingot`.
- [ ] Keep `IngotSize` as a legacy XML compatibility layer:
  - if explicit `OreAmount` exists, use it
  - if only `IngotSize` exists, translate to `OreAmount`
  - avoid writing `IngotSize` for newly generated arbitrary ingots
- [ ] Change `Ingot.Weight` to `OreAmount / 8F`.
- [ ] Change ingot value to use fractional pounds:
  - `Value = round((OreAmount / 8F) * MaterialsDaemon.ValuePerUnit(material))`
- [ ] Make ingot short/appraise output weight-driven:
  - "a 2-ounce bronze ingot"
  - "a 1-pound bronze ingot"
  - "an 8-pound bronze ingot"
- [ ] Add player commands for weight management:
  - `trim ingot to <amount>`
  - `trim <amount> from ingot`
  - `split ingot <amount>`
  - `combine ingots`, if same material and quality
- [ ] Create a smaller ingot/scrap object for trimmed metal.
- [ ] Avoid silent loss unless the player explicitly files, trashes, discards, or confirms destructive cleanup.

Acceptance criteria:

- Any positive `OreAmount` ingot has correct weight.
- Old fixed-size ingots still load.
- New ingots are not limited to four sizes.
- Players can prepare the amount of metal a recipe needs.

## Phase 3A: Normalize Raw Ore Separately From Ingots

Decision for this pass:

- Preserve the current raw ore model where ore object weight can be heavier than refined metal yield.
- Make the distinction visible and explicit in appraise, audits, and staff reference output.
- Defer skill-based yield and ore purity grades to 2.0 crafting.

Problems to fix:

- Raw `Ore` uses the same `IngotSizes` enum but has a different weight/yield relationship than ingots.
- A small ore/nugget currently weighs about 4 pounds and refines to 1 pound of metal.
- Ore appears in treasure tables, hopper deliveries, registries, and player storage, so changing size semantics can have economy-wide effects.
- The name `IngotSize` is misleading on raw ore XML where it is serialized as `OreSize`.

Implementation plan:

- [ ] Keep raw ore yield distinct from raw ore object weight.
- [ ] Add an explicit serialized `OreAmount` or `MetalYieldAmount` compatibility path for `Ore`.
- [ ] Keep legacy `OreSize` loading:
  - `SLIVER` -> 2 ounces of metal yield
  - `SMALL` -> 1 pound of metal yield
  - `MEDIUM` -> 8 pounds of metal yield
  - `LARGE` -> 64 pounds of metal yield
- [ ] Decide whether raw ore should continue to weigh more than its final metal yield.
- [ ] If yes, document the raw-to-refined yield ratio and expose it in appraise:
  - "This ore weighs about 4 pounds and may refine into 1 pound of copper."
- [ ] Do not add skill-based yield or purity-grade mechanics in this pass.
- [ ] Audit treasure and hopper tables that produce ore:
  - `xml/tables/treasure/**`
  - `xml/items/hopper/deliveries/metal/**`
  - `xml/items/crafting/ore/**`
- [ ] Ensure ore-to-liquid refining uses yield amount, not object weight.

Acceptance criteria:

- Ore remains economically distinct from ingots.
- Appraise makes raw weight and metal yield clear.
- Legacy ore XML and player-owned ore still load.
- Treasure and delivery tables do not accidentally flood the game with extra metal.

## Phase 4: Genericize Molds And Fix Cooling

Problems to fix:

- Molds require fixed capacity and fail unhelpfully when partially filled.
- Cooling a mold creates output based on mold size, not actual molten amount.
- `IngotMold.ReceiveCheck` allows ingots even though cooling only works on liquid.
- Component and bullet molds have similar capacity and feedback issues.
- Component molds currently consume approximately 8 ounces or 1 pound of metal depending on component type, but produced components can recycle as only 2 ounces because `MechanismComponent` defaults to `OreAmount = 1`.

Implementation plan:

- [ ] Convert ingot molds to generic ore-liquid molds.
- [ ] Let a mold hold any positive amount up to its capacity.
- [ ] When cooling an ingot mold, create an ingot with `OreAmount = oreLiquid.Drinks`.
- [ ] Preserve old mold XML by treating legacy `IngotSize` as mold capacity, not output identity.
- [ ] Improve partial cooling feedback:
  - if arbitrary ingots are allowed, cooling partial molds should work
  - if a specific mold still requires a target amount, report current and required amount
- [ ] Remove `Ingot` from `IngotMold.ReceiveCheck` unless there is a specific use case.
- [ ] Update component molds to set produced component `OreAmount` from consumed liquid.
- [ ] Audit `MechanismComponent`, `Tool`, and any other `IMeltable` mechanism classes for default `OreAmount = 1` recycle losses.
- [ ] Keep bullet mold behavior fixed-size unless firearms balance says otherwise, but improve messaging.

Acceptance criteria:

- `cool mold` produces an ingot equal to the actual molten metal in the mold.
- Partial ingot molds are useful instead of confusing.
- Cooling feedback says exactly what happened.
- Reclaiming cast components returns the correct amount of material.

## Phase 4A: Modernize Tongs And Active Cooling

Problems to fix:

- Tongs currently move the held object to null and store it on a private `HeldItem` field.
- Tongs are awkward for players because they can pull hot items out of the fire but do not provide an active way to cool what they are holding.
- The 15 pound tongs limit excludes many molds, ingots, armor pieces, and larger workpieces.
- Tongs check container receive rules with prep `on`, then special-case furnaces and oil troughs to move the item `in`.
- If tongs or their saved `HeldItem` get into a bad state, the held object may be difficult to recover.

Implementation plan:

- [ ] Replace private-null storage with a safer holder model, preferably making tongs a constrained container-like object.
- [ ] Ensure an item held by tongs remains visible in `look tongs`, staff inspection, and save recovery.
- [ ] Use the same prep for receive validation that the final move will use.
- [ ] Revisit the 15 pound limit:
  - keep a reasonable limit for small handheld tongs
  - add larger smithing tongs if heavy workpieces should be supported
  - provide a clear "too heavy for these tongs" message
- [ ] Add active cooling syntax:
  - `cool <item> with tongs`
  - `quench <item> in trough`
  - `dip <item> in trough`
- [ ] Let active cooling reduce temperature enough that the item can be safely grabbed, while preserving special tempering behavior for `IForgable` items.
- [ ] Make tongs feedback report whether the held item is still too hot to handle.

Acceptance criteria:

- Tongs do not strand held objects.
- Players can use tongs to make a hot item safe to grab.
- Tongs work cleanly with furnaces, molds, troughs, anvils, and the ground.
- Heavy-object failure is understandable rather than mysterious.

## Phase 4B: Rebuild Oil Troughs As Real Quenching Fixtures

Problems to fix:

- `OilTrough` is currently a `Container`, not a `LiquidContainer`.
- Several trough XML files describe oil or water in the long description, but the oil/water is not necessarily represented as actual liquid state.
- Players report that the visible oil appears to disappear after something is dropped into the trough, even though the trough remains usable.
- `OilTrough.Receive` lowers a hot object's temperature effect to 50, but does not explicitly model oil, water, quenching capacity, or active cooling commands.
- The class is tied to the old `IForgable.Temper` path, while the newer crucible/mold flow does not use it.

Implementation plan:

- [ ] Decide whether the generic class should be renamed to `QuenchingTrough`, with oil/water as configured contents.
- [ ] Make quenching troughs either:
  - inherit from `LiquidContainer`, or
  - keep a dedicated `QuenchingMedium` property if real liquid mechanics are too broad.
- [ ] Add serialized medium data:
  - `QuenchingMedium`: oil, water, brine, special
  - `NeverRunsOut` or equivalent for room fixtures
  - optional cooling strength
  - optional tempering modifier
- [ ] Ensure `look trough` always shows the medium regardless of items currently inside it.
- [ ] Support active commands:
  - `cool <item> in trough`
  - `quench <item> in oil`
  - `dip <item> in trough`
- [ ] Preserve passive behavior when a hot item is placed into the trough.
- [ ] Make old XML load safely by mapping existing `OilTrough` objects to the default oil/water quenching behavior.
- [ ] Review room XML where oil troughs are actually water troughs by description and configure medium appropriately.

Acceptance criteria:

- Oil/water state does not visually disappear after use.
- Quenching works whether the player drops the item in, releases it with tongs, or uses an explicit cooling command.
- Existing trough fixtures remain usable after reload.
- Old `IForgable` tempering behavior still works if any legacy blades are reachable.

## Phase 4C: Audit Bullet Molds And Ammunition Casting

Decision for this pass:

- Preserve the current infinite bullet pile behavior for now, but document it honestly.
- Treat the current 1 pound of molten metal -> one endless `AdvancedItemMaker` bullet pile behavior as an ammunition convenience model, not a finite metal conservation model.
- Improve capacity/cooling messaging and include bullet molds in the material audit.
- Add guardrails so endless bullet piles cannot become an infinite money, recycling, or material-generation source.
- Defer ammunition weight/economy redesign to a later crafting or firearms pass.

Problems to fix:

- `BulletMold` consumes a fixed 1 pound of molten metal and creates an `AdvancedItemMaker` pile with `Uses = 20`, `NeverRunsOut = true`, and `MaxHeldObjects = -1`.
- Because `NeverRunsOut` is true, the pile produces endless bullets despite the `Uses = 20` value.
- Bullet output is an `AdvancedItemMaker`, not individual bullet objects until used, so material, quality, value, recycling, and weight accounting need to be checked separately.
- The produced bullet object has `Weight = 0F`, while the pile represents multiple metal objects.
- Bullet molds use the same "not full" cooling behavior as other molds.

Implementation plan:

- [ ] Keep bullet molds fixed-size and endless-output for this pass.
- [ ] Improve messaging:
  - "The bullet mold needs 1 pound of molten metal."
  - "The mold contains 8 ounces and needs 8 more ounces."
- [ ] Ensure produced bullet piles preserve:
  - material
  - quality
  - current endless-pile semantics
- [ ] Ensure produced bullet piles and generated bullets do not allow:
  - infinite shop value
  - infinite recycling/reclaiming
  - infinite material conversion into other item types
  - unintended bulk storage of free permanent bullets, if that matters to firearm balance
- [ ] Decide whether the pile or individual generated bullets should have sale value. Recommended for this pass: value the pile as a convenience object, but do not allow generated bullets to become a money source.
- [ ] Confirm bullet piles and individual bullets behave consistently when split, used, sold, saved, dropped, or recycled.
- [ ] Add bullet molds to the material audit report.

Acceptance criteria:

- Bullet molds have clear capacity and cooling feedback.
- Bullet output has consistent material/quality/value behavior for an endless ammunition source.
- Ammunition casting does not bypass the material accounting model except where explicitly accepted as the current firearm convenience model.
- Endless bullet piles cannot be exploited for infinite money or reclaimable metal.

## Phase 4D: Triage Legacy Hammer, Anvil, Grinder, Blade, And Hilt Forging

Decision for this pass:

- Mark the old hammer/anvil/grinder/blade/hilt workpiece flow as legacy and unsupported for current player-facing forging.
- Do not delete the code.
- Preserve the old code and representative XML as future smithing reference material.
- Keep loader compatibility for existing saved/archived objects.
- Revisit this path as a possible future smithing enhancement rather than folding it into the current standardization pass.

Problems to fix:

- `Hammer`, `Anvil`, `Grinder`, `Blade`, and old `Hilt`/`ForgableObject` code represent an older workpiece forging model.
- Some old XML still references old forging objects.
- `Hilt` and `ForgableObject` are commented out in code, while legacy XML can still mention them.
- The modern active path appears to be refine -> pour -> cool, but the old path can still confuse staff and players if reachable.

Implementation plan:

- [ ] Decide whether the old workpiece path is:
  - retired and removed from live access
  - preserved only for staff/plot artifacts
  - rehabilitated as the future weapon-shaping step
- [ ] Audit all live room/object references to:
  - `Anvil`
  - `Hammer`
  - `Grinder`
  - `Blade`
  - `Hilt`
  - `ForgableObject`
- [ ] If retired:
  - move or clearly label old XML in an archive/legacy path
  - remove purchasable/reachable old tools
  - keep loader compatibility only where needed for old saved items
  - preserve code comments and implementation notes for future smithing work
- [ ] If rehabilitated:
  - define how hammering/grinding affect quality, damage, durability, and material loss
  - connect workpieces to the new material requirement model
  - make anvil placement and hammer/grinder feedback match the modern forging UX
- [ ] Ensure old `IForgable.Temper` behavior either remains intentionally supported or is replaced by the new quenching fixture API.

Acceptance criteria:

- Staff know whether the old forging path is live, deprecated, or future-facing.
- No reachable old object uses commented-out code paths.
- Hammer/anvil/grinder behavior does not conflict with modern casting/refining.
- Legacy code remains available for future smithing design.

## Phase 5: Make Pouring And Filling Use Weight Units

Problems to fix:

- The liquid code accepts "drinks", but ore-liquid appraisal talks in ounces and pounds.
- A mistaken `pour out` can destroy valuable molten metal.
- Pouring molten metal into invalid containers may destroy targets after the move instead of preventing the move.

Implementation plan:

- [ ] Add ore-liquid-specific amount parsing:
  - `2 ounces`
  - `12 oz`
  - `1 pound`
  - `1 lb`
  - `1 pound 4 ounces`
  - fallback integer syntax can remain temporarily as legacy "units"
- [ ] Convert parsed weight to `OreAmount` with rounding rules:
  - 2 ounces = 1 unit
  - round up only when explicitly acceptable
  - otherwise tell the player the smallest unit is 2 ounces
- [ ] Make ore-liquid pour/fill messages use pounds and ounces, not drinks.
- [ ] Require explicit `pour out crucible` or `dump crucible` for destructive disposal.
- [ ] Refuse invalid ore-liquid destinations before moving the liquid.
- [ ] Fix the generic `DoPour` error path that references the target container when the source lacks enough liquid.

Acceptance criteria:

- Players can pour by pounds and ounces.
- Metal is not silently destroyed by ambiguous syntax.
- Invalid containers are refused cleanly.

## Phase 6: Add Standard Material Requirement Data

The first pass should not try to model every hilt wrapping and rivet. It should create a stable requirement API with simple defaults.

Because `CraftDaemon` and `recipes` already exist, the material requirement work should cross-reference the current craft table ecosystem where useful, but it should not make weapons, shields, armor, or other unavailable smithing work appear as player craft recipes.

Decision for this pass:

- Use Option B: add a separate material/profile layer such as `CraftingRequirementsDaemon`.
- Treat this as staff-facing standardization and fame alteration support, not a new player smithing feature.
- Keep `CraftDaemon` as the player recipe authority for currently supported crafting.
- Cross-reference `CraftDaemon` categories when useful for shared display, validation, or future migration.
- Do not expose weapon, shield, armor, or other unsupported gear profiles through `recipes` unless the underlying player crafting workflow is actually available.
- For mixed-material gear, use the performance-critical material as the primary requirement for the first pass.
- Defer special or magical material minimum-size restrictions unless an exploit or obvious lore issue appears during audit.

Recommended new data model:

```csharp
public class CraftMaterialRequirement
{
    public string SlotName;
    public MaterialTypes[] AllowedMaterialClasses;
    public int OreAmount;
    public bool IsPrimary;
    public bool Required;
    public string Notes;
}
```

Recommended container:

```csharp
public class CraftingRecipeProfile
{
    public string ProfileId;
    public string AppliesToClass;
    public SpecificWeaponTypes? SpecificWeaponType;
    public ArmorTypes? ArmorType;
    public ShieldTypes? ShieldType;
    public float FinishedWeight;
    public CraftMaterialRequirement[] Requirements;
}
```

Data storage options:

- Preferred for consistency with existing daemon data: `xml/tables/crafting/gear_materials/*.xml`
- Alternative if simpler for staff charting: `xml/tables/crafting/gear_materials.json`

Recommended daemon:

`Daemons/CraftingRequirementsDaemon.cs`

Daemon responsibilities:

- load recipe profiles
- consume or cross-reference `CraftDaemon` recipe categories where useful
- provide fallback profiles when no explicit profile exists
- compute required primary material from item weight
- produce staff reference tables for material costs and fame alteration estimates
- validate item templates against expected weights and requirements
- provide helper formatting for appraise/crafting output
- expose player-safe recipe summaries to the existing `recipes` command only when the associated player crafting workflow exists

Phase 1 requirement rule:

```text
Primary material OreAmount = ceiling(FinishedWeightInPounds * 8)
```

Examples:

- 1 lb item = 8 `OreAmount`
- 2.5 lb item = 20 `OreAmount`
- 6 lb item = 48 `OreAmount`

Future recipe rule:

- Primary structural material remains the main requirement.
- Secondary slots can be added without changing the API:
  - grip
  - haft
  - lining
  - straps
  - wire wrap
  - fittings
  - decorative inlay

Example future longsword:

| Slot | Required | Allowed material classes | Example amount |
| --- | --- | --- | ---: |
| blade | yes | `METAL` | 2.75 lb |
| guard/pommel | yes | `METAL` | 0.25 lb |
| grip core | optional | `WOOD`, `BONE`, `METAL` | 0.25 lb |
| grip wrap | optional | `LEATHER`, `FABRIC`, `METAL` | 0.10 lb |

Example future axe:

| Slot | Required | Allowed material classes | Example amount |
| --- | --- | --- | ---: |
| head | yes | `METAL`, `BONE`, `STONE` | 2.5 lb |
| haft | yes | `WOOD`, `METAL`, `BONE` | 2.0 lb |
| grip | optional | `LEATHER`, `FABRIC`, `METAL` | 0.10 lb |

Mechanism component integration:

- Component molds and `WorkBench` recipes are part of the practical metal economy.
- Component recipes should get their own material requirement profiles keyed by `MechanismComponentTypes`.
- Workbench outputs should report which component materials determine the final object's material and quality.
- Existing hard-coded workbench recipes should remain hard-coded for this pass and be audited against the new material requirement chart.

Decision for this pass:

- Preserve the material type and `OreAmount` consumed when casting a `MechanismComponent`.
- Recycle components from their stored material type and amount, not from `MechanismComponent` defaults.
- Use predictable 1:1 material accounting for component casting and recycling unless an existing recipe explicitly documents loss.
- Add staff-facing material requirement profiles for mechanism components, keyed by `MechanismComponentTypes`.
- When `WorkBench` consumes components, preserve enough input material data for the finished object to be audited.
- If all consumed components share one material, let the finished mechanism use that material and the combined amount.
- If consumed components use mixed materials, record the input material breakdown for staff/debug/recycling rather than collapsing it silently.
- Do not redesign invention or make workbench recipes fully data-driven in this pass.

## Phase 7: Standardize Weapon Weights

Use these as draft target weights. The data pass should compare them against existing XML and flag special artifacts for manual review instead of blindly changing everything.

Interim material requirement:

- for metal weapons, primary metal requirement equals finished weight
- for wooden weapons, primary wood requirement equals finished weight
- for mixed weapons, use the dominant structural material for now
- future recipes can split the requirement into multiple slots

Draft weapon chart:

| SpecificWeaponType | Target weight | Primary material for first pass |
| --- | ---: | --- |
| `DAGGER` | 1.0 lb | metal |
| `MAIN_GAUCHE` | 1.5 lb | metal |
| `LONG_KNIFE` | 1.5 lb | metal |
| `RAPIER` | 2.5 lb | metal |
| `SHORTSWORD` | 2.0 lb | metal |
| `CUTLASS` | 2.5 lb | metal |
| `SCIMITAR` | 2.5 lb | metal |
| `BROADSWORD` | 3.0 lb | metal |
| `LONGSWORD` | 3.0 lb | metal |
| `FALCHION` | 3.5 lb | metal |
| `BASTARD_SWORD` | 4.0 lb | metal |
| `CLAYMORE` | 5.5 lb | metal |
| `GREATSWORD` | 6.0 lb | metal |
| `HANDAXE` | 3.0 lb | metal |
| `BATTLEAXE` | 4.5 lb | metal |
| `BROADAXE` | 5.0 lb | metal |
| `WARAXE` | 6.0 lb | metal |
| `CLUB` | 3.0 lb | wood |
| `CUDGEL` | 2.5 lb | wood |
| `MACE` | 3.0 lb | metal |
| `WARHAMMER` | 3.5 lb | metal |
| `MORNINGSTAR` | 4.0 lb | metal |
| `FLAIL` | 4.0 lb | metal |
| `GREATFLAIL` | 7.0 lb | metal |
| `GREATHAMMER` | 8.0 lb | metal |
| `MAUL` | 10.0 lb | metal |
| `STAFF` | 4.0 lb | wood |
| `PARRY_STAFF` | 4.5 lb | wood |
| `LONGSTAFF` | 5.0 lb | wood |
| `TREE_TRUNK` | 40.0 lb | wood |
| `KNUCKLES` | 1.0 lb | metal |
| `AWLPIKE` | 6.0 lb | mixed, metal first pass |
| `CORINTHIAN_AXE` | 7.0 lb | mixed, metal first pass |
| `GLAIVE` | 6.0 lb | mixed, metal first pass |
| `GREATSPEAR` | 6.0 lb | mixed, metal first pass |
| `HALBERD` | 7.0 lb | mixed, metal first pass |
| `JAVELIN` | 2.0 lb | mixed, wood first pass |
| `LANCE` | 10.0 lb | mixed, wood first pass |
| `LUCERNE_HAMMER` | 7.0 lb | mixed, metal first pass |
| `SCYTHE` | 5.0 lb | mixed, metal first pass |
| `SPEAR` | 4.0 lb | mixed, wood first pass |
| `WHIP` | 3.0 lb | leather |
| `ELECTRIC_ROD` | 2.0 lb | mechanism/special |
| `RETRACTABLE_CLAWS` | 2.0 lb | mechanism/special |

Implementation checklist:

- [ ] Add standard weight profiles for every `SpecificWeaponType`.
- [ ] On deserialization, apply a standard weight only if the template does not explicitly define one.
- [ ] Add audit warnings for items whose explicit XML weight differs from the standard by more than a chosen threshold.
- [ ] For `Weapon`, default `OreAmount` from finished weight when:
  - `OreAmount <= 0`
  - material class is `METAL`
  - weapon is not marked special/non-refinable
- [ ] Add future recipe profile overrides for mixed-material weapons.

## Phase 8: Standardize Shield Weights

Draft shield chart:

| ShieldType | Target weight | First-pass material requirement |
| --- | ---: | --- |
| `BUCKLER` | 3 lb | finished weight |
| `ROUND_SHIELD` | 6 lb | finished weight |
| `KITE_SHIELD` | 10 lb | finished weight |
| `TOWER_SHIELD` | 15 lb | finished weight |

Implementation checklist:

- [ ] Add standard shield profiles keyed by `ShieldTypes`.
- [ ] Default shield `OreAmount` from finished weight when material class is `METAL`.
- [ ] Leave room for future shield recipes:
  - face/planks
  - boss
  - rim
  - straps
  - padding
- [ ] Audit existing shield XML for intentionally oversized or artifact shields.

## Phase 9: Standardize Armor Weights

Armor is harder than weapons because the same `ArmorType` can cover different limbs. Use a coverage fraction model instead of assigning one flat weight to every armor object.

Draft full-body target weights:

| ArmorType | Full-body target weight | First-pass primary material |
| --- | ---: | --- |
| `CLOTH` | 6 lb | fabric |
| `LEATHER` | 15 lb | leather |
| `SCALE` | 30 lb | metal |
| `CHAIN` | 35 lb | metal |
| `PLATE` | 45 lb | metal |

Draft coverage fractions:

| Limb/region | Fraction |
| --- | ---: |
| head | 0.08 |
| neck | 0.02 |
| chest | 0.16 |
| back | 0.14 |
| abdomen | 0.10 |
| each arm | 0.08 |
| each hand | 0.02 |
| each leg | 0.12 |
| each foot | 0.03 |

Total full-body coverage fraction: `1.00`.

Implementation rule:

```text
Armor weight = full-body armor weight * sum(covered region fractions)
```

Clamp or minimums:

- minimum useful armor piece: 0.5 lb
- round to nearest 0.25 lb for display and recipe data
- staff may override special items manually

Implementation checklist:

- [ ] Add armor coverage weight helper.
- [ ] Derive default armor weight from `ArmorType` plus covered slots when XML weight is absent.
- [ ] Default metal armor `OreAmount` from finished weight when material class is `METAL`.
- [ ] Add future armor recipes:
  - outer plates/rings/scales
  - backing
  - straps
  - lining
  - fasteners
- [ ] Audit existing armor XML for extreme outliers.

## Phase 9A: Audit Forge Rooms, Tool Access, Shops, And Fixtures

Problems to fix:

- Some smithy rooms have real forge objects, while others describe tools as fake scenery.
- Some tools are supplied through display cases or shop restocking, while others are static room fixtures.
- Old and new forging tools coexist in XML paths.
- Updating code without updating fixtures can leave players unable to perform the documented flow.

Decision for this pass:

- Treat forge capability as room metadata or an external room profile, not a new coded room subclass.
- A forge profile declares staff intent; fixtures and tools still own the actual behavior.
- This supports the longer-term goal of collapsing rooms into one flexible construct with capabilities supplied by properties.
- Prefer an external profile table keyed by room path for the first pass, because it can classify existing rooms without editing every room XML file.
- If the room system later gains first-class capability properties, migrate these profiles into that system.
- The number of forge rooms is expected to be small enough for manual review; classify each discovered room individually rather than relying only on bulk heuristics.

Recommended profile fields:

```xml
<ForgeSiteProfile>
  <RoomPath>xml/realms/example/forge.xml</RoomPath>
  <Role>PUBLIC_FORGE</Role>
  <RequiredFixtures>Furnace,Bellows,Crucible,Tongs,QuenchingTrough</RequiredFixtures>
  <OptionalFixtures>ComponentMold,BulletMold,WorkBench</OptionalFixtures>
  <Notes>Primary public forge for this region.</Notes>
</ForgeSiteProfile>
```

Recommended roles:

- `PUBLIC_FORGE`: player-usable crafting site
- `PRIVATE_FORGE`: usable, but gated by ownership, faction, quest, or area access
- `SHOP_ONLY`: sells tools/materials, but is not a working forge
- `SCENERY`: forge-like description only
- `LEGACY`: old smithing objects preserved but unsupported
- `STAFF_TEST`: builder/admin/test space

Implementation plan:

- [ ] Audit live rooms containing:
  - `Furnace`
  - `Bellows`
  - `Crucible`
  - `IngotMold`
  - `ComponentMold`
  - `BulletMold`
  - `Anvil`
  - `Hammer`
  - `Grinder`
  - `Tongs`
  - `OilTrough` or future `QuenchingTrough`
- [ ] Categorize each location:
  - `PUBLIC_FORGE`
  - `PRIVATE_FORGE`
  - `SHOP_ONLY`
  - `SCENERY`
  - `LEGACY`
  - `STAFF_TEST`
- [ ] Add `xml/tables/crafting/forge_sites.xml` or equivalent profile storage.
- [ ] Build an audit that compares declared role/required fixtures to actual room contents.
- [ ] Manually review each discovered forge-like room and decide its intended role.
- [ ] Ensure every public forge has access to the minimum required tools for the supported flow.
- [ ] Replace fake scenery tools with real tools only where players are meant to use them.
- [ ] Update shop/display-case supply paths to the current templates.
- [ ] Make room descriptions match real functionality:
  - do not describe oil if the trough is configured as water
  - do not mention usable tongs if only fake scenery exists
  - do not imply an anvil/hammer workflow if that path is retired
- [ ] Add a staff fixture audit report listing forge rooms and missing required tools.

Acceptance criteria:

- Every documented public forging step is possible somewhere reachable.
- Room descriptions do not promise tools or media that are not mechanically present.
- Staff can quickly find which forge rooms are complete, partial, old, or scenery-only.
- Forge functionality intent can be changed by metadata/profile updates rather than room subclass rewrites.

## Phase 10: Appraise, Staff Reference, And Player Feedback

Player-facing improvements:

- [ ] `appraise ingot` reports exact metal amount.
- [ ] `appraise ore` reports both raw weight and expected metal yield.
- [ ] `appraise crucible` reports capacity and current molten metal amount.
- [ ] `appraise mold` reports capacity and current molten metal amount.
- [ ] `appraise component` reports reclaimable metal amount.
- [ ] `appraise weapon/armor/shield` reports reclaimable metal when applicable.
- [ ] `recipes` can show material requirements where those requirements are player-visible.
- [ ] Failed actions explain the missing amount or invalid material.
- [ ] Destructive actions with molten metal use explicit wording.

Item protection:

- [ ] Add or expose a player command to mark an owned/held item as protected from trashing and reclaiming.
- [ ] Recommended syntax:
  - `untrashable <item>`
- [ ] Do not use `protect`/`unprotect` for this feature; those verbs should remain available for future combat or defense mechanics.
- [ ] `untrashable <item>` should toggle the state:
  - if the item is trashable, set it to untrashable
  - if the item is untrashable, set it back to trashable
- [ ] Use existing `TrashStatus` infrastructure rather than adding a parallel flag.
- [ ] Protected player items should use `TrashTypes.NEVERREMOVE`, because existing trash cans and janitor cleanup already treat that as the strongest removal protection.
- [ ] Reclaiming, melting, filing, or other destructive material-recovery commands must refuse `TrashTypes.NEVERREMOVE` items with clear feedback.
- [ ] The player must manually remove protection before the item can be destroyed, trashed, melted, or reclaimed.
- [ ] When protection is removed, restore a safe player-owned status such as `PLAYERREMOVE` unless the item is registered or otherwise already has stronger staff/registry protection.
- [ ] Command feedback should be explicit:
  - "$Oh is now untrashable."
  - "$Oh is now trashable."
- [ ] `appraise` or another item-info command should show when an item is protected from trashing/reclaiming.

Staff-facing improvements:

- [ ] Add `@materialrequirements weapon`.
- [ ] Add `@materialrequirements armor`.
- [ ] Add `@materialrequirements shield`.
- [ ] Add `@materialrequirements component`.
- [ ] Add `@materialrequirements ore`.
- [ ] Add `@materialrequirements audit`.
- [ ] Support CSV or Markdown export for staff reference charts.

Example staff output:

```text
Weapon material requirements

Type          Weight  Primary  OreAmount  Notes
LONGSWORD     3.0 lb  metal           24
DAGGER        1.0 lb  metal            8
SPEAR         4.0 lb  wood            n/a  mixed recipe later
```

## Phase 11: Save Compatibility And Migration

Compatibility rules:

- Existing items with explicit `OreAmount` keep it.
- Existing items with only `IngotSize` translate to `OreAmount`.
- Existing raw ore with only `OreSize` translates to metal yield amount without changing raw ore weight unless explicitly migrated.
- Existing gear with explicit XML `Weight` keeps it unless manually audited.
- New standard weights apply only as defaults.
- Staff-generated reports identify mismatches before any XML rewrite.

Migration checklist:

- [ ] Add new serialized fields in a way that old XML ignores safely.
- [ ] Add `ShouldSerialize` guards so new XML does not preserve obsolete defaults.
- [ ] Load old ingots, ore, components, tools, weapons, armor, and shields in a test fixture.
- [ ] Load legacy old-forging XML fixtures in a test fixture or explicitly archive them.
- [ ] Confirm clone/downclone/persistence copy new fields.
- [ ] Confirm player save files with old ingots, ore, components, and tools still load.

## Phase 12: Verification Scenarios

Required manual QA:

- [ ] Light fuel inside a forge.
- [ ] Heat forge with fuel, then bellows.
- [ ] Touch or mishandle a very hot forging item and confirm accidental contact damage is capped.
- [ ] Refine one metal ingot.
- [ ] Refine two compatible alloy metals.
- [ ] Attempt refine with invalid object mixed into the crucible.
- [ ] Attempt to pour while crucible is refining.
- [ ] Pour 2 ounces into a mold.
- [ ] Pour 1 pound into a mold.
- [ ] Cool a partial generic mold into a partial ingot.
- [ ] Cool/quench an item held by tongs until it can be grabbed safely.
- [ ] Drop a hot item into an oil trough and confirm the visible oil/water state remains correct.
- [ ] Cast a component, recycle it, and confirm the returned metal equals consumed metal.
- [ ] Cast bullets and confirm material/quality/count/value/weight expectations.
- [ ] Refine raw ore and confirm raw weight differs from metal yield only by intended design.
- [ ] Try a known bad alloy ratio and confirm the batch is not silently ruined.
- [ ] Try a known alloy ratio with extra leftover metal and confirm partial-batch behavior.
- [ ] Run at least one existing workbench recipe that consumes forged components.
- [ ] Verify old hammer/anvil/grinder behavior is either intentionally disabled or works as documented.
- [ ] Visit each audited public forge room and confirm the documented tool set exists as real usable objects.
- [ ] Protect a metal item, attempt to melt/reclaim/trash it, then unprotect it and confirm the destructive path requires the manual toggle.
- [ ] Trim an ingot down to a recipe amount.
- [ ] Craft or simulate material requirement for a dagger.
- [ ] Craft or simulate material requirement for a longsword.
- [ ] Craft or simulate material requirement for a shield.
- [ ] Craft or simulate material requirement for one metal armor piece.
- [ ] Re-melt/reclaim crafted gear and confirm returned material amount.

Required automated tests if feasible:

- [ ] Unit conversion: pounds/ounces to `OreAmount`.
- [ ] `IngotSize` legacy conversion.
- [ ] `OreSize` legacy conversion and raw ore yield.
- [ ] Arbitrary ingot weight.
- [ ] Crucible transaction safety.
- [ ] Accidental hot-object contact damage cap.
- [ ] Alloy preflight and partial-batch behavior.
- [ ] Successful crafting preserves high-quality inputs.
- [ ] Failed crafting can damage quality with clear messaging.
- [ ] Mold cooling output amount.
- [ ] Component mold output `OreAmount` matches consumed liquid.
- [ ] Bullet mold output preserves expected accounting.
- [ ] Tongs held-item save/recovery.
- [ ] Quenching trough visible medium survives use.
- [ ] Workbench recipes preserve component material and quality rules.
- [ ] Forge fixture audit identifies incomplete or scenery-only forge rooms.
- [ ] `TrashTypes.NEVERREMOVE` blocks melting/reclaiming until manually removed.
- [ ] Default weapon material requirement.
- [ ] Default shield material requirement.
- [ ] Default armor material requirement by coverage.

## Suggested Implementation Order

1. Add tests/reporting around current forging quantities.
2. Fix `TemperatureEffect` double application.
3. Fix furnace lighting and bellows feedback.
4. Add accidental hot-object contact damage cap.
5. Make crucible refining transactional and locked while pending.
6. Add alloy preflight and non-destructive bad-ratio behavior.
7. Normalize crafting quality progression.
8. Make ingots weight-based while preserving `IngotSize`.
9. Normalize raw ore yield separately from ingot weight.
10. Make ingot molds generic and cooling amount-based.
11. Fix component mold recycle amounts.
12. Audit bullet mold output accounting.
13. Modernize tongs and active cooling.
14. Rebuild oil troughs as real quenching fixtures.
15. Triage old hammer/anvil/grinder workpiece forging.
16. Add ore-liquid weight parsing for pour/fill.
17. Add staff-facing crafting/material requirement profiles and cross-reference existing `CraftDaemon` where sensible.
18. Add standard weapon, shield, and armor profiles.
19. Audit forge rooms, shops, and tool fixtures.
20. Add staff reference chart output.
21. Run XML audit and manually review outliers.

## Remaining Decisions

No major design blockers remain for the standardization pass.

Implementation and audit choices still to make while working:

- Which exact forge-like room paths map to `PUBLIC_FORGE`, `PRIVATE_FORGE`, `SHOP_ONLY`, `SCENERY`, `LEGACY`, and `STAFF_TEST`.
- Whether any specific magical/special material needs a minimum-size restriction because of lore, balance, or exploit concerns found during audit.

## Final Acceptance Criteria

This project is complete when:

- the forge can be used through intuitive commands without losing material unexpectedly
- accidental hot-object contact damage is capped and gives useful feedback
- crucible refining is transaction-safe
- cooling creates weight-correct ingots
- ingots can represent arbitrary amounts of metal
- player-facing output uses pounds and ounces instead of drinks
- raw ore appraise distinguishes object weight from refined metal yield
- successful crafting/refining/mixing preserves high-quality inputs unless a failure or recipe-specific loss occurs
- weapons, shields, and armor have standard weight profiles
- mechanism components and bullet molds do not leak or duplicate metal value
- legacy hammer/anvil/grinder behavior is explicitly supported or retired
- reachable forge rooms have the real tools needed for their documented workflows
- metal gear can derive reclaimable material requirements from finished weight
- player-protected items cannot be trashed, melted, or reclaimed until protection is manually removed
- staff can generate a reference chart of material requirements
- old fixed-size ingots and existing gear XML still load safely

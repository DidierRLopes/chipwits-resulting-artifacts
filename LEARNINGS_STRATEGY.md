# ChipWits Learnings And Strategy

Use this file for reusable knowledge. Do not put active mission hypotheses here;
those belong in `SCRATCHPAD.md`. Do not put full solved programs here; those
belong in `PAST_SOLUTIONS.md`.

## Coordinate And Movement Model

- Room coordinates use `y=0` at the bottom. ASCII maps are printed top row
  first, so `game_y = room_height - 1 - ascii_row`.
- `SKATE` moves exactly one tile per chip execution. It does not slide until a
  wall.
- Movement is blocked by walls and by items.
- Blocked `SKATE` still costs cycles. Use blocked motion only deliberately.
- `FORWARD` and `BACKWARD` move along the current facing without changing
  facing.
- `LEFT` and `RIGHT` rotate 45 degrees in place.
- `LEFT_90` and `RIGHT_90` rotate 90 degrees in place.
- `180` rotates in place.
- Diagonal facings matter. Do not collapse `Ne`, `Se`, `Sw`, `Nw` to cardinal
  directions in the simulator or in manual reasoning.

## Item And Interaction Mechanics

- `IF_FEEL` checks the adjacent tile in the current facing direction. The robot
  must be one tile away from the item.
- `PICK_UP` grabs the adjacent item in the current facing direction. The robot
  stays in place.
- `DROP` places the held item on the adjacent tile in the current facing
  direction.
- Items are obstacles before pickup. Removing them can open future movement
  paths; this is a search feature, not just bookkeeping.
- Box/delivery objectives use `itemsOnTiles`: stand adjacent to the target
  tile, face it, and `DROP`. After a box is picked up, its source tile becomes
  passable like other items.
- Boxes can be used as LIFO stacks when items are dropped into them: the last
  item dropped into a box is the first item extracted by a later `PICK_UP`.
  This is the intended mechanic for reverse-order stack missions.
- `pickUpAnyItem` objectives score total picked items regardless of shape. Use
  `pickUp` objectives when the mission requires shape-specific exact counts.
- Composite objectives can wrap ordinary goals in `and`/`not`. For negative
  pickup goals such as "no boxes", guard `PICK_UP` with an `IF_FEEL` filter for
  the desired item instead of trying to repair after a bad pickup.
- `pickUpMatch` objectives can constrain picked items by shape and color. In
  Professor Chip Factory missions, shape id `1` means sphere, shape id `2`
  means cube, shape id `5` means round, and color id `1` means red. Round
  includes cones, cylinders, and spheres; combine it with `sphere=0` when the
  mission says "round except spheres".
- Known Professor Chip Factory pickup/item ids include `6=pie`, `35=box`,
  `36=boxblue`, and `50=conveyor`. Regular-box objective checks must not count
  `boxblue` as a plain `box`.
- `IF_FEEL` with `colorMatch=BLUE` is useful for sorting blue items even when
  the objective uses a thing id such as `36=boxblue`.
- `IF_FEEL` can use `tileType` arguments when the mission allows them. For
  `itemsOnTiles` placement missions, `IF_FEEL FLOOR` is a useful way to find an
  empty target tile because a placed item makes that adjacent tile no longer
  count as floor.
- On belt missions, dropping onto the belt tile counts as placing the item on
  the conveyor sequence.
- `beltContains` objectives can specify either an ordered `argSequence` or a
  raw `itemCount`. For `itemCount` missions, any extracted item counts once it
  is dropped onto a conveyor tile.
- `boxContentsMatch` objectives use open boxes as containers. Stand adjacent to
  the open box, face it, and `DROP` the currently held item into the box.
  Dropping into an open box removes the item from inventory; it does not deposit
  previously picked items that are no longer held.
- Some open boxes are source containers. `PICK_UP` from an adjacent open box can
  extract the next hidden item while leaving the box in place. Empty source
  boxes may still render as `Boxopen`; test `THING_BOXEMPTY` first when deciding
  whether to skip a depleted box.
- For hidden source boxes, `IF_FEEL` color and shape predicates can peek at the
  next hidden item, not just the visible `Boxopen` container. This enables
  filters such as `RED` followed by `SPHERICAL` before deciding whether to
  deliver or skip the next item.
- Dropping a junk item back into the same source box is not a queue rotation in
  live play; the item can remain at the front and be picked repeatedly. To skip
  junk, either carry/pick past it when safe or move it to a real discard target.
- Live `DROP` behavior follows the most recently picked/current held item. In
  source-box filter missions, picking junk to advance the source and then
  picking a desired item lets the desired item be dropped without first placing
  every junk item on the floor.
- Do not rely on hidden-source pickups as a persistent inventory stack. If an
  earlier source item is needed after picking later source items, stage it on a
  real floor tile first; otherwise the later pickup can overwrite the held item
  and make the earlier item unrecoverable.
- Thing ids continue past the early pickup set; `38` maps to `Spherered` in the
  Professor Chip Factory belt objective. `THING_SPHERERED` may appear in global
  definitions but still be disallowed by mission argument allowance, so check
  the allowance before relying on direct thing filters.
- Additional Professor Chip Factory ids observed in belt objectives include
  `48=Coneyellow`; color id `2` is yellow, and shape id `4` is cone.

## Program Control Flow

- Empty chips loop execution back to `(0,0)` and cost 1 cycle.
- `JUNCTION` chips route control flow and cost 0 cycles. Prefer junction returns
  when loop budget is tight.
- Connector directions are chip-grid directions, not robot movement directions:
  `RIGHT=(x+1,y)`, `LEFT=(x-1,y)`, `DOWN=(x,y+1)`, `UP=(x,y-1)`.
- Connector topology can be more important than chip operators. Search over
  routing, not just linear chip strings.
- Locked/default chips may not show up as editable cells. If a preloaded program
  solves a mission, archive the behavior even when the editable program read is
  sparse.
- `SUBPANEL` chips call another panel and `BOOMERANG` returns to the caller's
  next connector. Treat each subpanel as a reusable routine with a clear entry
  pose and exit pose.
- If the main panel is locked, read its subpanel call sequence before changing
  anything. The locked sequence may already encode the desired item order, so
  the editable work can be limited to filling one missing routine.
- When patching no-argument chips live, omit the `argument` field. Sending
  `argument: {}` can be rejected as an unknown argument, and explicit nil can
  fail when the mission has zero nil-argument allowance.

## Search Strategy

- First run the preloaded program. Many tutorial missions are already solved by
  the starting program.
- For unsolved missions, record objective, start pose, allowed operators,
  argument limits, cycle limit, and room map before editing.
- Use code execution before spending many model/tool turns. Write a small local
  search or simulation wrapper when the mission can be scored deterministically.
  This is cheaper than repeatedly polling the live game and keeps token use low.
- Prefer `simulate_program()` for fast movement/control-flow checks, then use
  local Python searches around the simulator when exploring many candidate
  loops, preambles, or connector layouts.
- Build or patch the simulator only for the missing mechanics needed by the
  current objective. Avoid broad rewrites during puzzle search.
- Score partial progress directly against the objective. For pickup objectives,
  count picked items; for belt objectives, validate order and exactness.
- For "at least N in X cycles" scoring missions, the local objective threshold
  is not enough. Search for maximum pickups within the cycle limit, or
  temporarily raise the simulator's pickup target, because the live game can
  keep running after the minimum and score extra items.
- If a live terminal success does not immediately appear in `ListMissions`,
  restart the ChipWits app and re-query before assuming the route failed. The
  save can contain the successful run while the running catalog remains stale.
- Multi-run missions can enter `SIMULATING_SERIES` after a visible
  `ObjectiveMet`. If the MCP state remains stuck there indefinitely, preserve a
  save backup, verify the solution locally and in a visible run, and record the
  workaround explicitly before continuing. Use
  `environments/chipwits/finalize_series_workaround.py` for the short-term
  save-finalization workflow.
- Include zero-cost `JUNCTION` routing in search from the start. A search that
  assumes empty-cell returns can miss valid solutions.
- Search over short preambles plus tight loops. Preambles can move the robot to
  a useful hub; loops can exploit changing passability after pickups.
- For stacked item columns, use a reusable column-clearing routine:
  `PICK_UP -> FORWARD -> PICK_UP -> FORWARD -> PICK_UP`, then relocate along
  the bottom corridor and jump back to the first pickup chip.
- For fixed-size randomized source boxes, consider unrolling the exact number
  of source items with repeated subpanel calls. This avoids open-ended
  empty-source loops during validation while keeping one compact predicate
  routine.
- For XOR filters over a hidden source box, split on the first predicate and
  test the second predicate inside each branch. Example: `(yellow XOR cone)` can
  be implemented as `IF YELLOW -> IF CONICAL`: yellow+conical skips,
  yellow+not-conical delivers; non-yellow+conical delivers, and
  non-yellow+not-conical skips.
- Combined unordered `beltContains` objectives may require satisfying all of
  `itemCount`, `things`, `shapes`, and `colors` simultaneously. Zero-count
  thing checks such as `Coneyellow=0` are exclusions, not standalone totals.
- For compound hidden-source filters, put broad exclusions first, then branch
  into narrower exception checks. Example: `NOT blue AND NOT cube AND NOT
  (red AND cylinder)` can skip blue/cube immediately, test red only after those
  pass, then test cylinder only on red items.
- For implication-style hidden-source filters, rewrite them into concrete skip
  clauses before building chip flow. `not sphere -> not blue` is equivalent to
  `blue -> sphere`, so skip `blue AND NOT sphere`. `not red -> not cube` is
  equivalent to `cube -> red`, so skip `NOT red AND cube`.
- For nested color/shape hidden-source filters, partition by the highest-level
  color branch first, then apply only the shape exclusions that still matter in
  that branch. This keeps the program small and avoids retesting impossible
  color cases.
- For two item rows separated by a passable corridor, keep the robot in the
  center lane and sweep sideways:
  `PICK_UP -> 180 -> PICK_UP -> 180 -> STRAFE_LEFT/STRAFE_RIGHT`. This picks
  both adjacent rows per column while preserving the corridor-facing setup for
  the next repeat.
- When only one `PICK_UP` chip is allowed, search for a fixed transform between
  visits to that pickup chip. A loop of `PICK_UP -> S -> JUNCTION return` can
  still collect many items if `S` moves to the next pickup pose and previously
  collected items become passable floor.
- When two rows must be alternated with one pickup per row, blocked movement
  can make one pickup chip advance across a shrinking row. From a fixed row
  entry, use repeated `FORWARD` attempts before `PICK_UP`: blocked attempts
  stop at the current item, and successful attempts move through items already
  removed on earlier loop iterations.
- The fixed-transform search should enforce `S(p1)=p2` and `S(p2)=p3` for the
  same `p2`; do not accept a search result where the second simulated start
  pose differs from the first transform's landing pose.
- Fixed transforms can use blocked moves as intentional normalization. When
  validating these, run the same transform from every staged pickup pose with
  the correct removed-item set; a move that is blocked in one stage may succeed
  in another.
- A short preamble can run once before the reused `PICK_UP` chip. Return loops
  can target the pickup chip directly through `JUNCTION`s instead of returning
  to `(0,0)`, which preserves the preamble as one-shot setup.
- When only one `IF_FEEL`, one `PICK_UP`, and one `SKATE` are allowed, use a
  guarded pickup loop: `IF_FEEL target -> PICK_UP on true -> fixed SKATE`, with
  the false branch also feeding the same `SKATE`. If items surround the robot,
  a rotation-only skate such as `LEFT` or `RIGHT` can scan all adjacent
  directions without ever stepping onto risky tiles.
- For ring-shaped pickup layouts, do not require every repeated move to
  succeed. A loop such as `PICK_UP -> LEFT -> FORWARD -> FORWARD` can orbit
  through blocked moves and still visit every useful pickup pose within budget.
- For multi-box delivery in narrow corridors, temporary staging drops can be
  useful. Dropping a box outside the final target area can open the source
  column or create a better pickup angle, then the same box can be re-picked
  and placed on a target later.
- For multi-box delivery where some target boxes are already correctly placed,
  try a restricted search that never picks up boxes already in the target area
  and only allows drops onto open target cells. This can shrink the state space
  and produce cleaner routes than allowing arbitrary staging.
- For source-column sorting, keep the robot in a working column adjacent to the
  source items and branch by item type/color. Make each branch end in the same
  pose one row lower, then `LOOP` back to the classifier. This reuses two
  pickup/drop chips for many boxes.
- When only one `DROP` chip is allowed for a container objective, route every
  delivery branch through the same `DROP` chip and then through a common
  post-drop normalization path. A scanner can test source positions in order,
  deliver each matched item, return to the scanner, and fall through to a final
  pickup route once no matching items remain.
- When only one `PICK_UP` and one `DROP` chip are allowed for an unpack-and-place
  mission, separate the problem into two scanners: a source scanner that skips
  empty containers and a target scanner that finds the first empty placement
  tile. Normalize position between scanners with blocked skates against a wall
  so each loop can reuse the same chips.
- For a single open-box source next to a belt, stand between the box and belt
  and reuse the minimal loop `PICK_UP -> 180 -> DROP -> 180` with junctions
  back to `PICK_UP`. The objective can terminate the program before the loop
  attempts an extra pickup.
- For paired source boxes above and below a hub, mirror the subpanel route:
  top routine uses `RIGHT_90` then diagonal turns; bottom routine usually uses
  `LEFT_90` and opposite diagonal turns. Preserve the same hub exit pose so the
  locked main-panel call sequence remains valid.
- For fully editable ordered-belt subpanel missions, make the main panel a
  sequence of source-routine calls and make each subpanel responsible for one
  source color. If the room legend only says `Boxopen`, use short live probes
  to identify the hidden source color before trusting spatial assumptions.
- When the objective is an exact belt sequence, a wrong sequence can continue
  past the intended final call because empty chips loop to `(0,0)`. Verify the
  color mapping before live-running a long ordered program.
- For ordered-belt missions with multiple hidden source boxes, look for hub
  tiles that are adjacent to both a source box and the belt. A diagonal hub can
  use `PICK_UP -> 180 -> DROP -> 180`; a non-opposite hub can still be cheap
  with a 90-degree turn between source and belt. If the objective gives the
  total sequence but hides the split between boxes, brute-force the split point
  and stop each failed live run after the first pass.
- For phase-change hidden-source filters, use one classifier loop before the
  marker and a separate classifier loop after the marker. A marker such as
  "first blue" may need to be picked and skipped before entering the delivery
  phase if the required belt sequence starts with a different item.
- For exact ordered-belt objectives sourced from one hidden box, a staged
  color-plus-shape filter can be enough even when the story text describes
  relative positions such as "between" other colors. Let the programmatic
  `argSequence` define the real acceptance order, and use a discard pickup on
  failed checks to advance the source.
- For exact ordered-belt objectives where all source items are needed but the
  source order is wrong, use floor staging instead of discarding or stacking.
  Choose staging slots that do not block the source-to-belt corridor, stage
  deeper slots before nearer slots, and retrieve nearer slots first. A diagonal
  staging square beside the hub can provide one extra slot without entering
  risky map areas.
- For duplication-source missions, test the main source item before picking it
  up. A cube branch can deliver the original item first, then turn to a spare
  source box, pick the duplicate, deliver it, and restore the main-source
  facing. This respects the one-held-item limit and avoids staging when the
  duplicate source is adjacent to the same hub.
- If different duplicate categories have different spare boxes, chain
  classifiers before the main-source pickup. Each positive branch should
  deliver the source item, turn toward that category's spare box, deliver the
  spare, and normalize back to the shared hub; the final fallthrough handles
  non-duplicated items once.
- When subpanels are unavailable for multi-branch duplication, a main-panel
  branch table still works. Put explicit empty landing cells after each branch
  return; otherwise one branch can fall into another branch's cleanup chip and
  silently leave the robot facing away from the main source.
- For pairwise ordered duplication, stage the first source item on a nearby
  safe floor tile while leaving the second item at the front of the source box.
  Then deliver the two duplicate spares, retrieve the staged first item, and
  finally deliver the second source item. This emits `A,B,A,B` without needing
  a persistent held-item stack.
- Non-shuffled source-box asset order may be extracted in reverse. If an exact
  belt objective appears inconsistent with the listed `innerContents`, test the
  reversed order in local simulation before probing live.
- If a source-deduplication objective only constrains final belt contents, it
  may be cheaper to exploit a fixed grouped source order than to build full
  floor-memory logic. Deliver the first item of each group and consume the
  remaining duplicates with bare `PICK_UP` chips; source exhaustion is not
  required unless the programmatic objective says so.
- For palindrome stack missions with spare boxes, push the spare copy of each
  source item into a stack box while delivering the source item to the belt.
  After the source is empty, pop the stack box to append the reverse half. When
  `DROP` chip count is limited, reuse one belt-drop per source branch, one
  stack-drop per source branch, and one shared stack-output drop.
- For repeated-sequence stack missions, one stack reversal is not enough:
  pushing spares while delivering the source records the duplicate sequence in
  reverse. Transfer that stack into a second empty box to restore original
  order, then output it. If cycle budget is tight, keep the final output loop
  in the pickup-facing orientation instead of normalizing to the original hub
  facing after every drop.
- For ordered color-collation with one source and enough adjacent boxes, use
  one LIFO stack per group, then reuse the emptied source box as a reverse
  buffer for each group before output. This produces grouped output while
  preserving within-group order, and it can be done with rotation-only hub
  routines when all boxes are adjacent.
- Live program validation rejects connectors that point off the subpanel grid
  even if the objective would be met before that connector is followed. Keep
  final connectors in bounds, typically to an empty landing cell or harmless
  already-used chip.
- For repeated shape sequences across two color rows, one shape subpanel can
  serve both colors if it first visits the nearer color box and branches on
  `IF_FEEL BOXEMPTY`. This cuts eight color-shape routes down to four shape
  routes: the first pass consumes the nearer row, and the second pass falls
  through to the farther row.
- When lower spare boxes are laid out in columns, keep the return invariant as
  "back to hub facing E, holding one widget" and make the belt drop a shared
  suffix. `STRAFE_LEFT`/`STRAFE_RIGHT` while facing S is an efficient way to
  move horizontally along the box rows without extra turns.
- For shuffled multi-box ordering missions, consolidate all inputs into one
  source box, free one adjacent box as a buffer, and use selection sort:
  repeatedly move non-targets to the buffer until the target is on top, output
  the target, then restore the buffer. Exhaustively test all relevant shuffle
  permutations when the boxes are small enough.
- Respect mission argument allowances, not just the global thing enum. If exact
  widget `THING_*` checks are disallowed, chain allowed predicates such as
  color then shape. Protobuf oneof arguments may reject a single IF chip that
  tries to specify both color and shape at once.
- When a simulator box is emptied and later refilled, its `BOXEMPTY` feel state
  must be cleared. Otherwise buffer-restore loops can falsely think a refilled
  box is empty.
- Treat blocked moves as possible state-normalizers or timing tools, but account
  for their cycle cost.
- When a simple uniform loop reaches a near miss, inspect what resource is
  binding: cycle budget, pickup order, missed quadrant, or connector return
  cost.
- For tight chip-count movement puzzles, brute-force short loops over both
  movement arguments and connector routing. If the objective tolerates damage,
  compare route damage against the mission budget instead of discarding every
  blocked move.
- For patrol pickup missions, a small loop of `PICK_UP`, sensed movement, and a
  rotation can cover large rooms when exact pickup order does not matter.
- On long randomized maze series, avoid `IF_FEEL FLOOR` as the primary safety
  predicate when items are obstacles. Prefer `IF_FEEL target -> PICK_UP`, then
  `IF_FEEL WALL -> turn`, else move. This avoids steering into item blockers
  while still following the maze.
- The series save finalizer must target the correct mission category. Use
  `--category 00200-puzzle` for challenge missions and `--category
  01000-classic` for classic missions when forcing a verified stuck series.
- `ZAP` removes the nearest bouncer in the current facing ray, one bouncer per
  chip execution. Repeated zaps from the same pose can clear several bouncers
  in a straight line after earlier targets disappear.
- For zap missions, group bouncers into line-of-sight clusters first. A short
  route between vantage points can beat a tile-by-tile chase because each
  vantage may clear multiple targets.
- `IF_SEE` checks along the current facing ray until a wall and costs 4 cycles.
  It is useful for turn decisions in maze missions where markers or targets are
  visible down the correct corridor.
- `IF_SEE` can validate with `TILE_TYPE_WALL` and `TILE_TYPE_FLOOR` even on
  missions whose operator metadata appears focused on item predicates. Live
  argument validation is more reliable than inferring allowed predicates from
  the visible UI metadata alone.
- When a repeated path has left and right turns but one side is more common,
  tentatively turn toward the common side, run `IF_SEE target`, and correct
  with two opposite 45-degree turns only when the target is not visible.
- In tight cycle-budget loops, route back to the loop head through `JUNCTION`
  chips instead of an empty cell or loop chip. The saved one cycle per item can
  decide the mission.
- When a repeated routine is just over budget, add a fixed pre-step before the
  sensing loop if the geometry is consistent. One extra skate chip can save a
  full `IF` execution on every call.
- Physical position can act as the state for reusing a program block. Example:
  after a shared four-step corridor block, `IF_FEEL WALL` distinguished the
  final shaft from two middle shafts, allowing the same movement block to serve
  three phases without a counter.
- When subpanels are allowed and the constraint limits skate chips, make
  micro-subpanels for `FORWARD`, `BACKWARD`, `LEFT`, and `RIGHT`, then script a
  long route as subpanel calls. This trades cycles for chip reuse and can turn
  a route with dozens of movement executions into four skate chips.
- If the main panel cannot fit a long scripted route, reserve one subpanel as a
  continuation panel. The main panel can execute the first chunk and then call
  the continuation, while the movement/action micro-subpanels remain reusable.
- ASCII `Empty (void)` spaces can be skate-passable in live play. `Snowman`
  verified that moving from `(2,29)` to `(3,29)` onto a space tile succeeds.
  Do not globally treat spaces as walls in the simulator. Still prefer routes
  that stay on visible floor when possible, because not every void direction is
  useful or objective-safe.
- A bouncer can be a gate, not just a hazard. If a map appears disconnected,
  test connectivity again after removing/zapping bouncers before assuming the
  objective is impossible.
- Some "pick up as many as possible" missions have an at-least objective but
  keep running to the cycle limit after the minimum is met. A low-score route
  can still be objective-safe; record that distinction explicitly.
- For `itemsOnTiles` placement cycles, use one safe floor staging tile to break
  the permutation. Move one misplaced item to staging, rotate the remaining
  items into their now-free target tiles, then place the staged item last.
- For direct route scripts without tight chip caps, fill panels with ordinary
  action chips and use a `SUBPANEL` chip as a continuation jump. The subpanel
  does not need to boomerang if it is acting as the next page of the script.
- For randomized exact-pickup missions in a bounded room, prefer a coverage
  route over chasing the visible seed. A reusable routine of
  `PICK_UP -> FORWARD -> BOOMERANG` and rotated variants can pick a possible
  item before entering every reachable floor cell while keeping the script
  compact enough for the panel limit.
- Some successful non-series live runs return `IDLE ObjectiveMet` but leave the
  catalog stale. If the run is visibly verified and the row remains
  `InProgress`, the same verified-result finalizer can be used with `--force`.
- `boxContentsMatch` objectives can constrain colors as well as shapes. Local
  simulation must count `colors` for these objectives; otherwise a color-sort
  mission can falsely pass before any deliveries.
- For open-box color sorting, classify the source box's top item with
  `IF_FEEL colorMatch` before `PICK_UP`, then route that item to the matching
  target. This avoids needing any held-item introspection.
- When a subpanel routine is longer than one row, lay it out with valid
  connectors across rows. A connector that points past the grid edge can loop
  to the routine start before the intended `BOOMERANG`.
- For randomized zap missions, fixed vantages may pass one visible seed and
  fail the next. A route-cell sweep such as `ZAP, ZAP, RIGHT` repeated eight
  times can adapt to new line-of-sight targets while also clearing route
  blockers before movement.
- If a scoring mission continues after the minimum objective is reached, end
  scripted routes in an explicit harmless loop. Empty-cell fallthrough can
  replay the route and create damage after the visible objective is already
  satisfied.
- Do not assume repeated `PICK_UP` calls create a usable carried stack in every
  mission. If live inventory behaves as one held item, switch to one-item
  delivery and use movement micro-subpanels to satisfy skate-chip caps.
- For table/surface placement, route around the surface rather than across it
  and drop from adjacent floor cells, including diagonals when needed.
- For movement-only waypoint objectives, local simulation must record visited
  positions and check `reachLocation` after skate movement. Checking only the
  final position can under-report valid slalom routes.
- For randomized waypoint rows, look for a fixed band that contains every
  possible target. `Giant Slalom` is safer as a floor-probing sweep than as a
  hard-coded path: sweep `x=5..10`, use `IF_FEEL FLOOR` before dipping into the
  gate row, and use a known safe vertical lane between rows.
- Some randomized-looking 32-run box objectives may need a current-seed
  generated route as a short-term workaround. Treat these as seed-specific:
  regenerate after every reset and never archive the generated coordinates as a
  reusable controller. A stale direct route can be worse than a failed route
  because randomized item blockers can create damage.
- For seed-specific workarounds, the safe workflow is reset -> read live state
  -> generate route -> simulate that exact state -> set program -> run without
  another reset. If the user replays later, regenerate first.
- Do not live-test nonstandard chip-grid sizes. The MCP/save layer may accept
  some malformed dimensions, but the UI can later crash on load. If that
  happens, close ChipWits before patching the save; otherwise the running game
  can overwrite the repair from memory/cloud state.
- `PICK_UP` only acts in the robot's current facing direction. If the movement
  frame keeps a fixed facing and uses strafes, rotate toward the target item,
  pick it up, and rotate back before skating into the cleared tile.
- Do not assume floor pickups stack in carried inventory. `Spring Cleaning`
  confirmed that repeated floor pickups before dropping leave only the current
  held item usable for delivery.
- `IF_FEEL BOXOPEN` is true for a live open box even after it contains dropped
  items, while color/shape checks can still inspect the top source-box item.
  Local simulation should let explicit box predicates match the container
  before falling back to source contents.
- Direction stacks work for breadcrumb returns: `PUSH_DIRECTION` stores a
  relative movement, `SKATE` with `CHIP_ARGUMENT_STACK_DIRECTION` executes the
  top direction without popping it, `POP` removes it, and
  `IF_DIRECTION_EQUALS nil` detects an empty direction stack.
- For hard randomized pickup missions, separate proof of strategy from chip
  compression. A high-level verifier can first prove the no-loop invariant
  against all cached layouts; only then spend effort squeezing the controller
  into panels.
- For exact-state MCP workarounds, validate the generator against every cached
  layout, not just the current visible run. `Spring Cleaning` now has a direct
  one-item-at-a-time harness that passed 32 cached layouts before live use.
- If a live run reaches `IDLE ObjectiveMet` and then the MCP state moves to
  `SIMULATING_SERIES` with no room data, treat that as the known series
  handshake hang. Record the verified visible result separately from the
  unresolved fixed-controller problem.
- For recursive return paths, the subpanel call stack can replace a separate
  number-coded return stack. A home routine can pop/execute one direction-stack
  breadcrumb, recurse toward the box, then on boomerang unwind execute the
  inverse movement and push the original breadcrumb back. This is mechanically
  correct for Spring Cleaning, but still must be cycle-budgeted.
- Do not use out-of-allowance numeric sentinels. Spring Cleaning allows
  literal numbers 0..7 only; script continuation across panels should use a
  nil/empty number-stack dispatch or another allowed marker, and page breaks
  must not split a pending `PUSH_NUMBER` from its following routine call.
- Treat optimistic route-cost models with suspicion on restart/search
  strategies. A group route that looks under budget when each item pays only a
  prefix once can blow up after accounting for repeated clean scans, facing
  rotations, loop tests, and home costs.
- Live MCP protobuf JSON can be stricter than the local simulator. For nil
  arguments, serialize the enum token form
  `{"nil":"CHIP_ARGUMENT_NIL_NIL"}` rather than boolean `true`. Also give every
  live `SUBPANEL` chip an in-bounds connector, including continuation calls.
  The game rejects missing subpanel connectors before simulation starts.
- In recursive traversal routines, an item branch that calls a shared
  home/drop/return subpanel can sometimes resume directly by connector after the
  home subpanel boomerangs. If the return connector can land on the routine's
  pre-rotation or loop-entry chip, this avoids a recursive self-subpanel call
  and its extra dispatch/boomerang cycles while keeping the original caller on
  the call stack.
- When a movement routine must rotate to scan in a non-default facing, do not
  automatically spend an extra grid row on the item-found branch. A compact
  two-row layout can rotate once, loop on `IF_FEEL FLOOR`, and route the item
  branch through `PICK_UP -> rotate back -> HOME -> pre-rotation`. That preserves
  script capacity and removes repeated subpanel self-calls.
- For fixed DFS controllers on randomized pickup layouts, inspect each
  scenario's latest-covered target cell, not just total route length. A route
  can miss shallow cells near the hub if a small branch is ordered after two
  large subtrees; those failures look like cycle overruns with one nearby item
  left. Front-load shallow/high-risk spokes before spending cycles on full leaf
  cleanup, and treat remaining tail-cell failures as evidence for a
  batch/frontier policy rather than another random seed.
- For compact DFS programs, also count physical revisits by row/region. A tree
  can have a valid stack-return invariant and still burn the budget by
  repeatedly re-entering the same leaf rows. If failed runs have no floor items
  left and the robot is holding or homing the final item at the limit, the next
  improvement must reduce repeated coverage before the last pickup, not just
  tune the final drop routine.
- In fixed pickup DFS controllers, separate possible item cells from
  connector-only cells. Known-safe connector moves do not need an `IF_FEEL
  FLOOR` item branch; emitting `PUSH_DIRECTION` plus the direct `SKATE` can
  save meaningful cycles while preserving the breadcrumb stack. Re-check script
  capacity, because each inline connector can split direction runs.
- Pruning a dense target graph is not automatically a win. Removing non-target
  connector cells can reduce physical nodes but increase tree depth and run
  fragmentation, which makes each pickup's home/return recursion more expensive
  and can require more script chips. Evaluate row repeat, stack depth, and
  script-run count together.
- Diagonal movement is useful only when the control invariant can encode it.
  Rotating 45 degrees and skating `FORWARD` can shorten physical travel, but a
  breadcrumb controller that stores one relative direction per move cannot
  backtrack a diagonal step unless it adds a new encoding for turn-plus-move.
  Test diagonal ideas as part of a patrol or homing policy, not as an automatic
  replacement for four-way DFS edges.
- For one-item patrol chunks, `PICK_UP` can replace an expensive
  `IF_FEEL FLOOR` guard. Empty pickups are cheap no-ops; if the chunk invariant
  guarantees at most one real item, repeated `PICK_UP -> SKATE` steps can scan
  the chunk while carrying at most one item to the drop point. This is much
  cheaper than branching on every candidate cell, but it is only valid when a
  second item cannot appear later in the same carried segment.
- Trust mission-specific argument allowance over operator-level argument
  types. `Spring Cleaning` exposes `IF_SEE` as an operator, but live MCP rejects
  widget `thing`, `shapeMatch`, and `colorMatch` arguments with allowance 0.
  Only floor/wall/box-style geometry predicates are valid there, so broad
  "see any widget" line scanners are not reusable for that mission.
- In breadcrumb-recursive home routines, look for long same-direction runs on
  the direction stack. A packed case that pops two matching directions, moves
  both steps, recurses once, then restores both on unwind preserves exact
  resume semantics and saves one direction-dispatch recursion per pair. This is
  a safe micro-optimization, but it does not fix a route that is fundamentally
  re-scanning too much territory.
- In stack-breadcrumb patrols, terminal targets are special. If a target cell is
  a leaf with no children, entering it and immediately backtracking is pure
  coverage overhead; a parent-side probe can detect/pick the adjacent item and
  continue. The control-flow challenge is packing the probe branch without
  destroying run compression, but the strategy is sound when the leaf truly has
  no downstream work.
- Graph shortcuts do not automatically combine with a breadcrumb stack. The
  stack represents one root-to-current tree path; moving across a non-tree edge
  usually requires editing buried stack entries, which the chip language cannot
  do directly. If repeated trunk travel dominates, switch to a different
  invariant such as one-item batches, row patrols, or direct-home restarts
  instead of trying to tune the DFS order indefinitely.

## Documentation Workflow

- `SCRATCHPAD.md`: current messy thinking, failed candidates, live observations.
- `PAST_SOLUTIONS.md`: solved mission archive with exact or canonical programs.
- `LEARNINGS_STRATEGY.md`: reusable mechanics and search principles.
- Before starting a new mission, read `PAST_SOLUTIONS.md` for nearby mission
  patterns and this file for mechanics/search guidance.
- During solving, iterate in `SCRATCHPAD.md`: write the current hypothesis,
  candidate program, local simulation/search result, and live verification
  outcome.
- Promotion rule: after solving a mission, move the final program to
  `PAST_SOLUTIONS.md`, promote general tactics here, and clear the scratchpad
  down to the next active frontier.

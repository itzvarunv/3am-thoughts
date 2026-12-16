# Two Demons Cancel Out

> Sequel to [laplaces-demon-gets-fired.md](laplaces-demon-gets-fired.md). One perfect predictor is already impossible. What happens when **two** predictors are aimed at each other?

---

## The idea

A commander (Thrawn) wins by modelling his enemy so well that he can predict their moves. Push it to the limit: give him a **cloned universe** in which he can run the enemy forward and see what they will do.

Now give the enemy (Sato) a cloned universe too.

- Thrawn's clone predicts: *"Sato sacrifices a ship so one rebel ship slips past."* Thrawn sets the bait.
- Sato's clone predicts the bait. Sato does something else.
- Thrawn's clone predicts Sato's clone…

**Question:** if both sides have a predictor, do both sides become unpredictable?

> [!WARNING]
> **Disclaimer: the clone itself may be paradoxical.**
> - **Can a clone even be wrong?** This is debatable. A true clone of the universe is exact by definition, so it can't be "90 % right". Anything less than exact is not a clone but a *model*. The 90 % AI section below is really about models, not clones.
> - **Looking at the clone breaks it.** The clone runs the universe *without* you watching it. The moment you see its outcome and act on it, the real universe diverges from the clone, so acting on the prediction is exactly what makes the prediction wrong (a self-defeating prophecy).
> - To stay correct, the clone would have to simulate *you seeing the clone and reacting*, which means containing a copy of itself. That is the same infinite regress as Step 1, and it appears even with **one** predictor and no opponent.
> - So everything below assumes the clone or model is treated as a forecast that can be acted against, not as a guaranteed future.

---

## How it develops

### Step 0: the one-predictor case is fine (Newcomb)

In Newcomb's problem, the predictor *rewards* one-boxing. If you might be the simulation inside the predictor, one-boxing fills the box for the real you. Prediction and choice agree, and neither side wants to break that. **Cooperative game, so a stable answer exists.**

### Step 1: two perfect clones means infinite regress

Thrawn vs Sato is **zero-sum**. Sato *wants* Thrawn's prediction to be wrong.

```mermaid
flowchart LR
    T[Thrawn simulates Sato] --> S[...which must include Sato simulating Thrawn]
    S --> T2[...which must include Thrawn simulating Sato]
    T2 --> S2[...]
    S2 -.never terminates.-> T
```

To fully simulate an opponent who is simulating you, the simulation must contain a copy of itself. It never finishes. You would have to be bigger than yourself.

### Step 2: it is provably impossible, not just hard

Sato adopts one rule: *"Do the opposite of whatever my copy of Thrawn's predictor says."*
Any prediction is now wrong by construction. This is the same diagonal argument as Turing's halting problem: **no perfect predictor can exist against an agent that can read the predictor and act against it.**

### Step 3: what rational demons actually do is randomize

In zero-sum games of this shape (matching pennies, rock-paper-scissors) there is no stable pure strategy. The stable point is a **mixed strategy**:

- **Mixed strategy:** a fixed probability over your options, e.g. *bait 60 %, feint 40 %*, with each actual choice drawn at random from it.
- **Mixed Nash equilibrium:** the probabilities at which neither side gains by changing its own, given the other's.

At equilibrium the cloned universe can learn your *probabilities* but not your *roll*. The two demons cancel out. Both sides end up unpredictable, and that is the **optimal** play, not a failure.

### Step 4: make the demons imperfect (90 % battlefield AI)

Real predictors aren't perfect clones. Let

- `p`: probability that one level of the opponent model is correct (e.g. `p = 0.9`)
- `k`: recursion depth, the number of levels of *"he thinks that I think that he thinks…"*
- `C(k) = p^k`: rough confidence in a depth-`k` prediction (every level must hold)

![confidence decay](assets/two-demons-decay.png)

| `k` | `C(k)` at `p = 0.9` |
|---|---|
| 1 | 90 % |
| 3 | 73 % |
| 5 | 59 % |
| 10 | 35 % |

**Imperfection kills the infinite regress.** Deeper thinking turns into noise, so a sensible AI stops at a shallow depth on its own. The regress doesn't explode; it fades out.

### Step 5: what the commander sees

The AI's output turns from *"enemy flanks left"* into *"flank 40 %, hold 35 %, retreat 25 %"*. That is still usable:

- **Minimax:** choose the plan whose worst case across all enemy options is least bad. A robust plan instead of a clever one.
- **Optionality:** reserves and reversible moves are worth more when prediction is weak.

### Step 6: when prediction cancels out, the edge moves elsewhere

| Lever | Why it still wins |
|---|---|
| **Better data** | Two 90 % models with different sensor feeds aren't equal. |
| **Speed** | A prediction is useless if the enemy has already moved (observe → decide → act loop). |
| **Systematic error** | The missing 10 % is *not random noise*. It is wrong in repeatable situations. Learn where the enemy AI is blind and attack there. |
| **Deception / data poisoning** | Corrupt what the enemy AI learns from instead of out-thinking it. |

### Side branch: demons that can't stop talking

Two agents interacting through free text create their own loop. LLMs have no built-in silent action, so two support bots can thank each other indefinitely (and run up a real bill). This is the cooperative cousin of the regress: nothing *inside* the system ends it, so it must be ended from outside (message caps, end states, structured protocols, a `no-reply` action).

---

## Where it breaks / open questions

1. **`C(k) = p^k` assumes the levels fail independently.** Real model errors are correlated. Does that make deep recursion better or worse than the curve suggests?
2. **What is the optimal depth `k*` given `p` and the cost of thinking time?** Probably the point where the extra accuracy from one more level is less than the speed lost to compute it.
3. **Asymmetric demons.** If Thrawn has `p = 0.95` and Sato has `p = 0.85`, does the better predictor win reliably, or does mixed strategy still flatten the gap?
4. **Exploiting systematic error.** If you model *how* the enemy AI is wrong, you are a predictor of a predictor. Does that restart the regress at one level higher?
5. **Machine-speed escalation.** Two AIs reacting to each other faster than humans can follow (cf. the 2010 Flash Crash). Where should the human brake sit?

---

## What it's secretly close to

- **Holmes vs Moriarty paradox** (Oskar Morgenstern, 1928): Holmes and Moriarty out-guessing each other forever, the original form of this exact problem. Von Neumann's **minimax theorem** resolved it with mixed strategies.
- **Newcomb's problem**: the cooperative, one-predictor version.
- **Self-defeating / self-fulfilling prophecy** (Merton; Popper's "Oedipus effect"): a prediction that changes the outcome once it is known.
- **Novikov self-consistency principle**: time-travel physics' answer, where only futures consistent with being seen are allowed.
- **Halting problem / diagonalization**: why a perfect predictor of an adversarial agent can't exist.
- **Level-k thinking / cognitive hierarchy** (behavioural game theory): real players reason only 1–3 levels deep.
- **Keynes' beauty contest**: guessing what others guess others will guess.
- **Boyd's OODA loop**: speed as the edge once prediction saturates.
- **Adversarial machine learning**: attacking a model's systematic blind spots and its training data.

---

## Possible project seed

Simulate the regress instead of arguing about it.

- **Game:** a 2-player ambush game (attacker picks a route, defender picks where to wait), repeated many rounds.
- **Agents:** each predicts the other with accuracy `p` and reasons to depth `k`.
- **Sweep:** `p ∈ {0.80, 0.90, 0.95, 0.99}`, `k ∈ {0…10}`, symmetric and asymmetric pairings.
- **Measure:** win rate vs `k`; whether play converges to the mixed Nash equilibrium; the optimal `k*` per `p`.
- **Stretch:** give errors structure (systematic rather than random) and add an agent that learns the opponent's blind spots.

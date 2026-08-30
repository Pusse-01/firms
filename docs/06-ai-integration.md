# 6 · Connecting AI (PPO / ASTRA) to Drive the Drones

How a learned policy takes control of the drones, and the one architectural
decision that determines whether this works at all.

---

## 6.1 Where the AI sits

The relay contract makes this simple. Anything that can produce a 23-float reply
can fly the drones. Today a hand-written survey pattern does it. Swap that
function for a policy and nothing else in the system changes.

```
Unreal ──telemetry──► Python ──► [ observation builder ]
                                        │
                                        ▼
                                 [ policy: PPO / ASTRA ]
                                        │
                                        ▼
                                 [ action → 23 floats ]
                                        │
Unreal ◄────────────────────────────────┘
```

**Unreal does not need to know an AI exists.** That is the value of keeping the
decision layer entirely in Python.

---

## 6.2 The decision that matters most: training speed

This is the thing to get right before writing any policy code.

PPO needs on the order of **10⁶–10⁷ environment steps**. Unreal runs at roughly
**60 steps/second in real time**.

```
10,000,000 steps ÷ 60 steps/sec ≈ 46 hours   ... for ONE run
```

And that is a single seed, single hyperparameter setting, with no parallelism.
A realistic study needs dozens of runs. Training directly against the live
Unreal simulation is not viable.

### The standard solution: two environments

| | Training env | Evaluation env |
|---|---|---|
| **What** | Lightweight Python model of the same dynamics | The real Unreal simulation |
| **Speed** | 10,000+ steps/sec, parallelisable | ~60 steps/sec, real time |
| **Fidelity** | Approximate — points moving on a grid | Full — rendering, terrain, physics |
| **Used for** | Learning the policy | Measuring it, and human-in-the-loop studies |

Train fast in Python, then run the trained policy against Unreal for evaluation
and for your operator studies. This is normal practice in sim-to-real research,
and it maps cleanly onto your thesis: Studies 1–2 need training throughput,
Studies 4–5 need fidelity and a human in the loop.

> If the two environments disagree, your results are meaningless. Keep the
> observation and action spaces **byte-identical** between them, and validate by
> running the same scripted policy in both and comparing trajectories.

---

## 6.3 Observation and action spaces

Design these once and freeze them. Changing them later invalidates every trained
checkpoint.

### Observation, per drone

```python
obs = {
    "self":  [x, y, z, yaw, battery, mode_onehot(4)],        #  9
    "fires": [[rel_x, rel_y, confidence, is_assigned]] * K,  # 4K  (K nearest)
    "peers": [[rel_x, rel_y, battery, mode]] * (N-1),        # 4(N-1)
    "env":   [wind_x, wind_y, ffdi_norm],                    #  3
}
```

Notes that matter:

- **Relative, not absolute, coordinates.** A policy trained on absolute world
  positions will not transfer when you move the georeference.
- **Fixed K.** Pad with zeros and add a validity flag. Variable-length
  observations break most PPO implementations.
- **Normalise everything to roughly [−1, 1].** Raw centimetre values (±100000)
  will destabilise training badly.

### Action

Two options, and the choice shapes the whole project:

**Low-level (continuous)** — the policy flies the aircraft:
```python
action = [vx, vy, vz, yaw_rate]     # Box(-1, 1, shape=(4,))
```

**High-level (discrete skills)** — the policy chooses *what to do*, and a
classical controller executes it:
```python
action = Discrete(K + 3)   # go to fire k | patrol | return to base | hold
```

**For ASTRA, the high-level space is the right one.** A hierarchical MARL
framework built around skill selection and asynchronous termination wants to
reason over *tasks*, not thrust vectors — and it makes the operator-facing
recommendations legible ("assign Drone 1 to fire F2" is explainable; a velocity
vector is not). Your Study 5 depends on operators being able to judge the AI's
suggestions.

---

## 6.4 A Gymnasium wrapper for the live simulation

```python
# scripts/firms_env.py
import sys, time
import numpy as np, gymnasium as gym
from gymnasium import spaces
sys.path.insert(0, "python_unreal_relay-5.5.3")
from tcp_relay import TCP_Relay, create_fields_string


class FirmsUnrealEnv(gym.Env):
    """Live Unreal simulation as a Gym environment (EVALUATION ONLY).

    Real-time locked at ~60 Hz -- far too slow for PPO training. Train against
    a fast surrogate with an identical interface, then evaluate here.
    """

    def __init__(self, n_drones=2, k_fires=5, base_port=1234):
        self.relays = [TCP_Relay(port=base_port + i) for i in range(n_drones)]
        self.n, self.k = n_drones, k_fires
        obs_dim = 9 + 4 * k_fires + 4 * (n_drones - 1) + 3
        self.observation_space = spaces.Box(-1.0, 1.0, (n_drones, obs_dim),
                                            dtype=np.float32)
        self.action_space = spaces.MultiDiscrete([k_fires + 3] * n_drones)

    def reset(self, seed=None, options=None):
        super().reset(seed=seed)
        for r in self.relays:            # send all-zero pose to re-home
            r.message = create_fields_string([0.0] * 23)
        time.sleep(0.5)
        return self._observe(), {}

    def step(self, action):
        for i, a in enumerate(action):
            target = self._skill_to_pose(i, int(a))
            self.relays[i].message = create_fields_string(target)
        time.sleep(1.0 / 60.0)           # real-time lock -- the bottleneck
        obs = self._observe()
        return obs, self._reward(), False, False, {}

    def _observe(self):
        rows = []
        for r in self.relays:
            raw = (r.message_in or b"").decode(errors="replace").split()
            vals = [float(v) for v in raw] if raw else [0.0] * 23
            rows.append(self._build_obs(vals))
        return np.asarray(rows, dtype=np.float32)
```

Then, with Stable-Baselines3:

```python
from stable_baselines3 import PPO
model = PPO.load("astra_policy.zip")

env = FirmsUnrealEnv(n_drones=2)
obs, _ = env.reset()
while True:
    action, _ = model.predict(obs, deterministic=True)
    obs, reward, term, trunc, _ = env.step(action)
```

---

## 6.5 Reward — where the research actually lives

Your thesis is about **multi-objective** decision-making, so the reward should
expose those objectives rather than hide them in one scalar:

```python
r = ( w1 * fires_detected
    + w2 * (-mean_response_time)
    + w3 * (-area_burned)
    + w4 * (-battery_used)
    + w5 * (-assets_lost) )
```

Keep the components **separate in the logs**, not just the weighted sum. Being
able to say "this policy trades 12% response time for 40% less asset risk" is a
far stronger result than a single reward curve — and it is exactly the conflict
you engineered into the operator scenario (the Drone 2 battery decision).

---

## 6.6 Where the human fits

Your studies compare autonomy conditions, so the policy needs three modes behind
one interface:

| Condition | Behaviour |
|---|---|
| **C1 Manual** | Policy runs but only *displays* suggestions; operator issues every command |
| **C2 Fixed autonomy** | Policy acts; operator can override; behaviour never adapts |
| **C3 Adaptive** | Theory-of-Mind estimate gates *how much* the policy does autonomously |

Implement as a wrapper, not three code paths:

```python
class AutonomyGate:
    def __init__(self, policy, condition, tom=None):
        self.policy, self.condition, self.tom = policy, condition, tom

    def decide(self, obs, operator_state=None):
        action = self.policy.predict(obs, deterministic=True)[0]
        if self.condition == "C1":
            return None, action              # suggest only
        if self.condition == "C2":
            return action, action            # always act
        level = self.tom.autonomy_level(operator_state)   # C3
        return (action if level >= 3 else None), action
```

One policy, one code path, condition as a parameter. That keeps the comparison
clean — any behavioural difference between conditions comes from the gate, not
from divergent implementations.

---

## 6.7 Build order

| Step | Deliverable |
|---|---|
| 1 | Freeze observation/action spaces; write them down |
| 2 | Fast surrogate env in pure Python, same spaces |
| 3 | Train PPO on the surrogate; confirm it learns something sensible |
| 4 | `FirmsUnrealEnv` wrapper; run a **scripted** policy in both, compare |
| 5 | Run the trained policy against Unreal; measure the fidelity gap |
| 6 | Add the autonomy gate and wire suggestions into the UI |
| 7 | Swap PPO for hierarchical ASTRA using the same interfaces |

Step 4 is the one people skip and then regret. Validating that the two
environments agree, using a policy whose behaviour you already know, is what
makes everything downstream trustworthy.

---

Next: [The Dashboards](08-dashboards.md)

> The HPC deployment guide is kept in the private implementation repository: it documents institutional cluster addresses and node names.

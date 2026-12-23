# Mushroom 🍄

An agent can read a healthy metric and still make the wrong call if that metric came from a previous rollout. **Mushroom** is an agent assurance framework. Its Python SDK checks whether evidence belongs to the resource and generation the agent is acting on.

## An SRE rollout

An SRE agent proposes increasing traffic to checkout release `r42` from **10% to 25%**. The error rate looks healthy, but the snapshot is from generation `g7` and the rollout is now on `g8`. The SDK returns `generation_mismatch`. A rollout policy that requires current evidence can use that result to hold traffic at 10% and request a fresh snapshot before deciding whether to advance.

Install the SDK with `pip install liem`. [Python package on PyPI](https://pypi.org/project/liem/)

For project collaborators: [Mushroom SDK](https://github.com/LIEM-Lab/mushroom) · [Cookbook](https://github.com/LIEM-Lab/cookbook) (private repositories).

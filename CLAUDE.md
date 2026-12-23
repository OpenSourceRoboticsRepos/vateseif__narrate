# CLAUDE.md

Guidance for working in this repository.

## What this is

Simulation code of **NARRATE: Versatile Language Architecture for Optimal Control in Robotics** (IROS 2024).
A user query goes to two GPT-4 prompts: the Task Planner (TP) splits it into subtasks, the Optimization
Designer (OD) turns each subtask into an objective and constraints written as CasADi expressions. An MPC
(do-mpc/IPOPT) runs them on one or two Franka arms in PyBullet. The ROS code is in another repository.

## Run (upstream way)

```
pip install -r requirements.txt     # Python 3.9
mkdir keys && echo <OpenAI key> > keys/gpt4.key
python simulation_http.py           # simulator + HTTP API on localhost:8080
streamlit run gui.py                # chat page
```

Needs a display (`SimulationConfig.render = True` opens the PyBullet GUI) and a paid API key.
`core.py` reads `keys/gpt4.key` at import time, even when no request is made.

## Architecture

- `config/config.py`: task (`Cubes`, `CleanPlate`, `Sponge`, `CookSteak`), model name, MPC horizon and limits.
- `prompts/prompts.py`: TP and OD prompts, for one robot and for two (`x_left`, `x_right`).
- `llm.py`: request to `api.openai.com` (address in the code), JSON answer.
- `robot.py`: `plan_task` (TP), `solve_task` (OD, gripper commands), `is_robot_busy` (end of a subtask:
  small cost, small cost change, or 25 s).
- `controller.py`: builds the do-mpc problem. OD strings are run with `eval`, so only use trusted answers.
  Inequalities are repeated for seven points of the hand, plus one for a held object.
- `simulation_http.py`: loop and HTTP handlers (`/make_plan`, `/upload_plan`, `/upload_optimizations`,
  `/next_task`, ...). `simulation_local.py`: the same without a server.
- The environments are in the fork `vateseif/Safe-panda-gym`, branch `safe_rl-panda-gym`.
- There is no success metric in the code (`is_success` returns False).

## Docker

- `Dockerfile`: Python 3.9, dependencies resolved as of July 2024, simulator fork at a fixed commit.
- `docker/narrate_demo.py`: headless evaluation of the six tasks; success checks written for the demo.
- `docker/answers.py`: recorded (Clean) and hand-written (others) answers used in place of GPT-4.
- `docker/run_llm.sh`: the whole pipeline with a free local model (llama.cpp server).

```
docker build -t osrr/vateseif__narrate:demo .
docker run --rm osrr/vateseif__narrate:demo
```

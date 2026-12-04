# Live pilot services: model gateway and trial egress proxy (DRAFT, untested until step 0)

The internal pilot (#121) only. Nothing here serves the public board (ADR-0007). These two run on the **main**
Docker daemon, on their own network `evalskills-egress` (172.31.248.0/24), publish nothing, and run with
`ip_forward=0` (#137, ADR-0003 amended 2026-11-14):

| Service | Port | Holds | Reaches |
| --- | --- | --- | --- |
| `gateway` (`gateway/gateway.py`), `172.31.248.2` | 8443 | the model key, as an env var the host sets for it alone (ADR-0008) | the upstream in `gateway.json` (NVIDIA Build), or in `gateway.anthropic.json` for the Claude plan (#304) |
| `egress-proxy` (`gateway/egress_proxy.py`), `172.31.248.3` | 3128 | nothing | the hostnames in `egress-proxy.json`, public addresses only |

The socket proxy attaches both to each trial's network, which is internal and has no address on the host, and names
them `evals-gateway` and `evals-proxy` in the trial. So a trial reaches these two and nothing else.

## Setup (as root, after `deploy/gvisor/host/` steps 1-8)
1. The key, in an env file only root reads, outside the checkout. In bash, paste it at the prompt, never on a command
   line, and never anywhere else:
   `install -d -m 0700 /etc/evalskills/secrets && (umask 077; read -rs K && printf 'GATEWAY_MODEL_KEY=%s\n' "$K" > /etc/evalskills/secrets/gateway.env; unset K)`.
   The file is root's, mode `0600`. Step 2 hands it to compose with `--env-file`, compose sets `GATEWAY_MODEL_KEY` in
   the gateway container alone, and the gateway takes it out of its environment at start, so no child inherits it.
   `docker inspect evalskills-gateway` still shows it, to whoever holds the host's Docker (ADR-0008, #218).
   A host set up before #218 has it in `/etc/evalskills/secrets/model_key`. Move it once, in bash, without printing
   it (`printf` is a builtin, so the key is on no process's command line):
   `(umask 077; printf 'GATEWAY_MODEL_KEY=%s\n' "$(cat /etc/evalskills/secrets/model_key)" > /etc/evalskills/secrets/gateway.env) && rm /etc/evalskills/secrets/model_key`,
   then step 2.
2. `sh deploy/gvisor/host/9-live.sh`, then again with `--yes`, with the socket proxy stopped:
   `docker compose --env-file /etc/evalskills/secrets/gateway.env up -d --build --force-recreate` on
   `/opt/evalskills/deploy/live/compose.yaml`.
   `docker logs evalskills-gateway` shows `listening`. Run it again after every `5-code.sh` that changes
   `gateway.json` or `egress-proxy.json`. Each service reads its file once, at start, and a running container keeps
   the file from before the checkout. So the step always recreates both, and fails unless each container reads the
   checked-out file (#234).
3. Trials reach them only through the socket proxy's attach. The host side reaches the gateway at `172.31.248.2`,
   which step 3 names `evals-gateway`.
4. Trials get the proxy from the trial user's Docker client config, `/var/lib/evals/.docker/config.json` (step 8).
   Docker then sets `HTTP(S)_PROXY` and `NO_PROXY` in every container that client creates. Without it, agent
   installs fail, and that is the safe failure.
5. A run token, for each run, copied to the runner's file without ever being printed:
   ```
   docker exec evalskills-gateway python3 -I /opt/gateway/gateway.py issue --config /etc/evalskills/gateway.json \
     --run RUN_ID --out /var/lib/evalskills-gateway/RUN_ID.token
   docker cp evalskills-gateway:/var/lib/evalskills-gateway/RUN_ID.token "$TIER3_GATEWAY_TOKEN_FILE"
   docker exec evalskills-gateway rm /var/lib/evalskills-gateway/RUN_ID.token
   ```
   `usage` shows each run's counts, and `revoke --run RUN_ID` ends a run.

## The Claude plan (#304)
The gateway has one upstream at a time. For the Claude plan it points at Anthropic's OpenAI-compatible API, with
`gateway.anthropic.json` (`claude-sonnet-5-5` only) and its own key file. The trials, the socket proxy and every cap
work as before. Before the first run, Enes sets a $100 spend limit on the key's workspace in the Anthropic Console:
that is the hard cap. The gateway's caps are a second line: 1.5M tokens a run (about $5 at E26's prompt-to-output
mix, up to $15 if it were all output) and 4,000 requests a day (ADR-0007, amended 2026-12-04).
1. The Anthropic key, as in step 1, into its own file:
   `(umask 077; read -rs K && printf 'GATEWAY_MODEL_KEY=%s\n' "$K" > /etc/evalskills/secrets/gateway-anthropic.env; unset K)`.
2. `EVALSKILLS_GATEWAY=anthropic sh deploy/gvisor/host/9-live.sh`, then again with `--yes`. It recreates the gateway
   on `gateway.anthropic.json` with that key, and checks the container reads it. `EVALSKILLS_GATEWAY` takes only
   `nvidia` (the default) or `anthropic`.
3. Run the pilot as below, with these in place of the NVIDIA model, smoke first as always:
   ```
   PILOT_SKILLS=claude.tsv TIER3_AGENT_MODEL=claude-sonnet-5-5 SKILL_EVAL_LLM_MODEL=claude-sonnet-5-5 ...
   ```
4. Back to NVIDIA Build: `sh deploy/gvisor/host/9-live.sh --yes` with no `EVALSKILLS_GATEWAY`.
The gateway's counts are tokens, not dollars, and a record's `cost_usd` stays empty: the run's cost is read off the
Anthropic Console and stated in the PR.

## Step-0 checks
- From a trial container: the gateway answers `GET /v1/models` with a token, `https://registry.npmjs.org/` works
  through the proxy, and everything else (another host, the host's other ports, the LAN) fails.
- Only trials use the proxy: from the app container and from the host, `172.31.248.3:3128` is refused
  (`client not allowed`, or no route). The proxy serves `allowed_clients` (172.31.240.0/21, the trial networks) only. The gateway
  answers anyone who reaches it, but only with a valid run token.
- `docker logs evalskills-egress-proxy` lists every `denied` host. The allowlist is a first guess (Debian and Ubuntu
  mirrors, nodejs.org, raw.githubusercontent.com for nvm's install script, github.com for the nvm clone that
  script makes, registry.npmjs.org). Add a host only after reading why it was needed.
  For the #121 pilot only, `open_egress: true` lets any public hostname through, and every other rule still holds
  (#236, ADR-0003 amended 2026-11-20). Set it back to false before any run beyond the pilot.
- The egress proxy also refuses the host's own addresses (`--deny`), which `9-live.sh` lists with
  `deploy/live/host-addrs.sh`. If the host's public address is only on a NAT in front of it, not on an interface,
  set `EVALSKILLS_DENY_EXTRA=<address>` for `9-live.sh`. Without a list, the proxy won't start.
- Streamed completions arrive with a usage chunk. Calls without one show as `unmetered` in `usage`.
- A call's tokens are counted before the client gets the end of the reply, so the next request is admitted against
  them. A client that hangs up mid-stream is still counted: the gateway reads on to the usage chunk, for at most
  `drain_timeout_s` (120 s).
- A chat request without an output limit gets `max_tokens` set to `max_output_tokens` (4096), or to what the run has
  left if that's less. After `per_run_unmetered` (3) calls whose usage never arrived, the run is refused, so the token
  cap fails closed.

## Running the pilot (#121; after the step-0 checks pass)
The runner is `pipeline/live_pilot.py`. It runs the skills in `pilot/skills.tsv` one at a time, with the baseline
arm on. Each run gets its own token, which is revoked when the run ends, and the gateway's counts go into the run's
record. Records go to `reports/pilot/results.jsonl`, which is never committed: the board shows no pilot result
(ADR-0007), and the public build refuses any `mode: tier3` record.

Prerequisites on the host: `deploy/gvisor/host/` steps 1-9. That gives this repository at `/opt/evalskills`,
SkillEvaluator at the pinned version with its `tier3` extra at `/opt/skillevaluator` (`SKILLEVALUATOR_DIR`), and the
trial user's Docker client `proxies` config. Run it as root from `/opt/evalskills`. Start the socket proxy for the
pilot (`systemctl start evalskills-docker-proxy`), and stop it afterwards: `systemctl stop evalskills-docker-proxy`,
then check that `systemctl is-active evalskills-docker-proxy` says `inactive`. `5-code.sh` and `9-live.sh` refuse
while it runs, because it keeps serving the code it started with (#230). `SKILLEVALUATOR_DIR` must be set: the runner
reads the evaluator's version from `/opt/skillevaluator/.venv` before the first run, and stops if it isn't there,
or if its checkout or its venv's version isn't the pin (`tier3.SKILLEVALUATOR_PIN`, what `5-code.sh` installs). A
host left on an old version once ran a smoke run that the proxy refused as `unsupported` (#288).

Always start with a smoke run (`--smoke`, docs/CONVENTIONS.md, Live runs). It runs each selected skill once, on
its first case only, with both arms, so a broken agent, grader or record shows up in minutes, not after an hour of
repeats. A skill whose own cases can't be cut to one (anything but a plain `evals.json`) is refused, recorded
`failed`, and never run in full. Run the full set only once a smoke run on the same commit and model has finished
`completed`. Inside `tmux`,
so a dropped connection can't end it:
```
python3 -I pipeline/live_pilot.py --smoke --dry-run  # what a smoke run would start; nothing starts
SKILLEVALUATOR_DIR=/opt/skillevaluator DOCKER_HOST=unix:///run/evalskills/docker.sock \
TIER3_GATEWAY_URL=http://evals-gateway:8443/v1 TIER3_AGENT_MODEL=nvidia/nemotron-3.5-super-vl-120b-a12b \
SKILL_EVAL_LLM_MODEL=nvidia/nemotron-3.5-super-vl-120b-a12b \
python3 -I pipeline/live_pilot.py --smoke --only obra__superpowers__skills__systematic-debugging   # smoke first
python3 -I pipeline/live_pilot.py --dry-run          # the full plan: every case and repeat
```

`TIER3_TIMEOUT_MULTIPLIER` (default 1, at most 4) scales every Harbor step timeout, the agent's 300 s included
(#294). Set it on the command line with the others, e.g. `TIER3_TIMEOUT_MULTIPLIER=2` for 600 s. The pilot refuses any
other value before it issues a token, and every record states the one it ran with. `TIER3_TIMEOUT` (3600 s) still
bounds the whole run.

`TIER3_JUDGE_BUDGET_SEC` (#300) is each LLM judge's time while a trial is graded. Unset, SkillEvaluator gives each
180 s, and the record's `judge_budget_s` is null. Set, it's passed on as `SKILL_EVAL_LLM_JUDGE_BUDGET_SEC`, and must be
above 0 and at most 180 s times `TIER3_TIMEOUT_MULTIPLIER`, so the three required judges still fit the verifier's
step. E.g. `TIER3_TIMEOUT_MULTIPLIER=2 TIER3_JUDGE_BUDGET_SEC=360`. The pilot refuses any other value before it issues
a token, and every record states the one it ran with.

`tier3.py` refuses to start anywhere but the socket proxy with `--env-mode gvisor`, while the proxy reports the
trial isolation broken, with a real provider key in its environment, or without a token. SkillEvaluator runs as the
trial user (`TIER3_TRIAL_USER`, default `evals`) in a fresh folder under `TIER3_RUN_ROOT` (`/srv/evals/run`), and
root copies the report's plain files to `reports/` when the trial ends (ADR-0003, amended 2026-11-13).
The copy is root's alone: folders `0700`, files `0600` (#256), so no other user of the host can read the run's
logs or transcripts. Reports written before #256 are `0755`/`0644`; close them once, as root, from `/opt/evalskills`:
`find reports -path 'reports/*/*-tier3-*' -type d -prune -exec chmod -R go-rwx {} +`.
A run that times out, writes no `lift.json` or doesn't succeed is recorded as `failed`, one with no comparable
cases, or whose skill SkillEvaluator says never activated (#265), as `inconclusive`, and one whose Dockerfile the proxy refuses as `unsupported`. None of them gets a score.
A `failed` run whose only trial errors are opencode's EPIPE crash after the agent's final step says so in its
reason (#278); it still gets no score and no retry.
The socket proxy refuses `docker cp` into a trial container: under runsc's rootfs overlay the copy can be hidden
from the sandbox, so Harbor uploads with `exec` + `tar` inside the container instead (#262, E16).
The report keeps Harbor's job folders (`--harbor-keep-jobs`, #254). When a trial ends without a reward, its grader's
output is in `_harbor-jobs/<job>/<trial>/verifier/test-stdout.txt` under the report folder:
`find reports/<skill>/<run> -path '*verifier*' -name 'test-std*'`.

While a run goes, SkillEvaluator's output is shown on the terminal as it arrives, each line prefixed with the run's
ID, and the same output is kept in the report's `run.log` (#239). The text comes from the trial, so escape sequences
and control characters are removed, lines are cut to 200 characters, and at most 50 lines a second are shown; the
rest are counted and stay in `run.log`. SkillEvaluator prints a "still running" line every minute, so a terminal that
stays silent for longer means something stalled. `TIER3_PROGRESS=0` turns this off.

`systemctl start evalskills-docker-proxy` returns before the proxy listens. The pilot and `--cleanup` wait up to
20 s for it to answer, and stop before any token if it doesn't (#264), so they can follow the start directly.

### Stopping a run (#259)

- **Ctrl-C once:** the current run finishes and is recorded, and the pilot then stops. The rest of the plan isn't
  started, and the pilot prints how many runs that leaves.
- **Ctrl-C again, or `kill -TERM` on the pilot:** the current trial stops now. It is contained the way a timed-out
  trial is: its processes are killed, its containers, networks and images are removed through the socket proxy, its
  report is copied and its token revoked. It is recorded `failed`, "stopped by the operator", with no score.
- **Never `kill -9`, and never close the `tmux` window.** Either leaves the trial's containers, networks, open token and
  run folder behind. If it happens anyway, start the socket proxy if it is down, then run, as root from
  `/opt/evalskills`:
  ```
  python3 -I pipeline/live_pilot.py --cleanup
  ```
  This kills whatever the trial user still runs, removes the trial objects, revokes every gateway token still open and
  removes `/srv/evals/run/t3-*`. It prints what it did and anything it couldn't do. It refuses while a pilot holds
  the lock (`reports/pilot/.lock`), and only one pilot runs at a time.

## Known limits
- Trial-to-gateway traffic is plain HTTP on the local bridge. The per-run token crosses it, and it is worthless
  once the run is revoked.
- Skill code can reach the allowlisted download hosts too. A trial holds no secret, and the skills are public
  (#123, item 6).

Undo: `GATEWAY_MODEL_KEY='' docker compose -f deploy/live/compose.yaml down -v`, then `rm -rf /etc/evalskills/secrets`.

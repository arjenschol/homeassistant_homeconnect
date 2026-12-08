# Contributing

make check

runs the four the CI workflow runs, and nothing the workflow does not, so a
local pass is the same set of checks a push faces:

    ruff check .
    ruff format --check .
    mypy custom_components/ tests/ tools/
    pytest tests/

`make check` prefers a virtualenv under `tmp/venv` when there is one, so the
checks run against the pinned versions rather than whatever is on the path.

Everything imported at runtime ships with Home Assistant: `aiohttp`,
`cryptography`, `zeroconf` and `voluptuous`, so the manifest lists no
requirements of its own. The checks need `homeassistant` and
`pytest-homeassistant-custom-component`.
Neither is needed to run the integration. The decompiled app and the scratch
work live in `tmp/`, which is not tracked, as is the app package itself.

`tools/check_login.py` walks the whole sign in against a real account outside
Home Assistant, says which step fails, and logs every request and answer
redacted. `--dump DIR` writes what every appliance said into that directory
with the serial numbers taken out, which is what a fixture is made from.

`tools/talk_to.py` holds a conversation with one appliance over the local
network, using the integration's own link, and prints every frame, every
value and every change of connection as they happen. It only listens: nothing
in it writes to the appliance. The shared key is read from a file so that it
lands in neither the shell history nor the process list, and that file belongs
under `tmp/`, which is not tracked. It announces a different identity from the
integration, so the two listen to one appliance at once without taking it off
each other; `--device-id` with the integration's own name, `homeassistant-`
and the last four characters of this install's id, makes it stand in the
integration's place instead, for seeing what a collision looks like.

The tests load a washing machine and an oven and check what comes out of them.
The config flow tests drive the real Home Assistant flow machinery, so they
cover which step follows which, what lands in the config entry, and which
message a failure puts on the form. Nothing in them touches the network.

**Validate** runs HACS validation and hassfest on every push, on any branch.
**Tests** runs the lint, the type check and the suite, but only on `main` and
on pull requests, so a push to a branch with no pull request open runs
Validate alone and a green tick there is not the whole set of checks.

Neither HACS validation nor hassfest runs locally. hassfest reads a good deal
more than the manifest: the strings and the translations are held to rules of
its own, so that workflow is the first sign of anything it covers.

A third, **Autorelease**, runs only when the version in the manifest changes.
It holds the release back on the same three checks, then tags the commit,
writes the release with the notes running from the tag before it, and puts a
zip of `custom_components/homeconnect` on it. Releasing is therefore a matter
of bumping the version and pushing. A release written by hand before the
workflow gets there keeps its own notes and is only given the zip, which is
how a release worth writing up properly still gets one.

How the integration works inside, from the login to the endpoints it
calls, is written up in [docs/how-it-works.md](docs/how-it-works.md).

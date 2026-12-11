# Lab 5 – Container security (steps 1 to 3)

## Step 1 – What's wrong with insecure-compose.yaml

1. The web service runs as `user: "0"`, which is root. If someone finds a bug in the Flask app or gunicorn, they get root inside the container straight away. In my compose.yaml the app runs as uid 10001 (set in the Dockerfile and again in compose).
2. `privileged: true` is the worst setting in the file. It basically turns off container isolation: all Linux capabilities, access to host devices, and an easy path to escape onto the host. I removed it and also added `cap_drop: [ALL]` and `no-new-privileges` on the web service.
3. The passwords are written directly in the YAML. Anyone who can see the repo can read them. In my version they come from a `.env` file that isn't committed, and the repo only has a `.env.example` with placeholder values.
4. The app and the database root account share the same password, so the app is effectively connecting as root. If that password leaks, the whole database is gone. I use a separate `flask` user for the app and a different root password.
5. MySQL is published on `3306:3306`, so anything that can reach my machine can try to log in to the database. Only the web container needs it, so in my compose the db has no `ports` at all and sits on an internal network.
6. The web port is published on all interfaces. For a local lab, `127.0.0.1` is enough, so that's what I bound it to.
7. There are no healthchecks, no resource limits and the filesystem is writable. I added healthchecks on both services, `read_only` with a `tmpfs` for `/tmp`, and memory, CPU and process limits on the web service.

While doing this I also found two problems in my own repo:

8. My `dockerignore` file was missing the dot at the start, so Docker never used it and `.env` and `.git` were being sent in the build context. I renamed it to `.dockerignore`.
9. My `.env` was tracked by Git and had been pushed to GitHub in the Lab 4 commit. I removed it from tracking, added a `.gitignore`, and changed both passwords. Since the old ones are still in the history, I treat them as leaked. I had to run `docker compose down -v` because MySQL only reads the password variables the first time the volume is created.

## Step 2 – Trade-offs of the hardening

1. Running as non-root with a read-only filesystem means the app can't write anywhere except `/tmp` and can't use ports below 1024. That's fine for this app since it listens on 8000 and doesn't write files.
2. I only dropped all capabilities on the web service. The MySQL image's entrypoint starts as root and switches to the `mysql` user, which needs some capabilities, so for the db I kept the defaults and just added `no-new-privileges`.
3. Putting the db on an internal network means I can't connect to MySQL from my laptop anymore. When I need to look inside, I use `docker compose exec db mysql ...` instead.
4. Using `.env` didn't require any change to the app, but the values can still be seen with `docker inspect`. Docker secrets (files) would be safer, but the app would need to be changed to read the password from a file.

## Step 3 – Scan findings

1. **SYNTHETIC-1 (HTTP parser, critical): fix now.** It can be reached through public requests and a patched version already exists, so there's no reason to wait. In our stack the HTTP parser facing the outside is gunicorn, so the fix is to bump it in `requirements.txt`, rebuild, run the tests and scan again. This should block the release until it's done. Owner: the security/ops team. It's a dependency update, not a change to our code, so they can patch and rebuild the image themselves.
2. **SYNTHETIC-2 (build-only compiler, high): not applicable at runtime, after checking.** A compiler only matters if it ends up in the image we actually run. I checked the runtime image for `gcc`/`cc` and it isn't there (`python:3.12-slim` doesn't ship one). If it had been there, the fix would be a multi-stage build. Owner: the platform/CI team, since they own the build pipeline and the base images.
3. **SYNTHETIC-3 (optional library, medium): accept for now, review in 30 days.** There's no patch yet and we don't know if the vulnerable code is even used. The owner should check whether we call it; if not, remove the library. If we do, turn off that feature and keep watching for a fix. Owner: the security team, who track the advisory, check reachability and decide when the 30-day review happens.
4. The main thing I took from this is that the severity label doesn't decide the order on its own. Whether the code is reachable and whether a fix exists matter more, which is why the "high" ended up lower priority than the "critical", and why a "medium" still gets a deadline.

## Step 4 - Create a deliberately failing test/check on a branch, capture failing GitHub Actions run, fix it, then capture a passing run.

skip for now

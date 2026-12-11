# mc-tools

Small public utility scripts by [MindContact](https://github.com/MindContact).
Each tool lives in its own folder and is self-contained: copy the folder,
read the script header, run it.

Written for Linux (developed on Manjaro/Arch); a script that needs something
specific says so in its header.

## Configuration

Machine-specific paths and settings live in a `.env` file inside each tool's
folder, loaded automatically when present. Start from the template:

```bash
cp clean-caches/.env.example clean-caches/.env   # then edit; .env is git-ignored
```

Every value is optional; each `.env.example` lists the defaults.

## Scripts

| Script | What it does |
|--------|--------------|
| [`clean-caches`](clean-caches/) | Lists and clears developer caches (Gradle, npm/pnpm/yarn, pip, NuGet, Maven, pub, Playwright, browsers, IDEs, pacman/yay, journal, Docker leftovers, flatpak), Android AVDs and the Claude desktop VM. |

### clean-caches

```bash
clean-caches/clean-caches.sh                 # list every cache with its size, delete nothing
clean-caches/clean-caches.sh all             # clear everything listed
clean-caches/clean-caches.sh node pip docker # clear only the ones named
```

- Everything it clears is re-downloaded or rebuilt on demand.
- A target skips itself while the program using it is running.
- `docker` clears the build cache, dangling images, images no container
  uses that were created more than `DOCKER_IMAGE_DAYS` days ago (default 30),
  anonymous volumes no container uses, unused named volumes whose name matches
  `DOCKER_CACHE_VOLUMES` (node_modules, Angular and NuGet caches by default),
  and stopped containers older than a week left by `docker run` without
  `--name` or `--rm`. Other named volumes (dev databases) are never removed:
  the default run lists the unused ones so you can drop them by hand. Named
  and compose containers are never touched, and whatever they use stays, even
  while they are stopped.
- `pacman` and `journal` need `sudo`.
- `avd` deletes every AVD except `KEEP_AVD` (default `lite`), and recreates it
  from `KEEP_AVD_IMAGE` if missing, using the SDK at `ANDROID_SDK_ROOT`.

## License

[MIT](LICENSE)

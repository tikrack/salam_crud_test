# back-end

## Structure

    main.salam              Start and Stop of the server; no handlers
    routes/                 one file per path: routes/users/[id].salam answers /users/:id with Get, Post, Put, Patch or Delete
    middleware/             Guard, Before, After and OnError, wired in [middleware] of salam.toml
    inputs/ outputs/        what a call reads with req.Input() and what it returns
    types/ models/          shared types, and the data the server keeps
    services/ store/        the logic, and where the data lives; call them as services.X and store.X
    locales/                the texts of error codes and field names, one file per language
    migrations/             001_users.sql and 001_users.down.sql: the database steps, run with salam migrate
    tests/                  tests that call the API in process with api.Call, run with salam test
    salam.toml              name, version, platforms, design and app identity (id, name, version) of the project; see docs/PROJECT_FILE.md

## Commands

    salam run               start the server on http://localhost:8080
    salam routes            list every call with its input, output and middleware
    salam test              run the tests of tests/ with the project's Start and Stop
    salam migrate up        apply the pending migrations (set DATABASE_URL, for example sqlite:app.db)
    salam build             make an executable

## Platforms

    linux, macos, windows

These are listed in salam.toml under [project]. Keep each source file next to the one that uses it, and put reusable parts in their own files.

# front-end

## Structure

    main.salam              the page frame: header and the Outlet where a route shows
    pages/                  one route per file: index.salam is /, about.salam is /about, _404.salam when nothing matches
    components/             one pub component per file, shared by the pages
    stores/                 state shared by several components and the funcs that change it
    server/                 server funcs; pages call them by name
    salam.toml              name, version, platforms, design and app identity (id, name, version) of the project; see docs/PROJECT_FILE.md

## Commands

    salam run               develop in the browser, reloads on every save
    salam build --platform=web  build dist/server and its assets
    salam run --platform=android
    salam run --platform=ios
    salam run --platform=linux
    salam run --platform=macos
    salam run --platform=windows
    salam build --platform=all  build every platform listed in salam.toml

## Platforms

    web, android, ios, linux, macos, windows

These are listed in salam.toml under [project]. Keep each source file next to the one that uses it, and put reusable parts in their own files.

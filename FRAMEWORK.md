# lua9p — 9cog Framework Role

## Role: Lightweight 9P Scripting Client

lua9p provides a pure-Lua 9P client for scripting interactions with the
9cog AI filesystem, enabling embedded and lightweight environments to
access framework services.

## Framework Integration

### AI Filesystem Client Helpers

These are a sketch against lua9p's API and have not been run against a live
`aifs` server. `p9.write` takes a luadata
segment, and long answers need a read loop rather than one 8 KB read.

```lua
-- 9cog framework helpers for lua9p
local p9 = require '9p'

-- Connect to AI filesystem
local function ai_connect(host, port)
    -- Create TCP connection and attach to /ai
    local conn = p9.newconn(read_fn, write_fn)
    -- The attach name is the session owner; aifs does no authentication.
    p9.attach(conn, os.getenv("USER") or "anonymous", "")
    return conn
end

-- Read a whole (small) file below the root
local function ai_read(conn, path)
    local fid = p9.newfid(conn)
    p9.walk(conn, conn.rootfid, fid, path)
    p9.open(conn, fid, p9.OREAD)
    local data = p9.read(conn, fid, 0, 8192)
    p9.clunk(conn, fid)
    return data
end

local function ai_write(conn, path, text)
    local fid = p9.newfid(conn)
    p9.walk(conn, conn.rootfid, fid, path)
    p9.open(conn, fid, p9.OWRITE)
    p9.write(conn, fid, 0, text)
    p9.clunk(conn, fid)
end

-- Create a session: each open of sessions/clone allocates one, and reading
-- it returns the new session's ID.
local function ai_session(conn)
    return (ai_read(conn, "sessions/clone"):gsub("%s+$", ""))
end

-- Chat with AI. The write blocks until the model has answered; ctl then
-- reads back the answer.
local function ai_chat(conn, session, query)
    ai_write(conn, "sessions/" .. session .. "/ctl", query)
    return ai_read(conn, "sessions/" .. session .. "/ctl")
end

-- Query knowledge graph: "LinkType atom_id [slot]". The result is kept
-- per user, so it can be read back with a second open.
local function ai_knowledge(conn, pattern)
    ai_write(conn, "knowledge/query", pattern)
    return ai_read(conn, "knowledge/query")
end

-- Get topology status
local function ai_topology(conn)
    return ai_read(conn, "topology/lifecycle")
end
```

## Architecture

```
┌────────────────────────────┐
│  Lua application           │
│  (embedded, IoT, scripts)  │
├────────────────────────────┤
│  lua9p (this repo)         │
│  9P2000 client library     │
│  + framework helpers       │
├────────────────────────────┤
│  TCP / Unix socket         │
├────────────────────────────┤
│  aifs server (9fs9rc)      │
│  AI filesystem             │
└────────────────────────────┘
```

## Key Files

| File | Purpose |
|------|---------|
| `9p.lua` | Core 9P protocol client |
| `testclient.lua` | Example usage (reference for framework helpers) |

## Unique Contribution

lua9p's flexible I/O callback design (`newconn(read, write)`) makes it
adaptable to any transport mechanism, enabling AI filesystem access from:
- Embedded Lua environments (games, editors, IoT)
- Redis/Nginx Lua scripting
- LuaJIT applications
- Plan 9 Lua interpreters

## See Also

- [9cog Framework Architecture](https://github.com/9cog/9fs9rc/blob/main/framework/ARCHITECTURE.md)

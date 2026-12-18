# OpenRollClient Engine

One WebAssembly download for deterministic board generation and dice physics.
Version 0.1.0 bundles the BGS v1 ABI and dice solver. This package contains the
compiled module, checksum, and notices. A game host supplies rules and state.

## Install

```sh
bun add @openrollclient/engine@https://github.com/OpenRollClient/orc-engine/releases/download/v0.1.0/openrollclient-engine-0.1.0.tgz @openrollclient/bgs@0.1.0 @openrollclient/dice@0.1.1
```

## Run with Bun

Save this as `example.mjs` and run `bun example.mjs`.
Initialize the physics wrapper before the first simulation.

```js
import { initializeBgs } from '@openrollclient/bgs'
import { initializeDicePhysics, polyhedronFor, simulateDiceThrow } from '@openrollclient/dice/physics'

const bytes = await Bun.file(new URL(import.meta.resolve('@openrollclient/engine'))).arrayBuffer()
const board = await initializeBgs(bytes)
if (!board.ok) throw new Error('Board kernel unavailable')
initializeDicePhysics(bytes)
const result = simulateDiceThrow([{
  solid: polyhedronFor(6), scale: 1,
  position: [0, 2, 0], quaternion: [0, 0, 0, 1],
  linear: [1, 0, 0], angular: [1, 2, 3],
}])
console.log('Physics steps:', result.steps)
// For a validated board request, call board.kernel.generate(request).
```

See [board requests and examples](https://github.com/OpenRollClient/bgs) and
[dice examples](https://github.com/OpenRollClient/dice). The wrappers are optional
for direct ABI users. They also ship their standalone binaries. The example reads
only the linked file.

## Browser and worker use

With Vite, import `url` from `@openrollclient/engine/engine.wasm?url`, fetch it
once, check the HTTP response and pass the resulting ArrayBuffer to the same
initializers. Serve the asset with the `application/wasm` MIME type. The wrappers
create independent instances. Separate workers do not share mutable state by
using the same URL. For a dice-only page the standalone dice solver is smaller.

## Verify a release

Download [engine.wasm and SHA256SUMS](https://github.com/OpenRollClient/orc-engine/releases/tag/v0.1.0)
into the same directory and run `sha256sum -c SHA256SUMS`. The package archive
contains the identical binary. See [third-party notices](./THIRD-PARTY-NOTICES.txt).

# VI:MP Wallet Sync

An experimental extension to the [VI:MP](https://github.com/VI-MP/VI-MP) client that lets server scripts pay cash into the player's in-game pocket, so that a server's own economy can be used in the game's native shops, vending machines and vendors.

> **Status: experimental.** The client builds successfully, and purchases from the game's ice cream vendor have been confirmed in game on one PC. Wider testing is in progress. This is not an official VI:MP release.

## Contents

- [Background](#background)
- [What this project adds](#what-this-project-adds)
- [How it works](#how-it-works)
- [Script API](#script-api)
- [Building](#building)
- [Installation](#installation)
- [Testing status](#testing-status)
- [Known limitations](#known-limitations)
- [Upstream contribution](#upstream-contribution)
- [Credits and licensing](#credits-and-licensing)

## Background

The game's vendors take payment from the player's in-game pocket: an inventory item named `currency_cash`. A multiplayer server normally keeps its own economy in a database, and the two balances are not connected.

VI:MP scripts can read the pocket and remove cash from it, but have no function that adds cash. A player can therefore hold thousands on the server while the game considers them almost broke. In testing, cash alone was not sufficient: the vendors' purchase options also required the game to start from VI:MP's base save (see [Installation](#installation)).

## What this project adds

| Component | Description |
|---|---|
| Client change | Two new Lua functions, `GetPlayerWalletCash` and `AddPlayerWalletCash`, implemented in `client/native_wallet.cpp` |
| Build workflow | `.github/workflows/build.yml`, which applies the change to VI:MP 0.3.7 and compiles `vimp.asi` |

The VI:MP server is not modified, and neither is the network protocol.

## How it works

1. The server remains the only authority over the player's balance.
2. A client script pays the server balance into the in-game pocket, up to the game's limit of 20,000.
3. The player buys something through the game's own interface, and the game deducts the price from the pocket.
4. The script detects the decrease and reports it, and the server charges the same amount to the player's account.

Steps 2 to 4 are the responsibility of the server's resources. This repository provides only the client functions they rely on.

The payment uses the game's own transaction call rather than a direct memory write. Before anything is called, the client checks the game build (1.0.2.1) and the first bytes of every game function involved. If a check fails, or a call faults, both functions are disabled for the session and the rest of the client keeps running.

## Script API

Both functions are available to client-side Lua.

### `GetPlayerWalletCash()`

Returns the cash in the local player's pocket, or `nil, reason`.

### `AddPlayerWalletCash(amount)`

Pays `amount` into the pocket. Returns `true, paid`, or `false, reason`. `paid` can be lower than `amount` when the pocket is nearly full. The game records the payment within about a second.

```lua
local cash = GetPlayerWalletCash()
if cash and cash < 500 then
    local ok, result = AddPlayerWalletCash(500 - cash)
    print(ok and ('Paid in: ' .. result) or ('Failed: ' .. result))
end
```

| Reason | Meaning |
|---|---|
| `invalid_amount` | The amount is not a whole number of 1 or more. |
| `wallet_full` | The pocket already holds 20,000. |
| `busy` | The previous payment is still being recorded. |
| `no_player`, `not_ready` | The player or the inventory is not available yet. |
| `no_wallet` | The current character has no pocket of its own. |
| `refused` | The game did not create a transaction. |
| `unsupported` | A build or function check failed, or an earlier call faulted. |
| `game_fault` | A game call faulted. Both functions are off for the session. |

Scripts should check that the functions exist, because the standard VI:MP client does not have them:

```lua
if type(AddPlayerWalletCash) == 'function' then
    -- wallet support is available
end
```

## Building

The client is compiled by GitHub Actions. No local development tools are required.

1. Push to this repository, or start the **Build vimp.asi** workflow manually from the **Actions** tab.
2. Open the completed run and download the **vimp-wallet** artifact.

The workflow checks out VI:MP at tag `v0.3.7`, prints and applies the change, builds the pinned version of ViceHook, and compiles the client with the same options as the official release. The change is stored in the workflow as compressed text; its full source is printed in the log of the step **Show the change and apply it**.

## Installation

Requirements: VI:MP client **0.3.7** and game build **1.0.2.1**.

1. Back up your game save.
2. Extract `vimp.asi` from the artifact to a permanent folder.
3. Close the game and the VI:MP launcher.
4. In Command Prompt, from the VI:MP installation folder, run the following with your own path. It must point to the file, not to its folder.

   ```bat
   vimp.exe config asi "C:\path\to\vimp.asi"
   ```

5. In the VI:MP launcher, set **Settings > Start from** to **Base save (experimental)**. With the default new game, vendors offered only a greeting in our tests. The base save is past the prologue, so messages, calls and objectives from the story may appear.
6. Start VI:MP as usual.

To return to the official client:

```bat
vimp.exe config asi ""
```

The original client file is not replaced. Do not update VI:MP while using this build, because it is compiled for version 0.3.7 only.

## Testing status

| Item | Status |
|---|---|
| Change applies to VI:MP 0.3.7 | Passed |
| Client compiles on GitHub Actions | Passed |
| Automated test of the pocket limit and payment timing rules | Passed |
| Cash appears in the in-game pocket | Passed |
| Purchases from the ice cream vendor, charged by the server | Passed, with the base save |
| Purchases from bartenders | Pending |
| Purchases from vending machines with this build | Pending |
| Fuel pumps | Pending |

## Known limitations

- **The pocket can only be topped up.** These functions do not lower it when the server balance decreases for another reason.
- **The pocket holds 20,000 at most**, whatever the server balance is.
- **The base save has cash of its own** (407 in our test). Cash that did not come from the server can be spent in the game.
- **Cash may be written to the local game save.** This has not been verified, so a backup is recommended.
- **Every player needs a client with these functions.** Players on the standard client are unaffected and do not get wallet support.
- **The server log reports the client as unofficial.** VI:MP servers compare client files with the official release. Versions 0.3.6 and 0.3.7 only log the difference and do not disconnect the player.
- **Client data must not be trusted.** Balances and charges must always be validated on the server.

## Upstream contribution

If in-game testing succeeds, the intention is to propose the change to the VI:MP project as a pull request into its `develop` branch, so that it can reach all players through a regular update. Acceptance is at the discretion of the VI:MP maintainers.

## Credits and licensing

- **[VI:MP](https://github.com/VI-MP/VI-MP)**: the multiplayer platform this work extends. Licensed under the GNU General Public License, version 3 or later, which also applies to this modification.
- **[Kerosene](https://github.com/ACDevkit/Kerosene)**: `native_wallet.cpp` is adapted from its `src/wallet.cpp`, under the MIT License reproduced below. Kerosene credits the payment method to worldsmith and the function addresses to woxa99.
- The implementation and this documentation were prepared with the assistance of Claude, an AI model by Anthropic.

This is an unofficial community project. It is not affiliated with or endorsed by Rockstar Games, Take-Two Interactive, the VI:MP team or the Kerosene project. It contains no game files.

<details>
<summary>Kerosene licence (MIT)</summary>

MIT License

Copyright (c) 2026 ACDevkit and the Kerosene contributors (https://github.com/ACDevkit/Kerosene, https://kerosene.gg)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>

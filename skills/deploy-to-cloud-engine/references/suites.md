# Suites: Apps That Sign In Together

A **suite** is a group of apps on one engine that act as one product: a person signs in once and is the same person (one Internet Identity principal) in every app, and the engine's owner or admins set each app's custom domain in one place. One app of the suite, the **sign-in app** (often a launcher), is the one every app signs in through, by its main canister.

The engine-operator does the wiring. After every change to the suite, to one of its apps, or to a domain, it calls `on_config_update` on every canister of the suite's apps. Each asset canister writes its own sign-in and domain files from that config. The app ships none of them and never hard-codes the sign-in address.

## Steps

1. In every app of the suite, build each asset canister from certified-assets **v1.1.0-beta.2** (below) with a `_preserve` file, and read `derivationOrigin` from `/.well-known/ii-derivation-origin` at page load.
2. Deploy the apps to the engine and record each one with `setApp` (SKILL.md, Step 2), with its canisters and its main canister.
3. Write the suite with `setSuite`, naming its `sign_in_app`.
4. Wait until `getSuiteConfigs` shows `applied` for every canister, usually within seconds.
5. Set each app's custom domain: on the app's **Domain** page in the console, or with `addCanisterDomain` (the engine's owner or an admin).
6. Open two apps of the suite and sign in to both: the principal is the same.

## Asset canisters: certified-assets v1.1.0-beta.2

Only certified-assets v1.1.0-beta.2 and later take `on_config_update`. `@dfinity/static-site` in the recipe registry is v1.0.0, which does not, so point at the release's own recipe. A recipe given by URL needs its `sha256`:

```yaml
# icp.yaml
canisters:
  - name: frontend
    recipe:
      type: https://github.com/dfinity/certified-assets/releases/download/v1.1.0-beta.2/recipe.hbs
      sha256: 821e40780f25ea9a6255f173724128e4ae030c032affa3a579abcf6b8fd5f7a4
      configuration:
        dir: dist
        build:
          - npm run build
```

Moving a deployed canister from `@dfinity/static-site` v0.4.x or v1.0.0 to this recipe is an upgrade that keeps its files. Run `icp deploy -e ic` with the engine's subnet as usual. Do not use v1.1.0-beta.1: it writes the sign-in address as `https://<id>.icp0.io`, which backends that check attributes reject (see "Backends that check attributes" below).

Keep the three written files across deploys. A deploy deletes every file the build does not ship, so list them in a `_preserve` file at the root of `dir`. With Vite, put it in `public/` so it lands in `dist/`:

```text
# Written by the canister from the engine's config.
/.well-known/ic-domains
/.well-known/ii-derivation-origin
/.well-known/ii-alternative-origins
```

Do not ship any of the three in the build: a shipped copy replaces what the canister wrote.

## Write the suite

```bash
icp canister call <engine-operator-id> setSuite '(record {
  key = opt "my-suite";
  name = opt "My Suite";
  apps = opt vec { "launcher"; "crm"; "hr" };
  sign_in_app = opt "launcher";
})' -n ic
```

- `apps` holds app keys and replaces the suite's list. An app left out leaves the suite. An app is in one suite at most.
- `sign_in_app` is one of `apps`. Every app signs in through that app's main canister. Without it, the suite only groups its apps in the console, and each app signs in on its own.
- You may write a suite when you may `setApp` every app it lists or held: the engine's owner and admins, or a member who controls each app's canisters.
- **Choose the sign-in app before anyone signs in.** Changing or dropping it later gives every user of every app a new principal. The operator refuses that without `force_sign_in = opt true`.
- **Write the suite before you protect any of its canisters.** A suite with a protected canister takes no new app and no new sign-in app.

## What each canister writes

From the config, certified-assets v1.1.0-beta.2 writes:

| File | On the sign-in app's main canister | On every other canister |
|------|-----------------------------------|-------------------------|
| `/.well-known/ii-derivation-origin` | Its own `https://<id>.icp.net` | The sign-in canister's `https://<id>.icp.net` |
| `/.well-known/ii-alternative-origins` | Every other canister's `https://<id>.icp.net`, and every domain of the suite | An empty list |
| `/.well-known/ic-domains` | Its own custom domains | Its own custom domains |

This replaces the manual setup the `custom-domains` skill describes for a suite (Step 2: shipping the sign-in canister's `ii-alternative-origins`, `setSignInCanister`). Do not combine the two.

## Sign in through the suite's sign-in canister

Read the derivation origin at page load, never from the build, so a change of the suite's sign-in app reaches the app without a rebuild:

```ts
import { AuthClient } from "@icp-sdk/auth/client";

const derivationOrigin = await fetch("/.well-known/ii-derivation-origin")
  .then((r) => (r.ok ? r.text() : undefined))
  .then((t) => t?.trim() || undefined)
  .catch(() => undefined);
const authClient = new AuthClient({ derivationOrigin });
```

An app in no suite reads its own address there, so the same code gives it its own principal.

Pass the value as written. Internet Identity gives the same principal for `icp.net`, `icp0.io` and `ic0.app`, but attributes carry the origin with the spelling the page sent.

A freshly installed canister serves no `ii-derivation-origin` until the operator's first `on_config_update`, so a sign-in in that window gets another principal. Before anyone signs in, wait for `applied` in `getSuiteConfigs`, or send the config at once:

```bash
icp canister call <engine-operator-id> pushSuiteConfig '(record { key = opt "my-suite" })' -n ic
```

## Backends that check attributes

A backend that verifies Internet Identity attributes with the `identity-attributes` library (see the `user-attributes` skill) compares the attested `implicit:origin` with its `frontend_origins` as text. In a suite, set `frontend_origins` to the sign-in canister's address exactly as the file holds it:

```text
https://<sign-in-canister-id>.icp.net
```

The `icp0.io` form of the same canister fails with `FrontendOriginMismatch`, although sign-in itself works.

## Let the operator call the canisters

Certified-assets' `on_config_update` accepts a controller or a principal authorized to sync. On an engine, when an asset canister refuses the operator as unauthorized, the operator adds itself to the canister's controllers, keeping the others, and calls again. You need to do nothing for asset canisters, except one that is protected or deployed by proposal: it shows `failed` with an authorization error, because the operator can't add itself.

The operator joins asset canisters only: it asks certified-assets' `governance()` first, which a backend does not have. A backend that implements `on_config_update` must accept the engine-operator by id, as in the example below (pass the id at install, or set it as a canister environment variable), or add the operator as a controller yourself. A backend that refuses the operator stays `failed`.

## Check the state

`getSuiteConfigs` (engine members) lists every suite with a sign-in app, its sign-in canister, and each canister's config state:

```bash
icp canister call <engine-operator-id> getSuiteConfigs '()' -n ic
```

| Status | Meaning |
|--------|---------|
| `applied` | The canister took the latest config. |
| `pending` | The operator has not sent it yet. |
| `busy` | A deploy was writing to the canister. The operator tries again at its next sweep. |
| `unsupported` | The canister has no `on_config_update`: an asset canister older than v1.1.0-beta.2, or a backend without the method. An asset canister in this state writes no sign-in or domain files, so shared sign-in and its domains do not work. |
| `failed` | The canister refused, with its reason in `message`. |

## Backends can take the config too

The operator sends the config to every canister of an app, not only to asset canisters. A backend that needs to know where its sibling apps are served, for example to put a link in an email, can implement the same method. A canister without it shows `unsupported` and is left alone.

```candid
type CanisterConfig = record {
  canister_id : principal;
  domains : vec text;
  derivation_origin_canister : opt bool;
  display_name : opt text;
  icon : opt text;
};
service : {
  on_config_update : (vec record { text; CanisterConfig }) -> (variant { Ok; Err : text });
}
```

Each call carries every canister's entry, keyed `<app key>/<canister name>`, lowercased (`crm/frontend`). Keep the latest config whole, accept it only from the engine-operator, and read only the fields you need: Candid drops the rest.

```motoko
import Principal "mo:core/Principal";

// `operator` is the engine-operator's id, given at install.
persistent actor class Backend(operator : Principal) {
  type CanisterConfig = { canister_id : Principal; domains : [Text] };

  var apps : [(Text, CanisterConfig)] = [];

  public shared ({ caller }) func on_config_update(config : [(Text, CanisterConfig)]) : async {
    #Ok;
    #Err : Text;
  } {
    if (caller != operator) return #Err("only the engine-operator sends the config");
    apps := config;
    #Ok;
  };

  // Where another app is served now: its first custom domain, or its canister address.
  func urlOf(name : Text) : ?Text {
    for ((n, c) in apps.vals()) {
      if (n == name) {
        return ?(if (c.domains.size() > 0) "https://" # c.domains[0] else "https://" # Principal.toText(c.canister_id) # ".icp.net");
      };
    };
    null;
  };

  // For example, the link an invitation email carries.
  public query func inviteLink(team : Text) : async ?Text {
    switch (urlOf("crm/frontend")) {
      case (?url) ?(url # "/join/" # team);
      case null null;
    };
  };
};
```

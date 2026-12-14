# The App Manifest: Declare a Bundle's Apps and Suite

`icp_appmanifest.yaml` sits next to the project's top-level `icp.yaml`. `icp project bundle` copies it into the `.icp` file as it is. It tells a cloud engine which apps the bundle's canisters make, whether they form a suite, and which app people sign in through. With it, nobody calls `setApp` and `setSuite` by hand after an install.

## The file

```yaml
version: 1

# What the bundle is called when it is uploaded.
name: My Suite
description: Three apps that share one sign-in.

suite:
  # A suggestion: the person installing may change it.
  key: my-suite
  name: My Suite
  # The key of one of `apps`. Every app derives its principals for that app's
  # main canister. Do not change it once people have signed in.
  signIn: launcher

apps:
  # key: the app's identity on the engine. Do not change it after the first install.
  - key: launcher
    name: Launcher
    description: Start page of the suite
    # A name from `canisters`: the canister the app opens at.
    main: launcher
    # Left: the canister's name in the project. Right: its label in the console.
    canisters:
      launcher: Frontend
      launcher-backend: Backend

  - key: my-app
    name: My App
    # A path the main canister serves.
    icon: /icon.svg
    main: apps/my-app:frontend
    canisters:
      apps/my-app:frontend: Frontend
```

## What each part decides

- **`apps[].main`** is the canister the app opens at: the console's **Open** button, the icon's address and the default target of a new domain. In an app with a frontend and a backend it names the frontend.
- **`suite.signIn`** names one app. That app's `main` is the one address every app of the suite derives Internet Identity principals for, and the canister that lists every other address as an allowed origin. Three apps have three `main`s, so the suite has to say which one is shared.
- **Without `suite`**, each app stands alone: its own `main` is what its own canisters sign in through, and nothing is shared between apps.
- **`suite.key`** and `suite.name` are suggestions. The console lets the person installing change the name, and picks another key when one is taken, so the same bundle can be installed twice on one engine.

## How canisters are named

Use the names the bundle gives its canisters:

- a canister of the top-level project keeps its bare name: `launcher`;
- a canister of a project listed under `dependencies:` is `<path of that project>:<canister name>`: `apps/my-app:frontend`.

So one manifest at the top describes a single project and a workspace of one project per app alike. A YAML key may hold the `:` and `/` unquoted.

## Rules the console checks before it deploys

The install is refused, with nothing deployed, when:

- `suite` is given without `apps`, or `apps` without `suite` (a bundle that is one app uses the top-level `main_canister` instead, see below);
- an app has no canisters, or two apps have the same key;
- an app's key is empty, longer than 200 characters, or has spaces or line breaks around it;
- a canister named in an app is not in the bundle, or is in two apps;
- a canister of the bundle is in no app;
- an app's `main` is not one of its `canisters`;
- `suite.signIn` names no app.

## A bundle that is one app

Leave out `suite` and `apps` and name the entry point at the top:

```yaml
name: My App
description: One app, a frontend and a backend.
main_canister: frontend
```

The console records the whole bundle as one app that opens at, and signs in through, `main_canister`.

## What the engine does with it

Installed through the console (**Your apps and services** → **Upload an app**), the console creates the canisters, then records each app and the suite with its sign-in app on the engine-operator. From then on the operator sends `on_config_update` to every canister of every app of the suite after each change (see `engine-config.md`).

In a workspace, an app's own project does not know the sign-in app's canister, so its deploy cannot write "sign in through the launcher". Let it write its own address. The engine replaces that from `suite.signIn` as soon as the manifest is recorded.

## From a terminal: `applyManifest`

`icp deploy` reads `icp.yaml` only, so after a deploy from a terminal the engine has no record of the apps. One call on the engine-operator records the whole manifest. It takes the manifest's content as Candid, with the id each canister got:

```bash
icp canister call <engine-operator-id> applyManifest '(record {
  suite = opt record { key = opt "my-suite"; name = opt "My Suite"; sign_in = opt "launcher" };
  apps = opt vec {
    record { key = opt "launcher"; name = opt "Launcher"; main = opt "launcher";
      canisters = opt vec {
        record { name = opt "launcher"; label = opt "Frontend"; canister_id = opt principal "<launcher id>" };
        record { name = opt "launcher-backend"; label = opt "Backend"; canister_id = opt principal "<backend id>" } } };
    record { key = opt "my-app"; name = opt "My App"; icon_path = opt "/icon.svg"; main = opt "apps/my-app:frontend";
      canisters = opt vec {
        record { name = opt "apps/my-app:frontend"; label = opt "Frontend"; canister_id = opt principal "<frontend id>" } } };
  };
})' -n ic
```

- `name` is the canister's name in the project, used to resolve `main`. `label` is what the console shows. `canister_id` is required.
- It is all or nothing: if any app or the suite is refused, no record changes. The answer says which rule was broken.
- It needs the same right as `setApp` on every app and `setSuite` on the suite.
- Sending the same manifest again changes nothing, so it is safe to run after every deploy.
- It does not change or remove the sign-in app of a suite that has one. That takes `setSuite` with `force_sign_in`, and gives every person a new principal.
- One call takes at most 100 canisters.
- An engine-operator from before this method answers that it has no such method. Use `setApp` once per app and then `setSuite` there.

Check the result with `getSuiteConfigs` on the engine-operator: every canister of the suite should read `applied`.

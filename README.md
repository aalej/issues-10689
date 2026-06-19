# Repro for issue 10689

## Versions

firebase-tools:

## Steps to reproduce

1. Run `firebase dataconnect:sdk:generate`
   - Errors out with

```
$ firebase --version
15.22.0
$ firebase dataconnect:sdk:generate
i  dataconnect: downloading dataconnect-emulator-3.4.12...
Progress: ================================================================================================================================================================> (100% of 30MB)
i  dataconnect: Removing outdated emulator files: dataconnect-emulator-3.4.11
E0620 00:55:02.313935   64521 generate_cmd.go:51] Failed to generate SDKs:
[connector "default"]: invalid Data Connect Connector example/mutations.gql:10:3: Cannot query field "_execute" on type "Mutation".

Error: An unexpected error has occurred.
```

1. Run `firebase deploy --only dataconnect --project PROJECT_ID`
   - Errors out with the same issue

```
$ firebase --version
15.22.0
$ firebase deploy --only dataconnect --project PROJECT_ID

=== Deploying to 'PROJECT_ID'...

i  deploying dataconnect
i  dataconnect: ensuring required API firebasedataconnect.googleapis.com is enabled...
i  dataconnect: ensuring required API sqladmin.googleapis.com is enabled...

Error: There are errors in your schema and connector files:
example/mutations.gql:10: Cannot query field "_execute" on type "Mutation".
```

An error is also thrown when running the mutation against the emulator(15.22.0)
<img src="./images/firebase-tools_15.22.0-err.png">

## Notes

Not reproducible on firebase-tools v15.21.0

```
$ firebase --version
15.21.0
$ firebase dataconnect:sdk:generate
I0620 00:51:12.756583   63856 codegen.go:101] [connector "default" javascriptSdk] Generating sources into "/Users/PATH/issues/10689/admin-app/src/dataconnect-generated"
I0620 00:51:12.764489   63856 collector.go:107] connector "default" javascriptSdk wrote into "/Users/PATH/issues/10689/admin-app/src/dataconnect-generated"
Generated sources: esm/package.json [17B] index.cjs.js [2765B] package.json [615B] README.md [20447B] .guides/usage.md [984B] index.d.ts [3542B] esm/index.esm.js [2449B] .guides/setup.md [584B] .guides/config.json [236B]
I0620 00:51:12.765849   63856 installsdk.go:55] Package @dataconnect/generated is already installed. Skipping installation
✔  dataconnect: Successfully Generated SDKs for services: test-dc-2
```

An error is also thrown when running the mutation against the emulator(15.22.0)
<img src="./images/firebase-tools_15.21.0-err.png">
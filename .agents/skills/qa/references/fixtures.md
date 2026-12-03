# Forbidden installs and missing fixtures

- If you may not install or reload anything at runtime, respect that limit. Use an isolated instance you are allowed to use, if one exists.
- Within what you are allowed to do, build any missing external fixture methods before you call it a blocker. Keep the app's real lifecycle paths, and label any effects you fake.
- Passing tests or builds don't replace testing in the running app.
- Some fixtures stand in for a native provider. Have them run the provider's public completion commands with the per-thread shell context that the real provider protocol supplies, not the provider service's environment. Then wait for the app's next reconciliation before you check downstream effects.

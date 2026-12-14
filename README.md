# A JSON-only edit leaves the Android release bundle unchanged

This is the [React Native community reproducer](https://github.com/react-native-community/reproducer-react-native) with React Native 0.89.0 and Hermes. [App.tsx](ReproducerApp/App.tsx) displays a string imported from [src/message.json](ReproducerApp/src/message.json). No changes to Metro or Gradle are needed.

Use a fresh checkout with the [React Native Android build prerequisites](https://reactnative.dev/docs/set-up-your-environment) and Yarn 1. No emulator is required.

```sh
cd ReproducerApp
yarn install --frozen-lockfile
cd android
bundle=app/build/generated/assets/react/release/index.android.bundle

./gradlew :app:createBundleReleaseJsAndAssets
LC_ALL=C grep -aoE 'JSON_REVISION_[AB]' "$bundle"

printf '{ "message": "JSON_REVISION_B" }\n' > ../src/message.json
./gradlew :app:createBundleReleaseJsAndAssets
LC_ALL=C grep -aoE 'JSON_REVISION_[AB]' "$bundle"

./gradlew :app:createBundleReleaseJsAndAssets --rerun
LC_ALL=C grep -aoE 'JSON_REVISION_[AB]' "$bundle"
```

| Build | Expected marker | Observed with 0.89.0 |
| --- | --- | --- |
| Initial build | JSON_REVISION_A | JSON_REVISION_A |
| Change only the imported JSON | JSON_REVISION_B | JSON_REVISION_A (UP-TO-DATE) |
| Force the bundle task to run | JSON_REVISION_B | JSON_REVISION_B |

The last step is a control: Metro picks up the edit when Gradle runs the task. To repeat, restore `src/message.json` and run the first build with `--rerun`.

# KatalonMobileWithCucumber

[![Validate project](https://github.com/momagdinayel/KatalonMobileWithCucumber/actions/workflows/validate.yml/badge.svg)](https://github.com/momagdinayel/KatalonMobileWithCucumber/actions/workflows/validate.yml)
![Katalon Studio](https://img.shields.io/badge/Katalon%20Studio-10.x-1DB954)
![Appium](https://img.shields.io/badge/Appium-2.x%20UiAutomator2-8A4182?logo=appium&logoColor=white)
![Cucumber](https://img.shields.io/badge/Cucumber-BDD-23D96C?logo=cucumber&logoColor=white)
![Groovy](https://img.shields.io/badge/Groovy-step%20definitions-4298B8)

A mobile BDD test written in **Katalon Studio** with **Cucumber** (Gherkin) feature files and Groovy step definitions. It drives the **General Store** Android practice app through its sign-up form and shopping cart, and checks that the cart shows both selected products and that the displayed total equals the sum of their prices.

> This is a Katalon Studio project. It needs Katalon Studio, an Appium server and an Android emulator or device, so it cannot run on a hosted CI runner. See [CI](#ci).

## What it covers

| # | Step | Checks |
|---|------|--------|
| 1 | Launch the General Store app from `app/General_Store.apk` | App starts |
| 2 | Pick **Egypt** from the country list, type a name, choose **Male**, tap **Let's Shop** | Form can be completed |
| 3 | Add the first two products to the cart and open the cart | Navigation works |
| 4 | Assert the product names are displayed and `price 1 + price 2 == total` | Cart contents and total |

The scenario is in [`Include/features/AddToCard.feature`](Include/features/AddToCard.feature) and its steps in [`Include/scripts/groovy/AddToCartSteps.groovy`](Include/scripts/groovy/AddToCartSteps.groovy).

## Tech stack

- **Katalon Studio** (project created with 10.0.1), Mobile project type
- **Cucumber** BDD through Katalon's built-in BDD support (`Include/features`)
- **Groovy** step definitions with `Mobile` built-in keywords
- **Appium 2** with the UiAutomator2 driver (Katalon starts it; see `settings/internal/com.kms.katalon.core.mobile.android.properties`)
- **Object Repository**: 13 XPath test objects built on the app's resource ids (`com.androidsample.generalstore:id/...`)

## Project structure

```
.
├── app/General_Store.apk          # app under test (2.9 MB, public practice app)
├── Include/
│   ├── features/AddToCard.feature # Gherkin scenario
│   ├── scripts/groovy/            # step definitions
│   └── config/log.properties
├── Object Repository/*.rs         # mobile test objects
├── Profiles/default.glbl          # global variables profile
├── settings/                      # Katalon project settings (device id, Appium config)
├── Drivers/                       # drop extra jars here if you ever need them (empty)
├── Task.prj                       # Katalon project file
└── .github/workflows/validate.yml # lightweight consistency check
```

## Run it

You need [Katalon Studio](https://katalon.com/download) (Enterprise or Free, 10.x or later), Node.js with Appium 2 and the UiAutomator2 driver, and an Android emulator (Android Studio AVD) or a real device.

1. Install Appium and the driver (Katalon can also manage this for you):
   ```bash
   npm install -g appium
   appium driver install uiautomator2
   ```
2. Start an Android emulator, e.g. `emulator -avd <your_avd>`, and check that `adb devices` lists it.
3. Open Katalon Studio, choose **File > Open Project** and select `Task.prj` (or this folder).
4. Under **Project > Settings > Mobile > Android**, set the Appium directory if Katalon does not find it.
5. The project is configured for `deviceId: emulator-5554`. If your device has another id, change it in *Project Settings > Mobile > Android* or in the toolbar device selector.
6. Open `Include/features/AddToCard.feature` and run it (**Run > Android**), or run it from the Cucumber feature editor.

The APK path is built at run time from `RunConfiguration.getProjectDir() + '/app/General_Store.apk'`, so it works wherever the project is opened.

## Reports

Katalon writes the results to `Reports/` (HTML, JUnit XML, CSV) and the Appium log to `appium.log`. Both are git-ignored; open the report from Katalon's **Report** view.

## CI

GitHub Actions runs [`validate.yml`](.github/workflows/validate.yml) on every push and pull request. It only checks that the project files are consistent: `.prj`, `.rs` and `.glbl` are well-formed XML, every `findTestObject()` used by the steps has a matching Object Repository file, and the APK is present. It does **not** run the mobile test, because that needs Katalon Studio and an Android emulator.

## Notes

- **App under test**: `General_Store.apk` is a well-known public practice app (package `com.androidsample.generalstore`) used in many Appium tutorials. At 2.9 MB it is small, so it stays in the repo.
- **Imports**: the steps import `cucumber.api.java.en.*`, which is what Katalon 10 and earlier ship. Katalon Studio 11 upgrades to Cucumber 7, where the imports must become `io.cucumber.java.en.*` (see Katalon's 10.x to 11.x migration guide).
- **Tests not run here**: this environment has no Katalon Studio, so the scenario was not executed as part of the 2026 clean-up. Its code was not changed.
- The prices are compared with `Float.parseFloat` after stripping `$`.

## Changelog

- **2026-12**: removed the committed Appium logs, Eclipse `.settings/` and the five jars in `Drivers/` (`cucumber-*` 7.20.1, `java-client` 9.3.0 and an empty `selenium-java` stub). The steps use Katalon's built-in Cucumber (`cucumber.api`) and Appium, so the jars were unused and could clash with the bundled libraries. Added a complete `.gitignore`, a lightweight validation workflow and this README.
- **2025-01**: first version.

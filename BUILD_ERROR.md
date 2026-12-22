# Ошибка сборки

## Ошибки компилятора Kotlin

```
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:182:32 Type mismatch: inferred type is Unit but View! was expected
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:250:16 Type mismatch: inferred type is LinearLayout but Unit was expected
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:255:32 Type mismatch: inferred type is Unit but View! was expected
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:336:16 Type mismatch: inferred type is LinearLayout but Unit was expected
```

## Последние 40 строк

```
> Task :app:parseDebugLocalResources
> Task :app:processDebugMainManifest
> Task :app:processDebugManifest
> Task :app:processDebugManifestForPackage
> Task :app:javaPreCompileDebug
> Task :app:mergeDebugShaders
> Task :app:compileDebugShaders NO-SOURCE
> Task :app:generateDebugAssets UP-TO-DATE
> Task :app:mergeDebugAssets
> Task :app:compressDebugAssets
> Task :app:processDebugResources
> Task :app:desugarDebugFileDependencies
> Task :app:mergeDebugStartupProfile
> Task :app:mergeDebugJniLibFolders
> Task :app:checkDebugDuplicateClasses
> Task :app:mergeDebugNativeLibs NO-SOURCE

> Task :app:compileDebugKotlin FAILED
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:182:32 Type mismatch: inferred type is Unit but View! was expected
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:250:16 Type mismatch: inferred type is LinearLayout but Unit was expected
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:255:32 Type mismatch: inferred type is Unit but View! was expected
e: file:///home/runner/work/school-schedule/school-schedule/project/app/src/main/java/ru/school/schedule/MainActivity.kt:336:16 Type mismatch: inferred type is LinearLayout but Unit was expected

> Task :app:mergeExtDexDebug

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:compileDebugKotlin'.
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.GradleCompilerRunnerWithWorkers$GradleKotlinCompilerWorkAction
   > Compilation error. See log for more details

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights.
> Get more help at https://help.gradle.org.

BUILD FAILED in 1m 41s
24 actionable tasks: 24 executed
```

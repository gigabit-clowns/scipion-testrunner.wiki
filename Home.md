This documentation is in a provisional status.

### Test configuration json format
In order to avoid unnecessary errors for some situations, while developing the plugin’s tests, a `JSON` will often be needed to define some data regarding the tests.
It is the `JSON` file referenced by the flag `--testData`.
```json
{
     "datasets": ["model_building_tutorial", "initial_volume"],
     "skippable": {
         "gpu": [
             "tests_cuda.TestCuda1",
             "tests_cuda.TestCuda2"
         ],
         "dependencies": [
             {
                 "name": "scipion-em-xmipp",
                 "module": "xmipp3",
                 "tests": [
                     "tests_xmipp.TestDependsOnXmipp1",
                     "tests_xmipp.TestDependsOnXmipp2"
                 ]
             }
         ],
         "others": [
             {
                 "test": "tests_large.TestRAMUsage",
                 "reason": "It uses too much RAM to be used within a free GitHub worker."
             }
         ]
     },
     "test-dependencies": {
         "tests_example.TestExample": ["tests_independent.TestIndependent"]
     }
 }
```

**Note:** All tests should also follow the naming convention shown in the example.
It is just a shorter version of the full test found with `scipion3 test --grep ...` command.

For example, test `pwem.tests.tests_example.TestExample` would be written `tests_example.TestExample`, since the rest is not needed (`pwem` is the module name which we already know since it's an argument, and tests is redundant, so the tool autocompletes this info for you).

The first and most important field to take into account is `datasets`.
This field’s value is a list of the dataset names your tests need.
It is important to include them because, even if running a test already downloads its dataset, when several tests running in parallel try to download the same datasets, it causes concurrency errors.
By adding them to this field, tests will be downloaded before any test is run.

The second field, `skippable`, is the skippable test section.
This section will contain all the tests that won’t be run, or will be skipped if certain conditions are met, defined by the fields inside it.

* `gpu`: It defines a list of tests that will be skipped if the `--noGpu` flag is used.
* `dependencies`: It defines a list of dependencies, each one with their own tests. It is devided in three sub-fields:
  * `name`: Name of the plugin (or python package, but intended for plugins) this test deppends on.
  * `module`: Module name of the plugin. If instead of a plugin, it is a python package, it will likely be the same name than name field.
  * `tests`: List of tests that have this dependency.

Here, the test tool will try to import the module defined, and, if succeeds, the tests are run normally. If it fails, they are skipped.
* `others`: This section defines a list of tests that will be skipped for different reasons than covered by the other sections. It has two sub-fields:
* `test`: The test that will be skipped.
* `reason`: Reason why that test is being skipped. This is used to print a message when skipping the test that will show the reason.

The third field, which is optional, is `test-dependencies`.
This fields contains a list, which will define every test that deppends on other test of the same plugin.
This is sometimes necessary, because if one test deppends on another one and they are run in parallel, it will cause errors, so it is meant to respect an execution order between them.

For example, let’s say we have four tests, called `A`, `B`, `C`, and `D`.
In this case, for example, `A` does not deppend on other tests.
`B` deppends on `A`, `C` deppends on `B`, and `D` deppends on both `A` and `C`.
For the given example, the `test-dependencies` field would look like this:
```json
"test-dependencies": {
    "B": ["A"],
    "C": ["B"],
    "D": ["A", "C"]
}
```

This will ensure that `A` will be executed first (in parallel with all of the other regular tests), then `B`, then `C`, and finally `D`, therefore, making sure there is no concurrency between interdependent tests.
# Automated Testing Framework Usage Guide

## Overview

The Cangjie Automated Testing Framework consists of two components: the Cangjie OpenHarmony Unit Testing Framework and UiTest.

The Cangjie OpenHarmony Unit Testing Framework is implemented based on the std.unittest library native to the Cangjie language, providing fundamental capabilities for writing unit test cases, executing them, and generating test reports. Building upon std.unittest, TestRunner has been adapted for the OH platform, enabling its use within applications.

UiTest offers capabilities for locating and manipulating UI components. By calling the interfaces provided by UiTest, users can write test scripts to achieve UI automation testing. The UiTest framework also provides auxiliary testing capabilities in the form of hdc shell commands, such as capturing screenshots, obtaining control trees, recording user operations, and injecting simulated UI operations.

This guide introduces the main features, implementation principles, environment setup, and methods for writing and executing test scripts in the Cangjie Automated Testing Framework.

## Implementation Principles

The testing framework is divided into a unit testing framework and a UI testing framework.

The unit testing framework serves as the foundational base of the testing framework, providing essential capabilities for test case identification, scheduling, execution, and result aggregation.

The UI testing framework primarily offers UiTest APIs for developers to invoke in corresponding test scenarios, while its script execution still relies on the unit testing framework.

### Unit Testing Framework

- Main Functions of the Unit Testing Framework

  ![UnitTest.jpg](figures/UnitTest.jpg)

- Basic Script Flow

    - Locate the corresponding TestRunner.registerCreator based on the -s unittest parameter, instantiate TestRunner, and sequentially execute onPrepare and onRun.
    - Parse startup parameters in onRun to identify which test cases to execute, along with timeout and other information.
    - Call the Cangjie kernel unittest to initialize and execute the test suite, saving test results in XML format on the device at `/data/app/el1/100/base/${bundleName}/tests`.
    - After all specified test suites are executed, read the XML test report and print it to the terminal and hilog logs.

### UI Testing Framework

- Main Functions of the UI Testing Framework

![Uitest.png](figures/Uitest.png)

## Writing and Executing Tests with Cangjie

### Setting Up the Environment

Refer to the official website for instructions on [downloading](https://developer.harmonyos.com/cn/develop/deveco-studio#download) DevEco Studio and performing the necessary configuration steps.

### Creating and Writing Test Scripts

#### Creating Test Scripts

<!--RP1-->
In DevEco Studio, create a new application development project. The ohosTest directory is where the test scripts are located.
<!--RP1End-->

#### Writing Unit Test Scripts

This section describes the capabilities supported by the unit testing framework and how to use them.

In the unit testing framework, test scripts must include the following basic elements:

1. Import dependencies to use the required testing interfaces.
2. Write test code, including the relevant logic such as interface calls.
3. Invoke assertion interfaces to set checkpoints in the test code. Without checkpoints, it cannot be considered a complete test script.

    The following example code implements a scenario where the test page is launched, and the current displayed page on the device is checked to see if it matches the expected page.

    <!-- compile -->

    ```cangjie
    //example_test.cj
    import kit.TestKit.*
    import kit.AbilityKit.*
    import std.unittest.*
    import std.unittest.common.*
    import std.unittest.testmacro.*

    @Test
    class TestExample00 {
        @TestCase
        func testUiExample(): Unit {
            let delegator = AbilityDelegatorRegistry.getAbilityDelegator()
            let bundleName = AbilityDelegatorRegistry
                .getArguments()
                .bundleName
            AppLog.info("uitest: TestUiExample begin")
            //start tested ability
            let want = Want(bundleName: bundleName, abilityName: 'EntryAbility')
            delegator
                .startAbility(want)
                .get()
            sleep(Duration.second * 5)
            //check top display ability
            let ability = delegator.getCurrentTopAbility()
            AppLog.info("get top ability")
            @Expect(ability.context.abilityInfo.name, 'EntryAbility')
        }
    }
    ```

#### Writing UI Test Scripts

This section introduces the capabilities supported by the UI testing framework and the corresponding API usage methods.

UI testing is based on unit testing. UI test scripts extend unit test scripts by adding UiTest interfaces. For details, refer to the [API documentation](../../../API_Reference/source_zh_cn/apis/TestKit/cj-apis-ui_test.md).

The following example code builds upon the unit test script above, implementing a scenario where a click operation is performed on the launched application page, and the resulting page change is checked to see if it matches the expected change.

1. Write the index.cj page code as the example demo under test.

    <!-- compile -->

    ```cangjie
    import ohos.base.*
    import ohos.component.*
    import ohos.state_manage.*
    import ohos.arkui.state_macro_manage.*

    @Entry
    @Component
    class EntryView {
        @State
        var message: String = "Hello World"

        func build() {
            Row {
                Column {
                    Text(this.message)
                        .fontSize(50)
                        .fontWeight(FontWeight.Bold)
                    Text("Next")
                        .fontSize(50)
                        .margin(top: 20)
                        .fontWeight(FontWeight.Bold)
                    Text("after click")
                        .fontSize(50)
                        .margin(top: 20)
                        .fontWeight(FontWeight.Bold)
                }.width(100.percent)
            }.height(100.percent)
        }
    }
    ```

2. Write specific test code in the example_test.cj file under ohosTest > cangjie.

    <!-- compile -->

    ```cangjie
    import kit.TestKit.*
    import kit.AbilityKit.*
    import std.unittest.*
    import std.unittest.common.*
    import std.unittest.testmacro.*

    @Test
    class TestExample00 {
        @TestCase
        func testUiExample(): Unit {
            let delegator = AbilityDelegatorRegistry.getAbilityDelegator()
            let bundleName = AbilityDelegatorRegistry
                .getArguments()
                .bundleName
            AppLog.info("uitest: TestUiExample begin")
            //start tested ability
            let want = Want(bundleName: bundleName, abilityName: 'EntryAbility')
            delegator
                .startAbility(want)
                .get()
            sleep(Duration.second * 5)
            //check top display ability
            let ability = delegator.getCurrentTopAbility()
            AppLog.info("get top ability")
            @Expect(ability.context.abilityInfo.name, 'EntryAbility')
            // ui test code
            // init driver
            let driver = Driver.create()
            driver.delayMs(1000)
            let button = driver.findComponent(On().text('Next'))
            //click button
            button.click()
            driver.delayMs(1000)
            //check text
            driver.assertComponentExist(On().text('after click'))
            driver.pressBack()
        }
    }
    ```

### Executing Test Scripts

#### Executing in DevEco Studio

Script execution requires connecting to a hardware device. Click the button to execute the test suite, i.e., all test cases defined in the testClass method.

![Execute.png](figures/Execute.png)

**Viewing Test Results**

After test execution, you can directly view the test results in DevEco Studio, as shown in the example below.

![TestResult.png](figures/Test_Result.png)

#### Executing in CMD

Script execution requires connecting to a hardware device, installing the application test package on the test device, and executing the aa command in the cmd window to complete the test cases.

> **Note:**
>
> Using the cmd method requires configuring the hdc environment variables.

**aa test Command Execution Parameters**

| Full Parameter | Short Parameter | Meaning | Example |
| ------------- | ------ | ------- | ------------ |
| --bundleName  | -b   | Application Bundle Name.  | - b com.test.example    |
| --packageName | -p  | Application module name, applicable to FA model applications. | - p com.test.example.entry         |
| --moduleName  | -m   | Application module name, applicable to STAGE model applications.        | -m entry     |
| NA    | -s  | Specific parameters, passed as key-value pairs. | - s unittest OpenHarmonyTestRunner |

The framework currently supports multiple test execution methods, triggered by passing configuration key-value pair parameters after the -s parameter, as shown in the table below.

| Parameter Name | Meaning | Values | Example |
| ------------ | ------------------- | ------------- | -------- |
| unittest| The OpenHarmonyTestRunner object used for test execution.| OpenHarmonyTestRunner or custom runner name | - s unittest OpenHarmonyTestRunner   |
| class |Specifies the test suite or test case to execute.| {testClassName}#{testCaseName},{testClassName}  | -s class attributeTest#testAttributeIt|

Currently, only test suite execution at the TestClass level is supported, not individual TestCase execution.

**Executing the test Command in the CMD Window**

> **Note:**
>
> Parameter configuration and commands are based on the Stage model.

Example 1: Execute all test cases.

```shell
hdc shell aa test -b xxx -m xxx -s unittest OpenHarmonyTestRunner
```

Example 2: Execute specified TestClass test suite cases. Separate multiple classes with commas.

```shell
  hdc shell aa test -b xxx -m xxx -s unittest OpenHarmonyTestRunner -s class s1,s2
```

**Viewing Test Results**

- After cmd execution is complete, the following log information will be printed.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<testsuite name="default.TestExample00" tests="1" failures="0" errors="0" skipped="0" time="7.990736" timestamp="2025-05-22T10:42:47.544499427+08:00">
        <testcase name="testUiExample" classname="default.TestExample00" assertions="1" time="7.989778"/>
</testsuite>
```

| Log Field | Meaning |
| -----------| --------------|
| testsuite.name | Name of the current test suite.|
| testsuite.tests    | Total number of test cases in the current suite. |
| testsuite.failures | Number of failed test cases. |
| testsuite.errors | Number of test cases with errors. |
| testsuite.skipped | Number of skipped test cases. |
| testsuite.time | Test suite execution duration (seconds). |
| testsuite.timestamp | Test suite execution start timestamp. |
| testcase.name | Test case name. |
| testcase.classname | Name of the test suite to which the case belongs. |
| testcase.assertions | Number of actual assertions in the test case. |
| testcase.time | Test case execution duration (seconds). |

> **Note:**
>
> In breakOnError mode, when a test case encounters an error, check the Ignore and interruption descriptions.

## Common Issues

### Common Issues in UI Test Cases

**1. Error log shows "Get windows failed/GetRootByWindow failed"**

**Issue Description**

UI test case execution fails, and the hilog shows "Get windows failed/GetRootByWindow failed."

**Possible Cause**

The ArkUI switch is not enabled, causing the control tree information of the tested interface to not be generated.

**Solution**

Execute the following command and restart the device before running the test case again.

```shell
hdc shell param set persist.ace.testmode.enabled 1
```

**2. Error log shows "uitest-api dose not allow calling concurrently"**

**Issue Description**

UI test case execution fails, and the hilog shows "uitest-api dose not allow calling concurrently."

**Possible Causes**

1. The test case involves multi-threaded concurrent calls to UITest interfaces, which is not supported.
2. Multiple processes in the test environment are concurrently executing UITest cases, leading to multiple UITest processes being started. The framework does not support multi-process calls.

**Solution**

1. Review the test case implementation to avoid multi-threaded concurrent calls to UITest interfaces.
2. Check the test environment to avoid multi-process concurrent execution of UITest-related cases.

**3. Error log shows "does not exist on current UI! Check if the UI has changed after you got the widget object"**

**Issue Description**

UI test case execution fails, and the hilog shows "does not exist on current UI! Check if the UI has changed after you got the widget object."

**Possible Cause**

After the target control is located in the test case code, the device interface changes, causing the located control to be lost and preventing further simulated operations.

**Solution**

Re-execute the UI test case.

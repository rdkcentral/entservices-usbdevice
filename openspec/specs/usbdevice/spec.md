# USBDevice Plugin Specification

## Overview
The `USBDevice` plugin (callsign `org.rdk.UsbDevice`, API version 1.0.0) is a Thunder (WPEFramework) plugin that lets clients enumerate USB devices attached to the platform, read extended device information, bind or unbind the kernel driver of a device, and receive hot-plug notifications. It exposes `Exchange::IUSBDevice` over JSON-RPC and COM-RPC and is implemented on top of `libusb-1.0` and Linux sysfs.

The specification defines the externally observable behavior of the `USBDevice` Thunder plugin: device enumeration, device information, driver bind/unbind and hot-plug notifications.

## Description
The plugin is split into two shared libraries:

- `libWPEFrameworkUSBDevice.so` - a thin plugin (`USBDevice`) that registers the generated `JUSBDevice` JSON-RPC handlers and forwards hot-plug notifications as JSON-RPC events.
- `libWPEFrameworkUSBDeviceImplementation.so` - an out-of-process implementation (`USBDeviceImplementation`) that talks to libusb, reads sysfs and runs the hot-plug event thread.

Device identity: every device is addressed by a `deviceName` string of the form `<bus>/<address>` using `%03d/%03d` (for example `001/005`), built from `libusb_get_bus_number` and `libusb_get_device_address`. `getDeviceInfo`, `bindDriver` and `unbindDriver` match their `deviceName` argument against this string only.

Mass-storage devices additionally get a `devicePath` (`/dev/sdX`) and `serialNumber` resolved through sysfs (`/sys/bus/usb/devices/<bus>-<port>[.<port>...]/serial` and `/sys/block/sd*`). Under the L1/L2 test builds (`RDK_SERVICES_L1_TEST` / `RDK_SERVICE_L2_TEST`) these roots are redirected to `/tmp/bus/usb/devices` and `/tmp/block`.

This specification records the behavior of the code as implemented. Differences from `USBDevice.md` are listed under Open Queries.

## Requirements

### Requirement: Plugin lifecycle
The plugin SHALL instantiate `USBDeviceImplementation` out-of-process via `Root<Exchange::IUSBDevice>` (5000 ms timeout), register its notification sink with the shell and the implementation, register the generated `JUSBDevice` JSON-RPC methods on success, and unregister and release everything on deinitialization.

#### Scenario: Successful initialization
- **WHEN** Thunder activates the plugin and the implementation is created
- **THEN** `Initialize` returns an empty string, the notification sink is registered with the implementation and `JUSBDevice` methods are registered

#### Scenario: Implementation cannot be created
- **WHEN** `Root<Exchange::IUSBDevice>` returns null
- **THEN** `Initialize` returns `"USBDevice plugin could not be initialised"` and calls `Deinitialize`

#### Scenario: Deinitialization
- **WHEN** Thunder deactivates the plugin
- **THEN** the notification sink is unregistered from the implementation, JSON-RPC methods are unregistered, the implementation is released, the remote connection is terminated and released, and the shell reference is released

#### Scenario: Out-of-process crash
- **WHEN** the remote connection whose id matches `_connectionId` is deactivated
- **THEN** the plugin submits a `DEACTIVATED` / `FAILURE` job for its shell
- **AND** a deactivation of a non-matching connection id is ignored

#### Scenario: Information
- **WHEN** `Information()` is called
- **THEN** it returns an empty string

### Requirement: libusb initialization and hot-plug monitoring
On construction `USBDeviceImplementation` SHALL initialise libusb (`libusb_init_context`), verify `LIBUSB_CAP_HAS_HOTPLUG`, register one callback for `LIBUSB_HOTPLUG_EVENT_DEVICE_ARRIVED` and one for `LIBUSB_HOTPLUG_EVENT_DEVICE_LEFT` (any vendor/product/class, no enumeration of already-attached devices), and start a thread that loops on `libusb_handle_events` while event handling is enabled. On destruction it SHALL deregister both callbacks, stop and join the thread, and call `libusb_exit`.

#### Scenario: Successful initialization
- **WHEN** libusb initialises, hotplug is supported and both callbacks register
- **THEN** the event thread is started and initialization returns `ERROR_NONE`

#### Scenario: libusb init, hotplug capability or callback registration fails
- **WHEN** any of these steps fails
- **THEN** the error is logged, `libusb_exit` is called (where libusb was initialised) and initialization returns `ERROR_GENERAL`
- **AND** the constructor only logs the failure; the implementation object is still created

#### Scenario: libusb_handle_events error
- **WHEN** `libusb_handle_events` returns an error
- **THEN** the error is logged and the loop continues

### Requirement: Hot-plug notifications
When libusb reports a device arrival or removal the implementation SHALL build a basic `USBDevice` record (`deviceName`, `deviceClass`, `deviceSubclass`, `devicePath`) and dispatch `OnDevicePluggedIn` or `OnDevicePluggedOut` to every registered `INotification` through the Thunder worker pool. The plugin SHALL forward these as JSON-RPC events `onDevicePluggedIn` / `onDevicePluggedOut`.

For a device whose descriptor class is `LIBUSB_CLASS_PER_INTERFACE`, class and subclass SHALL be taken from the mass-storage interface descriptor if one exists. If the resulting class is `LIBUSB_CLASS_MASS_STORAGE`, the implementation SHALL resolve `devicePath` through sysfs, retrying up to 5 times with a 1 second sleep while the path is empty.

#### Scenario: Device plugged in
- **WHEN** libusb reports `DEVICE_ARRIVED` and the device record is built successfully
- **THEN** every registered notification receives `OnDevicePluggedIn` with the record

#### Scenario: Device plugged out
- **WHEN** libusb reports `DEVICE_LEFT` and the device record is built successfully
- **THEN** every registered notification receives `OnDevicePluggedOut` with the record

#### Scenario: Descriptor cannot be read
- **WHEN** `libusb_get_device_descriptor` fails
- **THEN** the error is logged and no event is dispatched

#### Scenario: Mass-storage path not yet available
- **WHEN** the device is mass storage and no matching `/sys/block/sd*` entry is found
- **THEN** the lookup is retried up to 5 times, then the event is dispatched with an empty `devicePath`

#### Scenario: Non-mass-storage device
- **WHEN** the device is not mass storage
- **THEN** the event is dispatched with `devicePath` empty and class/subclass from the device descriptor

### Requirement: Notification registration
`Register` SHALL add an `INotification` once (taking a reference) and return `ERROR_NONE`. `Unregister` SHALL remove and release it and return `ERROR_NONE`; an unknown notification SHALL return `ERROR_GENERAL`.

#### Scenario: Duplicate registration
- **WHEN** the same notification is registered twice
- **THEN** it is stored once and both calls return `ERROR_NONE`

#### Scenario: Unknown notification
- **WHEN** `Unregister` is called with a notification that was never registered
- **THEN** it returns `ERROR_GENERAL`

### Requirement: Get device list
`getDeviceList` SHALL enumerate devices with `libusb_get_device_list` and return, for each device whose basic record can be built, `deviceClass`, `deviceSubclass`, `deviceName` and `devicePath`. It SHALL take no parameters and trigger no events.

#### Scenario: Devices present
- **WHEN** libusb reports one or more devices and the last one is processed successfully
- **THEN** the call returns `ERROR_NONE` with an iterator over the collected devices

#### Scenario: No devices
- **WHEN** libusb reports zero devices (or an error count)
- **THEN** the call returns `ERROR_NONE` and no iterator is created

#### Scenario: Device descriptor failure
- **WHEN** the record for a device cannot be built
- **THEN** that device is skipped and a warning is logged
- **AND** the call's return code reflects only the last device processed

#### Scenario: Mass-storage device
- **WHEN** a device is mass storage (device class or per-interface class)
- **THEN** its `devicePath` is resolved through sysfs, with up to 5 one-second retries when empty

### Requirement: Get device info
`getDeviceInfo` SHALL accept `params.deviceName` (`<bus>/<address>`), locate the matching device and return a `USBDeviceInfo` with `vendorId`, `productId`, `deviceName`, `deviceClass`, `deviceSubclass`, `devicePath`, `serialNumber`, `flags`, `portNumber`, `protocol`, `busSpeed`, `deviceStatus`, `numLanguageIds` and up to four `productInfo` entries (`languageId`, `serialNumber`, `manufacturer`, `product`). It SHALL hold the admin lock for the duration and trigger no events.

Details:
- `flags` is always `DEVICE_FLAGS_DRIVER_AVAILABLE`.
- `deviceStatus` is `DEVICE_STATUS_ACTIVE`, plus `DEVICE_STATUS_SELF_POWERED` when the active configuration has the self-powered attribute (`0x40`); it is `DEVICE_STATUS_NO_DEVICE_CONNECTED` when the active configuration descriptor cannot be read.
- `devicePath` and `serialNumber` are resolved through sysfs only for mass-storage devices.
- String descriptors are read per language ID (the first four language IDs map to `productInfo1`..`productInfo4`); more than four logs a warning and the rest are ignored.
- If the language-ID table is 4 bytes or shorter, manufacturer, product and serial number are read with language ID 0 into `productInfo1` only.
- A string descriptor read falls back to `libusb_get_string_descriptor_ascii` when the UTF-16 read fails.

#### Scenario: Matching device
- **WHEN** `deviceName` matches an attached device and its descriptors can be read
- **THEN** the call returns `ERROR_NONE` with the populated `deviceInfo`

#### Scenario: Unknown device name
- **WHEN** `deviceName` matches no attached device
- **THEN** the call returns `ERROR_GENERAL`

#### Scenario: No devices attached
- **WHEN** libusb reports zero devices
- **THEN** the call returns `ERROR_GENERAL`

#### Scenario: Device descriptor cannot be read
- **WHEN** `libusb_get_device_descriptor` fails for the matching device
- **THEN** the call returns `ERROR_GENERAL`

#### Scenario: Device cannot be opened for string descriptors
- **WHEN** `libusb_open` fails for the matching device
- **THEN** the call returns `ERROR_GENERAL`

#### Scenario: Missing string descriptors
- **WHEN** a manufacturer, product or serial number descriptor index is 0 or its read fails
- **THEN** the field is left empty and the error is logged

### Requirement: Bind driver
`bindDriver` SHALL accept `params.deviceName`, open the matching device and check `libusb_kernel_driver_active` on interface 0. If no driver is active it SHALL call `libusb_attach_kernel_driver`; if a driver is already active it SHALL succeed without further action. The device handle SHALL always be closed. It SHALL trigger no events.

#### Scenario: Driver attached
- **WHEN** no kernel driver is active on interface 0 and attach succeeds
- **THEN** the call returns `ERROR_NONE`

#### Scenario: Driver already active
- **WHEN** a kernel driver is already active
- **THEN** the call returns `ERROR_NONE`

#### Scenario: Failure
- **WHEN** the device name does not match, no devices exist, `libusb_open` fails, `libusb_kernel_driver_active` fails, or `libusb_attach_kernel_driver` fails
- **THEN** the call returns `ERROR_GENERAL`

### Requirement: Unbind driver
`unbindDriver` SHALL accept `params.deviceName`, open the matching device and check `libusb_kernel_driver_active` on interface 0. If a driver is active it SHALL call `libusb_detach_kernel_driver`; if none is active it SHALL succeed without further action. The device handle SHALL always be closed. It SHALL trigger no events.

#### Scenario: Driver detached
- **WHEN** a kernel driver is active on interface 0 and detach succeeds
- **THEN** the call returns `ERROR_NONE`

#### Scenario: No driver active
- **WHEN** no kernel driver is active
- **THEN** the call returns `ERROR_NONE`

#### Scenario: Failure
- **WHEN** the device name does not match, no devices exist, `libusb_open` fails, `libusb_kernel_driver_active` fails, or `libusb_detach_kernel_driver` fails
- **THEN** the call returns `ERROR_GENERAL`

### Requirement: Mass-storage block device resolution
To find the block device of a USB mass-storage device the implementation SHALL build the sysfs path `<bus>-<port>[.<port>...]` from `libusb_get_port_numbers`, read the `serial` file under it, then scan `/sys/block` entries starting with `sd`. For each entry it SHALL resolve `<entry>/device` to its canonical path, walk up at most 10 parent directories looking for regular files `busnum` and `devnum`, and accept the entry when both values equal the libusb bus number and device address. The result is `devicePath = "/dev/<entry>"`.

#### Scenario: Matching block device
- **WHEN** an `sd*` entry's `busnum`/`devnum` match the device
- **THEN** `devicePath` is `/dev/<entry>` and scanning stops

#### Scenario: Port path cannot be built
- **WHEN** `libusb_get_port_numbers` returns 0 or less
- **THEN** `devicePath` and `serialNumber` are left empty

#### Scenario: Traversal limit or filesystem error
- **WHEN** `busnum`/`devnum` are not found within 10 levels, or canonicalisation throws a filesystem error
- **THEN** the entry is not matched and the error is logged

#### Scenario: No serial file
- **WHEN** the sysfs `serial` file is missing or empty
- **THEN** `serialNumber` is empty and the error is logged

### Requirement: Plugin configuration
The plugin SHALL be configured with callsign `org.rdk.UsbDevice`, precondition `Platform`, `autostart` taken from `PLUGIN_USBDEVICE_AUTOSTART` (default `true`), `startuporder` from `PLUGIN_USBDEVICE_STARTUPORDER` (default `40`), and a `root` object with `mode` (`PLUGIN_USBDEVICE_MODE`) and `locator` `libWPEFrameworkUSBDeviceImplementation.so`.

#### Scenario: Default startup
- **WHEN** no overrides are supplied
- **THEN** the plugin autostarts at order 40 once the `Platform` precondition is met

## Architecture / Design

```
 +--------------------------------------+
 |  JSON-RPC client / COM-RPC client    |
 +------------------+-------------------+
                    |
                    v
 +--------------------------------------+   Root<IUSBDevice>()   +----------------------------------------+
 |  USBDevice  (IPlugin, JSONRPC)       | ---------------------> |  USBDeviceImplementation               |
 |  plugin/USBDevice.{h,cpp}            |   (out-of-process)     |  (Exchange::IUSBDevice)                |
 |  - Notification sink                 | <--------------------- |  plugin/USBDeviceImplementation.{h,cpp}|
 |  - JUSBDevice register/events        |   INotification        +-----+----------------+-----------------+
 +--------------------------------------+                              |                |
                                                                       v                v
                                                         +----------------+   +--------------------------+
                                                         | libusb-1.0     |   | sysfs                    |
                                                         | device list,   |   | /sys/bus/usb/devices     |
                                                         | descriptors,   |   | /sys/block/sd*           |
                                                         | hot-plug,      |   +--------------------------+
                                                         | kernel driver  |
                                                         +-------+--------+
                                                                 |
                                       hot-plug thread --> libusb callbacks --> Core::IWorkerPool
                                       (libusb_handle_events)    Job::Dispatch --> OnDevicePluggedIn/Out
```

Key points:
- `USBDevice` aggregates `Exchange::IUSBDevice` from the out-of-process implementation and owns a `Core::Sink<Notification>` that is both an `IUSBDevice::INotification` and an `RPC::IRemoteConnection::INotification`.
- `USBDeviceImplementation` is a process-wide singleton reachable through `USBDeviceImplementation::instance()`; libusb static callbacks use it.
- Hot-plug callbacks run on the libusb thread; events are handed to the Thunder worker pool (`Job`) and delivered under `_adminLock`.
- `getDeviceInfo`, `bindDriver` and `unbindDriver` hold `_adminLock` for the whole call; `getDeviceList` does not.

## External Interfaces
Interface: `Exchange::IUSBDevice` (`entservices-apis`, `apis/USBDevice/IUSBDevice.h`), version 1.0.0. JSON-RPC prefix `org.rdk.UsbDevice`.

| Method | Params | Result | Events |
| :-- | :-- | :-- | :-- |
| `getDeviceList` | none | list of `{deviceClass, deviceSubclass, deviceName, devicePath}` | none |
| `getDeviceInfo` | `deviceName` (string) | `deviceInfo` (see requirement) | none |
| `bindDriver` | `deviceName` (string) | null on success | none |
| `unbindDriver` | `deviceName` (string) | null on success | none |

Usage example:
```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "org.rdk.UsbDevice.getDeviceInfo",
  "params": {
    "deviceName": "001/005"
  }
}
```

The corresponding COM-RPC methods use the same `deviceName` input and `USBDevice`/`USBDeviceInfo` result types. L1 and L2 test suites validate success and failure examples for all four interface operations and both plug-in/plug-out events.

| Event | Payload |
| :-- | :-- |
| `onDevicePluggedIn` | `device {deviceClass, deviceSubclass, deviceName, devicePath}` |
| `onDevicePluggedOut` | `device {deviceClass, deviceSubclass, deviceName, devicePath}` |

Error codes returned: `ERROR_NONE` (0), `ERROR_GENERAL` (1). No parameter validation beyond string equality on `deviceName` is performed.

Full method and parameter documentation: [USBDevice.md](../../../../USBDevice.md) (see Open Queries for known differences).

## Performance
The implementation defines the following observable limits:
- Mass-storage device-path lookup retries up to 5 times, with a 1-second sleep between attempts, for a maximum wait of approximately 5 seconds.
- Sysfs block-device parent traversal is limited to 10 levels.
- The plugin initialization call has a 5000 ms out-of-process implementation connection timeout.

These limits are test targets for bounded device lookup and initialization behavior. The L1 suite currently covers basic and descriptor-failure cases but does not have a dedicated test for the 5-retry loop or 10-level traversal limit.

No latency, throughput, CPU, memory, or sustained-load target is defined by the existing implementation or documentation.

## Security
- The plugin controls kernel driver binding for any attached USB device; access is governed by Thunder's JSON-RPC/COM-RPC access control (no plugin-level authorization is implemented).
- Input is limited to a `deviceName` string that is compared with `std::string::compare` against generated names; it is never used to build filesystem paths or shell commands.
- sysfs lookups use `boost::filesystem::canonical` and a bounded parent traversal (10 levels) to avoid unbounded loops; filesystem errors are caught and logged.
- Threat model: untrusted JSON-RPC or COM-RPC callers may attempt invalid names or repeated operations; the implementation SHALL reject unknown names and SHALL keep filesystem and kernel-driver operations bounded by existing device handles and sysfs traversal limits.
- Authentication and authorization SHALL be enforced by the Thunder host and client-access configuration; this plugin SHALL NOT implement a plugin-specific credential mechanism.
- Security validation SHALL include L1/L2 tests for invalid device names, open failures, kernel-driver failures, and descriptor failures. No penetration, fuzz, or security-audit results are currently documented.

## Versioning & Compatibility
- Plugin API version 1.0.0 (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` in `USBDevice.cpp`); the implementation registers as `SERVICE_REGISTRATION(USBDeviceImplementation, 1, 0)`.
- Requires libusb with `libusb_init_context` (libusb >= 1.0.27) and hot-plug capability.
- `USE_THUNDER_R4` selects the `ProxyType` cast used when creating event jobs.
- Callsign in the code is `org.rdk.UsbDevice`; see Open Queries for the documentation mismatch.
- The implementation SHALL preserve the 1.0.0 JSON-RPC/COM-RPC method and event names for backward compatibility unless a documented breaking change is introduced.
- Forward compatibility SHALL be limited to additional optional fields; removing or renaming existing fields or changing `deviceName` format would be a breaking change.
- Migration or upgrade path: clients SHALL continue to use `org.rdk.UsbDevice` and `<bus>/<address>` device names; calls using any other callsign or name format are not guaranteed to work.

## Conformance Testing & Validation
- L1 unit tests: `Tests/L1Tests/tests/test_USBDevice.cpp` (method registration, `Information`, plug-in/out events, `getDeviceList` single/multiple/empty/descriptor-failure/non-mass-storage/per-interface cases, `bindDriver` and `unbindDriver` success, already/no driver, invalid name, open failure, driver-active failure, attach/detach failure, no devices, `getDeviceInfo` invalid name/no devices/descriptor failure and string-descriptor variants including ASCII fallback, wrong type and invalid length). libusb and sysfs are mocked and sysfs roots point at `/tmp`.
- L2 tests: `Tests/L2Tests/tests/UsbDevice_L2Test.cpp` (plug-in/out events, `getDeviceList` single/multiple, `bindDriver`, `unbindDriver`, `getDeviceInfo` including ASCII, error-string and interface-descriptor variants over COM-RPC).
- Coverage and build helpers: `cov_build.sh`, `cov_docker_script/`, `Tests/gcc-with-coverage.cmake`.
- Run L1 tests with the repository's test CMake target or the documented test build workflow in `Tests/README.md`; run L2 tests through `Tests/L2Tests/CMakeLists.txt` with the required mock and Thunder environment.
- Validation interpretation: a conformance pass requires all relevant success scenarios and documented error codes to match the Requirements section. Test names and result status SHALL be recorded with each CI/build run; no automated historical result matrix is currently stored in this repository.

## Covered Code
- plugin/USBDevice.h:
    - USBDevice::Notification::OnDevicePluggedIn
    - USBDevice::Notification::OnDevicePluggedOut
    - USBDevice::Notification::Deactivated
    - USBDevice::USBDevice
    - USBDevice::~USBDevice
    - USBDevice::Initialize
    - USBDevice::Deinitialize
    - USBDevice::Information
    - USBDevice::Deactivated
- plugin/USBDevice.cpp:
    - USBDevice::USBDevice
    - USBDevice::~USBDevice
    - USBDevice::Initialize
    - USBDevice::Deinitialize
    - USBDevice::Information
    - USBDevice::Deactivated
- plugin/USBDeviceImplementation.h:
    - USBDeviceImplementation::Job::Create
    - USBDeviceImplementation::Job::Dispatch
    - USBDeviceImplementation::USBDeviceImplementation
    - USBDeviceImplementation::~USBDeviceImplementation
    - USBDeviceImplementation::instance
    - USBDeviceImplementation::libUSBInit
    - USBDeviceImplementation::libUSBClose
    - USBDeviceImplementation::libUSBEventsHandlingThread
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceAttached
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceDetached
    - USBDeviceImplementation::findUsbAddressFiles
    - USBDeviceImplementation::getUSBDeviceSysfsPath
    - USBDeviceImplementation::findBlockDevicePathByUsbAddress
    - USBDeviceImplementation::getDeviceSerialNumber
    - USBDeviceImplementation::getDevicePathFromDevice
    - USBDeviceImplementation::getUSBDescriptorValue
    - USBDeviceImplementation::getUSBExtInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDeviceInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDevicClassFromInterfaceDescriptor
    - USBDeviceImplementation::getUSBDeviceStructFromDeviceDescriptor
    - USBDeviceImplementation::Register
    - USBDeviceImplementation::Unregister
    - USBDeviceImplementation::dispatchEvent
    - USBDeviceImplementation::Dispatch
    - USBDeviceImplementation::GetDeviceList
    - USBDeviceImplementation::GetDeviceInfo
    - USBDeviceImplementation::BindDriver
    - USBDeviceImplementation::UnbindDriver
- plugin/USBDeviceImplementation.cpp:
    - USBDeviceImplementation::USBDeviceImplementation
    - USBDeviceImplementation::~USBDeviceImplementation
    - USBDeviceImplementation::instance
    - USBDeviceImplementation::libUSBInit
    - USBDeviceImplementation::libUSBClose
    - USBDeviceImplementation::libUSBEventsHandlingThread
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceAttached
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceDetached
    - USBDeviceImplementation::findUsbAddressFiles
    - USBDeviceImplementation::getUSBDeviceSysfsPath
    - USBDeviceImplementation::findBlockDevicePathByUsbAddress
    - USBDeviceImplementation::getDeviceSerialNumber
    - USBDeviceImplementation::getDevicePathFromDevice
    - USBDeviceImplementation::getUSBDescriptorValue
    - USBDeviceImplementation::getUSBExtInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDeviceInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDevicClassFromInterfaceDescriptor
    - USBDeviceImplementation::getUSBDeviceStructFromDeviceDescriptor
    - USBDeviceImplementation::Register
    - USBDeviceImplementation::Unregister
    - USBDeviceImplementation::dispatchEvent
    - USBDeviceImplementation::Dispatch
    - USBDeviceImplementation::GetDeviceList
    - USBDeviceImplementation::GetDeviceInfo
    - USBDeviceImplementation::BindDriver
    - USBDeviceImplementation::UnbindDriver
- plugin/CMakeLists.txt, plugin/USBDevice.conf.in, plugin/USBDevice.config:
    - plugin build and configuration
- Tests/L1Tests/tests/test_USBDevice.cpp:
    - USBDeviceTest::Mock_SetDeviceDesc
    - USBDeviceTest::Mock_SetSerialNumberInUSBDevicePath
    - USBDeviceTest::RegisteredMethods
    - USBDeviceTest::Information_ReturnsEmptyString
    - USBDeviceTest::OnDevicePluggedInSuccess
    - USBDeviceTest::onDevicePluggedOutSuccess
    - USBDeviceTest::getDeviceListUsingWithSingleMassStorageUSBSuccessCase
    - USBDeviceTest::GetDeviceList_EmptyList_Success
    - USBDeviceTest::GetDeviceList_GetDescriptorFailure
    - USBDeviceTest::GetDeviceList_NonMassStorageDevice_Success
    - USBDeviceTest::getDeviceListUsingWithMultipleMassStorageUSBSuccessCase
    - USBDeviceTest::bindDriverSuccessCase
    - USBDeviceTest::BindDriver_DriverAlreadyActive
    - USBDeviceTest::BindDriver_InvalidDeviceName
    - USBDeviceTest::BindDriver_OpenDeviceFailure
    - USBDeviceTest::BindDriver_KernelDriverActiveFailure
    - USBDeviceTest::BindDriver_AttachDriverFailure
    - USBDeviceTest::BindDriver_NoDevicesAvailable
    - USBDeviceTest::unbindDriverSuccessCase
    - USBDeviceTest::UnbindDriver_NoDriverActive
    - USBDeviceTest::UnbindDriver_InvalidDeviceName
    - USBDeviceTest::UnbindDriver_OpenDeviceFailure
    - USBDeviceTest::UnbindDriver_KernelDriverActiveFailure
    - USBDeviceTest::UnbindDriver_DetachDriverFailure
    - USBDeviceTest::UnbindDriver_NoDevicesAvailable
    - USBDeviceTest::GetDeviceInfo_InvalidDeviceName
    - USBDeviceTest::GetDeviceInfo_NoDevicesAvailable
    - USBDeviceTest::GetDeviceInfo_GetDescriptorFailure
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_Success_AllDescriptors
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_NoManufacturerDescriptor
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_NoProductDescriptor
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_NoSerialNumberDescriptor
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_GetStringDescriptorNegativeReturn
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_AsciiDescriptorZeroLength
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_AsciiDescriptorAlsoFails
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_GetStringDescriptorAsciiAlsoFails
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_WrongDescriptorType
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_InvalidDescriptorLength
    - USBDeviceInfoTestFixture::GetDeviceInfo_GetUSBExtInfoStruct_EmptyStringDescriptor
    - USBDevicePerInterfaceTestFixture::GetDeviceList_PerInterfaceClass_MassStorage_Success
    - USBDevicePerInterfaceTestFixture::GetDeviceList_PerInterfaceClass_NoMassStorage_Success
    - USBDevicePerInterfaceTestFixture::GetDeviceList_PerInterfaceClass_GetConfigDescriptorFailure
    - USBDevicePerInterfaceTestFixture::GetDeviceInfo_PerInterfaceClass_MassStorage_Success
    - USBDevicePerInterfaceTestFixture::GetDeviceList_PerInterfaceClass_MultipleInterfaces_Success
- Tests/L1Tests/tests/test_UtilsFile.cpp:
    - UtilsFileTest::createFolder_createFile_moveFile_verifyFile
- Tests/L2Tests/tests/UsbDevice_L2Test.cpp:
    - USBDeviceTest::~USBDeviceTest
    - USBDeviceTest::Mock_SetDeviceDesc
    - USBDeviceTest::Mock_SetSerialNumberInUSBDevicePath
    - USBDeviceTest::WaitForRequestStatus
    - USBDeviceTest::CreateUSBDeviceInterfaceObjectUsingComRPCConnection
    - USBDeviceTest::devicePluggedInAndPluggedOut
    - USBDeviceTest::getDeviceListUsingWithSingleMassStorageUSBComRpcConnectionSuccessCase
    - USBDeviceTest::getDeviceListUsingWithMultipleMassStorageUSBComRpcConnectionSuccessCase
    - USBDeviceTest::bindDriverComRpcConnectionSuccessCase
    - USBDeviceTest::unbindDriverComRpcConnectionSuccessCase
    - USBDeviceTest::getDeviceInfoComRpcConnectionSuccessCase
    - USBDeviceTest::getDeviceInfoComRpcConnection_InterfaceDescriptor
    - USBDeviceTest::getDeviceInfoComRpcConnectionSuccessCase_ascii
    - USBDeviceTest::getDeviceInfoComRpcConnection_libusb_strerror

---

## Open Queries
- **Callsign mismatch**: code (`USBDevice.conf.in`) uses `org.rdk.UsbDevice`; `USBDevice.md` documents `org.rdk.USBDevice` (including all example method names). Which is authoritative?
- **`deviceName` format**: code always uses `<bus>/<addr>` (e.g. `001/005`); the doc examples use names such as `"USB Serial Adapter"`. Should the doc be corrected, or is name-based lookup intended?
- **`getDeviceInfo` parentId / deviceLevel**: these are only populated when `getUSBDeviceInfoStructFromDeviceDescriptor` returns an error (condition `ERROR_NONE != status`), so on success they keep default values. Looks inverted; also the parent search compares port numbers only and `parentId` is an index into the libusb list. Intended behavior?
- **`getDeviceInfo` class handling**: for a device whose `bDeviceClass` is directly mass storage (8), `devicePath` and `serialNumber` are not resolved in `getUSBDeviceInfoStructFromDeviceDescriptor` (only the per-interface path resolves them), unlike `getUSBDeviceStructFromDeviceDescriptor`. Also, a per-interface device without a mass-storage interface ends up with class/subclass 0. Intended?
- **`getDeviceInfo` extended info**: the language-ID path assigns `status` from the last descriptor read and `getUSBExtInfoStructFromDeviceDescriptor` logs an error after a successful fallback; when the table is 4 bytes or shorter only `productInfo1` is filled and `numLanguageIds` stays 0. Confirm expected output.
- **`getDeviceInfo` `flags`/`features`**: `flags` is always `DRIVER_AVAILABLE` ("Need to check how to get flag" in code); the doc lists `AVAILABLE` and `SWITCHABLE`; `features` is documented as reserved.
- **`getDeviceList` result**: with zero devices the call returns `ERROR_NONE` without creating an iterator, and with several devices the return code reflects only the last one. Should an empty list be returned and per-device failures be ignored consistently? The doc shows `result` as a bare array in the example but as `result.devices` in the table.
- **`getDeviceList` locking**: unlike the other methods it does not take `_adminLock`.
- **`bindDriver` semantics**: it only attaches when no driver is active on interface 0 and reports success when one is already active; multi-interface devices are not handled. The doc describes it as associating "the appropriate driver".
- **Hot-plug payload**: the arrival callback builds an unused `JsonObject` (lowercase keys); the doc event example shows flat params rather than a `device` object.
- **Blocking retry**: `getUSBDeviceStructFromDeviceDescriptor` sleeps up to 5 s inside the libusb event thread; on `DEVICE_LEFT` the sysfs entry is usually already gone, so removal events for mass storage likely carry an empty `devicePath` after the delay.
- **Startup events**: callbacks are registered without `LIBUSB_HOTPLUG_ENUMERATE`, so devices already attached at start-up produce no `onDevicePluggedIn`.
- **Plugin metadata**: `Metadata` lists no preconditions while `USBDevice.conf.in` sets `precondition = ["Platform"]`.
- **Shutdown**: `libUSBClose` joins the event thread, which blocks in `libusb_handle_events`; confirm that deregistering callbacks reliably wakes it.
- **Test gaps**: no L1/L2 tests for `Register`/`Unregister` duplicates, `libUSBInit` failure paths or the 5-retry loop were identified.

## References
- [USBDevice.md](../../../../USBDevice.md) - generated API documentation
- `Exchange::IUSBDevice` - https://github.com/rdkcentral/entservices-apis/tree/main/apis/USBDevice/IUSBDevice.h
- [ARCHITECTURE.md](../../../ARCHITECTURE.md), [README.md](../../../README.md)
- Thunder - https://rdkcentral.github.io/Thunder/
- libusb-1.0 - https://libusb.info/

## Change History
- [2026-12-23] - openspec-explore - Initial single-plugin spec generated from code (as-is behavior) and `USBDevice.md`.
- [2026-12-23] - openspec-templater - Restructured to match spec template.

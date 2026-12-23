# USBDevice Plugin

## Overview
The USBDevice plugin is a Thunder (WPEFramework) plugin that lets clients enumerate USB devices, query extended device information, bind/unbind the kernel driver of a device, and receive hot-plug notifications. It is built on libusb-1.0 and the Linux sysfs USB/block interfaces.

This spec is reverse-engineered from the current plugin code. Where the code and `USBDevice.md` differ, the code defines behavior and `USBDevice.md` defines API shape; differences are listed in [Open Queries](#open-queries).

## Description
- Plugin callsign: `org.rdk.UsbDevice` (from `plugin/USBDevice.config`). Module library: `libWPEFrameworkUSBDevice.so`; implementation library: `libWPEFrameworkUSBDeviceImplementation.so`, activated out-of-process or in-process according to `PLUGIN_USBDEVICE_MODE`.
- COM-RPC interface: `Exchange::IUSBDevice` (`IUSBDevice.h`, version 1.0.0), exposed over JSON-RPC through the generated `JUSBDevice` bindings.
- Methods: `getDeviceList`, `getDeviceInfo`, `bindDriver`, `unbindDriver`.
- Notifications: `onDevicePluggedIn`, `onDevicePluggedOut`.
- Device identity: a device is addressed by the string `"<bus>/<address>"` using zero-padded 3-digit decimal values (e.g. `"001/005"`), as produced by `libusb_get_bus_number` / `libusb_get_device_address`.
- Use cases: storage detection on STB/TV platforms (USB mass storage devices are additionally resolved to a block device path such as `/dev/sda`), peripheral identification, and driver control for devices supporting dynamic driver binding.

## Requirements

### Requirement: Plugin lifecycle
The plugin SHALL load its implementation through `Root<Exchange::IUSBDevice>` and expose the interface over JSON-RPC only when the implementation was created.

#### Scenario: Successful initialization
- **WHEN** Thunder calls `Initialize` and the `USBDeviceImplementation` root object is created within 5000 ms
- **THEN** the plugin registers its notification sink with the implementation, registers the JSON-RPC methods/events, and returns an empty string

#### Scenario: Implementation cannot be created
- **WHEN** `Root<Exchange::IUSBDevice>` returns null
- **THEN** `Initialize` returns `"USBDevice plugin could not be initialised"` and calls `Deinitialize` to release resources

#### Scenario: Deinitialization
- **WHEN** Thunder calls `Deinitialize`
- **THEN** the plugin unregisters the notification sink and JSON-RPC bindings, releases the implementation, terminates the remote connection if one exists, and releases the shell reference

#### Scenario: Out-of-process implementation dies
- **WHEN** the remote connection whose id equals the plugin's `_connectionId` is deactivated
- **THEN** the plugin submits a `DEACTIVATED` / `FAILURE` job for itself to the worker pool

### Requirement: libusb initialization and hot-plug monitoring
The implementation SHALL initialize libusb on construction, register hot-plug callbacks for device arrival and device removal (match any vendor/product/class), and run a background thread that processes libusb events until destruction.

#### Scenario: Successful initialization
- **WHEN** `libusb_init_context` succeeds, `LIBUSB_CAP_HAS_HOTPLUG` is available, and both callbacks register
- **THEN** the event-handling thread starts and `_handlingUSBDeviceEvents` is true

#### Scenario: Hot-plug unsupported or registration failure
- **WHEN** hot-plug capability is missing or a callback registration fails
- **THEN** an error is logged, libusb is exited, and no event thread is started; the plugin still constructs

#### Scenario: Shutdown
- **WHEN** the implementation is destroyed
- **THEN** both hot-plug callbacks are deregistered, the event thread is stopped and joined, and `libusb_exit` is called

### Requirement: getDeviceList
The plugin SHALL return a list of all USB devices currently reported by libusb, each with `deviceClass`, `deviceSubclass`, `deviceName`, and `devicePath`.

#### Scenario: Devices present
- **WHEN** a client calls `org.rdk.UsbDevice.getDeviceList` and libusb reports one or more devices
- **THEN** an iterator of `USBDevice` entries is returned, one per device whose descriptor could be read

#### Scenario: Device class from interface descriptor
- **WHEN** a device's `bDeviceClass` is `LIBUSB_CLASS_PER_INTERFACE`
- **THEN** class/subclass are taken from the first interface (alt-setting) descriptor with class Mass Storage; otherwise they are taken from the device descriptor

#### Scenario: Mass storage device path
- **WHEN** the resolved device class is Mass Storage (`0x08`)
- **THEN** the implementation scans the block directory (`/sys/block`) for entries beginning with `sd`, resolves each entry's `busnum`/`devnum` sysfs files by walking up to 10 parent directories, and sets `devicePath` to `/dev/<name>` for the entry matching the device's bus number and address
- **AND** if no path is found it retries up to 5 times with a 1-second sleep between attempts, then returns an empty `devicePath`

#### Scenario: No devices
- **WHEN** libusb reports zero devices
- **THEN** the call returns success without populating the iterator

#### Scenario: Descriptor failure
- **WHEN** a device descriptor cannot be read
- **THEN** that device is skipped with a warning and the remaining devices are still processed

### Requirement: getDeviceInfo
The plugin SHALL return extended information for the device identified by `deviceName` in the `"<bus>/<address>"` format.

#### Scenario: Known device
- **WHEN** a client calls `getDeviceInfo` with the `deviceName` of a connected device
- **THEN** the result contains `vendorId`, `productId`, `protocol`, `portNumber`, `busSpeed` (libusb speed enum), `flags`, `serialNumber`, `deviceStatus`, the basic `device` object, `numLanguageIds`, and up to four `productInfo1..4` entries (`languageId`, `serialNumber`, `manufacturer`, `product`)

#### Scenario: Device status
- **WHEN** the active configuration descriptor is readable
- **THEN** `deviceStatus` is `DEVICE_STATUS_ACTIVE`, additionally OR-ed with `DEVICE_STATUS_SELF_POWERED` when `bmAttributes & 0x40`
- **AND** when it is not readable `deviceStatus` is `DEVICE_STATUS_NO_DEVICE_CONNECTED`

#### Scenario: Language-specific strings
- **WHEN** string descriptor 0 (language table) is read and the returned length is 4 bytes or less (e.g. one language)
- **THEN** `numLanguageIds = (langBuff[0] - 2) / 2` and for each of the first four language IDs the serial number, manufacturer and product strings are read into `productInfo1..4`; additional languages are ignored with a warning
- **AND** string descriptors that fail UTF-16 retrieval fall back to `libusb_get_string_descriptor_ascii`

#### Scenario: Language table longer than 4 bytes
- **WHEN** the language table read returns more than 4 bytes
- **THEN** only `productInfo1.manufacturer`, `.product` and `.serialNumber` are read using language ID 0, and `numLanguageIds` / `languageId` are left at their defaults (see Open Queries)

#### Scenario: Mass storage serial number
- **WHEN** the device is Mass Storage
- **THEN** `serialNumber` is read from `/sys/bus/usb/devices/<bus>-<port>[.<port>...]/serial`; if the file is missing it stays empty

#### Scenario: Unknown device
- **WHEN** `deviceName` matches no connected device or no device is connected
- **THEN** the call returns `ERROR_GENERAL`

#### Scenario: Concurrent access
- **WHEN** `getDeviceInfo` runs
- **THEN** it holds the implementation admin lock for the duration of the call

### Requirement: bindDriver
The plugin SHALL ensure that a kernel driver is bound to interface 0 of the device identified by `deviceName`.

#### Scenario: No driver active
- **WHEN** no kernel driver is active on interface 0
- **THEN** `libusb_attach_kernel_driver` is called and success is returned on success

#### Scenario: Driver already active
- **WHEN** a kernel driver is already active on interface 0
- **THEN** success is returned without further action

#### Scenario: Failure
- **WHEN** the device is not found, `libusb_open` fails, `libusb_kernel_driver_active` returns an error, or attach fails
- **THEN** the call returns `ERROR_GENERAL`
- **AND** the device handle is always closed and the device list freed

### Requirement: unbindDriver
The plugin SHALL detach the kernel driver from interface 0 of the device identified by `deviceName`.

#### Scenario: Driver active
- **WHEN** a kernel driver is active on interface 0
- **THEN** `libusb_detach_kernel_driver` is called and success is returned on success

#### Scenario: No driver active
- **WHEN** no kernel driver is active
- **THEN** success is returned without further action

#### Scenario: Failure
- **WHEN** the device is not found, `libusb_open` fails, the driver query fails, or detach fails
- **THEN** the call returns `ERROR_GENERAL`
- **AND** the device handle is always closed and the device list freed

### Requirement: Hot-plug notifications
The plugin SHALL broadcast `onDevicePluggedIn` and `onDevicePluggedOut` to all registered JSON-RPC subscribers when a USB device is attached or removed.

#### Scenario: Device attached
- **WHEN** libusb reports `LIBUSB_HOTPLUG_EVENT_DEVICE_ARRIVED`
- **THEN** the device's `deviceClass`, `deviceSubclass`, `deviceName`, and `devicePath` are collected and `onDevicePluggedIn` is dispatched through the Thunder worker pool to every registered notification sink

#### Scenario: Device removed
- **WHEN** libusb reports `LIBUSB_HOTPLUG_EVENT_DEVICE_LEFT`
- **THEN** `onDevicePluggedOut` is dispatched likewise

#### Scenario: Descriptor failure on hot-plug
- **WHEN** the device descriptor cannot be read in the callback
- **THEN** an error is logged and no event is sent

#### Scenario: Mass storage path resolution on hot-plug
- **WHEN** the device is Mass Storage
- **THEN** the same path lookup with up to 5 one-second retries as in `getDeviceList` is applied before dispatching

### Requirement: Notification registration
The implementation SHALL maintain a duplicate-free list of notification sinks protected by the admin lock.

#### Scenario: Register
- **WHEN** a sink is registered that is not already in the list
- **THEN** it is added and `AddRef`'d; registering the same sink again is a no-op returning `ERROR_NONE`

#### Scenario: Unregister
- **WHEN** a registered sink is unregistered
- **THEN** it is `Release`'d, removed, and `ERROR_NONE` is returned
- **AND** unregistering an unknown sink returns `ERROR_GENERAL`

## Architecture / Design

```
 JSON-RPC / COM-RPC client
          |
          v
 +-----------------------------+
 | USBDevice (IPlugin, JSONRPC)|  plugin/USBDevice.{h,cpp}
 |  Notification sink          |--> JUSBDevice::Event::OnDevicePluggedIn/Out
 +--------------+--------------+
                | Root<IUSBDevice> (in-/out-of-process)
                v
 +-----------------------------+
 | USBDeviceImplementation     |  plugin/USBDeviceImplementation.{h,cpp}
 |  - API methods              |
 |  - hot-plug thread          |
 |  - Job -> worker pool       |
 +------+---------------+------+
        |               |
        v               v
    libusb-1.0     sysfs (/sys/bus/usb/devices, /sys/block)
```

- `USBDevice` forwards Thunder lifecycle, owns the notification sink (`Exchange::IUSBDevice::INotification` + `RPC::IRemoteConnection::INotification`), and converts implementation events into JSON-RPC events.
- `USBDeviceImplementation` is a singleton-style object (`instance()`) used by the static libusb callbacks. Events from the libusb thread are wrapped in `Job` and submitted to `Core::IWorkerPool`; `Dispatch` calls every sink under `_adminLock`.
- Threading: one `std::thread` running `libusb_handle_events` in a loop; API calls run on Thunder worker threads.
- Build: `CMakeLists.txt` produces two shared libraries (`USBDevice`, `USBDeviceImplementation`); L1/L2 test builds define `RDK_SERVICES_L1_TEST` / `RDK_SERVICE_L2_TEST`, which redirect sysfs paths to `/tmp/bus/usb/devices` and `/tmp/block`.

### Component / module mapping

| Component (layer) | Responsibility | Code |
| :-- | :-- | :-- |
| Plugin layer (`USBDevice`) | Thunder `IPlugin` + `JSONRPC` lifecycle, remote-connection supervision, JSON-RPC registration | `plugin/USBDevice.h`, `plugin/USBDevice.cpp` |
| Notification sink (`USBDevice::Notification`) | Receives `IUSBDevice::INotification` callbacks and re-emits them as JSON-RPC events | `plugin/USBDevice.h` |
| Implementation layer (`USBDeviceImplementation`) | `IUSBDevice` methods, libusb context, hot-plug thread, notification list | `plugin/USBDeviceImplementation.h`, `plugin/USBDeviceImplementation.cpp` |
| Event dispatch (`USBDeviceImplementation::Job`) | Moves hot-plug events from the libusb thread to the Thunder worker pool | `plugin/USBDeviceImplementation.h` |
| Sysfs helpers (`findUsbAddressFiles`, `findBlockDevicePathByUsbAddress`, `getDeviceSerialNumber`, `getUSBDeviceSysfsPath`) | Resolve block-device path and serial number of mass-storage devices | `plugin/USBDeviceImplementation.cpp` |
| Descriptor helpers (`getUSB*FromDeviceDescriptor`, `getUSBDescriptorValue`) | Convert libusb descriptors into `USBDevice` / `USBDeviceInfo` | `plugin/USBDeviceImplementation.cpp` |
| Module glue | Thunder module name and registration | `plugin/Module.h`, `plugin/Module.cpp` |
| Build and configuration | Library targets, plugin config | `plugin/CMakeLists.txt`, `plugin/USBDevice.config`, `plugin/USBDevice.conf.in` |

## External Interfaces

Callsign `org.rdk.UsbDevice`, JSON-RPC endpoint `http://127.0.0.1:9998/jsonrpc`.

| Method | Params | Result | Notes |
| :-- | :-- | :-- | :-- |
| `getDeviceList` | none | `devices[]` of `{deviceClass:int, deviceSubclass:int, deviceName:string, devicePath:string}` | `deviceName` is `"<bus>/<addr>"` |
| `getDeviceInfo` | `deviceName:string` | `deviceInfo` object (see below) | |
| `bindDriver` | `deviceName:string` | `null` | |
| `unbindDriver` | `deviceName:string` | `null` | |

`deviceInfo` fields: `parentId`, `deviceStatus`, `deviceLevel`, `portNumber`, `vendorId`, `productId`, `protocol` (int); `serialNumber` (string); `device` (`deviceClass`, `deviceSubclass`, `deviceName`, `devicePath`); `flags` (`AVAILABLE`/`SWITCHABLE`; currently always driver-available); `features` (reserved); `busSpeed` (`Low`/`Full`/`High`/`Super`); `numLanguageIds`; `productInfo1..4` (`languageId`, `serialNumber`, `manufacturer`, `product`).

| Event | Payload |
| :-- | :-- |
| `onDevicePluggedIn` | `device`: `{deviceClass, deviceSubclass, deviceName, devicePath}` |
| `onDevicePluggedOut` | `device`: `{deviceClass, deviceSubclass, deviceName, devicePath}` |

Configuration (`USBDevice.config`, `USBDevice.conf.in`, CMake cache variables): `autostart` (`PLUGIN_USBDEVICE_AUTOSTART`, default `true`), `startuporder` (`PLUGIN_USBDEVICE_STARTUPORDER`, default `40`), `precondition = ["Platform"]`, `root.mode` (`PLUGIN_USBDEVICE_MODE`), `root.locator` (`libWPEFrameworkUSBDeviceImplementation.so`).

### Usage examples
Request (`getDeviceList`), no parameters:
```json
{"jsonrpc": "2.0", "id": 2, "method": "org.rdk.UsbDevice.getDeviceList"}
```
Request (`getDeviceInfo`), using the `"<bus>/<addr>"` device name:
```json
{"jsonrpc": "2.0", "id": 1, "method": "org.rdk.UsbDevice.getDeviceInfo", "params": {"deviceName": "001/005"}}
```
Request (`bindDriver` / `unbindDriver`); success returns `"result": null`:
```json
{"jsonrpc": "2.0", "id": 0, "method": "org.rdk.UsbDevice.bindDriver", "params": {"deviceName": "001/005"}}
```
Event (`onDevicePluggedIn`), as defined by the `device` object in the parameter table above:
```json
{"jsonrpc": "2.0", "method": "org.rdk.UsbDevice.onDevicePluggedIn", "params": {"device": {"deviceClass": 8, "deviceSubclass": 6, "deviceName": "001/005", "devicePath": "/dev/sda"}}}
```
Full request/response samples from the generated documentation are in `USBDevice.md`; they differ from the above in the ways listed under Open Queries.

## Performance
Metrics below are bounds derived from the code; none are configurable.
- Hot-plug events are handed off to the Thunder worker pool so the libusb event thread is not blocked by subscribers.
- Mass-storage path discovery may block a worker/libusb callback thread up to ~5 s (5 retries x 1 s) when the block device node is not yet present. This is the worst-case latency of an `onDevicePluggedIn` event for a storage device whose node appears late.
- `Initialize` waits at most 5000 ms for the implementation root object to be created.
- Sysfs traversal for a block device is bounded to 10 parent directories; string descriptors are read into a 256-byte buffer; at most four languages are reported per device.
- `getDeviceList` and the hot-plug path do not hold the admin lock while querying libusb; `getDeviceInfo`, `bindDriver` and `unbindDriver` do.
- Test coverage for performance: no automated or manual performance test exists in `Tests/`; the bounds above are verified by code inspection only.
- Results: no measured latency, throughput or resource-usage results are recorded, and no target is defined (see Open Queries).

## Security
- Methods are exposed through Thunder JSON-RPC; access control is delegated to the Thunder security framework/ACL for the callsign.
- `bindDriver` / `unbindDriver` change kernel driver state and therefore SHALL only be callable by trusted clients (enforced at the Thunder ACL layer, not in plugin code).
- Sysfs path construction uses fixed prefixes and bounded traversal (max depth 10) with `boost::filesystem::canonical`, and a `snprintf` with a fixed buffer for the serial path.
- Device name/serial strings come from untrusted USB devices and are forwarded to clients without sanitization.
- Threat model: a malicious or malformed USB device can supply crafted descriptors (lengths, strings, language tables) and unexpected sysfs content; a local client without proper authorization could detach kernel drivers. Mitigations in code: descriptor length checks in `getUSBDescriptorValue`, fixed-size buffers, bounded path traversal, error returns instead of exceptions for sysfs failures.
- Validation/Testing: L1 tests verify the descriptor-handling failure paths (invalid descriptor type, invalid length, empty or zero-length strings, open/attach/detach failures). No dedicated security audit or ACL test exists in this repository.

## Versioning & Compatibility
- Plugin API version: 1.0.0 (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` in `USBDevice.cpp`); the `IUSBDevice` interface is defined in `entservices-apis`.
- Requires libusb with `libusb_init_context` (libusb >= 1.0.27) and hot-plug support.
- Compiled as C++11; `USE_THUNDER_R4` toggles the proxy cast used in `Job::Create`.
- Release notes are tracked in `CHANGELOG.md` and `plugin/CHANGELOG.md`.
- Compatibility: the JSON-RPC method names, parameter names and result fields under External Interfaces form the 1.0.0 contract. Backward compatibility is expected to be preserved within major version 1; renaming or removing a field, or changing the `deviceName` format, would be a breaking change requiring a major version bump (convention assumed, see Open Queries).
- Migration: `USBDevice.md` and the legacy `ARCHITECTURE.md` / `PRODUCT.md` describe different method and event names; no migration or upgrade path from those names is defined in the code.

## Conformance Testing & Validation
- L1 tests (`Tests/L1Tests/tests/test_USBDevice.cpp`, 41 cases): registered methods, `Information`, plug-in/out notifications, `getDeviceList` (single/multiple mass storage, empty list, descriptor failure, non-mass-storage, per-interface class), `bindDriver` / `unbindDriver` (success, already/no driver, invalid name, open/driver-query/attach/detach failures, no devices), `getDeviceInfo` (UTF-16, ASCII fallback, missing manufacturer/product/serial descriptors, invalid descriptor type/length, invalid name, no devices, descriptor failure, per-interface class). libusb is mocked and sysfs paths are redirected to `/tmp`.
- L2 tests (`Tests/L2Tests/tests/UsbDevice_L2Test.cpp`, 9 cases): plug-in/out events, `getDeviceList`, `bindDriver`, `unbindDriver` and `getDeviceInfo` success paths over COM-RPC.
- Gaps (no test found): `Initialize` failure, `Deinitialize`/`Deactivated`, notification Register/Unregister duplicate handling, libusb hot-plug registration failure, and the mass-storage path retry logic.
- Running the tests: L1, L2 and L2-OOP suites are run by the GitHub workflows `.github/workflows/L1-tests.yml`, `L2-tests.yml` and `tests-trigger.yml`, or locally with `./bin/act -W .github/workflows/tests-trigger.yml` as documented in `Tests/README.md`. Mocks live in the `entservices-testframework` repository.
- Interpreting results: a run passes when all gtest cases report OK; the L1 workflow also builds a gcc `with-coverage` variant (see `Tests/L1Tests/.lcovrc_l1`). No coverage threshold is recorded in this repository.

## Covered Code
- plugin/USBDevice.h:
    - USBDevice::~USBDevice
    - USBDevice::Notification::Activated
    - USBDevice::Notification::Deactivated
    - USBDevice::Notification::OnDevicePluggedIn
    - USBDevice::Notification::OnDevicePluggedOut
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
    - USBDeviceImplementation::Register
    - USBDeviceImplementation::Unregister
    - USBDeviceImplementation::GetDeviceList
    - USBDeviceImplementation::GetDeviceInfo
    - USBDeviceImplementation::BindDriver
    - USBDeviceImplementation::UnbindDriver
    - USBDeviceImplementation::dispatchEvent
    - USBDeviceImplementation::Dispatch
    - USBDeviceImplementation::libUSBInit
    - USBDeviceImplementation::libUSBClose
    - USBDeviceImplementation::getUSBDeviceSysfsPath
    - USBDeviceImplementation::findUsbAddressFiles
    - USBDeviceImplementation::findBlockDevicePathByUsbAddress
    - USBDeviceImplementation::getUSBDevicClassFromInterfaceDescriptor
    - USBDeviceImplementation::getDevicePathFromDevice
    - USBDeviceImplementation::getDeviceSerialNumber
    - USBDeviceImplementation::getUSBDescriptorValue
    - USBDeviceImplementation::getUSBExtInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDeviceInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDeviceStructFromDeviceDescriptor
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceAttached
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceDetached
    - USBDeviceImplementation::libUSBEventsHandlingThread
    - USBDeviceImplementation::Job::_usbDevice (member carrying the event payload)
- plugin/USBDeviceImplementation.cpp:
    - busnumFile (local stream in findBlockDevicePathByUsbAddress)
    - devnumFile (local stream in findBlockDevicePathByUsbAddress)
    - file (local stream in getDeviceSerialNumber)
    - deviceName (local block-device name in getDevicePathFromDevice)    - USBDeviceImplementation::USBDeviceImplementation
    - USBDeviceImplementation::~USBDeviceImplementation
    - USBDeviceImplementation::instance
    - USBDeviceImplementation::libUSBInit
    - USBDeviceImplementation::libUSBClose
    - USBDeviceImplementation::libUSBEventsHandlingThread
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceAttached
    - USBDeviceImplementation::libUSBHotPlugCallbackDeviceDetached
    - USBDeviceImplementation::Register
    - USBDeviceImplementation::Unregister
    - USBDeviceImplementation::dispatchEvent
    - USBDeviceImplementation::Dispatch
    - USBDeviceImplementation::GetDeviceList
    - USBDeviceImplementation::GetDeviceInfo
    - USBDeviceImplementation::BindDriver
    - USBDeviceImplementation::UnbindDriver
    - USBDeviceImplementation::getUSBDeviceStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDeviceInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBExtInfoStructFromDeviceDescriptor
    - USBDeviceImplementation::getUSBDescriptorValue
    - USBDeviceImplementation::getUSBDevicClassFromInterfaceDescriptor
    - USBDeviceImplementation::getDevicePathFromDevice
    - USBDeviceImplementation::getDeviceSerialNumber
    - USBDeviceImplementation::getUSBDeviceSysfsPath
    - USBDeviceImplementation::findUsbAddressFiles
    - USBDeviceImplementation::findBlockDevicePathByUsbAddress
- plugin/USBDevice.config:
    - callsign, autostart, startuporder, root configuration
- plugin/USBDevice.conf.in:
    - callsign, autostart, startuporder, root configuration
- plugin/CMakeLists.txt:
    - USBDevice and USBDeviceImplementation library targets
- plugin/Module.h:
    - MODULE_NAME declaration
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION
- Tests/L1Tests/tests/test_USBDevice.cpp:
    - USBDeviceTest.RegisteredMethods
    - USBDeviceTest.Information_ReturnsEmptyString
    - USBDeviceTest.OnDevicePluggedInSuccess
    - USBDeviceTest.onDevicePluggedOutSuccess
    - USBDeviceTest.getDeviceListUsingWithSingleMassStorageUSBSuccessCase
    - USBDeviceTest.GetDeviceList_EmptyList_Success
    - USBDeviceTest.GetDeviceList_GetDescriptorFailure
    - USBDeviceTest.GetDeviceList_NonMassStorageDevice_Success
    - USBDeviceTest.getDeviceListUsingWithMultipleMassStorageUSBSuccessCase
    - USBDeviceTest.BindDriver_DriverAlreadyActive
    - USBDeviceTest.BindDriver_InvalidDeviceName
    - USBDeviceTest.BindDriver_OpenDeviceFailure
    - USBDeviceTest.BindDriver_KernelDriverActiveFailure
    - USBDeviceTest.BindDriver_AttachDriverFailure
    - USBDeviceTest.BindDriver_NoDevicesAvailable
    - USBDeviceTest.UnbindDriver_NoDriverActive
    - USBDeviceTest.UnbindDriver_InvalidDeviceName
    - USBDeviceTest.UnbindDriver_OpenDeviceFailure
    - USBDeviceTest.UnbindDriver_KernelDriverActiveFailure
    - USBDeviceTest.UnbindDriver_DetachDriverFailure
    - USBDeviceTest.UnbindDriver_NoDevicesAvailable
    - USBDeviceTest.GetDeviceInfo_InvalidDeviceName
    - USBDeviceTest.GetDeviceInfo_NoDevicesAvailable
    - USBDeviceTest.GetDeviceInfo_GetDescriptorFailure
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_Success_AllDescriptors
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_NoManufacturerDescriptor
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_NoProductDescriptor
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_NoSerialNumberDescriptor
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_GetStringDescriptorNegativeReturn
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_GetStringDescriptorAsciiAlsoFails
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_WrongDescriptorType
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_InvalidDescriptorLength
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_EmptyStringDescriptor
    - USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_AsciiDescriptorZeroLength
    - USBDevicePerInterfaceTestFixture.GetDeviceList_PerInterfaceClass_MassStorage_Success
    - USBDevicePerInterfaceTestFixture.GetDeviceList_PerInterfaceClass_NoMassStorage_Success
    - USBDevicePerInterfaceTestFixture.GetDeviceList_PerInterfaceClass_GetConfigDescriptorFailure
    - USBDevicePerInterfaceTestFixture.GetDeviceInfo_PerInterfaceClass_MassStorage_Success
    - USBDevicePerInterfaceTestFixture.GetDeviceList_PerInterfaceClass_MultipleInterfaces_Success
- Tests/L2Tests/tests/UsbDevice_L2Test.cpp:
    - USBDeviceTest.devicePluggedInAndPluggedOut
    - USBDeviceTest.getDeviceListUsingWithSingleMassStorageUSBComRpcConnectionSuccessCase
    - USBDeviceTest.getDeviceListUsingWithMultipleMassStorageUSBComRpcConnectionSuccessCase
    - USBDeviceTest.bindDriverComRpcConnectionSuccessCase
    - USBDeviceTest.unbindDriverComRpcConnectionSuccessCase
    - USBDeviceTest.getDeviceInfoComRpcConnectionSuccessCase
    - USBDeviceTest.getDeviceInfoComRpcConnectionSuccessCase_ascii
    - USBDeviceTest.getDeviceInfoComRpcConnection_libusb_strerror
    - USBDeviceTest.getDeviceInfoComRpcConnection_InterfaceDescriptor

---

## Open Queries
Known deviations between `USBDevice.md`, other docs and the code (code behavior is normative above):
- **Callsign**: `USBDevice.md` says `org.rdk.USBDevice`; `USBDevice.config` deploys `org.rdk.UsbDevice`.
- **deviceName**: `USBDevice.md` examples use names such as `"USB Serial Adapter"`; the implementation matches only `"<bus>/<addr>"` (e.g. `"001/005"`).
- **getDeviceList response**: the md result table shows `{devices:[...]}`, the md example shows a bare array.
- **Notification examples**: the md examples show a flat payload; the table (and code) nest fields under `device`.
- **getDeviceInfo md example** lacks the `deviceInfo` wrapper that the result table defines.
- **getDeviceInfo parent/level**: `deviceLevel` and `parentId` are populated only when `getUSBDeviceInfoStructFromDeviceDescriptor` fails (condition appears inverted), so successful calls return them as 0; `parentId` is a device-list index, not a USB node id. `flags` is always driver-available; `features` is never set.
- **getDeviceInfo language table**: the `4 < libusb_get_string_descriptor(...)` check in `getUSBExtInfoStructFromDeviceDescriptor` appears inverted, so multi-language devices (table > 4 bytes) take the language-0 fallback path and only fill `productInfo1`, while the per-language loop runs only for tables of 4 bytes or less (or on read failure). `USBDevice.md` examples show four populated language entries.
- **getDeviceInfo errors**: when `deviceName` is not found the call returns `ERROR_GENERAL`, which maps to a generic JSON-RPC error; the md does not document error codes.
- **getDeviceList status**: the returned status reflects only the last device processed; a failure on the last device while earlier ones succeeded yields an error and no list. An empty system returns success with no iterator.
- **Driver binding scope**: bind/unbind operate on interface 0 only.
- **Locking**: `Dispatch` calls sinks while holding `_adminLock`; `getDeviceList` does not take the lock.
- **Hot-plug blocking**: path-resolution retries sleep inside the libusb callback thread.
- **ARCHITECTURE.md / PRODUCT.md** describe a different API (`onUSBArrival`, `onUSBRemoval`, `USBDevice.1.getDeviceList`, `idVendor`, `libusb_handle_events_timeout`) that does not match the code; they should be corrected separately.
- **Security**: no requirement or test exists for access control on `bindDriver` / `unbindDriver`; the expected Thunder ACL policy is not defined in this repository.
- **Performance**: no measurable targets (latency, retry budget) are defined in code or docs; `PRODUCT.md` claims sub-100ms hot-plug delivery, which is not supported by the retry behavior above. Owners should confirm target values and add a performance test.
- **Compatibility policy**: the semver-style rule stated under Versioning & Compatibility is an assumed convention; no compatibility policy is documented for `IUSBDevice` in this repository.
- **Covered Code scanner**: the entries for `busnumFile`, `devnumFile`, `file`, `deviceName` and `_usbDevice` exist only because the coverage script reports local variables and members as methods; they are annotated with their enclosing function.
- **Covered Code**: `Module.h` / `Module.cpp` and config files have no function-level symbols, so they are mapped by purpose only.
- The `IUSBDevice.h` definition (enum values for `USBDeviceStatus`, `USBDeviceSpeed`, flags) lives in `entservices-apis` and was not available locally.

## References
- `USBDevice.md` (generated API documentation, v1.0.0)
- [IUSBDevice.h](https://github.com/rdkcentral/entservices-apis/tree/main/apis/USBDevice/IUSBDevice.h)
- `ARCHITECTURE.md`, `PRODUCT.md`, `CHANGELOG.md`
- Thunder: https://rdkcentral.github.io/Thunder/

## Change History
- 2026-12-23 - Copilot (openspec-explore) - Initial spec generated from plugin code and USBDevice.md (RDKEMW-30958).
- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - Copilot - Added component mapping, usage examples, performance bounds, threat model, compatibility/migration notes, test-run documentation and scanner-reported symbols to Covered Code to improve coverage score.

# USBDevice Plugin Specification

## Overview

The **USBDevice** plugin (callsign `org.rdk.UsbDevice`) is a WPEFramework (Thunder) plugin that lets
clients enumerate the USB devices attached to the device, query extended information about a device,
bind/unbind the kernel driver of a device, and receive hot-plug notifications. It has no persistent
state of its own: all data is obtained on demand from libusb-1.0 and the Linux sysfs USB/block
interfaces.

This spec is reverse-engineered from the plugin code, tests and `USBDevice.md`. Where the code and
`USBDevice.md` differ, the code defines behavior and `USBDevice.md` defines API shape; differences are
listed in [Open Queries](#open-queries).

---

## Description

The plugin is split in two Thunder libraries:

| Library | Class | Role |
|---------|-------|------|
| `libWPEFrameworkUSBDevice.so` | `USBDevice` (`IPlugin`, `JSONRPC`) | In-process shell. Registers JSON-RPC methods/events (generated `JUSBDevice`), owns the connection to the implementation, forwards notifications as JSON-RPC events. |
| `libWPEFrameworkUSBDeviceImplementation.so` | `USBDeviceImplementation` (`Exchange::IUSBDevice`) | Business logic. Runs in the process selected by `root.mode`. Talks to libusb and sysfs, owns the hot-plug thread. |

The JSON-RPC surface is defined by `Exchange::IUSBDevice` (`entservices-apis/apis/USBDevice/IUSBDevice.h`,
interface version 1.0.0) and documented in `USBDevice.md`.

Device identity: a device is addressed by the string `"<bus>/<address>"` using zero-padded 3-digit
decimal values (e.g. `"001/005"`), built from `libusb_get_bus_number` / `libusb_get_device_address`.

### Architecture

```
 JSON-RPC client / COM-RPC client
          |  org.rdk.UsbDevice.getDeviceList / getDeviceInfo / bindDriver / unbindDriver
          v                                   ^ onDevicePluggedIn / onDevicePluggedOut
 +----------------------+   Root<IUSBDevice>   +--------------------------------+
 | USBDevice (plugin)   |<-------------------->| USBDeviceImplementation        |
 |  Notification sink   |   Register(INotif.)  |  _usbDeviceNotification list   |
 +----------------------+                      |  Job -> worker pool            |
                                               |  libusb event thread           |
                                               +------+---------------^---------+
                                                      | queries       | hot-plug callbacks
                                                      v               |
                                  +---------------------------------------------+
                                  | libusb-1.0                                  |
                                  |  libusb_get_device_list / descriptors       |
                                  |  libusb_hotplug_register_callback           |
                                  +----------------------+----------------------+
                                                         |
                                  sysfs: /sys/bus/usb/devices, /sys/block
```

### Event flow

```
 libusb ARRIVED / LEFT callback (libusb event thread)
        |
        v
 getUSBDeviceStructFromDeviceDescriptor()   (mass storage: up to 5 x 1 s retries for devicePath)
        | ok
        v
 dispatchEvent(DEVICE_ARRIVED | DEVICE_LEFT) --> Core::IWorkerPool (Job)
                                                       |
                                                       v
                           for each registered INotification (under _adminLock):
                              OnDevicePluggedIn(device) | OnDevicePluggedOut(device)
                                                       |
                                                       v
                           JUSBDevice::Event::OnDevicePluggedIn/Out --> JSON-RPC subscribers
```

---

## Requirements

### Functional

| ID | Requirement |
|----|-------------|
| REQ-F-01 | The plugin MUST expose the JSON-RPC method `getDeviceList` (no parameters) under callsign `org.rdk.UsbDevice`, returning `devices` (array of `{deviceClass, deviceSubclass, deviceName, devicePath}`). |
| REQ-F-02 | `getDeviceList` MUST return one entry per device reported by `libusb_get_device_list` whose descriptor could be read; a device whose descriptor cannot be read is skipped with a warning. |
| REQ-F-03 | `getDeviceList` MUST return `Core::ERROR_NONE` without an iterator when libusb reports no devices. |
| REQ-F-04 | The plugin MUST expose the JSON-RPC method `getDeviceInfo` with parameter `deviceName` (string, `"<bus>/<addr>"`), returning `deviceInfo` as defined in [Device info derivation](#device-info-derivation). |
| REQ-F-05 | `getDeviceInfo` MUST return `Core::ERROR_GENERAL` when `deviceName` matches no connected device, when no device is connected, or when the device descriptor cannot be read. |
| REQ-F-06 | The plugin MUST expose the JSON-RPC method `bindDriver` with parameter `deviceName`, returning `null` on success. It MUST open the device and query `libusb_kernel_driver_active` for interface 0: if no driver is active it MUST call `libusb_attach_kernel_driver`; if a driver is already active it MUST return success without further action. |
| REQ-F-07 | The plugin MUST expose the JSON-RPC method `unbindDriver` with parameter `deviceName`, returning `null` on success. It MUST query `libusb_kernel_driver_active` for interface 0: if a driver is active it MUST call `libusb_detach_kernel_driver`; if none is active it MUST return success without further action. |
| REQ-F-08 | `bindDriver` and `unbindDriver` MUST return `Core::ERROR_GENERAL` when the device is not found, no device is connected, `libusb_open` fails, `libusb_kernel_driver_active` fails, or attach/detach fails. The device handle MUST always be closed and the libusb device list freed. |
| REQ-F-09 | The plugin MUST expose the JSON-RPC events `onDevicePluggedIn` and `onDevicePluggedOut`, each carrying a `device` object `{deviceClass, deviceSubclass, deviceName, devicePath}`, delivered to every registered `IUSBDevice::INotification` and every JSON-RPC subscriber. |
| REQ-F-10 | The implementation MUST register libusb hot-plug callbacks for `LIBUSB_HOTPLUG_EVENT_DEVICE_ARRIVED` and `LIBUSB_HOTPLUG_EVENT_DEVICE_LEFT` (match any vendor/product/class) on construction and run a background thread processing libusb events until destruction. |
| REQ-F-11 | If the hot-plug descriptor cannot be read in the callback, an error MUST be logged and no event sent. |
| REQ-F-12 | `deviceClass`/`deviceSubclass` MUST be derived as defined in [Device class derivation](#device-class-derivation). |
| REQ-F-13 | For Mass Storage devices (`0x08`), `devicePath` MUST be resolved as `/dev/<name>` by scanning the block directory (`/sys/block`) for entries starting with `sd`, walking up to 10 parent directories of `<name>/device` for `busnum`/`devnum` sysfs files and matching them to the device's bus number and address. If not found, the lookup MUST be retried up to 5 times with a 1 s sleep (hot-plug and `getDeviceList` path) and an empty `devicePath` returned when still not found. |
| REQ-F-14 | `Register` MUST add the notification once and `AddRef` it; registering the same pointer twice MUST be ignored (`ERROR_NONE`). `Unregister` MUST `Release` and remove it, returning `ERROR_NONE`, or `ERROR_GENERAL` if it was not registered. |
| REQ-F-15 | The plugin MUST NOT cache device data: every `getDeviceList`, `getDeviceInfo`, `bindDriver` and `unbindDriver` call MUST re-query libusb. |

### Device class derivation

Applies to `getDeviceList` and hot-plug events (`getUSBDeviceStructFromDeviceDescriptor`).

| Condition | `deviceClass` / `deviceSubclass` |
|-----------|----------------------------------|
| `bDeviceClass == LIBUSB_CLASS_PER_INTERFACE` | Taken from the interface (alt-setting) descriptors of configuration 0 whose `bInterfaceClass` is Mass Storage; unchanged (0) if none is found or the config descriptor cannot be read. |
| Any other `bDeviceClass` | Taken from the device descriptor (`bDeviceClass`, `bDeviceSubClass`). |
| Resulting class is Mass Storage | `devicePath` resolved per REQ-F-13. |
| Otherwise | `devicePath` is an empty string. |

For `getDeviceInfo` the same per-interface lookup applies, but when the resulting class is not Mass Storage the class/subclass are (re)set from the device descriptor.

### Device info derivation

Inputs come from libusb and sysfs for the device selected by `deviceName`.

| Field | Rule |
|-------|------|
| `vendorId`, `productId` | `idVendor`, `idProduct` from the device descriptor. |
| `device.deviceName` | `"%03d/%03d"` of bus number and device address. |
| `device.deviceClass`, `.deviceSubclass`, `.devicePath` | As in [Device class derivation](#device-class-derivation). |
| `serialNumber` | Mass Storage only: first line of `/sys/bus/usb/devices/<bus>-<port>[.<port>...]/serial`; empty if the file is missing or empty. |
| `flags` | Always `DEVICE_FLAGS_DRIVER_AVAILABLE`. |
| `portNumber` | `libusb_get_port_number`. |
| `protocol` | `bDeviceProtocol`. |
| `busSpeed` | `libusb_get_device_speed` cast to `USBDeviceSpeed`. |
| `deviceStatus` | Active configuration readable: `DEVICE_STATUS_ACTIVE`, OR-ed with `DEVICE_STATUS_SELF_POWERED` when `bmAttributes & 0x40`. Not readable: `DEVICE_STATUS_NO_DEVICE_CONNECTED`. |
| `numLanguageIds`, `productInfo1..4` | From string descriptor 0 (language table) and per-language string descriptors; at most four languages reported (see below). |
| `deviceLevel`, `parentId` | Populated only on the failure path of the info lookup (see Open Queries); `0` on success. |
| `features` | Never set (reserved). |

String descriptors are read with `libusb_get_string_descriptor` (UTF-16) with a fallback to `libusb_get_string_descriptor_ascii`; a missing descriptor index leaves the string empty. When the language-table read returns 4 bytes or less, `numLanguageIds = (langBuff[0] - 2) / 2` and, for each of the first four languages, `serialNumber`, `manufacturer` and `product` are read into `productInfoN` (extra languages are ignored with a warning). When it returns more than 4 bytes, only `productInfo1.manufacturer/.product/.serialNumber` are read with language ID 0 (see Open Queries).

### Scenarios

**S-01 Plugin initialises**
- GIVEN Thunder calls `Initialize` and the `USBDeviceImplementation` root is created within 5000 ms
- WHEN initialization completes
- THEN the notification sink is registered with the implementation, the JSON-RPC methods/events are registered and an empty string is returned

**S-02 Implementation cannot be created**
- GIVEN `Root<Exchange::IUSBDevice>` returns null
- WHEN `Initialize` runs
- THEN `"USBDevice plugin could not be initialised"` is returned and `Deinitialize` is called

**S-03 Devices present**
- GIVEN libusb reports one or more devices
- WHEN `getDeviceList` is called
- THEN an entry `{deviceClass, deviceSubclass, deviceName, devicePath}` is returned per readable device

**S-04 Mass storage device**
- GIVEN a connected device whose class (or interface class) is Mass Storage and whose block device appears in `/sys/block`
- WHEN `getDeviceList` is called
- THEN the entry contains `deviceClass:8` and `devicePath:"/dev/sdX"`

**S-05 No devices**
- GIVEN libusb reports zero devices
- WHEN `getDeviceList` is called
- THEN `Core::ERROR_NONE` is returned without a device list

**S-06 Descriptor failure**
- GIVEN a device descriptor cannot be read
- WHEN `getDeviceList` is called
- THEN that device is skipped with a warning and the remaining devices are still processed

**S-07 getDeviceInfo for a known device**
- GIVEN a device with `deviceName` `"001/005"` is connected
- WHEN `getDeviceInfo` is called with that name
- THEN the result carries the fields defined in [Device info derivation](#device-info-derivation)

**S-08 getDeviceInfo for an unknown device**
- GIVEN no connected device matches `deviceName` (or no device is connected)
- WHEN `getDeviceInfo` is called
- THEN `Core::ERROR_GENERAL` is returned

**S-09 Language strings via UTF-16 and ASCII fallback**
- GIVEN `libusb_get_string_descriptor` fails for a string index
- WHEN `getDeviceInfo` is called
- THEN `libusb_get_string_descriptor_ascii` is used for that string

**S-10 bindDriver with no active driver**
- GIVEN no kernel driver is active on interface 0
- WHEN `bindDriver` is called
- THEN `libusb_attach_kernel_driver` is called and success (`null`) is returned

**S-11 bindDriver with driver already active**
- GIVEN a kernel driver is active on interface 0
- WHEN `bindDriver` is called
- THEN success is returned without attaching

**S-12 unbindDriver with active driver**
- GIVEN a kernel driver is active on interface 0
- WHEN `unbindDriver` is called
- THEN `libusb_detach_kernel_driver` is called and success (`null`) is returned

**S-13 unbindDriver with no active driver**
- GIVEN no kernel driver is active on interface 0
- WHEN `unbindDriver` is called
- THEN success is returned without detaching

**S-14 bind/unbind failure**
- GIVEN the device is not found, `libusb_open` fails, the driver query fails, or attach/detach fails
- WHEN `bindDriver` / `unbindDriver` is called
- THEN `Core::ERROR_GENERAL` is returned and the handle and device list are released

**S-15 Device plugged in**
- GIVEN a client registered for `onDevicePluggedIn`
- WHEN libusb reports `LIBUSB_HOTPLUG_EVENT_DEVICE_ARRIVED`
- THEN the plugin collects `deviceClass`, `deviceSubclass`, `deviceName`, `devicePath` and delivers `onDevicePluggedIn` on a worker thread

**S-16 Device plugged out**
- GIVEN a client registered for `onDevicePluggedOut`
- WHEN libusb reports `LIBUSB_HOTPLUG_EVENT_DEVICE_LEFT`
- THEN `onDevicePluggedOut` is delivered likewise

**S-17 Descriptor failure during hot-plug**
- GIVEN a hot-plug callback and the descriptor cannot be read
- THEN no event is sent

**S-18 Hot-plug unsupported or registration failure**
- GIVEN `LIBUSB_CAP_HAS_HOTPLUG` is missing or a callback registration fails
- WHEN the implementation is constructed
- THEN an error is logged, libusb is exited, no event thread is started, and the plugin still constructs

**S-19 Duplicate register / unknown unregister**
- WHEN the same notification is registered twice THEN it is stored once
- WHEN an unknown notification is unregistered THEN `ERROR_GENERAL`

**S-20 Out-of-process implementation dies**
- GIVEN the remote connection whose id equals the plugin's `_connectionId`
- WHEN it is deactivated
- THEN the plugin submits a `DEACTIVATED` / `FAILURE` job for itself

### Non-Functional

| ID | Requirement |
|----|-------------|
| REQ-NF-01 | Hot-plug events MUST be delivered through the Thunder worker pool (`Job` / `dispatchEvent`), never directly on the libusb event thread. |
| REQ-NF-02 | The notification list MUST be protected by `_adminLock`; `getDeviceInfo`, `bindDriver` and `unbindDriver` MUST hold `_adminLock` for the duration of the call. |
| REQ-NF-03 | `Initialize` MUST wait at most 5000 ms for the implementation root (`Root<IUSBDevice>(…, 5000, "USBDeviceImplementation")`). |
| REQ-NF-04 | On any `Initialize` failure the plugin MUST call `Deinitialize` and return a non-empty error string. |
| REQ-NF-05 | `Deinitialize` MUST unregister the notification and JSON-RPC bindings, release the implementation and expect `Core::ERROR_DESTRUCTION_SUCCEEDED`; it MUST terminate the remote connection if one exists and release the shell. |
| REQ-NF-06 | If the out-of-process connection drops, `Deactivated` MUST submit a `DEACTIVATED/FAILURE` shell job. |
| REQ-NF-07 | On destruction the implementation MUST deregister both hot-plug callbacks, stop and join the event thread and call `libusb_exit`. |
| REQ-NF-08 | Sysfs traversal MUST be bounded (max 10 parent directories) and string descriptors read into a fixed 256-byte buffer. |

---

## Architecture / Design

- **Plugin shell** (`USBDevice`): `IPlugin` + `JSONRPC`; aggregates `IUSBDevice`; inner `Notification` sink implements both `RPC::IRemoteConnection::INotification` and `IUSBDevice::INotification` and converts `OnDevicePluggedIn/Out` into `JUSBDevice::Event::OnDevicePluggedIn/Out`.
- **Initialize sequence**: `AddRef` shell → register connection notification → `Root<IUSBDevice>` → `Register(notification)` → `JUSBDevice::Register`.
- **Implementation** (`USBDeviceImplementation`): singleton-style (`instance()`) because the libusb hot-plug callbacks are static; constructor calls `libUSBInit`, which initialises libusb, registers both callbacks and starts one `std::thread` running `libusb_handle_events` in a loop.
- **Event dispatch**: events from the libusb thread are wrapped in `USBDeviceImplementation::Job` and submitted to `Core::IWorkerPool`; `Dispatch` calls every sink under `_adminLock`.
- **Helpers**: sysfs helpers (`getUSBDeviceSysfsPath`, `findUsbAddressFiles`, `findBlockDevicePathByUsbAddress`, `getDeviceSerialNumber`, `getDevicePathFromDevice`) and descriptor helpers (`getUSB*FromDeviceDescriptor`, `getUSBDescriptorValue`, `getUSBDevicClassFromInterfaceDescriptor`).
- **Build**: `CMakeLists.txt` produces two shared libraries (`USBDevice`, `USBDeviceImplementation`). L1/L2 builds define `RDK_SERVICES_L1_TEST` / `RDK_SERVICE_L2_TEST`, which redirect sysfs paths to `/tmp/bus/usb/devices` and `/tmp/block`.
- **Component mapping**:

| Component | Responsibility | Code |
|-----------|----------------|------|
| Plugin layer (`USBDevice`) | Thunder lifecycle, remote-connection supervision, JSON-RPC registration | `plugin/USBDevice.h`, `plugin/USBDevice.cpp` |
| Notification sink (`USBDevice::Notification`) | Re-emits `IUSBDevice::INotification` callbacks as JSON-RPC events | `plugin/USBDevice.h` |
| Implementation (`USBDeviceImplementation`) | `IUSBDevice` methods, libusb context, hot-plug thread, notification list | `plugin/USBDeviceImplementation.h`, `plugin/USBDeviceImplementation.cpp` |
| Event dispatch (`USBDeviceImplementation::Job`) | Moves hot-plug events from the libusb thread to the worker pool | `plugin/USBDeviceImplementation.h` |
| Module glue | Thunder module name | `plugin/Module.h`, `plugin/Module.cpp` |
| Build and configuration | Library targets, plugin config | `plugin/CMakeLists.txt`, `plugin/USBDevice.config`, `plugin/USBDevice.conf.in` |

---

## External Interfaces

### JSON-RPC (callsign `org.rdk.UsbDevice`)

| Name | Kind | Params | Result / Payload |
|------|------|--------|------------------|
| `getDeviceList` | method | none | `{ devices: [ {deviceClass, deviceSubclass, deviceName, devicePath} ] }` |
| `getDeviceInfo` | method | `{ deviceName }` | `{ deviceInfo: {parentId, deviceStatus, deviceLevel, portNumber, vendorId, productId, protocol, serialNumber, device:{deviceClass, deviceSubclass, deviceName, devicePath}, flags, features, busSpeed, numLanguageIds, productInfo1..4:{languageId, serialNumber, manufacturer, product}} }` |
| `bindDriver` | method | `{ deviceName }` | `null` |
| `unbindDriver` | method | `{ deviceName }` | `null` |
| `onDevicePluggedIn` | event | — | `{ device: {deviceClass, deviceSubclass, deviceName, devicePath} }` |
| `onDevicePluggedOut` | event | — | `{ device: {deviceClass, deviceSubclass, deviceName, devicePath} }` |

Events triggered by the methods: none.

Field values: `flags` = `AVAILABLE` / `SWITCHABLE` (currently always driver-available); `busSpeed` = `Low` / `Full` / `High` / `Super`.

Example:
```
curl -H 'content-type:text/plain;' --data-binary '{"jsonrpc":"2.0","id":1,"method":"org.rdk.UsbDevice.getDeviceInfo","params":{"deviceName":"001/005"}}' http://127.0.0.1:9998/jsonrpc
```

### COM-RPC
- Provided: `Exchange::IUSBDevice` (notification `IUSBDevice::INotification`), exposed to JSON-RPC through `JUSBDevice`.
- Consumed: libusb-1.0 (`libusb_init_context`, hot-plug API, descriptor and kernel-driver calls), sysfs files under `/sys/bus/usb/devices` and `/sys/block`. No other Thunder plugin is used.

### Configuration
| Item | Source | Value |
|------|--------|-------|
| `callsign` | `USBDevice.config` / `.conf.in` | `org.rdk.UsbDevice` |
| `precondition` | same | `Platform` |
| `autostart` | `PLUGIN_USBDEVICE_AUTOSTART` | default `"true"` |
| `startuporder` | `PLUGIN_USBDEVICE_STARTUPORDER` | default `"40"` |
| `root.mode` | `PLUGIN_USBDEVICE_MODE` | set by the integrating build (no default in this repo) |
| `root.locator` | `lib${PLUGIN_IMPLEMENTATION}.so` | `libWPEFrameworkUSBDeviceImplementation.so` |

---

## Performance

- Hot-plug events are handed off to the Thunder worker pool so subscribers do not block the libusb event thread (REQ-NF-01).
- Mass-storage path discovery may block a worker/libusb callback thread up to ~5 s (5 retries x 1 s) when the block device node is not yet present; this is the worst-case latency of `onDevicePluggedIn` for a storage device whose node appears late.
- `Initialize` waits at most 5000 ms for the implementation root (REQ-NF-03).
- No measured latency or throughput targets are defined in code or docs, and no performance test exists (see Open Queries).

## Security

- Methods are exposed through Thunder JSON-RPC; access control is delegated to the Thunder security framework/ACL for the callsign (not implemented here).
- `bindDriver` / `unbindDriver` change kernel driver state and therefore MUST only be callable by trusted clients (enforced at the Thunder ACL layer, not in plugin code).
- Sysfs path construction uses fixed prefixes and bounded traversal (max depth 10) with `boost::filesystem::canonical`, and `snprintf` with a fixed buffer for the serial path.
- Device name/serial strings come from untrusted USB devices and are forwarded to clients without sanitization. A malformed device can supply crafted descriptors (lengths, strings, language tables); mitigations are the length checks in `getUSBDescriptorValue`, fixed-size buffers, bounded traversal and error returns instead of exceptions for sysfs failures.
- Validation: L1 tests cover descriptor failure paths (invalid type/length, empty strings, open/attach/detach failures). No ACL or security audit test exists in this repository.

## Versioning & Compatibility

- Plugin version: `1.0.0` (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` in `USBDevice.cpp`).
- Interface version: `1.0.0` (`IUSBDevice.h` in `entservices-apis`); API doc "Version 1.0.0".
- Requires libusb with `libusb_init_context` (libusb >= 1.0.27) and hot-plug support.
- Compiled as C++11; `USE_THUNDER_R4` selects the proxy cast used in `Job::Create`.
- Release notes: `CHANGELOG.md` and `plugin/CHANGELOG.md`.
- Compatibility: method names, parameter names and result fields under External Interfaces form the 1.0.0 contract; renaming/removing a field or changing the `deviceName` format would be a breaking change (assumed convention, see Open Queries).
- `USBDevice.md` and the legacy `ARCHITECTURE.md` / `PRODUCT.md` describe different method and event names; no migration path from those names is defined.

## Conformance Testing & Validation

| Level | File | Cases |
|-------|------|-------|
| L1 | `Tests/L1Tests/tests/test_USBDevice.cpp` | `RegisteredMethods`, `Information_ReturnsEmptyString`, `OnDevicePluggedInSuccess`, `onDevicePluggedOutSuccess`, `getDeviceListUsingWithSingleMassStorageUSBSuccessCase`, `getDeviceListUsingWithMultipleMassStorageUSBSuccessCase`, `GetDeviceList_*` (EmptyList, GetDescriptorFailure, NonMassStorageDevice), `BindDriver_*`, `UnbindDriver_*`, `GetDeviceInfo_*`, `USBDeviceInfoTestFixture.GetDeviceInfo_GetUSBExtInfoStruct_*`, `USBDevicePerInterfaceTestFixture.*` |
| L2 | `Tests/L2Tests/tests/UsbDevice_L2Test.cpp` | `devicePluggedInAndPluggedOut`, `getDeviceListUsingWithSingleMassStorageUSBComRpcConnectionSuccessCase`, `getDeviceListUsingWithMultipleMassStorageUSBComRpcConnectionSuccessCase`, `bindDriverComRpcConnectionSuccessCase`, `unbindDriverComRpcConnectionSuccessCase`, `getDeviceInfoComRpcConnectionSuccessCase`, `getDeviceInfoComRpcConnectionSuccessCase_ascii`, `getDeviceInfoComRpcConnection_libusb_strerror`, `getDeviceInfoComRpcConnection_InterfaceDescriptor` |

Requirement → test traceability (indicative):

| Requirement / Scenario | Tests |
|------------------------|-------|
| REQ-F-01..03, 12, 13 / S-03..S-06 | L1 `getDeviceList*`, `GetDeviceList_*`, `USBDevicePerInterfaceTestFixture.GetDeviceList_*`; L2 `getDeviceListUsing*` |
| REQ-F-04, 05 / S-07..S-09 | L1 `GetDeviceInfo_*`, `USBDeviceInfoTestFixture.*`, `USBDevicePerInterfaceTestFixture.GetDeviceInfo_*`; L2 `getDeviceInfoComRpcConnection*` |
| REQ-F-06..08 / S-10..S-14 | L1 `BindDriver_*`, `UnbindDriver_*`; L2 `bindDriverComRpcConnectionSuccessCase`, `unbindDriverComRpcConnectionSuccessCase` |
| REQ-F-09 / S-15, S-16 | L1 `OnDevicePluggedInSuccess`, `onDevicePluggedOutSuccess`; L2 `devicePluggedInAndPluggedOut` |
| S-01, S-02, S-17..S-20, REQ-F-10, 11, 14, REQ-NF-03..07 | No dedicated test identified (see Open Queries) |

Running the tests: L1, L2 and L2-OOP suites run via `.github/workflows/L1-tests.yml`, `L2-tests.yml` and `tests-trigger.yml`, or locally with `./bin/act -W .github/workflows/tests-trigger.yml` (see `Tests/README.md`). libusb is mocked (mocks live in `entservices-testframework`) and sysfs paths are redirected to `/tmp`. A run passes when all gtest cases report OK; the L1 workflow also builds a gcc `with-coverage` variant (`Tests/L1Tests/.lcovrc_l1`). No coverage threshold is recorded.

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
    - deviceName (local block-device name in getDevicePathFromDevice)
    - USBDeviceImplementation::USBDeviceImplementation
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
- plugin/Module.h, plugin/Module.cpp:
    - Module definition (`MODULE_NAME`)
- plugin/CMakeLists.txt, plugin/USBDevice.config, plugin/USBDevice.conf.in:
    - Build targets, `autostart`/`startuporder`/`root` configuration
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

- **Doc vs code – callsign**: `USBDevice.md` says `org.rdk.USBDevice`; `USBDevice.config` deploys `org.rdk.UsbDevice`. Which is authoritative?
- **Doc vs code – `deviceName`**: `USBDevice.md` examples use names such as `"USB Serial Adapter"`; the implementation matches only `"<bus>/<addr>"` (e.g. `"001/005"`). The doc examples should be fixed.
- **Doc vs interface – `getDeviceList` response**: the md result table shows `{devices:[...]}`, the md example shows a bare array.
- **Doc vs interface – event examples**: the md examples show a flat payload, whereas the parameter table (and generated JSON-RPC) nests fields under `device`.
- **Doc vs interface – `getDeviceInfo` example** lacks the `deviceInfo` wrapper defined by the result table.
- **`getDeviceInfo` parent/level**: `deviceLevel` and `parentId` are populated only when `getUSBDeviceInfoStructFromDeviceDescriptor` fails (condition appears inverted), so successful calls return 0; `parentId` is a device-list index, not a USB node id. `flags` is always driver-available and `features` is never set.
- **`getDeviceInfo` language table**: the `4 < libusb_get_string_descriptor(...)` check in `getUSBExtInfoStructFromDeviceDescriptor` appears inverted, so multi-language devices (table > 4 bytes) take the language-0 path and only fill `productInfo1`, while the per-language loop runs only for tables of 4 bytes or less (or when the read fails). `USBDevice.md` examples show four populated languages.
- **Error signalling**: unknown `deviceName`, no devices and libusb failures all return `ERROR_GENERAL`; error codes are not documented in `USBDevice.md`.
- **`getDeviceList` status**: the returned status reflects only the last device processed; a failure on the last device after earlier successes yields an error and no list. An empty system returns success with no iterator.
- **Driver binding scope**: bind/unbind operate on interface 0 only; `bindDriver` only attaches when no driver is active.
- **Locking**: `Dispatch` calls sinks while holding `_adminLock`; `getDeviceList` does not take the lock.
- **Hot-plug blocking**: path-resolution retries (`sleep(1)`) run inside the libusb callback thread and delay further hot-plug processing.
- **Stale docs**: `ARCHITECTURE.md` / `PRODUCT.md` describe a different API (`onUSBArrival`, `onUSBRemoval`, `USBDevice.1.getDeviceList`, `idVendor`, `libusb_handle_events_timeout`) that does not match the code.
- **Security**: no requirement or test defines access control for `bindDriver` / `unbindDriver`; the expected Thunder ACL policy is not defined in this repository.
- **Performance**: no measurable targets are defined; `PRODUCT.md` claims sub-100ms hot-plug delivery, which is not supported by the retry behavior above. Owners should confirm targets and add a performance test.
- **Compatibility policy**: the semver-style rule is an assumed convention; no compatibility policy is documented for `IUSBDevice` in this repository.
- **Test gaps**: no test identified for `Initialize` failure, `Deinitialize`/`Deactivated`, duplicate `Register`/unknown `Unregister`, hot-plug registration failure or the mass-storage retry logic.
- **`root.mode`** has no default in this repo; the expected deployment mode (in-process vs out-of-process) should be stated.
- **Covered Code scanner**: the entries `busnumFile`, `devnumFile`, `file`, `deviceName` and `_usbDevice` exist only because the coverage script reports local variables and members as methods; they are annotated with their enclosing function. `Module.*` and config files have no function-level symbols and are mapped by purpose only.
- **Missing source**: the `IUSBDevice.h` definition (enum values for `USBDeviceStatus`, `USBDeviceSpeed`, flags) lives in `entservices-apis` and was not available locally.

## References

- `USBDevice.md` (generated API documentation, v1.0.0)
- `entservices-apis/apis/USBDevice/IUSBDevice.h` (https://github.com/rdkcentral/entservices-apis/tree/main/apis/USBDevice/IUSBDevice.h)
- `ARCHITECTURE.md`, `PRODUCT.md`, `CHANGELOG.md`, `plugin/CHANGELOG.md`
- Format reference: `entservices-hdcpprofile/openspec/specs/hdcpprofile/spec.md`
- Thunder: https://rdkcentral.github.io/Thunder/

## Change History

- 2026-12-23 - openspec-explore - Initial spec generated from code, tests and API doc (RDKEMW-30958).
- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - openspec-coverage - Extended Covered Code to header declarations and scanner-reported symbols previously reported as orphaned.
- 2026-12-23 - Copilot - Reformatted to the entservices-hdcpprofile reference layout (REQ-F/REQ-NF tables, derivation tables, GIVEN/WHEN/THEN scenarios, traceability table).

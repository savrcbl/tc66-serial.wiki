Welcome to the tc66-serial wiki!

# API Reference

Both packages expose the same set of operations under a `Tc66Client` class. Method names follow each language's convention (PascalCase in .NET, camelCase in Node.js), and .NET methods are synchronous while Node.js methods are `async`/return Promises — otherwise they behave identically.

## Creating a client

**.NET**
```csharp
new Tc66Client(string portName, int baudRate = 115200, int timeoutMs = 3000)
```

**Node.js**
```ts
new Tc66Client(path: string, options?: { baudRate?: number; timeoutMs?: number })
```

| Parameter | Required? | Default | Description |
|---|---|---|---|
| port / path | Yes | — | OS device name, e.g. `COM10` on Windows or `/dev/ttyACM0` on Linux/macOS |
| baudRate | No | `115200` | Serial baud rate. TC66 devices always use 115200 — only change this if you know what you're doing |
| timeoutMs | No | `3000` | How long to wait for a response before giving up |

## Methods

| Method | Parameters | Returns | Description |
|---|---|---|---|
| `Connect` / `connect` | none | nothing | Opens the serial connection. Must be called before any other method. |
| `Disconnect` / `disconnect` | none | nothing | Closes the connection. Safe to call even if already disconnected. |
| `QueryMode` / `queryMode` | none | `string` | Returns the device's current display mode. |
| `GetReading` / `getReading` | none | a reading object (see below) | Requests, decrypts, and parses a full measurement snapshot. This is the main method you'll use. |
| `PreviousPage` / `previousPage` | none | nothing | Moves the on-device screen to the previous page. |
| `NextPage` / `nextPage` | none | nothing | Moves the on-device screen to the next page. |
| `RotateScreen` / `rotateScreen` | none | nothing | Rotates the on-device screen orientation. |
| `GetAvailablePorts` / `listPorts` *(static)* | none | list of port names | Lists serial ports visible to the OS — call this before connecting if you don't already know the port name. |

## What `GetReading()` / `getReading()` gives you

| Field | Type | Meaning |
|---|---|---|
| voltage | number | Bus voltage, in volts |
| current | number | Bus current, in amperes |
| power | number | Bus power, in watts |
| resistance | number | Estimated load resistance, in ohms |
| group0Mah / group0Mwh | number | Accumulator group 0 — capacity / energy |
| group1Mah / group1Mwh | number | Accumulator group 1 — capacity / energy |
| dPlusVoltage / dMinusVoltage | number | USB D+ / D- line voltage, in volts |
| temperature | number | Temperature magnitude (sign is separate — see `SignedTemperature`/`getSignedTemperature`) |
| productName, version, serialNumber, runCount | — | Device identity info |
| pac1/2/3ChecksumValid | bool | Whether each internal checksum passed — check these if a reading looks wrong |

## Example

**.NET**
```csharp
using var client = new Tc66Client("COM10");
client.Connect();
var reading = client.GetReading();
Console.WriteLine($"{reading.Voltage:F4} V");
client.NextPage();
```

**Node.js**
```ts
const client = new Tc66Client('/dev/ttyACM0');
await client.connect();
const reading = await client.getReading();
console.log(`${reading.voltage.toFixed(4)} V`);
await client.nextPage();
```
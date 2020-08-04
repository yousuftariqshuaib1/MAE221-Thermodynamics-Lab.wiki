## Constructor

```python
g = Photon(String name, String access_token, String port)
```

_Arguments_

* `String name` - Photon ID or Photon name retrieved from Photon setup.
* `String access_token` - Authorization token retrieved from Particle CLI.
* `String port` - Serial port Photon is connected to

_Returns_

* A Photon object that knows how to access the following functions and methods.

## Functions

### analogRead

```python
output = g.analogRead(String pin)
```

Sample the voltage of an analog pin.

_Arguments_

* `String pin` - The name of the pin connected to sample.

_Returns_

* A value corresponding to 0-3.33V.

***

### analogWrite

```python
g.analogWrite(String pin, Int Value)
```

Writes a voltage value to an analog pin.

_Arguments_

* `String pin` - The name of the pin connected to sample.
* `Int value` - The bit value to write. Takes a value between 0-3.33V.

_Returns_

* Voltage outputted
***
### connect
```python
g.connect()
```

Connects Photon to cloud and Wi-Fi if disconnected.

_Arguments_
* None

_Returns_
* None
***
### digitalRead

```python
output = g.digitalRead(String pin)
```

Sample the bit value of a digital pin.

_Arguments_

* `String pin` - The name of the pin connected to sample.

_Returns_

* The bit value at that pin. Takes value of 0 for LOW and 1 for HIGH.
***
### digitalWrite

```python
g.digitalWrite(String pin, Int Value)
```

Writes a bit value to a digital pin.

_Arguments_

* `String pin` - The name of the pin connected to sample.
* `Int value` - The bit value to write. Takes a value of 0 or 1 corresponding to HIGH or LOW.

_Returns_

* Value written

***

### disconnect

```python
g.disconnect()
```

Disconnects the Photon from the Cloud and Wi-Fi if connected.

_Arguments_
* None

_Returns_
* None

***
### getPin

```python
intValue = g.getPin(String pin)
```

Converts the name of the string to the integer value associated with that pin.

_Arguments_

* `String pin` - The name of the pin connected to get the integer value of.

Returns

* Integer value of the pin
***
### getPinMode

```python
mode = g.getPinMode(String pin)
```

Prints whether a pin is an input or output pin

_Arguments_

* String pin - The name of the pin connected to get the mode of.

_Returns_

* None
***

### isConnected

```python
connection = g.isConnected()
```

Tells whether the Photon is connected to the internet or not.

_Arguments_

   * None

_Returns_

   * Returns True if the device associated with the Photon's name is connected to the internet and False if the device is not.

***
### setInput

```python
g.setInput(String pin)
```

Designates a pin to be an input pin

_Arguments_

* `String pin` - The name of the pin connected to sample.

_Returns_

* 1 if successful, -1 if already designated as an input/output
***
### setOutput

```python
g.setOutput(String pin)
```

Designates a pin to be an output pin

_Arguments_

* `String pin` - The name of the pin connected to sample.

_Returns_

* 1 if successful, -1 if already designated as an input/output
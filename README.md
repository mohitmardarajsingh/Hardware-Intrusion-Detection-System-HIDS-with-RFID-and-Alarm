# Hardware Intrusion Detection System (HIDS) with RFID and Alarm

An ESP32-based hardware security prototype that reads RFID cards,
monitors physical presence with a PIR motion sensor, controls an access
relay, and sends security events to a local MQTT broker for monitoring
in Node-RED.

> **Project status:** This README documents the initial local MQTT
> connectivity prototype. The MQTT test code below sends a test event;
> it is not yet the complete RFID authentication, encrypted
> credential-storage, or production intrusion-detection firmware.

------------------------------------------------------------------------

## 1. Project overview

The system is designed around an ESP32 edge device.

### Intended workflow

1.  An RFID reader detects a card.
2.  The ESP32 checks whether the card is authorized.
3.  The relay can control an electronic lock for an authorized card.
4.  Failed or suspicious access attempts can activate the buzzer.
5.  The ESP32 publishes events to an MQTT broker over Wi-Fi.
6.  Node-RED subscribes to the MQTT topic and displays the events.
7.  A PIR sensor can detect nearby movement, while an RTC can provide
    timestamps and an OLED can show local status.

### Communication architecture

``` text
RC522 RFID ─┐
PIR sensor ─┤
RTC module ─┤
OLED display├──> ESP32 ── Wi-Fi / MQTT ──> Mosquitto Broker ──> Node-RED
Relay      ─┤
Buzzer     ─┘
```

For the first test, the ESP32 publishes a test message to Mosquitto.
RFID and PIR event publishing can be integrated after the MQTT
connection is verified.

------------------------------------------------------------------------

## 2. Hardware identification

The board shown in the project setup appears to be an **ESP32 DevKit V1
using an ESP-WROOM-32 module** (30-pin layout). Confirm the exact board
variant against the markings on your board.

The ESP32-WROOM-32 supports 2.4 GHz Wi-Fi. It does **not** support 5 GHz
Wi-Fi.

------------------------------------------------------------------------

## 3. Bill of materials

The project sheet lists these components:

  ------------------------------------------------------------------------
  Component             Specification /                           Quantity
                        description           
  --------------------- --------------------- ----------------------------
  ESP32 development     ESP32-WROOM-32,                                  1
  board                 38-pin listed in      
                        project BOM           

  RFID reader           RC522 / MFRC522,                                 1
                        13.56 MHz, SPI, with  
                        cards                 

  PIR motion sensor     HC-SR501                                         1

  OLED display          0.96-inch SSD1306,                               1
                        128 × 64, I2C         

  RTC module            DS3231, I2C, CR2032                              1
                        backup                

  Relay module          5 V, 1-channel,                                  1
                        optocoupler module    

  Active buzzer         5 V                                              1

  Breadboard            400-point                                        1

  Jumper wires          Mixed M-M, M-F and                           1 set
                        F-F                   

  Resistor kit          Assorted values                                  1

  USB cable             Data cable compatible                            1
                        with the development  
                        board                 
  ------------------------------------------------------------------------

The project sheet's listed estimated total is **₹1,210**. Prices and
availability can change.

------------------------------------------------------------------------

## 4. Wiring reference

The following pin assignments are transcribed from the project
connection table. Check the labels on your own modules before powering
the circuit.

### RC522 RFID reader to ESP32 (SPI)

  RC522 pin   ESP32 pin   Purpose
  ----------- ----------- -----------------
  SDA / SS    GPIO 5      SPI chip select
  SCK         GPIO 18     SPI clock
  MOSI        GPIO 23     SPI MOSI
  MISO        GPIO 19     SPI MISO
  RST         GPIO 4      Reset
  3.3V        3V3         Power
  GND         GND         Ground

**Important:** On the RC522, the pin labelled `SDA` is used as the SPI
chip-select (SS) pin in this wiring, not as an I2C SDA connection. Power
the RC522 from 3.3 V, not 5 V.

### Other modules

  Module pin     ESP32 pin   Notes
  -------------- ----------- --------------------------------
  HC-SR501 OUT   GPIO 34     Digital input
  HC-SR501 VCC   VIN / 5V    As listed in the project sheet
  DS3231 SDA     GPIO 21     Shared I2C bus
  DS3231 SCL     GPIO 22     Shared I2C bus
  OLED SDA       GPIO 21     Shared I2C bus
  OLED SCL       GPIO 22     Shared I2C bus
  Relay IN       GPIO 26     Active-low relay input

Connect module grounds to a common ESP32 ground. The project sheet does
not specify the buzzer pin, so choose a suitable GPIO and update the
firmware before wiring it. Do not connect a buzzer or other load in a
way that exceeds the ESP32 GPIO current limits.

**Electrical safety checks:**

-   ESP32 GPIO pins are 3.3 V logic and are not 5 V tolerant.
-   Verify that the PIR sensor's OUT signal never exceeds 3.3 V before
    connecting it to GPIO 34.
-   Verify the relay module's input compatibility and power
    requirements.
-   Do not connect mains voltage to a breadboard. If switching
    mains-powered equipment, use an appropriately rated enclosed module
    and qualified supervision.
-   Disconnect USB power before changing wiring.

------------------------------------------------------------------------

## 5. Software requirements

### Arduino IDE

Install the ESP32 board package:

1.  Open Arduino IDE.
2.  Open **Tools → Board → Boards Manager**.
3.  Search for `esp32`.
4.  Install **esp32 by Espressif Systems**.
5.  Select **Tools → Board → esp32 → ESP32 Dev Module** (or the exact
    matching board option available for your board).
6.  Select the correct COM port.

### Arduino libraries

Open **Sketch → Include Library → Manage Libraries** and install:

  Library name           Author / publisher   Used for
  ---------------------- -------------------- ---------------------------
  PubSubClient           Nick O'Leary         MQTT publish/subscribe
  ArduinoJson            Benoit Blanchon      JSON event payloads
  MFRC522                GithubCommunity      RC522 RFID reader
  Adafruit SSD1306       Adafruit             OLED display
  Adafruit GFX Library   Adafruit             Graphics support for OLED
  RTClib                 Adafruit             DS3231 RTC

The following headers are supplied by the ESP32 Arduino core or standard
Arduino environment and normally do not need separate Library Manager
installation:

-   `WiFi.h`
-   `WiFiClient.h`
-   `Wire.h`
-   `SPI.h`

The MQTT test sketch below does not yet use ArduinoJson, MFRC522,
Adafruit SSD1306, Adafruit GFX, or RTClib. They are listed because they
are intended for later HIDS integration.

------------------------------------------------------------------------

## 6. Install Mosquitto MQTT broker on Windows

Mosquitto is the MQTT broker. It receives messages from the ESP32 and
forwards them to subscribers such as Node-RED.

1.  Download the Windows installer from the [official Mosquitto download
    page](https://mosquitto.org/download/).

2.  Install Mosquitto.

3.  The default installation folder is usually:

    ``` text
    C:\Program Files\mosquitto
    ```

4.  Open that folder and locate `mosquitto.conf`.

5.  Back up the original configuration file before editing it.

6.  For a temporary test on a trusted private LAN only, add these lines
    to the configuration:

    ``` ini
    listener 1883
    allow_anonymous true
    ```

7.  Save the file.

This anonymous, unencrypted configuration is only for initial local
testing. Do not expose port 1883 to the public internet, use it on an
untrusted network, or treat it as the final secure configuration. For
the final demonstration, configure broker authentication and TLS, and
verify the broker certificate on the ESP32.

### Start Mosquitto manually

Open Command Prompt as Administrator:

``` cmd
cd "C:\Program Files\mosquitto"
```

If the Mosquitto Windows service is already running, stop it before
starting a second broker process:

``` cmd
net stop mosquitto
```

If Windows reports that the service is not running, continue.

Start Mosquitto in verbose mode:

``` cmd
mosquitto.exe -c mosquitto.conf -v
```

Keep this terminal open while testing. It displays broker activity.

------------------------------------------------------------------------

## 7. Test Mosquitto locally before using the ESP32

Use two Command Prompt windows.

### Terminal 1: Subscribe

``` cmd
cd "C:\Program Files\mosquitto"
mosquitto_sub.exe -h localhost -t "hids/test" -v
```

Leave this terminal running. It waits for messages.

### Terminal 2: Publish

``` cmd
cd "C:\Program Files\mosquitto"
mosquitto_pub.exe -h localhost -t "hids/test" -m "HIDS MQTT WORKING"
```

The subscriber should display:

``` text
hids/test HIDS MQTT WORKING
```

If this test fails, resolve the broker/configuration problem before
proceeding to the ESP32.

------------------------------------------------------------------------

## 8. Find the laptop's current local IPv4 address

On the Windows laptop:

1.  Open Command Prompt.

2.  Run:

    ``` cmd
    ipconfig
    ```

3.  Under the active Wi-Fi adapter, find **IPv4 Address**.

4.  Use that address as the MQTT broker address in the ESP32 sketch.

Do not hard-code an example IP address. The address can change when the
router assigns a new DHCP lease. If the address changes, update the
sketch or configure a DHCP reservation in the router.

### Network requirements

-   The ESP32 must connect to a **2.4 GHz Wi-Fi network**.
-   The laptop may use 5 GHz if the router allows communication between
    clients on both bands.
-   The ESP32 and laptop must be on the same reachable local network.
-   Guest Wi-Fi, AP/client isolation, or firewall rules can prevent
    devices from communicating.
-   If Windows Firewall prompts for Mosquitto, allow it only on the
    trusted **Private** network.
-   If needed, create a private-network inbound firewall rule for TCP
    port `1883`. Do not open this port to public networks.

------------------------------------------------------------------------

## 9. ESP32 MQTT test firmware

This sketch connects the ESP32 to 2.4 GHz Wi-Fi, connects to a local
Mosquitto broker over TCP port 1883, and publishes one test alert at
startup.

Before uploading, replace the Wi-Fi and broker placeholders with your
own local settings. Do not commit real Wi-Fi credentials to a public
repository.

``` cpp
#include <WiFi.h>
#include <PubSubClient.h>

// =================================
// 1. WIFI CONFIGURATION
// =================================

const char* ssid = "YOUR_2_4_GHZ_WIFI_NAME";
const char* password = "YOUR_WIFI_PASSWORD";

// =================================
// 2. MQTT BROKER CONFIGURATION
// =================================

// Enter the current IPv4 address of the laptop running Mosquitto.
const char* mqtt_server = "YOUR_LAPTOP_IPV4_ADDRESS";

const int mqtt_port = 1883;

const char* mqtt_client_id = "HIDS_ESP32_01";

// MQTT topics
const char* alert_topic = "hids/room01/alerts";
const char* status_topic = "hids/room01/status";

// =================================
// 3. MQTT CLIENT
// =================================

WiFiClient espClient;
PubSubClient mqtt(espClient);

// =================================
// 4. WIFI CONNECTION
// =================================

void connectWiFi() {
  Serial.println();
  Serial.print("Connecting to WiFi: ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println();
  Serial.println("WiFi Connected!");

  Serial.print("ESP32 IP Address: ");
  Serial.println(WiFi.localIP());
}

// =================================
// 5. MQTT CONNECTION
// =================================

void connectMQTT() {
  while (!mqtt.connected()) {
    Serial.println("Connecting to MQTT Broker...");

    if (mqtt.connect(mqtt_client_id)) {
      Serial.println("MQTT Connected Successfully!");

      mqtt.publish(
        status_topic,
        "HIDS ESP32 ONLINE",
        true
      );
    } else {
      Serial.print("MQTT Connection Failed. State: ");
      Serial.println(mqtt.state());

      Serial.println("Retrying in 3 seconds...");
      delay(3000);
    }
  }
}

// =================================
// 6. PUBLISH SECURITY ALERT
// =================================

void publishAlert(const char* event) {
  if (!mqtt.connected()) {
    connectMQTT();
  }

  String message = "{";
  message += "\"device\":\"HIDS_01\",";
  message += "\"event\":\"";
  message += event;
  message += "\",";
  message += "\"status\":\"ALERT\"";
  message += "}";

  bool result = mqtt.publish(
    alert_topic,
    message.c_str()
  );

  if (result) {
    Serial.println("MQTT Message Published!");
    Serial.println(message);
  } else {
    Serial.println("MQTT Publish Failed!");
  }
}

// =================================
// 7. SETUP
// =================================

void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.println();
  Serial.println("================================");
  Serial.println(" HIDS MQTT INITIALIZATION");
  Serial.println("================================");

  connectWiFi();

  mqtt.setServer(mqtt_server, mqtt_port);
  mqtt.setBufferSize(512);

  connectMQTT();

  // Publish one test event after connecting.
  publishAlert("TEST_INTRUSION");
}

// =================================
// 8. MAIN LOOP
// =================================

void loop() {
  if (WiFi.status() != WL_CONNECTED) {
    connectWiFi();
  }

  if (!mqtt.connected()) {
    connectMQTT();
  }

  mqtt.loop();
}
```

### Upload procedure

1.  Connect the ESP32 to the laptop using a USB data cable.
2.  Open Arduino IDE.
3.  Select the matching ESP32 board and COM port.
4.  Enter your 2.4 GHz Wi-Fi SSID and password in the sketch.
5.  Enter the laptop's current IPv4 address in `mqtt_server`.
6.  Confirm that Mosquitto is running.
7.  Click **Verify** to compile.
8.  Click **Upload**.
9.  Open **Serial Monitor** and set the baud rate to `115200`.

### Expected Serial Monitor output

``` text
HIDS MQTT INITIALIZATION

Connecting to WiFi...
WiFi Connected!

ESP32 IP Address: [ESP32 local address]

Connecting to MQTT Broker...
MQTT Connected Successfully!

MQTT Message Published!
{"device":"HIDS_01","event":"TEST_INTRUSION","status":"ALERT"}
```

The exact ESP32 IP address and timing will depend on your network.

------------------------------------------------------------------------

## 10. Connect Node-RED to Mosquitto

Node-RED can subscribe to the MQTT topics and display incoming events.

1.  Open Node-RED in a browser (commonly `http://localhost:1880`).

2.  Drag an **MQTT IN** node onto the flow.

3.  Open its configuration.

4.  Create or select a broker connection with:

      Setting             Value
      ------------------- ----------------------------------------
      Server              Laptop's current IPv4 address
      Port                `1883`
      Topic               `hids/#`
      QoS                 `0`
      Username/password   Empty for the temporary anonymous test
      TLS                 Disabled for this temporary test

5.  Add a **Debug** node.

6.  Connect MQTT IN to Debug.

7.  Click **Deploy**.

8.  Open the Debug sidebar.

When the ESP32 publishes its startup test message, Node-RED should
receive a JSON payload similar to:

``` json
{
  "device": "HIDS_01",
  "event": "TEST_INTRUSION",
  "status": "ALERT"
}
```

If Node-RED is running on the same laptop as Mosquitto, `localhost` can
be used as the broker address in Node-RED. The ESP32 must use the
laptop's LAN IPv4 address, not `localhost`.

------------------------------------------------------------------------

## 11. MQTT topics planned for HIDS

Use a consistent topic structure as the project grows:

  Topic                  Purpose
  ---------------------- -------------------------------------
  `hids/room01/alerts`   Security and intrusion events
  `hids/room01/status`   Device online/status messages
  `hids/room01/access`   Authorized and denied access events

Example event names:

-   `TEST_INTRUSION`
-   `AUTHORIZED_ACCESS`
-   `UNAUTHORIZED_ACCESS`
-   `INTRUSION_DETECTED`

The current test sketch publishes `TEST_INTRUSION` once during startup.
The other event names are examples for later integration into the RFID
decision logic.

------------------------------------------------------------------------

## 12. Integrate MQTT with RFID and intrusion logic

After the MQTT connection test works, call `publishAlert()` from the
relevant parts of the RFID and alarm code:

``` cpp
// Example: call this when an authorized card is accepted.
publishAlert("AUTHORIZED_ACCESS");

// Example: call this when an unauthorized card is rejected.
publishAlert("UNAUTHORIZED_ACCESS");

// Example: call this when the intrusion threshold is reached.
publishAlert("INTRUSION_DETECTED");
```

These are integration examples, not a complete RFID authentication
implementation. Place each call inside the corresponding event-handling
branch. Do not publish the same event continuously from `loop()`.

The final firmware should also:

-   Keep local access logs if Wi-Fi or the broker is unavailable.
-   Retry sending queued events after reconnection.
-   Use the RTC for event timestamps.
-   Apply a defined failed-attempt window and reset policy.
-   Avoid storing or transmitting raw card UIDs unnecessarily.

------------------------------------------------------------------------

## 13. Important cybersecurity limitations

This prototype is not yet a production-grade security system.

1.  **MQTT encryption:** The port `1883` test uses unencrypted TCP. Use
    MQTT over TLS (commonly port `8883`) with certificate verification
    for the secured version.
2.  **Broker access control:** Anonymous access is only for a temporary
    trusted-LAN test. Configure unique credentials and topic permissions
    before the final demonstration.
3.  **RFID UID security:** A card UID is not a secret and can be copied
    or emulated. Hashing a UID alone does not prevent cloning. Stronger
    authentication requires a card that supports a cryptographic
    challenge-response protocol and appropriate key management.
4.  **Encrypted storage:** The test sketch does not implement AES-128
    encryption or encrypted EEPROM/NVS credential storage.
5.  **Replay protection:** The test sketch does not implement a rolling
    nonce or replay-protection mechanism.
6.  **Reliable event delivery:** The test sketch does not maintain a
    persistent offline event queue. Add local buffering and retry logic
    for reliable logging.
7.  **Physical security:** Protect the ESP32, wiring, relay, and broker
    host from unauthorized physical access.

Do not describe these security features as implemented until they have
been developed and tested.

------------------------------------------------------------------------

## 14. Troubleshooting

  -----------------------------------------------------------------------
  Problem                             Checks
  ----------------------------------- -----------------------------------
  ESP32 cannot connect to Wi-Fi       Confirm the SSID is 2.4 GHz,
                                      password is correct, and signal is
                                      available.

  MQTT connection fails               Confirm Mosquitto is running,
                                      broker IP is current, and port is
                                      `1883`.

  Local publish/subscribe test fails  Check `mosquitto.conf`, broker
                                      terminal output, and whether
                                      another Mosquitto service is using
                                      the port.

  ESP32 cannot reach broker           Check Windows Firewall, router
                                      client isolation, and whether both
                                      devices can communicate on the LAN.

  Node-RED receives nothing           Check broker address, topic
                                      `hids/#`, Deploy status, and Debug
                                      sidebar.

  ESP32 repeatedly reconnects         Check Wi-Fi stability, broker logs,
                                      IP address, and whether another
                                      client is using the same MQTT
                                      client ID.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Development checklist

-   [ ] Install ESP32 board support in Arduino IDE.
-   [ ] Install the required Arduino libraries.
-   [ ] Install Mosquitto on Windows.
-   [ ] Configure and start the local MQTT broker.
-   [ ] Verify Mosquitto with `mosquitto_pub` and `mosquitto_sub`.
-   [ ] Confirm that a 2.4 GHz Wi-Fi network is available to the ESP32.
-   [ ] Find the laptop's current IPv4 address.
-   [ ] Upload the ESP32 MQTT test sketch.
-   [ ] Receive the test message in Node-RED.
-   [ ] Integrate RFID access events.
-   [ ] Integrate PIR, relay, buzzer, OLED, and RTC logic.
-   [ ] Add authenticated MQTT and TLS.
-   [ ] Implement secure RFID authentication and replay protection.
-   [ ] Implement persistent offline event logging and recovery.

------------------------------------------------------------------------

## 16. References

-   [Eclipse Mosquitto --- Download](https://mosquitto.org/download/)
-   [Eclipse Mosquitto ---
    Documentation](https://mosquitto.org/documentation/)
-   [PubSubClient library](https://github.com/knolleary/pubsubclient)
-   [ArduinoJson documentation](https://arduinojson.org/)
-   [Node-RED documentation](https://nodered.org/docs/)

------------------------------------------------------------------------

**Project:** Hardware Intrusion Detection System (HIDS) with RFID and
Alarm\
**Platform:** ESP32-WROOM-32 / ESP32 DevKit\
**Communication:** Wi-Fi and MQTT\
**Broker:** Eclipse Mosquitto\
**Monitoring:** Node-RED

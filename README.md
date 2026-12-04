# Esp-IOT-Home-ControlEsp-IOT-Home-Control
ESP32 based IoT project to control LED, buzzer and relay through a web interface.

#include <WiFi.h>
#include <WebServer.h>

// WiFi Access Point
const char* ssid = "ESP32-Control";
const char* password = "12345678";

// Pin definitions
#define LED_PIN 2
#define BUZZER_PIN 25
#define RELAY_PIN 26

WebServer server(80);

// Webpage
String webpage = R"rawliteral(
<!DOCTYPE html>
<html>
<head>
  <title>ESP32 Home Control</title>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <style>
    body {
      font-family: Arial;
      text-align: center;
      background: #f2f2f2;
    }
    button {
      padding: 15px 30px;
      margin: 10px;
      font-size: 18px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <h2>ESP32 Device Control</h2>

  <h3>LED Control</h3>
  <a href="/led/on"><button>LED ON</button></a>
  <a href="/led/off"><button>LED OFF</button></a>

  <h3>Buzzer Control</h3>
  <a href="/buzzer/on"><button>Buzzer ON</button></a>
  <a href="/buzzer/off"><button>Buzzer OFF</button></a>

  <h3>Relay Control</h3>
  <a href="/relay/on"><button>Relay ON</button></a>
  <a href="/relay/off"><button>Relay OFF</button></a>
</body>
</html>
)rawliteral";

void setup() {
  Serial.begin(115200);

  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  pinMode(RELAY_PIN, OUTPUT);

  digitalWrite(LED_PIN, LOW);
  digitalWrite(BUZZER_PIN, LOW);
  digitalWrite(RELAY_PIN, LOW);

  WiFi.softAP(ssid, password);

  Serial.println("ESP32 Access Point Started");
  Serial.println(WiFi.softAPIP());

  server.on("/", []() {
    server.send(200, "text/html", webpage);
  });

  server.on("/led/on", []() {
    digitalWrite(LED_PIN, HIGH);
    server.send(200, "text/html", webpage);
  });

  server.on("/led/off", []() {
    digitalWrite(LED_PIN, LOW);
    server.send(200, "text/html", webpage);
  });

  server.on("/buzzer/on", []() {
    digitalWrite(BUZZER_PIN, HIGH);
    server.send(200, "text/html", webpage);
  });

  server.on("/buzzer/off", []() {
    digitalWrite(BUZZER_PIN, LOW);
    server.send(200, "text/html", webpage);
  });

  server.on("/relay/on", []() {
    digitalWrite(RELAY_PIN, HIGH);
    server.send(200, "text/html", webpage);
  });

  server.on("/relay/off", []() {
    digitalWrite(RELAY_PIN, LOW);
    server.send(200, "text/html", webpage);
  });

  server.begin();
}

void loop() {
  server.handleClient();
}

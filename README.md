#include <WiFi.h>
#include <SPI.h>
#include <MFRC522.h>
#include <PubSubClient.h>
#include "esp_sleep.h"
#include "driver/rtc_io.h"
#include "esp_system.h"

const char* ssid = "";
const char* password = "";

const char* mqtt_server = "";
const int mqtt_port = 1883;
const char* mqtt_user = "";
const char* mqtt_password = "";

const char* rfidTopic = "";
const char* paymentTopic = "";
const char* statusTopic = "";

WiFiClient mqttNetworkClient;
PubSubClient mqttClient(mqttNetworkClient);

unsigned long lastMqttAttempt = 0;

const int SS_PIN = 5;
const int RST_PIN = 22;

MFRC522 rfid(SS_PIN, RST_PIN);

const int ledPinW = 2;
const int ledPinG = 15;
const int ledPinR = 4;
const int BUZZER_PIN = 12;
const int BUTTON_PIN = 13;

bool paymentMode = false;
bool lastButtonState = HIGH;
bool purchaseCompleted = false;

char sessionId[17];

unsigned long lastButtonTime = 0;
unsigned long lastLedBlink = 0;

bool redLedState = false;

void generateSessionID() {
  uint32_t random1 = esp_random();
  uint32_t random2 = esp_random();

  snprintf(
    sessionId,
    sizeof(sessionId),
    "%08lX%08lX",
    (unsigned long)random1,
    (unsigned long)random2
  );

  Serial.print("Shopping Session ID: ");
  Serial.println(sessionId);
}

void wifi_setup() {
  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);
  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");

  unsigned long startTime = millis();

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
    digitalWrite(ledPinR, HIGH);
    delay(200);
    digitalWrite(ledPinR, LOW);

    if (millis() - startTime > 20000) {
      Serial.println("\nWiFi connection failed!");
      ESP.restart();
    }
  }

  Serial.println("\nWiFi Connected!");
  Serial.print("ESP32 IP Address: ");
  Serial.println(WiFi.localIP());
  digitalWrite(ledPinR, LOW);
}

bool connectMQTT() {

  if (mqttClient.connected()) {
    return true;
  }

  if (WiFi.status() != WL_CONNECTED) {
    return false;
  }

  lastMqttAttempt = millis();

  Serial.println("\nConnecting to MQTT Broker...");

  if (mqttClient.connect(
        "smart_cart_01",
        mqtt_user,
        mqtt_password)) {

    Serial.println("MQTT Connected!");
    Serial.print("Broker IP: ");
    Serial.println(mqtt_server);
    Serial.print("Port: ");
    Serial.println(mqtt_port);

    mqttClient.publish(
      statusTopic,
      "{\"device_id\":\"smart_cart_01\","
      "\"status\":\"online\"}",
      true
    );
    return true;
  } else {
    Serial.print("MQTT connection failed. State: ");
    Serial.println(mqttClient.state());
    return false;
  }
}

bool publishMQTT(
  const char* topic,
  const char* payload
) 
{

  if (!mqttClient.connected()) {
    if (!connectMQTT()) {
      Serial.println("MQTT unavailable!");
      return false;
    }
  }

  Serial.println("\nPublishing MQTT message...");

  bool published = mqttClient.publish(
    topic,
    payload
  );

  if (published) {
    Serial.println("MQTT PUBLISH SUCCESSFUL!");
    Serial.print("Topic: ");
    Serial.println(topic);
    Serial.print("Payload: ");
    Serial.println(payload);
    mqttClient.loop();
    return true;
  } else {
    Serial.println("MQTT PUBLISH FAILED!");
    return false;
  }
}

bool publishRFIDScan(const String &uid) {

  char payload[250];

  snprintf(
    payload,
    sizeof(payload),
    "{\"device_id\":\"smart_cart_01\","
    "\"session_id\":\"%s\","
    "\"event\":\"rfid_scan\","
    "\"uid\":\"%s\"}",
    sessionId,
    uid.c_str()
  );

  Serial.println("\nSending RFID data to MQTT...");

  return publishMQTT(
    rfidTopic,
    payload
  );
}

bool publishPaymentEvent(
  const char* event,
  const String &confirmationUID = ""
) {

  char payload[300];

  if (confirmationUID.length() > 0) {
    snprintf(
      payload,
      sizeof(payload),
      "{\"device_id\":\"smart_cart_01\","
      "\"session_id\":\"%s\","
      "\"event\":\"%s\","
      "\"confirmation_uid\":\"%s\"}",
      sessionId,
      event,
      confirmationUID.c_str()
    );
  } else {
    snprintf(
      payload,
      sizeof(payload),
      "{\"device_id\":\"smart_cart_01\","
      "\"session_id\":\"%s\","
      "\"event\":\"%s\"}",
      sessionId,
      event
    );
  }

  Serial.println("\nSending payment event to MQTT...");

  return publishMQTT(
    paymentTopic,
    payload
  );
}

void updateConnectionLED() {
  if (mqttClient.connected()) {
    digitalWrite(ledPinG, HIGH);
    digitalWrite(ledPinR, LOW);
    redLedState = false;
  } else {
    digitalWrite(ledPinG, LOW);
    if (millis() - lastLedBlink >= 500) {
      lastLedBlink = millis();
      redLedState = !redLedState;
      digitalWrite(ledPinR, redLedState);
    }
  }
}

void goToSleep() {
  Serial.println("\n========== DEVICE SLEEP ==========");
  Serial.println("Press GPIO13 to activate the device.");

  if (mqttClient.connected()) {
    mqttClient.publish(
      statusTopic,
      "{\"device_id\":\"smart_cart_01\","
      "\"status\":\"offline\"}",
      true
    );

    mqttClient.loop();
    delay(200);
    mqttClient.disconnect();
  }

  digitalWrite(ledPinW, LOW);
  digitalWrite(ledPinG, LOW);
  digitalWrite(ledPinR, LOW);
  WiFi.disconnect(true);
  WiFi.mode(WIFI_OFF);

  rtc_gpio_init(GPIO_NUM_13);
  rtc_gpio_set_direction(
    GPIO_NUM_13,
    RTC_GPIO_MODE_INPUT_ONLY
  );

  rtc_gpio_pullup_en(GPIO_NUM_13);
  rtc_gpio_pulldown_dis(GPIO_NUM_13);

  esp_sleep_enable_ext0_wakeup(GPIO_NUM_13, 0);

  Serial.flush();
  esp_deep_sleep_start();
}

void payment_process(const String &confirmationUID) {
  Serial.println("\n========== PAYMENT CONFIRMATION ==========");
  Serial.println("Publishing payment confirmation...");

  bool published = publishPaymentEvent(
    "payment_confirmed",
    confirmationUID
  );

  if (!published) {
    Serial.println("\nPAYMENT EVENT FAILED!");
    Serial.println("Payment confirmation was not published.");
    Serial.println("Tap the RFID card again to retry.");
    tone(BUZZER_PIN, 500, 500);
    return;
  }

  Serial.println("\nPAYMENT CONFIRMATION PUBLISHED!");
  Serial.println("Node-RED will process the transaction.");
  tone(BUZZER_PIN, 2000, 500);
  digitalWrite(ledPinG, HIGH);
  digitalWrite(ledPinR, LOW);
  digitalWrite(ledPinW, HIGH);
  delay(1500);

  paymentMode = false;

  digitalWrite(ledPinG, LOW);
  digitalWrite(ledPinW, LOW);
  Serial.println("\nPayment event sent to MQTT.");
  Serial.println("Device entering sleep mode.");

  purchaseCompleted = true;
}

void payment_button() {
  bool buttonState = digitalRead(BUTTON_PIN);

  if (buttonState == LOW &&
      lastButtonState == HIGH &&
      millis() - lastButtonTime > 300) {

    lastButtonTime = millis();

    if (!paymentMode) {
      paymentMode = true;
      Serial.println("\n========== PAYMENT MODE ==========");
      Serial.println("Tap any RFID card to confirm payment.");
      Serial.println("Press button again to cancel payment.");

      bool published = publishPaymentEvent(
        "payment_started"
      );

      if (!published) {
        Serial.println("WARNING: Payment start event not published.");
      }
      digitalWrite(ledPinW, LOW);
      digitalWrite(ledPinG, LOW);
    } else {
      paymentMode = false;
      Serial.println("\nPayment Cancelled.");
      Serial.println("Returning to Shopping Mode.");
      publishPaymentEvent(
        "payment_cancelled"
      );

      digitalWrite(ledPinG, mqttClient.connected() ? HIGH : LOW);
      digitalWrite(ledPinW, LOW);
    }
  }

  lastButtonState = buttonState;
}

void rfid_read() {
  if (!rfid.PICC_IsNewCardPresent()) {
    return;
  }

  if (!rfid.PICC_ReadCardSerial()) {
    return;
  }

  String uid = "";

  for (byte i = 0; i < rfid.uid.size; i++) {
    if (rfid.uid.uidByte[i] < 0x10) {
      uid += "0";
    }

    uid += String(
      rfid.uid.uidByte[i],
      HEX
    );
  }

  uid.toUpperCase();

  Serial.println("\n================================");
  Serial.println("       RFID CARD DETECTED");
  Serial.println("================================");
  Serial.print("Scanned UID: ");
  Serial.println(uid);

  if (paymentMode) {
    payment_process(uid);
    rfid.PICC_HaltA();
    rfid.PCD_StopCrypto1();
    return;
  }

  Serial.println("\nPublishing RFID UID...");

  bool published = publishRFIDScan(uid);

  if (published) {
    Serial.println("\nRFID DATA SENT SUCCESSFULLY!");
    Serial.println("Node-RED will process the product.");
    digitalWrite(ledPinW, HIGH);
    tone(BUZZER_PIN, 2000, 200);
    delay(500);
    digitalWrite(ledPinW, LOW);
  } else {
    Serial.println("\nRFID DATA PUBLISH FAILED!");
    tone(BUZZER_PIN, 500, 500);
    digitalWrite(ledPinR, HIGH);
    delay(1000);
    digitalWrite(ledPinR, LOW);
  }

  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();

  Serial.println("\nRemove card before scanning again.");

  delay(1000);
}

void setup() {
  Serial.begin(115200);

  pinMode(ledPinR, OUTPUT);
  pinMode(ledPinW, OUTPUT);
  pinMode(ledPinG, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);

  digitalWrite(ledPinR, LOW);
  digitalWrite(ledPinW, LOW);
  digitalWrite(ledPinG, LOW);

  esp_sleep_wakeup_cause_t wakeupReason =
      esp_sleep_get_wakeup_cause();

  if (wakeupReason != ESP_SLEEP_WAKEUP_EXT0) {
    Serial.println("\nDevice is waiting for activation.");
    Serial.println("Press GPIO13 to start.");
    goToSleep();
  }
  else {
    Serial.println("\n========== DEVICE ACTIVATED ==========");
    Serial.println("ESP32 Woken Up!");
    rtc_gpio_deinit(GPIO_NUM_13);
  }

  generateSessionID();

  pinMode(BUTTON_PIN, INPUT_PULLUP);

  while (digitalRead(BUTTON_PIN) == LOW) {
    delay(10);
  }

  lastButtonState = HIGH;
  lastButtonTime = millis();

  wifi_setup();

  mqttClient.setServer(
    mqtt_server,
    mqtt_port
  );

  mqttClient.setKeepAlive(30);
  mqttClient.setSocketTimeout(5);

  connectMQTT();

  SPI.begin(18, 19, 23, SS_PIN);

  rfid.PCD_Init();

  Serial.println("\nRFID Reader Ready!");
  Serial.println("Tap your products.");
  Serial.print("MQTT Session ID: ");
  Serial.println(sessionId);
}

void loop() {

  if (WiFi.status() != WL_CONNECTED) {
    digitalWrite(ledPinG, LOW);
    wifi_setup();
  }

  if (mqttClient.connected()) {
    mqttClient.loop();
  } else if (
    millis() - lastMqttAttempt >= 5000
  ) {
    connectMQTT();
  }

  updateConnectionLED();
  payment_button();
  rfid_read();

  if (purchaseCompleted) {
    purchaseCompleted = false;
    goToSleep();
  }
}

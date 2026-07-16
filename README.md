# IoT-Based-In#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define SOIL_PIN 34
#define RELAY_PIN 26

LiquidCrystal_I2C lcd(0x27, 16, 2);

int moistureValue = 0;
int threshold = 2500;  // Adjust this!

void setup() {
  Serial.begin(115200);

  pinMode(RELAY_PIN, OUTPUT);
  digitalWrite(RELAY_PIN, HIGH); // Relay OFF (active LOW)

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0,0);
  lcd.print("Smart Plant");
  lcd.setCursor(0,1);
  lcd.print("System Start");
  delay(2000);
  lcd.clear();
}

void loop() {
  moistureValue = analogRead(SOIL_PIN);

  Serial.print("Moisture: ");
  Serial.println(moistureValue);

  lcd.setCursor(0,0);
  lcd.print("Moist:");
  lcd.print(moistureValue);
  lcd.print("   ");

  if (moistureValue > threshold) {
    // DRY SOIL → Pump ON
    digitalWrite(RELAY_PIN, LOW);

    lcd.setCursor(0,1);
    lcd.print("Pump: ON ");
  } else {
    // WET SOIL → Pump OFF
    digitalWrite(RELAY_PIN, HIGH);

    lcd.setCursor(0,1);
    lcd.print("Pump: OFF");
  }

  delay(1000);
}telligent-Plant-Monitoring-System-with-AI-Enabled-Vision

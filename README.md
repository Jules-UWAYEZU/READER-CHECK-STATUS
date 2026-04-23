# READER-CHECK-STATUS
Reader check status (RFID reader + ESP8266) 
#include <SPI.h>
#include <MFRC522.h>

#define SS_PIN  4   // GPIO4 (D2)
#define RST_PIN 5   // GPIO5 (D1)

MFRC522 rfid(SS_PIN, RST_PIN);

void setup() {
  Serial.begin(115200);
  delay(1000);

  Serial.println("Starting SPI...");
  SPI.begin();

  Serial.println("Initializing RC522...");
  rfid.PCD_Init();

  delay(1000);

  byte version = rfid.PCD_ReadRegister(MFRC522::VersionReg);

  Serial.print("RC522 Version: 0x");
  Serial.println(version, HEX);

  if (version == 0x00 || version == 0xFF) {
    Serial.println("❌ RC522 NOT detected (wiring issue)");
  } else {
    Serial.println("✅ RC522 detected!");
  }
}

void loop() {
}

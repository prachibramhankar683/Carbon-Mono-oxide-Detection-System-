    # Carbon-Mono-oxide-Detection-System-
To design and develop a Carbon Monoxide detection system using a CO gas sensor and a microcontroller that can monitor the concentration of CO in the environment and generate visual and audible alerts when the gas level exceeds a safe threshold, thereby preventing health hazards caused due to CO exposure
   #include <Arduino.h>                   // Main Arduino functions

    void setup() {
    pinMode(A0, INPUT);             // Sensor connected to A0 (input)
    pinMode(13, OUTPUT);           // LED or buzzer on pin 13
    pinMode(12, OUTPUT);            // LED or buzzer on pin 12
    Serial.begin(9600);                  // Start serial communication
}

void loop() {

    int sens = analogRead(A0);      // Read CO sensor value (0–1023)

    if (sens >= 220)     		  // Threshold value for CO gas
 {                     
        digitalWrite(13, HIGH);
        delay(500);
        digitalWrite(13, LOW);

        digitalWrite(12, HIGH);
        delay(500);
        digitalWrite(12, LOW);

        digitalWrite(13, HIGH);
        delay(500);
        digitalWrite(13, LOW);

        digitalWrite(12, HIGH);
        delay(500);
        digitalWrite(12, LOW);

    } else {
        digitalWrite(13, LOW);         // LED OFF when CO level is safe
        digitalWrite(12, LOW);
    }

    Serial.println(sens);                   // Print CO sensor value to Serial Monitor
}

##  MSBS CAlculation
![image](https://github.com/user-attachments/assets/3ef21824-eb2f-4004-a7b4-192ba91b1943)

## Embodied Energy
![image](https://github.com/user-attachments/assets/63f4b37f-f245-4b33-ad76-fd93b1e3e33b)


## code
// Motor pins
const int motor1_in1 = 4;
const int motor1_in2 = 5;
const int motor2_in1 = 18;
const int motor2_in2 = 19;
const int motor3_in1 = 22;
const int motor3_in2 = 23;

// Constants
const float gravity = 9.81;
const float radius_m = 15.0 / 1000.0; // 15mm radius

// Masses (kg)
const float mass1 = 0.2;   // Pulley 1
const float mass2 = 0.15;  // Pulley 2
const float mass3 = 0.1;   // Pulley 3

void setup() {
  Serial.begin(115200);

  // Set motor pins as output
  pinMode(motor1_in1, OUTPUT); pinMode(motor1_in2, OUTPUT);
  pinMode(motor2_in1, OUTPUT); pinMode(motor2_in2, OUTPUT);
  pinMode(motor3_in1, OUTPUT); pinMode(motor3_in2, OUTPUT);

  // Run motors for 3 cycles
  for (int i = 1; i <= 3; i++) {
    Serial.print("Cycle "); Serial.println(i);

    // Clockwise
    Serial.println("→ Rotating clockwise...");
    rotateMotors(HIGH, LOW);
    delay(2000);

    // Stop
    Serial.println("→ Stopping motors...");
    rotateMotors(LOW, LOW);
    delay(1000);

    // Anticlockwise
    Serial.println("→ Rotating anticlockwise...");
    rotateMotors(LOW, HIGH);
    delay(2000);

    // Stop
    Serial.println("→ Stopping motors...\n");
    rotateMotors(LOW, LOW);
    delay(1000);
  }

  // Calculate torques
  float torque1 = mass1 * gravity * radius_m;
  float torque2 = mass2 * gravity * radius_m;
  float torque3 = mass3 * gravity * radius_m;

  // Display torques
  Serial.println("\n=== Torque Calculations After Motor Runs ===");
  Serial.print("Pulley 1 (200g): "); Serial.print(torque1, 4); Serial.println(" N·m");
  Serial.print("Pulley 2 (150g): "); Serial.print(torque2, 4); Serial.println(" N·m");
  Serial.print("Pulley 3 (100g): "); Serial.print(torque3, 4); Serial.println(" N·m");
  Serial.println("Torque Ranking: 1 > 2 > 3");
  Serial.println("============================================");
}

void loop() {
  // Nothing in loop
}

void rotateMotors(int in1, int in2) {
  digitalWrite(motor1_in1, in1); digitalWrite(motor1_in2, in2);
  digitalWrite(motor2_in1, in1); digitalWrite(motor2_in2, in2);
  digitalWrite(motor3_in1, in1); digitalWrite(motor3_in2, in2);
}
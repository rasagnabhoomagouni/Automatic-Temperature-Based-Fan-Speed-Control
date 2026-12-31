# Automatic-Temperature-Based-Fan-Speed-Control
Read temperature using a TMP36 analog sensor, display readings in the Serial Monitor and automatically adjust a DC motor (representing a fan) using PWM.

Arduino UNO project simulated in Tinkercad. A TMP36 sensor reads the
temperature and PWM on pin D9 controls a DC motor through an NPN transistor.

## Components
Arduino UNO, TMP36, DC motor, NPN transistor, 1 kΩ resistor,
flyback diode, breadboard, 5 V supply

#Code
// Automatic Temperature-Based Fan Speed Control
// Arduino UNO + TMP36 + DC motor driven by an NPN transistor

const int sensorPin = A0;   // TMP36 output
const int fanPin = 9;       // PWM pin, to transistor base through 1 kΩ

void setup() {
  pinMode(fanPin, OUTPUT);  // D9 drives the transistor
  Serial.begin(9600);       // start Serial Monitor at 9600 baud
}

void loop() {
  // Read the sensor: 10-bit ADC gives 0 to 1023
  int reading = analogRead(sensorPin);

  // Convert the ADC value to voltage (0 to 5 V)
  float voltage = reading * 5.0 / 1023.0;

  // TMP36: 0.5 V at 0 °C, rising 10 mV per °C
  float temperature = (voltage - 0.5) * 100.0;

  // Choose the fan speed from the temperature
  int pwm;
  if (temperature < 25) {
    pwm = 0;                // below 25 °C: fan OFF
  } else if (temperature < 35) {
    pwm = 150;              // 25 to below 35 °C: medium speed
  } else {
    pwm = 255;              // 35 °C and above: full speed
  }

  analogWrite(fanPin, pwm); // apply the PWM signal

  // Display the readings
  Serial.print("Temperature: ");
  Serial.print(temperature);
  Serial.print(" C, PWM: ");
  Serial.println(pwm);

  delay(500);               // wait 500 ms before the next reading
}

## Operation
PWM (Pulse Width Modulation) switches a signal rapidly between ON and OFF. The duty cycle is the percentage of each period for which the signal is ON.

analogWrite() accepts values from 0 to 255 and produces a PWM signal of about 490 Hz on pin D9. This signal switches the transistor, which switches the motor's external 5 V supply. A higher duty cycle gives the motor a higher average voltage, so it spins faster.
PWM value	|Duty cycle	Approx.| average voltage|	Fan state
0	                 0%	                0 V	        OFF
150	              58.8%	           2.94 V	       Medium
255	              100%	              5 V	      Full speed
The voltages ignore the small drop across the transistor. The flyback diode protects the transistor from the voltage spike produced by the motor coil when it is switched off.

## Circuit
![Circuit](circuit.png)

## Output
![Serial Monitor](serial_monitor.png)


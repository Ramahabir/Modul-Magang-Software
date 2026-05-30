# Modul Pengkodean Motor Mechanum, Omniwheel, dan Roda Biasa untuk Robot Transporter

## Daftar Isi
1. [Pengenalan Jenis Roda](#pengenalan-jenis-roda)
2. [Roda Biasa (Standard Wheels)](#roda-biasa)
3. [Omniwheels](#omniwheels)
4. [Mechanum Wheels](#mechanum-wheels)
5. [Perbandingan dan Pemilihan](#perbandingan-dan-pemilihan)

---

## Pengenalan Jenis Roda

Sebelum memahami kode, kita perlu memahami bagaimana setiap jenis roda bekerja. Pikirkan robot seperti **pemain sepak bola**:
- **Roda biasa** = pemain yang hanya bisa bergerak maju/mundur (striker biasa)
- **Omniwheel** = pemain yang bisa bergerak ke semua arah (pemain tengah fleksibel)
- **Mechanum** = pemain yang bisa bergerak dengan cara yang sangat kompleks, bahkan berputar sambil bergerak lateral

---

## 1. RODA BIASA (Standard Wheels)

### Konsep Dasar
Roda biasa adalah roda tradisional yang hanya bergerak searah dengan sumbu rotasinya.

**Analogi:** Seperti kereta api di rel - hanya bisa maju atau mundur sesuai rel, perlu berputar untuk mengubah arah.

### Karakteristik
- ✅ Sederhana dan efisien
- ✅ Torque tinggi
- ❌ Tidak bisa bergerak lateral (sideways)
- ❌ Perlu ruang untuk berputar

### Kode Implementasi - 4 Roda Biasa (Differential Drive)

```python
class StandardWheelRobot:
    def __init__(self, motor_left_pin, motor_right_pin, max_speed=255):
        """
        Robot dengan 2 motor DC (left dan right)
        """
        self.motor_left = motor_left_pin
        self.motor_right = motor_right_pin
        self.max_speed = max_speed
    
    def move_forward(self, speed=255):
        """Bergerak maju"""
        self.motor_left.forward(speed)
        self.motor_right.forward(speed)
    
    def move_backward(self, speed=255):
        """Bergerak mundur"""
        self.motor_left.backward(speed)
        self.motor_right.backward(speed)
    
    def turn_left(self, speed=255):
        """Berputar ke kiri"""
        self.motor_left.backward(speed)    # Motor kiri mundur
        self.motor_right.forward(speed)    # Motor kanan maju
    
    def turn_right(self, speed=255):
        """Berputar ke kanan"""
        self.motor_left.forward(speed)     # Motor kiri maju
        self.motor_right.backward(speed)   # Motor kanan mundur
    
    def stop(self):
        """Berhenti"""
        self.motor_left.stop()
        self.motor_right.stop()
```

### Kode Arduino untuk Roda Biasa

```cpp
// Definisi pin motor
const int MOTOR_LEFT_PIN1 = 2;
const int MOTOR_LEFT_PIN2 = 3;
const int MOTOR_RIGHT_PIN1 = 4;
const int MOTOR_RIGHT_PIN2 = 5;

// Fungsi untuk mengatur kecepatan motor
void setMotor(int pin1, int pin2, int speed) {
  if (speed > 0) {
    digitalWrite(pin1, HIGH);
    digitalWrite(pin2, LOW);
  } else if (speed < 0) {
    digitalWrite(pin1, LOW);
    digitalWrite(pin2, HIGH);
  } else {
    digitalWrite(pin1, LOW);
    digitalWrite(pin2, LOW);
  }
  analogWrite(pin1, abs(speed));
}

// Bergerak maju
void moveForward(int speed) {
  setMotor(MOTOR_LEFT_PIN1, MOTOR_LEFT_PIN2, speed);
  setMotor(MOTOR_RIGHT_PIN1, MOTOR_RIGHT_PIN2, speed);
}

// Bergerak mundur
void moveBackward(int speed) {
  moveForward(-speed);
}

// Berputar ke kiri
void turnLeft(int speed) {
  setMotor(MOTOR_LEFT_PIN1, MOTOR_LEFT_PIN2, -speed);
  setMotor(MOTOR_RIGHT_PIN1, MOTOR_RIGHT_PIN2, speed);
}
```

---

## 2. OMNIWHEELS (Roda Omni)

### Konsep Dasar
Omniwheel memiliki **roller kecil di sekitar perimeter roda utama**. Roda utama menggerakkan robot ke satu arah, sementara roller memberikan **slip lateral** tanpa hambatan.

**Analogi:** Seperti **kasir di toko yang sedang mendorong keranjang belanja sambil berjalan menyamping**. Keranjang bergerak maju karena dorong (motor utama), tapi roda belanja bisa slip ke samping (roller), sehingga kasir bisa bergerak miring!

### Karakteristik
- ✅ Bisa bergerak ke semua arah (maju, mundur, samping)
- ✅ Bisa bergerak diagonal
- ✅ Bisa berputar di tempat
- ❌ Lebih kompleks dari roda biasa
- ❌ Torque berkurang karena friction roller

### Setup 4 Omniwheel Robot

**Posisi Roda:**
```
  FL -------- FR
   |          |
   |  ROBOT   |
   |          |
  BL -------- BR

FL = Front Left (Depan Kiri)
FR = Front Right (Depan Kanan)
BL = Back Left (Belakang Kiri)
BR = Back Right (Belakang Kanan)
```

### Kode Implementasi - Omniwheel (Python)

```python
import math

class OmniWheelRobot:
    def __init__(self, motor_fl, motor_fr, motor_bl, motor_br):
        """
        Robot dengan 4 motor omniwheel
        motor_xx: object motor dengan method forward(), backward(), stop()
        """
        self.motor_fl = motor_fl  # Front Left
        self.motor_fr = motor_fr  # Front Right
        self.motor_bl = motor_bl  # Back Left
        self.motor_br = motor_br  # Back Right
    
    def move_omnidirectional(self, vx, vy, omega, max_speed=255):
        """
        Gerak omni-directional
        
        Args:
            vx: Kecepatan X (samping, negatif = kiri, positif = kanan)
            vy: Kecepatan Y (depan, positif = maju, negatif = mundur)
            omega: Kecepatan rotasi (positif = counterclockwise, negatif = clockwise)
            max_speed: Kecepatan maksimal motor (0-255)
        """
        
        # Kinematik omniwheel 4-roda
        # Setiap roda memiliki vektor kecepatan yang berbeda
        
        speed_fl = vy + vx + omega
        speed_fr = vy - vx - omega
        speed_bl = vy - vx + omega
        speed_br = vy + vx - omega
        
        # Normalisasi agar tidak melebihi max_speed
        speeds = [speed_fl, speed_fr, speed_bl, speed_br]
        max_val = max(abs(s) for s in speeds)
        
        if max_val > max_speed:
            speed_fl = int(speed_fl * max_speed / max_val)
            speed_fr = int(speed_fr * max_speed / max_val)
            speed_bl = int(speed_bl * max_speed / max_val)
            speed_br = int(speed_br * max_speed / max_val)
        
        # Set motor speeds
        self._set_motor_speed(self.motor_fl, speed_fl)
        self._set_motor_speed(self.motor_fr, speed_fr)
        self._set_motor_speed(self.motor_bl, speed_bl)
        self._set_motor_speed(self.motor_br, speed_br)
    
    def _set_motor_speed(self, motor, speed):
        """Helper: Set motor speed (positif maju, negatif mundur)"""
        if speed > 0:
            motor.forward(abs(speed))
        elif speed < 0:
            motor.backward(abs(speed))
        else:
            motor.stop()
    
    # Fungsi gerak dasar menggunakan fungsi omni-directional
    
    def move_forward(self, speed=200):
        """Bergerak maju"""
        self.move_omnidirectional(0, speed, 0)
    
    def move_backward(self, speed=200):
        """Bergerak mundur"""
        self.move_omnidirectional(0, -speed, 0)
    
    def move_left(self, speed=200):
        """Bergerak ke kiri"""
        self.move_omnidirectional(-speed, 0, 0)
    
    def move_right(self, speed=200):
        """Bergerak ke kanan"""
        self.move_omnidirectional(speed, 0, 0)
    
    def rotate_clockwise(self, speed=150):
        """Berputar searah jarum jam"""
        self.move_omnidirectional(0, 0, -speed)
    
    def rotate_counterclockwise(self, speed=150):
        """Berputar berlawanan jarum jam"""
        self.move_omnidirectional(0, 0, speed)
    
    def move_diagonal_forward_right(self, speed=200):
        """Bergerak diagonal (maju-kanan)"""
        self.move_omnidirectional(speed, speed, 0)
    
    def stop(self):
        """Berhenti"""
        self.motor_fl.stop()
        self.motor_fr.stop()
        self.motor_bl.stop()
        self.motor_br.stop()
```

### Kode Arduino untuk Omniwheel

```cpp
// Definisi pin PWM untuk 4 motor
const int MOTOR_FL_A = 2;
const int MOTOR_FL_B = 3;
const int MOTOR_FL_PWM = 5;

const int MOTOR_FR_A = 4;
const int MOTOR_FR_B = 6;
const int MOTOR_FR_PWM = 9;

const int MOTOR_BL_A = 7;
const int MOTOR_BL_B = 8;
const int MOTOR_BL_PWM = 10;

const int MOTOR_BR_A = 11;
const int MOTOR_BR_B = 12;
const int MOTOR_BR_PWM = 13;

struct Motor {
  int pin_a, pin_b, pin_pwm;
};

Motor motors[4] = {
  {MOTOR_FL_A, MOTOR_FL_B, MOTOR_FL_PWM},
  {MOTOR_FR_A, MOTOR_FR_B, MOTOR_FR_PWM},
  {MOTOR_BL_A, MOTOR_BL_B, MOTOR_BL_PWM},
  {MOTOR_BR_A, MOTOR_BR_B, MOTOR_BR_PWM}
};

void setMotorSpeed(int motor_idx, int speed) {
  Motor m = motors[motor_idx];
  
  if (speed > 0) {
    digitalWrite(m.pin_a, HIGH);
    digitalWrite(m.pin_b, LOW);
  } else if (speed < 0) {
    digitalWrite(m.pin_a, LOW);
    digitalWrite(m.pin_b, HIGH);
  } else {
    digitalWrite(m.pin_a, LOW);
    digitalWrite(m.pin_b, LOW);
  }
  
  analogWrite(m.pin_pwm, abs(speed));
}

void moveOmnidirectional(int vx, int vy, int omega) {
  // Kinematik omniwheel
  int speed_fl = vy + vx + omega;
  int speed_fr = vy - vx - omega;
  int speed_bl = vy - vx + omega;
  int speed_br = vy + vx - omega;
  
  // Normalisasi
  int speeds[4] = {speed_fl, speed_fr, speed_bl, speed_br};
  int max_speed = 255;
  int max_val = 0;
  
  for (int i = 0; i < 4; i++) {
    if (abs(speeds[i]) > max_val) max_val = abs(speeds[i]);
  }
  
  if (max_val > max_speed) {
    for (int i = 0; i < 4; i++) {
      speeds[i] = (speeds[i] * max_speed) / max_val;
    }
  }
  
  setMotorSpeed(0, speeds[0]); // FL
  setMotorSpeed(1, speeds[1]); // FR
  setMotorSpeed(2, speeds[2]); // BL
  setMotorSpeed(3, speeds[3]); // BR
}

void setup() {
  for (int i = 0; i < 4; i++) {
    pinMode(motors[i].pin_a, OUTPUT);
    pinMode(motors[i].pin_b, OUTPUT);
    pinMode(motors[i].pin_pwm, OUTPUT);
  }
}

void loop() {
  // Contoh: Bergerak maju
  moveOmnidirectional(0, 200, 0);
  delay(2000);
  
  // Bergerak ke kanan
  moveOmnidirectional(200, 0, 0);
  delay(2000);
  
  // Berputar
  moveOmnidirectional(0, 0, 150);
  delay(2000);
  
  // Berhenti
  moveOmnidirectional(0, 0, 0);
  delay(1000);
}
```

---

## 3. MECHANUM WHEELS

### Konsep Dasar
Mechanum wheels adalah **yang paling fleksibel**. Setiap roda memiliki **roller diagonal kecil** yang tersusun dalam pola tertentu. Kombinasi rotasi 4 roda Mechanum memungkinkan robot untuk bergerak ke **segala arah** dan **berputar** secara bersamaan.

**Analogi:** Bayangkan **4 orang penari square dance**, masing-masing berputar ke arah yang berbeda. Ketika mereka berkoordinasi dengan pola tertentu:
- Jika semua berputar **searah dan kecepatan sama** → grup bergerak maju
- Jika **diagonal berlawanan** → grup bergerak samping
- Jika **semua berputar ke luar** → grup berputar di tempat
- Kombinasi apapun → gerakan yang fleksibel!

### Karakteristik
- ✅ Bisa bergerak ke segala arah + berputar simultaneous
- ✅ **Holonomic** (dapat mencapai pose apapun)
- ✅ Presisi tinggi
- ❌ Paling kompleks
- ❌ Torque rendah (roller kecil)
- ❌ Konsumsi daya tinggi

### Pola Roda Mechanum

```
       FRONT
FL (↙ roller)  FR (↘ roller)
    \            /
     \          /
      \        /
       \      /
       /      \
      /        \
     /          \
    /            \
BL (↘ roller)  BR (↙ roller)
       BACK

Pola roller menentukan kinematik robot
```

### Kode Implementasi - Mechanum (Python)

```python
import math

class MechanumWheelRobot:
    def __init__(self, motor_fl, motor_fr, motor_bl, motor_br):
        """
        Robot dengan 4 motor Mechanum
        """
        self.motor_fl = motor_fl
        self.motor_fr = motor_fr
        self.motor_bl = motor_bl
        self.motor_br = motor_br
        self.max_speed = 255
    
    def move_mechanum(self, vx, vy, omega):
        """
        Kinematik Mechanum - Formula standar
        
        Args:
            vx: Kecepatan X (samping, - = kiri, + = kanan)
            vy: Kecepatan Y (depan, + = maju, - = mundur)
            omega: Kecepatan rotasi (angular velocity)
        
        Referensi: ROS Mechanum kinematics
        https://research.ijcaonline.org/volume113/number3/pxc3901833.pdf
        """
        
        # Mechanum kinematik (standard)
        speed_fl = vy - vx - omega
        speed_fr = vy + vx + omega
        speed_bl = vy + vx - omega
        speed_br = vy - vx + omega
        
        # Normalisasi
        speeds = [speed_fl, speed_fr, speed_bl, speed_br]
        max_val = max(abs(s) for s in speeds)
        
        if max_val > self.max_speed:
            speed_fl = int(speed_fl * self.max_speed / max_val)
            speed_fr = int(speed_fr * self.max_speed / max_val)
            speed_bl = int(speed_bl * self.max_speed / max_val)
            speed_br = int(speed_br * self.max_speed / max_val)
        
        self._set_motor_speed(self.motor_fl, speed_fl)
        self._set_motor_speed(self.motor_fr, speed_fr)
        self._set_motor_speed(self.motor_bl, speed_bl)
        self._set_motor_speed(self.motor_br, speed_br)
    
    def _set_motor_speed(self, motor, speed):
        """Set motor speed"""
        if speed > 0:
            motor.forward(abs(speed))
        elif speed < 0:
            motor.backward(abs(speed))
        else:
            motor.stop()
    
    # Gerakan dasar
    
    def move_forward(self, speed=200):
        """Bergerak maju"""
        self.move_mechanum(0, speed, 0)
    
    def move_backward(self, speed=200):
        """Bergerak mundur"""
        self.move_mechanum(0, -speed, 0)
    
    def move_left(self, speed=200):
        """Bergerak ke kiri"""
        self.move_mechanum(-speed, 0, 0)
    
    def move_right(self, speed=200):
        """Bergerak ke kanan"""
        self.move_mechanum(speed, 0, 0)
    
    def rotate_cw(self, speed=150):
        """Berputar searah jarum jam"""
        self.move_mechanum(0, 0, -speed)
    
    def rotate_ccw(self, speed=150):
        """Berputar berlawanan jarum jam"""
        self.move_mechanum(0, 0, speed)
    
    def move_and_rotate(self, vx, vy, omega, speed=150):
        """
        Gerakan simultan: lateral + maju/mundur + rotasi
        Keunggulan Mechanum!
        """
        self.move_mechanum(vx, vy, omega)
    
    def stop(self):
        """Berhenti"""
        self.motor_fl.stop()
        self.motor_fr.stop()
        self.motor_bl.stop()
        self.motor_br.stop()


# Contoh penggunaan
class SimpleMotor:
    """Mock motor untuk testing"""
    def __init__(self, name):
        self.name = name
        self.speed = 0
    
    def forward(self, speed):
        self.speed = speed
        print(f"{self.name}: Forward {speed}")
    
    def backward(self, speed):
        self.speed = -speed
        print(f"{self.name}: Backward {speed}")
    
    def stop(self):
        self.speed = 0
        print(f"{self.name}: Stop")


# Test
if __name__ == "__main__":
    robot = MechanumWheelRobot(
        SimpleMotor("FL"),
        SimpleMotor("FR"),
        SimpleMotor("BL"),
        SimpleMotor("BR")
    )
    
    print("=== Maju ===")
    robot.move_forward(200)
    
    print("\n=== Samping kanan ===")
    robot.move_right(200)
    
    print("\n=== Diagonal maju-kanan + rotasi ===")
    robot.move_and_rotate(100, 150, 80)
    
    print("\n=== Berhenti ===")
    robot.stop()
```

### Kode Arduino untuk Mechanum

```cpp
// Pin definitions
const int MOTOR_FL_A = 2;
const int MOTOR_FL_B = 3;
const int MOTOR_FL_PWM = 5;

const int MOTOR_FR_A = 4;
const int MOTOR_FR_B = 6;
const int MOTOR_FR_PWM = 9;

const int MOTOR_BL_A = 7;
const int MOTOR_BL_B = 8;
const int MOTOR_BL_PWM = 10;

const int MOTOR_BR_A = 11;
const int MOTOR_BR_B = 12;
const int MOTOR_BR_PWM = 13;

typedef struct {
  int pin_a, pin_b, pin_pwm;
} Motor;

Motor motors[4] = {
  {MOTOR_FL_A, MOTOR_FL_B, MOTOR_FL_PWM}, // 0: FL
  {MOTOR_FR_A, MOTOR_FR_B, MOTOR_FR_PWM}, // 1: FR
  {MOTOR_BL_A, MOTOR_BL_B, MOTOR_BL_PWM}, // 2: BL
  {MOTOR_BR_A, MOTOR_BR_B, MOTOR_BR_PWM}  // 3: BR
};

void setMotorSpeed(int motor_idx, int speed) {
  Motor m = motors[motor_idx];
  
  if (speed > 0) {
    digitalWrite(m.pin_a, HIGH);
    digitalWrite(m.pin_b, LOW);
  } else if (speed < 0) {
    digitalWrite(m.pin_a, LOW);
    digitalWrite(m.pin_b, HIGH);
  } else {
    digitalWrite(m.pin_a, LOW);
    digitalWrite(m.pin_b, LOW);
  }
  
  analogWrite(m.pin_pwm, abs(speed));
}

void moveMechanum(int vx, int vy, int omega) {
  // Mechanum kinematik
  int speed_fl = vy - vx - omega;
  int speed_fr = vy + vx + omega;
  int speed_bl = vy + vx - omega;
  int speed_br = vy - vx + omega;
  
  // Normalisasi
  int speeds[4] = {speed_fl, speed_fr, speed_bl, speed_br};
  int max_speed = 255;
  int max_val = 0;
  
  for (int i = 0; i < 4; i++) {
    if (abs(speeds[i]) > max_val) max_val = abs(speeds[i]);
  }
  
  if (max_val > max_speed) {
    for (int i = 0; i < 4; i++) {
      speeds[i] = (speeds[i] * max_speed) / max_val;
    }
  }
  
  for (int i = 0; i < 4; i++) {
    setMotorSpeed(i, speeds[i]);
  }
}

void setup() {
  Serial.begin(9600);
  for (int i = 0; i < 4; i++) {
    pinMode(motors[i].pin_a, OUTPUT);
    pinMode(motors[i].pin_b, OUTPUT);
    pinMode(motors[i].pin_pwm, OUTPUT);
  }
}

void loop() {
  // Sequence test
  
  // Maju
  Serial.println("Moving forward...");
  moveMechanum(0, 200, 0);
  delay(2000);
  
  // Kanan
  Serial.println("Moving right...");
  moveMechanum(200, 0, 0);
  delay(2000);
  
  // Diagonal + Rotasi
  Serial.println("Diagonal forward-right + rotate...");
  moveMechanum(150, 150, 100);
  delay(2000);
  
  // Berhenti
  moveMechanum(0, 0, 0);
  delay(1000);
}
```

---

## 4. PERBANDINGAN DAN PEMILIHAN

### Tabel Perbandingan

| Aspek | Roda Biasa | Omniwheel | Mechanum |
|-------|-----------|-----------|----------|
| **Gerak Maju/Mundur** | ✅ Optimal | ✅ Baik | ✅ Baik |
| **Gerak Lateral** | ❌ Tidak bisa | ✅ Bisa | ✅ Bisa |
| **Rotasi** | ✅ Bisa | ✅ Bisa | ✅ Bisa |
| **Kombinasi Gerakan** | ❌ Tidak | ⚠️ Terbatas | ✅ Penuh (Holonomic) |
| **Kompleksitas Kode** | ⭐ Sangat Mudah | ⭐⭐ Sedang | ⭐⭐⭐ Kompleks |
| **Konsumsi Daya** | ⭐ Rendah | ⭐⭐ Sedang | ⭐⭐⭐ Tinggi |
| **Torque/Kekuatan** | ✅ Tinggi | ⚠️ Sedang | ❌ Rendah |
| **Harga** | $ Murah | $$ Sedang | $$$ Mahal |
| **Maintenance** | ⭐ Mudah | ⭐⭐ Sedang | ⭐⭐⭐ Kompleks |

### Rekomendasi Penggunaan

**Gunakan RODA BIASA jika:**
- ✅ Robot hanya perlu bergerak maju/mundur (conveyor, transportir lurus)
- ✅ Torque/kekuatan sangat penting
- ✅ Budget terbatas
- ✅ Ruang tidak terbatas (bisa berputar)

**Gunakan OMNIWHEEL jika:**
- ✅ Robot perlu bergerak ke semua arah (warehouse picker)
- ✅ Torque masih penting
- ✅ Ruang terbatas (minimal turning radius)
- ✅ Budget menengah

**Gunakan MECHANUM jika:**
- ✅ Robot perlu gerakan **sangat fleksibel**
- ✅ Harus bergerak sambil berputar (RoboCup, soccer robot)
- ✅ Presisi dan kontrol sangat penting
- ✅ Budget tidak masalah
- ✅ Ruang sangat terbatas

---

## 5. TIPS IMPLEMENTASI

### 1. Calibration Motor
```python
# Semua motor harus memiliki kecepatan identik pada PWM yang sama
def calibrate_motors(robot):
    """Fungsi untuk testing kalibrasi motor"""
    for speed in [100, 150, 200, 255]:
        print(f"\nTest speed {speed}:")
        robot.move_forward(speed)
        time.sleep(1)
        
        # Amati apakah robot bergerak lurus
        # Jika belok, catat motor mana yang lebih cepat
        robot.stop()
        time.sleep(0.5)
```

### 2. PID Controller untuk Presisi
```python
class PIDMotor:
    """Motor dengan kontrol PID"""
    def __init__(self, name, kp=0.1, ki=0.01, kd=0.05):
        self.name = name
        self.kp = kp
        self.ki = ki
        self.kd = kd
        self.integral = 0
        self.last_error = 0
    
    def calculate_pid(self, target_speed, actual_speed):
        error = target_speed - actual_speed
        self.integral += error
        derivative = error - self.last_error
        
        output = (self.kp * error + 
                  self.ki * self.integral + 
                  self.kd * derivative)
        
        self.last_error = error
        return output
```

### 3. Safety Limits
```python
class SafeRobot:
    """Robot dengan safety checks"""
    def __init__(self, *args):
        self.robot = MechanumWheelRobot(*args)
        self.max_speed = 200
        self.timeout = 5.0  # Stop otomatis setelah 5s
        self.last_command_time = 0
    
    def move_safe(self, vx, vy, omega):
        """Gerak dengan safety checks"""
        import time
        
        # Limit kecepatan
        max_val = max(abs(vx), abs(vy), abs(omega))
        if max_val > self.max_speed:
            scale = self.max_speed / max_val
            vx, vy, omega = vx*scale, vy*scale, omega*scale
        
        self.robot.move_mechanum(vx, vy, omega)
        self.last_command_time = time.time()
    
    def check_timeout(self):
        """Stop jika timeout"""
        import time
        if time.time() - self.last_command_time > self.timeout:
            self.robot.stop()
```

---

## 6. CHEAT SHEET

### Untuk Roda Biasa
```python
robot.move_forward()     # Maju
robot.move_backward()    # Mundur
robot.turn_left()        # Berputar kiri
robot.turn_right()       # Berputar kanan
```

### Untuk Omniwheel
```python
robot.move_forward()               # Maju
robot.move_backward()              # Mundur
robot.move_left()                  # Kiri
robot.move_right()                 # Kanan
robot.rotate_counterclockwise()    # Putar CCW
robot.rotate_clockwise()           # Putar CW
robot.move_diagonal_forward_right()  # Diagonal
```

### Untuk Mechanum
```python
robot.move_forward()               # Maju
robot.move_backward()              # Mundur
robot.move_left()                  # Kiri
robot.move_right()                 # Kanan
robot.rotate_cw()                  # Putar CW
robot.rotate_ccw()                 # Putar CCW
robot.move_and_rotate(vx, vy, omega)  # Kombinasi apapun!
```

---

## Referensi

1. **Mechanum Wheel Kinematics**: 
   - Wang et al. "Motion Control of Omnidirectional Wheeled Mobile Robot"
   
2. **Omniwheel Dynamics**:
   - Kim, D.W., et al. "Omnidirectional Mobile Robot Design"

3. **Robot Dynamics**:
   - Murray, Richard M., et al. "A Mathematical Introduction to Robotic Manipulation"

---

## Lisensi & Notes
Modul ini dibuat untuk pembelajaran robotika. Setiap implementasi harus disesuaikan dengan hardware spesifik dan library yang tersedia (ROS, PyTorch, Arduino, dll).

**Happy Coding! 🤖**

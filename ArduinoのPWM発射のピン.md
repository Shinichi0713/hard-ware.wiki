
Arduino Uno などにある **ピン番号の横に「\~」チルダマークがついているピン** は、
**PWM（Pulse Width Modulation = パルス幅変調）出力ができるピン** を意味します。

---

## 1️⃣ 通常のデジタルピン

* `digitalWrite(pin, HIGH/LOW)` で **ON/OFF（5V/0V）** の出力しかできない
* アナログ的な値（中間の3Vとか2Vとか）は出せない

---

## 2️⃣ 「\~」つきのPWMピン

* `analogWrite(pin, value)` を使って **0〜255 の値** を出力できる

  * 内部的には電圧を変えているわけではなく、ON/OFF の比率（デューティ比）を高速で切り替えて疑似的に中間電圧を実現している
  * 例: `analogWrite(ledPin, 128)` → 50% のデューティ比で点滅 → 平均すると約 2.5V 相当の明るさになる
* Uno では以下のピンが PWM 出力可能

  ```
  3, 5, 6, 9, 10, 11
  ```

---

## 3️⃣ 実際の使い方例

### LED の明るさを変える

```cpp
int ledPin = 9; // ~マークのあるピンを使用

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  for (int i = 0; i <= 255; i++) {
    analogWrite(ledPin, i); // 明るさを徐々に上げる
    delay(10);
  }
  for (int i = 255; i >= 0; i--) {
    analogWrite(ledPin, i); // 明るさを徐々に下げる
    delay(10);
  }
}
```

---

## 4️⃣ 応用例

* LED の調光
* モータの回転速度制御（PWM → モータドライバへ入力）
* サーボ制御（専用ライブラリを使うが内部ではPWM的な信号）
* オーディオ出力など

---

🔑 **まとめ**

* **\~付きピン = PWM対応ピン**
* `analogWrite()` が使える → 中間の出力ができる
* **\~なしピン = ON/OFF だけ**


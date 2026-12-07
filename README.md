# Sterowanie silnikiem DC z potencjometru (Arduino UNO + L293D + 9V)

Prosty projekt na Arduino UNO sterujący prędkością obrotową oraz kierunkiem pracy silnika prądu stałego (DC) za pomocą potencjometru (działającego jak przepustnica) oraz mostka H **L293D**. Zasilanie silnika zostało rozdzielone od zasilania logiki i podłączone do osobnej baterii 9V ze wspólną masą (`GND`).

## Założenia działania

* **Środek potencjometru (ok. `0%`)** – brak pracy silnika (`PWM = 0`, oba wejścia kierunku w stanie `LOW`). Zastosowano martwą strefę (`abs(procent) < 3`), aby uniknąć przypadkowego drgania silnika w położeniu neutralnym.
* **Obrót w jedną stronę (`> 0%` do `100%`)** – płynne zwiększanie wypełnienia sygnału PWM (`0`–`255`) przy stałej polaryzacji wejść sterujących kierunkiem.
* **Obrót w przeciwną stronę (`< 0%` do `-100%`)** – odwrócenie kierunku obrotów przez zmianę stanów logicznych na wejściach sterujących oraz płynne sterowanie PWM (`0`–`255`).
* **Osobne zasilanie silnika** – silnik zasilany jest z baterii 9V przez pin `VCC2` układu L293D, natomiast logika mostka, potencjometr i mikrokontroler pracują na `5V` z Arduino przy zachowaniu wspólnej masy.

## Wykaz elementów

* **Arduino UNO**
* **Mostek H L293D**
* **Silnik DC**
* **Potencjometr** (odczyt na `A0`)
* **Bateria 9V** (zasilanie części wykonawczej / silnika)
* Przewody połączeniowe

## Podłączenie (okablowanie)

### Zasilanie i wspólna masa
* **Bateria 9V (`+`)** -> pin `8` (`VCC2`) na L293D (zasilanie silnika, bez rezystora)
* **Bateria 9V (`-`)** -> `GND` na Arduino
* **Piny `GND` na L293D** -> wspólna masa (`GND` Arduino / minus baterii 9V)
* **Arduino `5V`** -> pin `16` (`VCC1`) na L293D (zasilanie logiki mostka) oraz jeden skrajny pin potencjometru

### Sterowanie i sygnały
* **Arduino pin `~9` (PWM)** -> pin `1` (`Enable 1,2`) na L293D
* **Arduino pin `7`** -> pin `2` (`Input 1`) na L293D (`kierunek1`)
* **Arduino pin `8`** -> pin `7` (`Input 2`) na L293D (`kierunek2`)
* **Silnik DC** -> wyjścia `Output 1` (pin `3`) oraz `Output 2` (pin `6`) na L293D
* **Potencjometr** -> skrajne piny do `5V` i `GND`, środkowy pin (suwak) do `A0` na Arduino

## Kod programu (Arduino C++)

```cpp
const int pinPotencjometru = A0;
const int silnikPWM = 9;
const int kierunek1 = 7;
const int kierunek2 = 8;

void setup() {
  Serial.begin(9600);

  pinMode(silnikPWM, OUTPUT);
  pinMode(kierunek1, OUTPUT);
  pinMode(kierunek2, OUTPUT);
}

void loop() {
  int odczyt = analogRead(pinPotencjometru);

  // Zakres od -100% do 100% (0% oznacza brak pracy silnika)
  int procent = map(odczyt, 0, 1023, -100, 100);

  // Martwa strefa na srodku, zeby silnik nie ruszal przy lekkim drganiu
  if (abs(procent) < 3) {
    procent = 0;
  }

  // Przeliczenie wartosci bezwzglednej na wypelnienie impulsu PWM (0 - 255)
  int pwm = map(abs(procent), 0, 100, 0, 255);

  if (procent < 0) {
    // Obroty w jedna strone
    digitalWrite(kierunek1, LOW);
    digitalWrite(kierunek2, HIGH);
  }
  else if (procent > 0) {
    // Obroty w druga strone
    digitalWrite(kierunek1, HIGH);
    digitalWrite(kierunek2, LOW);
  }
  else {
    // Brak pracy silnika
    digitalWrite(kierunek1, LOW);
    digitalWrite(kierunek2, LOW);
    pwm = 0;
  }

  // Ustawienie dlugosci impulsu PWM na wejsciu Enable 1,2 mostka L293D
  analogWrite(silnikPWM, pwm);

  Serial.print("Przepustnica: ");
  Serial.print(procent);
  Serial.print("% | PWM: ");
  Serial.println(pwm);

  delay(50);
}

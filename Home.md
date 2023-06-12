# Arduino biblioteka za DS18B20 senzor

Ova biblioteka omogućava jednostavno korišćenje DS18B20 senzora temperature bez korišćenja postojećih biblioteka. Uz pomoć ove biblioteke, možete lako čitati temperaturu sa DS18B20 senzora i koristiti je u vašim Arduino projektima.

## Instalacija

1. Preuzmite najnoviju verziju biblioteke kao ZIP arhivu sa [ovde](link ka zip arhivi).
2. Otvorite Arduino IDE.
3. Idite na "Sketch" -> "Include Library" -> "Add .ZIP Library".
4. Izaberite preuzetu ZIP arhivu biblioteke.
5. Biblioteka će biti instalirana i spremna za upotrebu.

## Uključivanje biblioteke

Da biste koristili DS18B20 biblioteku u vašem Arduino kodu, uključite je na sledeći način:

```cpp
#include <DS18B20.h>
```

## Kreiranje objekta DS18B20 senzora

Da biste koristili DS18B20 senzor, prvo morate kreirati objekat DS18B20 klase. Prilikom kreiranja objekta, treba specificirati broj pina na kojem je senzor priključen. Na primer:

```cpp
DS18B20 ds18b20(2);
```

U ovom primeru, DS18B20 senzor je priključen na pin 2.

## Inicijalizacija senzora

Pre nego što možete čitati temperaturu sa senzora, potrebno je inicijalizovati senzor pozivom metode `init()`. Na primer:

```cpp
ds18b20.init();
```

## Čitanje temperature

Da biste pročitali temperaturu sa DS18B20 senzora, možete koristiti metode `getTemperaturaC()` i `getTemperaturaF()`. Metoda `getTemperaturaC()` vraća temperaturu u Celzijusima, dok metoda `getTemperaturaF()` vraća temperaturu u Farenhajtima. Na primer:

```cpp
float temperaturaC = ds18b20.getTemperaturaC();
float temperaturaF = ds18b20.getTemperaturaF();
```

## Postavljanje rezolucije senzora

Rezolucija senzora određuje preciznost merenja temperature. Možete postaviti rezoluciju senzora pozivom metode `postaviRezoluciju()` i prosleđivanjem vrednosti rezolucije u bitima (9-12). Na primer:

```cpp
ds18b20.postaviRezoluciju(10);
```

## Postavljanje alarmne temperature

Možete postaviti alarmnu temperaturu senzora pozivom metode `postaviAlarmnuTemperaturu()` i prosleđivanjem vrednosti alarmne temperature. Na primer:

```cpp
ds18b20.postaviAlarmnuTemperaturu(25.0);
```

## Provera aktiviranog alarma

Možete proveriti da li je alarm aktiviran na senzoru pozivom metode `jeAlarmAktiviran()`. Metoda će vratiti `true` ako je alarm aktivan, ili `false` ako nije. Na primer:

```cpp
bool alarmAktivan = ds18b20.jeAlarmAktiviran();
```

## Onemogućavanje/omogućavanje parazitnog napajanja

DS18B20 senzor podržava parazitno napajanje, gde je senzor napajan putem jednog pina. Možete onemogućiti ili omogućiti parazitno napajanje pozivanjem metoda `onemoguciParazitnoNapajanje()` i `dozvoliParazitnoNapajanje()`. Na primer:

```cpp
ds18b20.onemoguciParazitnoNapajanje();
```

```cpp
ds18b20.dozvoliParazitnoNapajanje();
```

## Spremanje i učitavanje postavki

Biblioteka podržava spremanje postavki (rezolucija, alarmna temperatura) u EEPROM memoriju mikrokontrolera, tako da se postavke mogu očuvati nakon resetovanja mikrokontrolera. Spremanje postavki se vrši pozivom metode `sacuvajPostavke()`, dok se učitavanje postavki vrši pozivom metode `ucitajPostavke()`. Na primer:

```cpp
ds18b20.sacuvajPostavke();
```

```cpp
ds18b20.ucitajPostavke();
```

## Primer koda

Ovde je primer koda koji demonstrira osnovnu upotrebu DS18B20 biblioteke:

```cpp
#include <DS18B20.h>

#define DS18B20_PIN 2

DS18B20 ds18b20(DS18B20_PIN);

void setup() {
  Serial.begin(9600);
  ds18b20.init();
}

void loop() {
  float temperaturaC = ds18b20.getTemperaturaC();
  float temperaturaF = ds18b20.getTemperaturaF();

  Serial.print("Temperatura u C: ");
  Serial.println(temperaturaC);
  Serial.print("Temperatura u F: ");
  Serial.println(temperaturaF);

  delay(1000);
}
```

## Autor

Biblioteka je razvijena od strane Radenka Bogdanovica.

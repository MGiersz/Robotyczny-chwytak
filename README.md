# Robotyczny chwytak

Chwytak na Arduino Uno sterowany ruchem palców. Projekt wykonany w ramach studiów, z wykorzystaniem gotowych podzespołów.

Film z budowy: [Robotyczny chwytak – proces tworzenia](https://www.youtube.com/watch?v=RQqSPHZa0WY)

## Jak to działa

Chwytakiem steruje pięć czujników podczerwieni (IR). Gdy czujnik wykryje palec, odpowiedni serwomechanizm obraca się o jeden stopień co 10 ms, aż do ustawionej granicy.

- Cztery czujniki odpowiadają za ruch w lewo, w prawo, w górę i w dół.
- Piąty otwiera chwytak. Po zabraniu palca chwytak sam się zamyka.

## Podzespoły

- Arduino Uno
- 3 serwomechanizmy SG-90
- 5 odbiciowych czujników IR

## Podłączenie

| Pin | Element |
|---|---|
| 2 | czujnik: prawo |
| 3 | czujnik: lewo |
| 4 | czujnik: góra |
| 5 | czujnik: dół |
| 6 | czujnik: chwytanie |
| 9 | serwo: lewo/prawo |
| 10 | serwo: góra/dół |
| 11 | serwo: chwytak |

## Uruchomienie

Otwórz `robocik.ino` w Arduino IDE, wybierz płytkę Arduino Uno i wgraj program. Biblioteka `Servo` jest dostępna w Arduino IDE.

[Українською](#українською) · [English](#english)

## Українською

### Що рахує гра

Корабель летить під тяжінням Юпітера й усіх чотирьох супутників одночасно. Самі супутники рухаються за своїми орбітами. Тому
переліт — не пряма лінія, а вдалий момент: треба вийти так, щоб зустрітися із ціллю, коли вона прилетить у ту саму точку.

### Δv — головна валюта

**Δv** показує, наскільки корабель ще може змінити свою швидкість, у м/с. На старті це близько 6 500 м/с для маршового двигуна.
Переліт від Ганімеда до Каллісто з виходом на орбіту коштує приблизно 2 100 м/с. Перед стартом дивись на рядок «After known burns»:
там те, що лишиться.

### Програма

Програма — це список кроків «умова → дія». Комп'ютер на старті пам'ятає 8 кроків, після покращень 12 і 16. Типовий переліт:

1. імпульс відльоту у визначений час;
2. корекція курсу через добу або раніше;
3. очікування входу у сферу впливу цілі;
4. гальмування в найнижчій точці;
5. вирівнювання орбіти.

Програму можна скласти й самому кнопкою **BUILD PROGRAM MANUALLY**.

### Політ до уламка біля іншого супутника

- **Без покращення комп'ютера:** спершу лети до супутника, потім плануй зближення з його орбіти.
- **З 12 кроками пам'яті:** одна програма робить усе. Після прибуття комп'ютер сам рахує зближення, бо наперед місце уламка точно не
  вгадати.

### Утримання позиції

Біля уламка програма тримає корабель на відстані 1 км. Якщо він відійшов надто далеко, програма зупиниться й попросить спланувати
зближення знову.

### Коли щось не так

- **Collision course** — курс веде в поверхню. Після відльоту це може виправити корекція; якщо попередження лишилося після неї, дій.
- **Program halted** — програма стала. PLAN пише причину; усунь її та натисни **CONTINUE**.
- **Avionics** чи живлення не працюють — керування немає, доки не полагодиш. Ремонт руками можливий і без комп'ютера.

## English

### What the game computes

The ship flies under the gravity of Jupiter and all four moons at once, and the moons move along their own orbits. So a transfer is
not a straight line but good timing: you leave so as to meet the target when it reaches the same point.

### Δv is the main currency

**Δv** says how much the ship can still change its speed, in m/s. You start with about 6 500 m/s for the main engine. A transfer from
Ganymede to Callisto, including capture into orbit, costs about 2 100 m/s. Before leaving, read the "After known burns" line: that is
what will remain.

### The program

A program is a list of "condition → action" steps. The computer remembers 8 steps at the start, 12 and 16 after upgrades. A typical
transfer:

1. a departure burn at a set time;
2. a course correction a day later or sooner;
3. waiting to enter the target's sphere of influence;
4. a capture burn at the lowest point;
5. trimming the orbit.

You can also write one yourself with **BUILD PROGRAM MANUALLY**.

### Flying to a wreck around another moon

- **Without a computer upgrade:** fly to the moon first, then plan the approach from its orbit.
- **With 12 steps of memory:** one program does it all. On arrival the computer works out the approach itself, because nobody can say
  in advance exactly where the wreck will be.

### Holding position

Beside a piece the program keeps the ship 1 km away. If the ship has drifted too far, the program stops and asks you to plan the
approach again.

### When something is wrong

- **Collision course** — the course leads into the surface. Right after departure a correction may fix it; if the warning stays after
  that, act.
- **Program halted** — the program has stopped. PLAN gives the reason; fix it and press **CONTINUE**.
- **Avionics** or power are out — no control until you repair them. Repairs by hand work without the computer.

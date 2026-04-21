> # ⚠️ **ВНИМАНИЕ**  
> # Всё, что здесь пишется — это чисто мои эксперименты и издевательства над моим “жертвенным” AD5X. А значит возможно оно вам не надо.
> Это не гайд, а лишь личный опыт и информационный материал для общего развития.  
> Всё описанное может навредить вашему принтеру ибо всё ещё в разработке и постоянно допиливается.  
> Все действия вы выполняете на свой страх и риск.  
> В тексте может быть много орфографических и пунктуационных ошибок, ибо мне лень ещё и это соблюдать.  
> UPD: После обновления принтера, похоже, происходит перезапись файла `printer.base.cfg`, так что все действия придётся повторять заново.

# 1. Основная информация

## 1.1. Касательно инфы от FlashForge и моего решения
По уверениям техподдержки FlashForge, у AD5X нет возможности подключения дополнительных вентиляторов к разъёму PLA_fan (ну, они мне так сказали). Однако моё желание реализовать данную фичу и понимание того, что всё должно работать, пересилили их попытки меня убедить. И, как оказалось, реализовать это проще простого — и с этим справится даже ваша кошка за дополнительную вкусняшку. Собственно, поэтому эта страница и появилась.

## 1.2. Кому это может пригодится и зачем
Данная информация предназначена для тех, кто остаётся на стоковой прошивке, а также для таких же, как я, любителей поковыряться своими шелудивыми лапками там, куда лучше не лезть. Для остальных существует прекрасный [Z-Mod](https://wiki.zmod.link/ru/), в котором это, вроде бы, и так работает. Сам PLA_fan можно использовать как для бокового обдува моделей, так и для рециркуляции, но лично я сделал рециркуляцию напрямую от блока и вывел кнопку включения на боковую панель своей зашивки, поэтому такой вариант тут рассматривать не буду, но если нужно будет, могу подсказать, как это реализовать.

<img width="288" height="640" alt="photo_5411135632043610879_y" src="https://github.com/user-attachments/assets/04dbb968-a527-4bc5-926c-92180eb3fb81" />

# 2. Подготовка и остальная дичь

## 2.1. Подготовка
Для начала вам нужно:
1. Приобрести сам пропеллер 12032 и подключить его (я брал [этот](https://ozon.ru/t/lwJ2ZaN)).
2. Надыбать на просторах интернета кожух — можно купить готовый от самих FlashForge либо распечатать. Чуть позже залью свой.
3. "Выкачать" файл `printer.base.cfg` по инструкции ниже.
### 2.1.1. Инструкция по "выкачиванию" `printer.base.cfg` через флешку и инженерное меню
1. Втыкаем флешку
<img width="640" height="288" alt="1" src="https://github.com/user-attachments/assets/78ac7b43-db14-40ce-8ede-924c3284cdf3" />  

2. Заходим сюды, нажимаем на "Информация об устройстве" и держим пока не откроется меню (хз сколько там секунд держать)
<img width="640" height="288" alt="2" src="https://github.com/user-attachments/assets/8ad78370-4605-49cc-a1c5-3a823644b941" />

3. После открытия инженерного меню переходим на вкладку "Test"
<img width="640" height="288" alt="3" src="https://github.com/user-attachments/assets/a5c03d99-91aa-426b-8349-2e4cbbe8d9c7" />

4. На вкладке тест жмакаем "get"
<img width="640" height="288" alt="4" src="https://github.com/user-attachments/assets/429993ff-5492-4610-b669-edaf028aa006" />

5. После того как принтер скинет файлы, вытаскиваем флешку и идём к компьютеру.

# 3. Простой вариант реализации работы PLA_fan без большого количества воды и ненужной вам инфы
Открываем наш `printer.base.cfg` и погнали но перед этим лучше сделайте резервную копию файла.   
UPD: После обновления принтера, похоже, происходит перезапись файла `printer.base.cfg`, так что все действия придётся повторять заново.

Для понимания
1. `fanM106` - это кулер в голове принтера
2. `chamber_fan` - это наш родной боковой обдув подключенный на `PLA_fan`

## 3.1 Убираем комментарии с нашего кулька
Наш `PLA_fan` сидит на пине `PB7` и в нашем файле `printer.base.cfg` есть такие строчки

```ini
#[fan_generic chamber_fan]
#pin:PB7
#hardware_pwm:False
```
мы просто убираем все # чтобы получить такой код

```ini
[fan_generic chamber_fan]
pin:PB7
hardware_pwm:False
```

## 3.2. Заменяем макросы `M106` и `M107`

В самом коде уже есть эти макросы, и они относительно работают, если также убрать `# ` со строк, отвечающих за наш `chamber_fan`, но мне они абсолютно не нравятся, и я не буду объяснять почему, ибо мне лень, поэтому просто меняем код `M106`

```ini
[gcode_macro M106]
gcode:
  {% if 'S' in params %}
    {% set speed = params['S']|float %}
  {% else %}
    {% set speed = 255.0|float%}
  {% endif %}
  {% if 'T' in params %}
    {% set index = params['T']|int %}
  {% endif %}
  {% if 'P' in params %}
    {% set index = params['P']|int %}
  {% endif %}
  {% if index == 101 %}
      SET_FAN_SPEED FAN=chamber_fan SPEED={speed/255.0}
  {% elif index == 2 %}
  #    SET_FAN_SPEED FAN=chamber_fan SPEED={speed/255.0}
  {% elif index == 102 %}
      
  {% else %}
   #   SET_FAN_SPEED FAN=fanM106 SPEED={speed/255.0}
  {% endif %}
```

на этот 

```ini
[gcode_macro M106]
gcode:
  {% set s = params.S|default(0)|float / 255.0 %}
  {% set p = params.P|default(0)|int %}

  {% if p == 2 %}
      SET_FAN_SPEED FAN=chamber_fan SPEED={s}
  {% else %}
      SET_FAN_SPEED FAN=fanM106 SPEED={s}
  {% endif %}
```

Пояснение по `M107`. FlashPrint и Orca Slicer, вроде как, не отправляют эту команду в файлах печати (перебрал весь G-code файл, но не нашёл её там), а вот при отмене печати через экран как раз-таки срабатывает эта команда (проверял, добавив в `M107` включение LED-ленты — это сработало только при отмене печати с экрана). Больше нигде я её пока не обнаружил, но на всякий случай заменим её код

```ini
[gcode_macro M107]
gcode:
  {% if 'T' in params %}
    {% set index = params['T']|int %}
  {% endif %}
  {% if 'P' in params %}
    {% set index = params['P']|int %}
  {% endif %}
  {% if index == 101 %}
  #    SET_FAN_SPEED FAN=chamber_fan SPEED=0.0
  {% elif index == 2 %}
  #    SET_FAN_SPEED FAN=chamber_fan SPEED=0.0
  {% else %}
      SET_FAN_SPEED FAN=fanM106 SPEED=0.0
  {% endif %}
```

на этот код

```ini
[gcode_macro M107]
gcode:
  {% set p = params.P|default(0)|int %}

  {% if p == 2 %}
      SET_FAN_SPEED FAN=chamber_fan SPEED=0
  {% else %}
      SET_FAN_SPEED FAN=fanM106 SPEED=0
  {% endif %}
```

сохраняем и через флешку записываем обратно в принтер. В пункте 4 инструкции вместо `get` жмем `put` и перезагружаем принтер.

<img width="640" height="288" alt="5" src="https://github.com/user-attachments/assets/1d18eac5-7165-42a6-afcc-35a9044344d1" />



Поздравляю, теперь у вас есть более-менее рабочая версия бокового обдува, и вы можете спокойно выставлять в слайсере нужную вам скорость кулька и радоваться.

<img width="731" height="584" alt="6" src="https://github.com/user-attachments/assets/28ae9da5-e9d8-493b-9079-880002c24d85" />


# 4. Продвинутый вариант управления кулером на PLA_fan и немного про fanM106 (кулер в голове)

Тут уже будут расписаны мои мелкие модификации логики бокового обдува. Меня очень сильно бесило, что кулер стартовал сразу с заданных скоростей, и я решил сделать для него плавный пуск и плавное выключение, используя `ramp` и впоследствии добавив `kickstart`. Нужно ли это вам решайте сами.

Напоминаю
1. `fanM106` - это кулер в голове принтера
2. `chamber_fan` - это наш родной боковой обдув подключенный на `PLA_fan`

## 4.1 Делаем плавный набор и сброс скоростей (теперь с мелкими пояснениями)

### 4.1.1 `M106`— ПЕРЕНАПРАВЛЕНИЕ ВЕНТИЛЯТОРОВ + RAMP ЛОГИКА
Полный код, а дальше пояснение кому нужно

```ini
[gcode_macro M106]
variable_chamber_target: 0.0

gcode:
  {% set s = params.S|default(255)|float / 255.0 %}
  {% set p = params.P|default(params.T|default(0))|int %}

  {% if p == 2 %}
      SET_GCODE_VARIABLE MACRO=M106 VARIABLE=chamber_target VALUE={s}
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.01
  {% else %}
      SET_FAN_SPEED FAN=fanM106 SPEED={s}
  {% endif %}
```

Пояснение кода
1. Переменная состояния

```ini
variable_chamber_target: 0.0
```
хранит “целевую скорость” для нашего вентилятора

2. Обработка скорости (S)

```ini
{% set s = params.S|default(255)|float / 255.0 %}
```
что происходит:

-берём S из команды `M106`  
-если нет → считаем `255`  
-переводим в диапазон `0.0–1.0`  

3. Определение вентилятора `(P / T)`

```ini
{% set p = params.P|default(params.T|default(0))|int %}
```
логика:

-если есть `P` → используем его  
-иначе если есть `T` → используем его  
-иначе → `0`

По идее это даёт совместимость с разными слайсерами

4. Разделение логики

```ini
{% if p == 2 %}
```
ключевой момент:

* `P=2` → наш вентилятор (chamber_fan)
* `всё остальное` → обычный вентилятор (fanM106)

5. ВЕТКА 1: CHAMBER FAN (P=2)

```ini
SET_GCODE_VARIABLE MACRO=M106 VARIABLE=chamber_target VALUE={s}
UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.01
```

Что происходит:
1. Сохраняем цель
```ini
chamber_target = s
```
-задаём, к какой скорости нужно прийти

2. Запускаем `ramp`
```ini
ramp_chamber_fan
```
отдельный цикл:  
-постепенно меняет скорость  
-делает это плавно  

Важно:  
-вентилятор НЕ меняется напрямую  
-он всегда идёт через ramp  

6. ВЕТКА 2: ОБЫЧНЫЙ ВЕНТИЛЯТОР

```ini
SET_FAN_SPEED FAN=fanM106 SPEED={s}
```

Что происходит:  
-скорость применяется сразу  

без:
-`ramp`  
-задержек  
-промежуточных шагов  

ЗАЧЕМ ТАК СДЕЛАНО  

`fanM106` (быстрый пуск):  

-нужен мгновенный отклик  
-используется для охлаждения модели  

`chamber_fan` (медленный пуск):  
 
-важна стабильность  
-нельзя делать резкие изменения  
-нужен плавный `airflow`  

### 4.1.2 `M107` — КОРРЕКТНОЕ ВЫКЛЮЧЕНИЕ ВЕНТИЛЯТОРОВ (Вряд ли надо, но пусть будет)

Внятно поясню... Как я обнаружил, FlashPrint и Orca Slicer по завершению отправляют в G-Code не `M107`, а `M106 S0` и `M106 P2 S0`. Капать дальше смысла не вижу, ибо для страховки всё же делаем нормальный `M107`
Просто втыкаем этот код и не задаём тупых вопросов!!!

```ini
[gcode_macro M107]
gcode:
  {% set p = params.P|default(0)|int %}

  {% if p == 2 %}
      SET_GCODE_VARIABLE MACRO=M106 VARIABLE=chamber_target VALUE=0
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.01
  {% else %}
      SET_FAN_SPEED FAN=fanM106 SPEED=0
  {% endif %}
```

### 4.1.3 `ramp_chamber_fan` — ПЛАВНОЕ УПРАВЛЕНИЕ БОКОВЫМ ВЕНТИЛЯТОРОМ

Тут мы реализуем сам `ramp` для плавного изменения скоростей кулера
Всё так же код и после пояснение (код вставляем сразу после кода `M107` чтобы получилась такая структура)
<img width="661" height="930" alt="image" src="https://github.com/user-attachments/assets/edafe0ca-6051-4ab8-b5b3-d752fa5d8da4" />

Сам код:
```ini
[delayed_gcode ramp_chamber_fan]
gcode:
  {% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
  {% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}

  #kickstart (если стоит 0 и нужно запустить)
  {% if current < 0.01 and target > 0 %}
    SET_FAN_SPEED FAN=chamber_fan SPEED=0.45
    {% set current = 0.45 %}
  {% endif %}

  {% set step = 0.05 %}

  {% if current > target %}
      {% set new = [current - step, target]|max %}
  {% elif current < target %}
      {% set new = [current + step, target]|min %}
  {% else %}
      {% set new = target %}
  {% endif %}

  SET_FAN_SPEED FAN=chamber_fan SPEED={new}

  {% if new != target %}
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.05
  {% endif %}
```
Пояснение:
1. Получение текущей скорости:

```ini
{% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
```

-берём текущую скорость вентилятора

`default(0)` защищает от:

* ошибок при старте
* отсутствующего значения

2. Получение целевой скорости:

```ini
{% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}
```

- это значение задаётся через `M106 P2`

- именно сюда вентилятор должен прийти

3. `KICKSTART` (ОЧЕНЬ ВАЖНО)

```ini
{% if current < 0.01 and target > 0 %}
  SET_FAN_SPEED FAN=chamber_fan SPEED=0.45
  {% set current = 0.45 %}
{% endif %}
```

Что это делает:

если вентилятор стоит (≈0) и нужно его запустить
* даём стартовый импульс 45%

Зачем это нужно:

Многие вентиляторы (по личному опыту):

не стартуют на 10–20%
но нормально стартуют на 40–50%

И тут можно поэкспериментировать с вашим кулером и подобрать значения, подходящие вам... Лично у меня на двух принтерах: один стартует с 41%, а второй спокойно даже с 16%. И тут я вам не эксперт, чтобы пояснить, почему так.

4. Шаг изменения скорости:

```ini
{% set step = 0.05 %}
```

- изменение за один цикл = `5%`

5. Логика приближения к цели

```ini
{% if current > target %}
```

- Если нужно уменьшить
```ini
current - step
```
- Если увеличить
```ini
current + step
```
- Ограничение (очень важно)
```ini
|max / |min
```

гарантирует:

* не перелетит цель
* не будет “пилы”

6. Применение скорости

```ini
SET_FAN_SPEED FAN=chamber_fan SPEED={new}
```

- задаём новую промежуточную скорость

🔹 7. Повтор цикла

```ini
{% if new != target %}
  UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.05
{% endif %}
```

Что происходит:

Если цель не достигнута: макрос вызывает сам себя через 0.05 сек. В итоге получается плавная кривая изменения скорости

И на этом с текущей моей версией мы закончили. Если вы сделали всё правильно, то получите плавный боковой обдув без рывков и я не знаю, зачем это нужно, но я просто захотел так сделать. И хрен меня кто за это осудит.

## 4.2. Немного про `fanM106`

Про кулер в голове можно много чего сказать и много что с ним можно сделать. Но в данный момент я реализовал только тот же ramp, и он относительно бесполезен, так что писать про него не вижу особого смысла, но в планах есть пара интересных задумок. Как протестирую так и напишу.


# 5. Хардкор вариант управления охлаждением (fanM106 и боковой обдув) с кучей наворотов (в разработке)

> Пока данный этап тестируется и допиливается, но уже реализовано:
> 1. Автоматическая работа кулера по типу используемого пластика (по сути то же самое, что и настройка скорости в параметрах филамента в слайсере, но нужно для дальнейших экзекуций).
> 2. Автокалибровка скоростей на мостах и других нависаниях (отслеживается скорость перемещения головы и таким образом определяется нужная скорость обдува).
> 3. Привязка скорости относительно высоты слоя (на нижних слоях не даёт максимальный обдув, чтобы не остужать стол).
> 4. “Heat smoothing” эффект (если на fanM106 резко прилетает S0 во время печати, то chamber_fan подхватывает и компенсирует падение, медленно замедляясь).

> В планах: (капец каких далеких планах)
> 1. Silent mode (тихий режим кулеров для ночной печати, если принтер мешает).
> 2. Пока не придумал, что добавить...
> Данный функционал тестируется и допиливается. Пока на моём “жертвенном” AD5X периодически вылетают различные ошибки. Если вам интересна данная тема, можете продолжать следить за развитием ветки.


## 1. Мои варианты модификация для бокового обдува.
### 1.1. Адаптация под используемый материал чтобы избежать кривой настройки филамента.

Стартуем с добавления в стартовый код слайсера такой строчки:
```ini
SET_MATERIAL TYPE=[filament_type]
```

Пример:
```ini
SET_MATERIAL TYPE=[filament_type]
M190 S[bed_temperature_initial_layer_single]
M104 S[nozzle_temperature_initial_layer]
G90
M83
G1 Z2 F6000
G1 X50 Y-1 Z0.25 F9000
G1 X70 E3 F900
G1 X200 E10 F1800
```

Далее в наш `printer.base.cfg` добавляем новый макрос:
```ini
[gcode_macro SET_MATERIAL]
variable_material: "PLA"

gcode:
  {% set mat = params.TYPE|string %}
  SET_GCODE_VARIABLE MACRO=SET_MATERIAL VARIABLE=material VALUE='"{mat}"'
  RESPOND MSG="Material set to: {mat}"
```

И обновляем наш уже написанный ramp:
```ini
[delayed_gcode ramp_chamber_fan]
gcode:
  {% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
  {% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}
  {% set material = printer["gcode_macro SET_MATERIAL"].material|string %}

  # --- авто-определение материала ---
  {% if "PLA" in material %}
    {% set max_speed = 1.0 %}
    {% set step = 0.06 %}
    {% set kick = 0.45 %}
  {% elif "PETG" in material %}
    {% set max_speed = 0.6 %}
    {% set step = 0.04 %}
    {% set kick = 0.35 %}
  {% elif "ABS" in material %}
    {% set max_speed = 0.3 %}
    {% set step = 0.02 %}
    {% set kick = 0.25 %}
  {% else %}
    {% set max_speed = 0.5 %}
    {% set step = 0.03 %}
    {% set kick = 0.3 %}
  {% endif %}

  # ограничение скорости по материалу
  {% set target = [target, max_speed]|min %}

  # kickstart
  {% if current < 0.01 and target > 0 %}
    SET_FAN_SPEED FAN=chamber_fan SPEED={kick}
    {% set current = kick %}
  {% endif %}

  # плавное изменение
  {% if current > target %}
      {% set new = [current - step, target]|max %}
  {% elif current < target %}
      {% set new = [current + step, target]|min %}
  {% else %}
      {% set new = target %}
  {% endif %}

  SET_FAN_SPEED FAN=chamber_fan SPEED={new}

  # повтор пока не достигли цели
  {% if new != target %}
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.05
  {% endif %}
```

И всё. Теперь у нас есть умное управление боковым обдувом с автоопределением материала. Всё будет регулироваться автоматически, и можно не париться, что при печати ABS при прилёте команды `M106 P2 S255` принтер вхерачит кулер на 100%, так как макрос ограничивает его до 30%. Я хз, как можно так накосячить при нарезке, чтобы не заметить в настройках прутка скорость вертушки в 100%, ибо если вы печатаете ABS, значит, вы уже как минимум шарите в том, что делаете, но всё же.

### 1.2. Делаем так, чтобы наш боковой обдув зависел не только от материала, но и от скорости печати.

Я не знаю, зачем вам это понадобится, но, как я уже говорил, всё, что здесь пишется, — это чисто мои эксперименты и издевательства над моим “жертвенным” AD5X.
Ну я предупредил , а теперь снова меням наш `ramp` на:
```ini
[delayed_gcode ramp_chamber_fan]
gcode:
  {% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
  {% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}
  {% set material = printer["gcode_macro SET_MATERIAL"].material|string %}
  {% set velocity = printer.toolhead.velocity|float %}

  # --- настройки под материал ---
  {% if "PLA" in material %}
    {% set max_speed = 1.0 %}
    {% set step = 0.06 %}
    {% set kick = 0.45 %}
  {% elif "PETG" in material %}
    {% set max_speed = 0.6 %}
    {% set step = 0.04 %}
    {% set kick = 0.35 %}
  {% elif "ABS" in material %}
    {% set max_speed = 0.3 %}
    {% set step = 0.02 %}
    {% set kick = 0.25 %}
  {% else %}
    {% set max_speed = 0.5 %}
    {% set step = 0.03 %}
    {% set kick = 0.3 %}
  {% endif %}

  # --- адаптация по скорости ---
  # нормализуем скорость (пример: 0–300 мм/с)
  {% set speed_factor = velocity / 300.0 %}
  {% set speed_factor = [speed_factor, 1.0]|min %}
  {% set speed_factor = [speed_factor, 0.2]|max %}

  # применяем к целевой скорости
  {% set target = target * speed_factor %}

  # ограничение по материалу
  {% set target = [target, max_speed]|min %}

  # kickstart
  {% if current < 0.01 and target > 0 %}
    SET_FAN_SPEED FAN=chamber_fan SPEED={kick}
    {% set current = kick %}
  {% endif %}

  # плавное изменение
  {% if current > target %}
      {% set new = [current - step, target]|max %}
  {% elif current < target %}
      {% set new = [current + step, target]|min %}
  {% else %}
      {% set new = target %}
  {% endif %}

  SET_FAN_SPEED FAN=chamber_fan SPEED={new}

  # повтор
  {% if new != target %}
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.05
  {% endif %}
```
МАЛЕНЬКОЕ ПОЯСНЕНИЕ ЗА ВСЁ "ЭТО"

Медленная печать (например 40 мм/с)  
`speed_factor ≈ 0.2–0.3`  
`→ слабый обдув`

*  лучше адгезия
*  меньше переохлаждение

Быстрая печать (200–300 мм/с)  
`speed_factor ≈ 0.7–1.0`  
`→ сильный обдув`

*  лучше охлаждение
*  меньше соплей и деформаций

ЧТО МОЖНО НАСТРОИТЬ
1. Максимальная скорость нормализации  
`velocity / 300.0`

2. Минимальный обдув  
`|max 0.2`

можно сделать:  
0.1 → почти выключен  
0.3 → стабильный поток  

3. Поведение для материалов

Можно усилить эффект:

PLA → сильно зависит от скорости  
ABS → почти игнорирует скорость

РЕЗУЛЬТАТ

* обдув зависит от реальной скорости  
* автоматическая оптимизация  
* лучшее качество на разных режимах  
* меньше ручной настройки  

### 1.3. Адаптацию по типу движения (периметр / инфилл)
И раз уж мы затронули тему скорости, то почему бы не привязаться ещё и к чему-нибудь. Нас же никто за это не накажет.
Но тут важно сразу: Klipper сам по себе НЕ знает тип движения (периметр/инфилл) — это знает только слайсер.
Значит решение одно: слайсер помечает тип движения, а Klipper под него адаптируется.

Итак, слайсер вставляет в G-code метки:
```ini
;TYPE:WALL-OUTER
;TYPE:FILL
```

Мы их перехватываем и меняем поведение вентилятора, а для этого добавляем новый макрос:

```ini
[gcode_macro SET_PRINT_TYPE]
variable_type: "UNKNOWN"

gcode:
  {% set t = params.TYPE|string %}
  SET_GCODE_VARIABLE MACRO=SET_PRINT_TYPE VARIABLE=type VALUE='"{t}"'
```

Дальше в OrcaSlicer:

`Printer Settings → Custom G-code`

Находим:

`“Before layer change G-code” или “Custom G-code”`

И тыркаем туды:
```ini
SET_PRINT_TYPE TYPE=[gcode_type]
```

И снова обновляем наш уже любимый `ramp`:
```ini
[delayed_gcode ramp_chamber_fan]
gcode:
  {% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
  {% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}
  {% set material = printer["gcode_macro SET_MATERIAL"].material|string %}
  {% set velocity = printer.toolhead.velocity|float %}
  {% set ptype = printer["gcode_macro SET_PRINT_TYPE"].type|string %}

  # --- материал ---
  {% if "PLA" in material %}
    {% set max_speed = 1.0 %}
    {% set step = 0.06 %}
    {% set kick = 0.45 %}
  {% elif "PETG" in material %}
    {% set max_speed = 0.6 %}
    {% set step = 0.04 %}
    {% set kick = 0.35 %}
  {% elif "ABS" in material %}
    {% set max_speed = 0.3 %}
    {% set step = 0.02 %}
    {% set kick = 0.25 %}
  {% else %}
    {% set max_speed = 0.5 %}
    {% set step = 0.03 %}
    {% set kick = 0.3 %}
  {% endif %}

  # --- скорость ---
  {% set speed_factor = velocity / 300.0 %}
  {% set speed_factor = [speed_factor, 1.0]|min %}
  {% set speed_factor = [speed_factor, 0.2]|max %}

  {% set target = target * speed_factor %}

  # --- тип движения ---
  {% if "WALL-OUTER" in ptype %}
    {% set type_factor = 0.6 %}
  {% elif "WALL-INNER" in ptype %}
    {% set type_factor = 0.8 %}
  {% elif "FILL" in ptype %}
    {% set type_factor = 1.0 %}
  {% elif "SKIN" in ptype %}
    {% set type_factor = 0.7 %}
  {% else %}
    {% set type_factor = 1.0 %}
  {% endif %}

  {% set target = target * type_factor %}

  # ограничение
  {% set target = [target, max_speed]|min %}

  # kickstart
  {% if current < 0.01 and target > 0 %}
    SET_FAN_SPEED FAN=chamber_fan SPEED={kick}
    {% set current = kick %}
  {% endif %}

  # плавность
  {% if current > target %}
      {% set new = [current - step, target]|max %}
  {% elif current < target %}
      {% set new = [current + step, target]|min %}
  {% else %}
      {% set new = target %}
  {% endif %}

  SET_FAN_SPEED FAN=chamber_fan SPEED={new}

  {% if new != target %}
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.05
  {% endif %}
```
КАК ЭТО РАБОТАЕТ  
Периметр   
`меньше обдув → лучше поверхность`  
Инфилл  
`максимальный обдув → скорость и охлаждение `   
Топ/скин    
`средний обдув → без артефактов ` 

### 1.4. Вводим “профиль модели” для автокалибровки обдува под модель
И тут сейчас в начале куча воды и моих мыслей на эту тему. Зачем вообще нужна “автокалибровка обдува под модель”, если по факту она нам и не нужна, но всё же. Как известно, одна и та же модель печатается по-разному в зависимости от геометрии. И что мы тут хотим получить? А вот что:  
<img width="744" height="233" alt="изображение_2026-04-21_210304259" src="https://github.com/user-attachments/assets/5996718a-fb00-4a38-aa4d-92cdb894321f" />

Зачем это реально нужно
1. меньше артефактов
*    меньше “волны” на стенках
*    меньше перегрева углов
*    меньше провалов на мелких деталях

2. стабильнее качество на сложных моделях

     Особенно:
*    миниатюры
*    решётки
*    механика
*    тонкие корпуса

### Но есть важная правда (очень важно)
# ❌ Это НЕ обязательно

В реальности:
* 80–90% качества уже решает слайсер
* Orca / Prusa / Cura уже умеют:  
`bridge fan`  
`overhang fan`  
`thin walls tuning`  

Поэтому — это:

*  эксперимент
*  кастомный контроль
*  fine-tuning для “перфекционизма”

А теперь после всего этого текста переходим к коду.  
Создаём новый макрос:
```ini
[gcode_macro SET_MODEL_COOLING]
variable_level: 1.0

gcode:
  {% set lvl = params.LEVEL|default(1.0)|float %}
  SET_GCODE_VARIABLE MACRO=SET_MODEL_COOLING VARIABLE=level VALUE={lvl}
```

В OrcaSlicer добавляем:

`Start / Layer G-code:`

```ini
SET_MODEL_COOLING LEVEL=1.0
```

И уже в сотый раз обновляем `ramp`:
```ini
[delayed_gcode ramp_chamber_fan]
gcode:
  {% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
  {% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}

  {% set material = printer["gcode_macro SET_MATERIAL"].material|string %}
  {% set velocity = printer.toolhead.velocity|float %}
  {% set model = printer["gcode_macro SET_MODEL_COOLING"].level|default(1.0)|float %}
  {% set ptype = printer["gcode_macro SET_PRINT_TYPE"].type|string %}

  # ---------------------------
  # 1. МАТЕРИАЛ
  # ---------------------------
  {% if "PLA" in material %}
    {% set mat = 1.0 %}
    {% set step = 0.06 %}
    {% set kick = 0.45 %}
    {% set max_fan = 1.0 %}
  {% elif "PETG" in material %}
    {% set mat = 0.7 %}
    {% set step = 0.04 %}
    {% set kick = 0.35 %}
    {% set max_fan = 0.6 %}
  {% elif "ABS" in material %}
    {% set mat = 0.4 %}
    {% set step = 0.02 %}
    {% set kick = 0.25 %}
    {% set max_fan = 0.3 %}
  {% else %}
    {% set mat = 0.6 %}
    {% set step = 0.03 %}
    {% set kick = 0.3 %}
    {% set max_fan = 0.5 %}
  {% endif %}

  # ---------------------------
  # 2. СКОРОСТЬ
  # ---------------------------
  {% set speed_factor = velocity / 300.0 %}
  {% set speed_factor = [speed_factor, 1.0]|min %}
  {% set speed_factor = [speed_factor, 0.2]|max %}

  # ---------------------------
  # 3. ТИП ПЕЧАТИ
  # ---------------------------
  {% if "WALL-OUTER" in ptype %}
    {% set type_factor = 0.6 %}
  {% elif "WALL-INNER" in ptype %}
    {% set type_factor = 0.8 %}
  {% elif "FILL" in ptype %}
    {% set type_factor = 1.0 %}
  {% elif "SKIN" in ptype %}
    {% set type_factor = 0.7 %}
  {% elif "BRIDGE" in ptype %}
    {% set type_factor = 1.4 %}
  {% else %}
    {% set type_factor = 1.0 %}
  {% endif %}

  # ---------------------------
  # 4. МОДЕЛЬ
  # ---------------------------
  {% set model_factor = model %}

  # ---------------------------
  # ФИНАЛЬНЫЙ РАСЧЁТ
  # ---------------------------
  {% set new_target = target * mat * speed_factor * type_factor * model_factor %}
  {% set new_target = [new_target, max_fan]|min %}

  # ---------------------------
  # KICKSTART
  # ---------------------------
  {% if current < 0.01 and new_target > 0 %}
    SET_FAN_SPEED FAN=chamber_fan SPEED={kick}
    {% set current = kick %}
  {% endif %}

  # ---------------------------
  # RAMP
  # ---------------------------
  {% if current > new_target %}
      {% set new = [current - step, new_target]|max %}
  {% elif current < new_target %}
      {% set new = [current + step, new_target]|min %}
  {% else %}
      {% set new = new_target %}
  {% endif %}

  SET_FAN_SPEED FAN=chamber_fan SPEED={new}

  {% if new != new_target %}
      UPDATE_DELAYED_GCODE ID=ramp_chamber_fan DURATION=0.05
  {% endif %}
```

# После словие
К сожалению, очень много фич очень криво работают, а точнее по факту стабильно реализовать удалось только вышеописанное. Ещё раз уточню, что всё, что я тут написал и всё, что сделал с одним из своих AD5X — это просто мои эксперименты, а не какие-то указания к действию, без которых принтер не будет печатать нормально... Тут даже наоборот — можно превратить даже простую печать в полную дичь и сломать всё. Я просто проверял свои возможности, так сказать.

В действительности дальше обычного `ramp` нет смысла идти, и то только если вас тоже бесит, что кулер начинает крутиться с максимальных оборотов сразу. В остальном даже это, по сути, не нужно.

Вся эта статья является мини-пособием для людей, которые хотят в чём-либо разобраться. И то для всех, кто хочет реально разбираться, есть [Z-Mod](https://wiki.zmod.link/ru/) и большое комьюнити, которое сможет с ним помочь.

Коротко: с PLA_fan я пока закончу, но, возможно, ещё вернусь к этой теме, но уже в виде той же рециркуляции — умной (или не очень).

А пока мои лапки тянутся к кулеру в бошке, подсветке и вообще пайке матплаты ради запуска разъёмов на кулеры фильтров. Надеюсь, что хоть кому-то весь этот бред будет полезен, хотя до конца, возможно, никто и не дочитает.
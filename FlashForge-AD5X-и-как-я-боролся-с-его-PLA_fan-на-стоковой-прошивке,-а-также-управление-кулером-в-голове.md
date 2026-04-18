> ⚠️ **ВНИМАНИЕ**  
> Это не гайд, а лишь личный опыт и информационный материал.  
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

# 2. Моя реализация и остальная дичь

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

## 3. Простой вариант реализации работы PLA_fan без большого количества воды и ненужной вам инфы
Открываем наш `printer.base.cfg` и погнали но перед эти лучше сделайте резервную копию файла. 
UPD: После обновления принтера, похоже, происходит перезапись файла `printer.base.cfg`, так что все действия придётся повторять заново.

Для понимания
1. `fanM106` - это кулер в голове принтера
2. `chamber_fan` - это наш родной боковой обдув подключенный на `PLA_fan`

### 3.1 Убираем комментарии с нашего кулька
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

### 3.2. Заменяем макросы `M106` и `M107`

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

Важно  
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

`fanM106` (быстрый пуск)  

-нужен мгновенный отклик  
-используется для охлаждения модели  

`chamber_fan` (медленный пуск) 
 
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

Сам код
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
Пояснение
1. Получение текущей скорости

```ini
{% set current = printer["fan_generic chamber_fan"].speed|default(0)|float %}
```

-берём текущую скорость вентилятора

default(0) защищает от:

* ошибок при старте
* отсутствующего значения

2. Получение целевой скорости

```ini
{% set target = printer["gcode_macro M106"].chamber_target|default(0)|float %}
```

- это значение задаётся через M106 P2

- именно сюда вентилятор должен прийти
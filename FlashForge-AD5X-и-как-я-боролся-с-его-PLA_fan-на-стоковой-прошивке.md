> ⚠️ **ВНИМАНИЕ**  
> Это не гайд, а лишь личный опыт и информационный материал.  
> Всё описанное может навредить вашему принтеру ибо всё ещё в разработке и постоянно допиливается.  
> Все действия вы выполняете на свой страх и риск.  
> В тексте может быть много орфографических и пунктуационных ошибок, ибо мне лень ещё и это соблюдать.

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
Открываем наш `printer.base.cfg` и погнали
### 3.1 Убираем комментарии с нашего кулька
Наш PLA_fan сидит на пине `PB7` и в нашем файле `printer.base.cfg` есть такие строчки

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

а этот код `M107`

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

на этот 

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

и сохраняем
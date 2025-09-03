---
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## Введение в программирование роботов на Robot Operating System
  Модуль 01 - Введение в ROS2
drawings:
  persist: false
transition: fade-out
title: Введение в ROS2
mdc: true
css: unocss
---

# **Введение в программирование роботов на Robot Operating System**

**1 семестр, 2025г.**

---
transition: fade-out
layout: image
image: ./assets/me.jpg
---

# **О себе**

## Кудинов Виталий Юрьевич
- **м.н.с. ЦИИ НГУ**
- **участник программы "Глобальное образование"**
- **MSc in Computer Engineering**
- **работал с C++, Python, CUDA**
- **участник конференций ISC High Performance и HPG**
- **автор 8 научных статей в области машинного обучения**

---
transition: fade-out
---

# **Проекты**

<div class="flex gap-6 h-full">
  <!-- Left side - Two lists -->
  <div class="flex flex-col gap-4 flex-1">
    <!-- Technologies list -->
    <div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm>
      <div flex items-center bg="white/10" px-3 py-2 rounded-md>
        <div i-carbon:data-check text-amber-300 text-sm mr-2 />
        <div font-semibold>
          Технологии
        </div>
      </div>
      <div px-4 py-3>
        <div flex flex-col gap-3>
          <div>
            <div text-sm font-medium>ROS2</div>
            <div text-sm font-medium>Python/C++</div>
            <div text-sm font-medium>Компьютерное зрение</div>
          </div>
        </div>
      </div>
    </div>

  <div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm>
    <div flex items-center bg="white/10" px-3 py-2 rounded-md>
      <div i-carbon:settings text-amber-300 text-sm mr-2 />
        <div font-semibold>
          Возможности
        </div>
      </div>
      <div px-4 py-3>
        <div flex flex-col gap-2>
          <div text-sm font-medium>• Автономная навигация</div>
          <div text-sm font-medium>• Обнаружение объектов</div>
          <div text-sm font-medium>• Картография</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Right side - Video -->
  <div class="flex-2">
    <SlidevVideo controls autoplay autoreset loop class="w-full h-80 object-cover rounded-lg">
      <source src="./assets/ros_3dnn.mp4" type="video/mp4" />
      <p>
        Your browser does not support videos. You may download it
        <a href="./assets/ros_3dnn.mp4">here</a>.
      </p>
    </SlidevVideo>
  </div>
</div>

---
transition: fade-out
---

# **Проекты**

<div class="flex gap-6 h-full">
  <!-- Left side - Two lists -->
  <div class="flex flex-col gap-4 flex-1">
    <!-- Technologies list -->
    <div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm>
      <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
        <div i-carbon:data-check text-amber-300 text-sm mr-2 />
        <div font-semibold>
          Технологии
        </div>
      </div>
      <div px-4 py-3>
        <div flex flex-col gap-3>
          <div>
            <div text-sm font-medium>ROS2</div>
            <div text-sm font-medium>Python</div>
            <div text-sm font-medium>Reinforcement Learning</div>
          </div>
        </div>
      </div>
    </div>

  <div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm>
    <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
      <div i-carbon:settings text-amber-300 text-sm mr-2 />
        <div font-semibold>
          Возможности
        </div>
      </div>
      <div px-4 py-3>
        <div flex flex-col gap-2>
          <div text-sm font-medium>• Реалистичная симуляция</div>
          <div text-sm font-medium>• Обучение комплексным движениям</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Right side - Video -->
  <div class="flex-2">
    <SlidevVideo controls autoplay autoreset loop class="w-full h-80 object-cover rounded-lg">
      <source src="./assets/youbot_sim.mp4" type="video/mp4" />
      <p>
        Your browser does not support videos. You may download it
        <a href="./assets/youbot_sim.mp4">here</a>.
      </p>
    </SlidevVideo>
  </div>
</div>

---
transition: fade-out
---

# **Проекты**

<div class="flex gap-6 h-full">
  <!-- Left side - Two lists -->
  <div class="flex flex-col gap-4 flex-1">
    <!-- Technologies list -->
    <div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm>
      <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
        <div i-carbon:data-check text-amber-300 text-sm mr-2 />
        <div font-semibold>
          Технологии
        </div>
      </div>
      <div px-4 py-3>
        <div flex flex-col gap-3>
          <div>
            <div text-sm font-medium>ROS2</div>
            <div text-sm font-medium>Python</div>
            <div text-sm font-medium>Machine Learning (CV,NN)</div>
          </div>
        </div>
      </div>
    </div>

  <div border="2 solid white/5" rounded-lg overflow-hidden bg="white/5" backdrop-blur-sm>
    <div flex items-center bg="white/10" backdrop-blur px-3 py-2 rounded-md>
      <div i-carbon:settings text-amber-300 text-sm mr-2 />
        <div font-semibold>
          Возможности
        </div>
      </div>
      <div px-4 py-3>
        <div flex flex-col gap-2>
          <div text-sm font-medium>• Динамические параметры окружения</div>
          <div text-sm font-medium>• Высокая точность определения</div>
        </div>
      </div>
    </div>
  </div>

  <!-- Right side - Video -->
  <div class="flex-2">
    <SlidevVideo controls autoplay autoreset loop class="w-full h-80 object-cover rounded-lg">
      <source src="./assets/youbot_pick.mp4" type="video/mp4" />
      <p>
        Your browser does not support videos. You may download it
        <a href="./assets/youbot_pick.mp4">here</a>.
      </p>
    </SlidevVideo>
  </div>
</div>

---
transition: fade
---

# Why ROS?

**ROS (Robot Operating System) - это набор программных средств с открытым исходным кодом для разработки робототехнических приложений.**

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-blue/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold text-blue">Преимущества</h3>
    <ul class="list-disc list-inside">
      <li>Real-time программная платформа</li>
      <li>Используется от исследований до производства</li>
      <li>Поддержка различных платформ: x86, ARM, RISC</li>
    </ul>
  </div>
  <div class="bg-green/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold text-green">Лицензии</h3>
    <ul class="list-disc list-inside">
      <li>ROS 1: BSD лицензия</li>
      <li>ROS 2: Apache лицензия</li>
      <li>Коммерческое использование</li>
    </ul>
  </div>
</div>

---
layout: image-right
transition: fade
image: ./assets/ros_features.png
---

# **Особенности ROS**

<div class="grid grid-cols-1 gap-4 mt-4">
  <div class="bg-yellow/20 p-3 rounded-lg">
    <h3 class="text-lg">Мультиязычность</h3>
    <p font-bold> Легкая коммуникация между узлами на Python и C++</p>
  </div>
  
  <div class="bg-purple/20 p-3 rounded-lg">
    <h3 class="text-lg">Богатая экосистема</h3>
    <p font-bold>Пакеты для вычисления траекторий, SLAM алгоритмов, дистанционного управления и многого другого</p>
  </div>
  
  <div class="bg-red/20 p-3 rounded-lg">
    <h3 class="text-lg">Цифровой двойник</h3>
    <p font-bold>Моделирование роботов перед внедрением в реальный мир</p>
  </div>
</div>

---
transition: fade-out
---

# **План курса ROS2 (сентябрь - декабрь)**

## Неделя 1: Введение в ROS2 и основы
- **Обзор архитектуры ROS2 и сравнение с ROS1**
- **Настройка среды ROS2**
- **Средства разработки и лучшие практики**

## Неделя 2: Инструменты ROS2, отладка и расширенные концепции
- **Инструменты командной строки (ros2 run, ros2 node, ros2 topic и т.д.)**
- **Узлы, темы и сообщения**
- **Издатели и подписчики**
- **Сервисы и клиенты**

---
transition: fade-out
---

## Неделя 3: Визуализация, пакеты, действия и сервисы
- **RViz2 для визуализации и инструменты rqt для отладки**
- **Launch файлы и система параметров**
- **Actions и жизненные циклы**
- **Управляемые узлы и переходы состояний**

## Неделя 4: tf2 (Библиотека преобразований)
- **Понимание координатных рамок и преобразований**
- **Статические и динамические преобразования**
- **Трансляция и прослушивание трансформаций**
- **Инструменты tf2 и лучшие практики**

---
transition: fade-out
---

## Неделя 5: tf2 (продолжение), моделирование Gazebo и URDF
- **Создание моделей роботов с помощью URDF**
- **Типы суставов и свойства связей**
- **Добавление датчиков и других компонентов**

## Неделя 6: Моделирование Gazebo и URDF (продолжение)
- **Xacro для модульной разработки URDF**
- **Введение в симулятор Gazebo**
- **Создание и загрузка файлов мира**
- **Интеграция URDF-моделей в Gazebo**
- **Плагины Gazebo для датчиков и исполнительных механизмов**

---
transition: fade-out
---

## Неделя 7: Навигационный стек - часть 1
- **Введение в nav2**
- **Карты и SLAM (одновременная локализация и картирование)**
- **Cost maps и планирование пути**

## Неделя 8: Навигационный стек - часть 2
- **Автономная навигация**
- **AMCL и Kalman**
- **Дерево поведения**
- **Интеграция пользовательских плагинов**

---
transition: fade-out
---

## Неделя 9: Компьютерное зрение в ROS2
- **Введение в OpenCV**
- **Основы обработки изображений**
- **Обнаружение и сопоставление признаков**
- **Получение и публикация изображений**
- **Узлы обработки изображений**
- **Обнаружение объектов с помощью предварительно обученных моделей**

## Неделя 10: 3D восприятие
- **Обработка облаков точек с помощью PCL**
- **Интеграция камер глубины и LiDAR**
- **Распознавание трехмерных объектов**

---
transition: fade-out
---

## Неделя 11: Мультироботизированные системы, манипуляторы
- **Распределенные системы в ROS2**
- **Межроботное взаимодействие**
- **Кооперативные задачи и роевая робототехника**
- **ПО MoveIt** 

## Неделя 12: Безопасность и DDS в ROS2
- **Концепции безопасности в ROS2**
- **Реализация безопасной коммуникации**
- **Контроль доступа и аутентификация**
- **Принципы работы DDS и отладка передачи данных**

---
transition: fade-out
---

## Неделя 13: Введение в обучение с подкреплением
- **Основы RL**
- **Q-обучение и градиенты политики**
- **Интеграция OpenAI Gym с ROS2**

## Неделя 14: Обучение с подкреплением для робототехники
- **RL для управления роботами**
- **Реализация алгоритмов RL в ROS2**
- **Тематические исследования и приложения**

---
transition: fade-out
---

## Неделя 15: Презентации финальных проектов
- **Демонстрация студенческих проектов**
- **Обзор ключевых концепций**
- **Будущие направления в ROS2 и робототехнике**

## Неделя 16: Резерв

<div class="absolute bottom-10 left-10 bg-blue-500 text-white p-4 rounded-lg animate-pulse">
  <b>Огромная просьба!</b><br>
  Задавайте вопросы в течение всего курса,<br>
  оставляйте свой feedback, помогайте в улучшении<br>
  подачи материала, предлагайте свои идеи по проектам
</div>

---
transition: slide-up
background: https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1770&q=80
---

# **Неделя 1 - Введение в ROS2**

## План занятия
1. **Обзор архитектуры ROS2**
2. **Настройка среды ROS2**
3. **Средства разработки ROS2 и лучшие практики**
4. **Дополнительные ресурсы и дальнейшие шаги**

---
transition: fade
---

# Принцип работы ROS

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-gray/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Предоставляет:</h3>
    <ul class="list-disc list-inside">
      <li>Аппаратную абстракцию</li>
      <li>Управление устройством низкого уровня</li>
      <li>Передачу сообщений между процессами</li>
      <li>Управление пакетами</li>
    </ul>
  </div>
  
  <div class="bg-gray/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Важно:</h3>
    <ul class="list-disc list-inside">
      <li>Не является операционной системой</li>
      <li>Работает поверх Windows или Linux</li>
      <li>Не заменяет основную ОС</li>
    </ul>
  </div>
</div>

---
transition: slide-up
---

# ROS2 vs ROS1

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-red/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold text-red">ROS1</h3>
    <ul class="list-disc list-inside">
      <li>Master-Slave архитектура</li>
      <li>XML-RPC для связи</li>
      <li>Единые точки отказа</li>
      <li>Отдельные библиотеки C++/Python</li>
    </ul>
  </div>
  
  <div class="bg-green/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold text-green">ROS2</h3>
    <ul class="list-disc list-inside">
      <li>DDS (Data Distribution Service)</li>
      <li>Децентрализованная связь</li>
      <li>Повышенная надежность</li>
      <li>Единая базовая библиотека (rcl)</li>
    </ul>
  </div>
</div>

---
transition: fade
---

# ROS2 vs ROS1

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-yellow/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Качество обслуживания (QoS)</h3>
    <p>ROS 2: Настраиваемые параметры QoS для управления надежностью доставки сообщений</p>
  </div>
  
  <div class="bg-purple/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Многопоточность</h3>
    <p>ROS 2: Истинное многопоточное выполнение для современных многоядерных процессоров</p>
  </div>
</div>

---
transition: fade
---

# Технические различия

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-blue/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Система сборки</h3>
    <p>ROS 1: Catkin</p>
    <p>ROS 2: Ament (более гибкие конфигурации)</p>
  </div>
  
  <div class="bg-green/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Launch файлы</h3>
    <p>ROS 1: XML (ограниченные возможности)</p>
    <p>ROS 2: Python (сложная логика, лучшее управление)</p>
  </div>
</div>

---
transition: fade
---

# Цели дизайна ROS2

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-gray/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Основные цели</h3>
    <ul class="list-disc list-inside">
      <li>Поддержка систем реального времени</li>
      <li>Работа в неидеальных сетях</li>
    </ul>
  </div>
  
  <div class="bg-gray/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Масштабируемость</h3>
    <ul class="list-disc list-inside">
      <li>От небольших встраиваемых систем до развертывания большого парка оборудования</li>
      <li>Производственные среды</li>
    </ul>
  </div>
</div>

---
layout: image
transition: fade-out
image: ./assets/sponsors.png
---

---
layout: image
transition: fade-out
image: ./assets/sber.png
---

---
layout: image
transition: fade-out
image: ./assets/offer.png
---

---
transition: fade-out
background: https://images.unsplash.com/photo-1517245386807-bb43f82c33c4?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=1770&q=80
---

# Настройка среды ROS2

## Поддерживаемые платформы
- Ubuntu Linux (основная платформа для разработки)
- macOS
- Windows 10 (родная и WSL2)
- Виртуальная машина (VirtualBox, VMware)

## Способы установки
- Бинарные пакеты (рекомендуется для новичков)
- Сборка из исходников (для опытных пользователей)

---
transition: fade
---

# Установка под Ubuntu 22.04


```bash
sudo apt update
sudo apt install curl
export ROS_APT_SOURCE_VERSION=$(curl -s https://api.github.com/repos/ros-infrastructure/ros-apt-source/releases/latest | grep -F "tag_name" | awk -F\" '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb "https://github.com/ros-infrastructure/ros-apt-source/releases/download/${ROS_APT_SOURCE_VERSION}/ros2-apt-source_${ROS_APT_SOURCE_VERSION}.$(. /etc/os-release && echo $VERSION_CODENAME)_all.deb" # If using Ubuntu derivates use $UBUNTU_CODENAME
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
sudo apt full-upgrade
sudo apt install ros-humble-desktop
```

<div class="absolute bottom-4 right-4 bg-blue-500 text-white p-2 rounded text-sm">
  <a href="https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html" target="_blank">
    Ubuntu (deb packages) — ROS 2 Documentation
  </a>
</div>

---
transition: fade
---

# Установка WSL2

```bash
wsl --install
wsl --set-default-version 2

# Установка Ubuntu в WSL2
wsl --install -d Ubuntu-22.04

# После установки следуйте инструкциям для Ubuntu
```

<div class="absolute bottom-4 right-4 bg-blue-500 text-white p-2 rounded text-sm">
  <a href="https://learn.microsoft.com/en-us/windows/wsl/install" target="_blank">
    Install WSL | Microsoft Learn
  </a>
</div>

---
layout: image-right
image: ./assets/turtlesim.png
transition: fade
---

# Проверка работоспособности (Turtlesim)

Turtlesim - легкий симулятор для обучения основам ROS 2.

```bash
# Запуск turtlesim в одном терминале
ros2 run turtlesim turtlesim_node

# Управление черепахой в другом терминале
ros2 run turtlesim turtle_teleop_key
```

---
transition: slide-up
layout: image-right
image: ./assets/terminal.gif
---

# IDE разработки ROS2

- **Visual Studio Code** с ROS расширениями:
  - Syntax highlighting (launch, URDF, etc.)
  - IntelliSense для пакетов ROS2
  - Встроенный терминал

- **Терминалы**: Tmux/Alacritty/Gnome-terminal
  - Одновременная активность нескольких сессий
  - Запуск узлов, launch файлов

---
transition: fade
---

# Git для проектов ROS2

```bash
# Пример .gitignore для ROS2
build/
install/
log/
*.pyc
__pycache__/
```

<div class="grid grid-cols-2 gap-8 mt-8">
  <div class="bg-blue/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Лучшие практики</h3>
    <ul class="list-disc list-inside">
      <li>Частые коммиты</li>
      <li>Ветки для разработки</li>
      <li>Контроль версий src/</li>
      <li>Теги для релизов</li>
    </ul>
  </div>
  
  <div class="bg-green/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Дополнительно</h3>
    <ul class="list-disc list-inside">
      <li>Git LFS для больших файлов</li>
      <li>Линтинг и code style</li>
      <li>Документация кода</li>
    </ul>
  </div>
</div>

---
transition: slide-up
---

# Основа курса

<div class="grid grid-cols-2 gap-4 mt-4">
  <div class="bg-blue/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Требования к знаниям</h3>
      <ul class="list-disc list-inside">
        <li>Linux, С++/Python, Git</li>
        <li>Чтение документации на английском языке</li>
      </ul>
    </div>
  <div class="bg-green/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Требование к оборудованию</h3>
      <ul class="list-disc list-inside">
        <li>Ubuntu 22.04/24.04 как вторая ОС</li>
        <li>Или WSL2 в Windows</li>
      </ul>
  </div>
  <div class="bg-red/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Формат занятий</h3>
      <ul class="list-disc list-inside">
        <li>Теоретическая часть на лекциях</li>
        <li>Практические задания (несколько часов в неделю)</li>
      </ul>
  </div>
  <div class="bg-white/20 p-4 rounded-lg">
      <h3 class="text-lg font-bold">Git репозиторий</h3>
      <ul class="list-disc list-inside">
        <li>Аккаунт на GitHub с открытым репозиторием</li>
        <li>Структура директорий согласно заданиям</li>
        <li>Инициалы студента и необходимые ссылки</li>
      </ul>
  </div>
</div>

---
transition: fade
---

# Источники знаний

<div class="grid grid-cols-1 gap-4 mt-4">
  <div class="bg-blue/20 p-4 rounded-lg">
    <h3 class="text-lg font-bold">Основные ресурсы</h3>
    <ul class="list-disc list-inside">
      <li><a href="https://docs.ros.org/en/humble/">https://docs.ros.org/en/humble/</a></li>
      <li><a href="https://docs.ros.org/en/jazzy/">https://docs.ros.org/en/jazzy/</a></li>
      <li><a href="https://discourse.ros.org">https://discourse.ros.org</a></li>
      <li><a href="https://docs.ros.org/en/humble/The-ROS2-Project/ROSCon-Content.html">https://docs.ros.org/en/humble/The-ROS2-Project/ROSCon-Content.html</a></li>
    </ul>
  </div>
</div>

---
transition: fade
---

# Q&A


<div class="grid grid-rows-2 gap-6">

  <!-- Row 1 -->
  <div class="grid grid-cols-2 place-items-center gap-6">
    <img src="./assets/Octicons-mark-github.png" class="bg-white/50 p-4 w-40 h-auto rounded-lg shadow" />
    <div>
      <h2>GitHub</h2>
      <p>github.com/virusapex</p>
    </div>
  </div>

  <!-- Row 2 -->
  <div class="grid grid-cols-2 place-items-center gap-6">
    <img src="./assets/gmail.png" class="bg-white/20 p-4 w-40 h-auto rounded-lg shadow" />
    <div>
      <h2>GMail</h2>
      <p>v.kudinov@g.nsu.ru</p>
    </div>
  </div>

</div>

---
transition: fade
---

<div class="text-center mt-16">
  <h2 class="text-3xl font-bold text-blue-600">Удачи в изучении ROS2!</h2>
  <p class="text-xl mt-4">Следующее занятие: Инструменты ROS2 и основы программирования</p>
</div>

<div class="absolute bottom-10 left-10 bg-blue-500 text-white p-4 rounded-lg animate-pulse">
  <b>Не стесняйтесь задавать вопросы!</b><br>
  Ваши вопросы помогают улучшить курс<br>
  и сделать материал более понятным
</div>

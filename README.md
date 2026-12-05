# Практическое задание "Жизненный цикл ПО" - Розаев А.Ю.

## Цель задания
- Научиться настраивать Scrum и Kanban доски в Kaiten.
- Понять жизненный цикл задачи в Scrum: от создания до завершения.
- Освоить работу с подзадачами, комментариями и трудозатратами.
- Научиться настраивать дополнительные колонки

## Инструменты, которые пригодятся для выполнения задания

- Материалы занятия «Жизненный цикл ПО».
- Доступ к Kaiten.
- Доступ в интернет.
- Дополнительные инструкции от разработчика Kaiten.

## Подготовка к выполнению:

- Получить бесплатную PRO версию Kaiten
- Настроить её для своей команды разработки
- Создать доски Kanban и Scrum.

---

## Задания

1. Настройка доски

- Создано пространство и добавлена новая доска типа Scrum.
- Добавлена новая колонка «Готово для тестирования», колонка перемещена так, чтобы она была после колонки «В работе».

![1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_1.png)

2. Создание задачи по Frontend

- Создана задача в Backlog доске - «Frontend Bug»

![2_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_1.png)

- Задача перемещена на доску Sprint, в колонку Бэклог спринта.

![2_2](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_2.png)

- Задача перемещена в колонку «В работе» и там добавлен комментарий «Frontend Bug» -> «Баг будет устранён путём обновления библиотеки в микрофронтенде».

![2_3](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_3.png)

- В выбранной задаче создана дочерняя карточка в Backlog доске с названием «Обновить библиотеку» «[LIB-456] Upgrade Material-UI from v4.12.3 to v5.0.0 in product-details microfrontend to resolve layout bugs»

![2_4](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_4.png)

- Новая карточка перемещена в Бэклог Спринта, потом «В работе», в колонке «В работе» добавлен комментарий «Library Material-UI updated to v5.0.0», также добавлены трудозатраты в новой задаче — 1ч.

![2_5_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_5_1.png)

![2_5_2](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_5_2.png)

- Дочерняя задача перемещена в колонку «Готово» на доске Sprint.

![2_6](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_6.png)

- Родительская задача «Поправить bug на Frontend» перемещена в колонку «Готово» на доске Sprint, списано потраченное время 0,2 ч.

![2_7_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_7_1.png)

![2_7_2](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_2_7_2.png)

3. Создание задачи по Backend

- Созданы две задачи в Backlog доске «Backend — Integration with YandexPay» и «Поправить bug на Backend».

![3_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_1.png)

- Добавлена дочерняя задача в задачу «Поправить bug на Backend», подзадача названа «Update API Endpoint for Improved Error Handling», получившаяся подзадача перемещена в колонку «Готово для тестирования».

![3_2_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_2_1.png)

![3_2_2](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_2_2.png)

- Новая дочерняя задача перемещена в колонку «В работе» и добавлен комментарий «Update the API endpoint to enhance error handling mechanisms.» Также добавлены трудозатраты (4ч) и задача перемещена в колонку «Готово для тестирования».

![3_3_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_3_1.png)

![3_3_2](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_3_2.png)

- В новой колонке «Готово для тестирования» добавлен комментарий «All tests passed successfully» и трудозатраты (1ч). Задача перемещена в колонку «Готово».

![3_4_1](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_4_1.png)

![3_4_2](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_4_2.png)

- Задача «Поправить bug на Backend» завершена перемещением в колонку «Готово».

![3_5](https://github.com/expgt/net-fops-hw-17-1/blob/main/17_1_3_5.png)
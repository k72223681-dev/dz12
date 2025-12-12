<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Визуализация задания — стиль</title>
  <style>
    /* Общая раскладка: две колонки */
    body {
      margin: 20px;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: #fff;
      color: #111;
    }

    .layout {
      display: flex;
      align-items: flex-start;
      gap: 30px;
      max-width: 1100px;
      margin: 0 auto;
    }

    /* Левая колонка — картинка */
    .left {
      flex: 1 1 420px;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .left img {
      width: 420px;
      height: auto;
      display: block;
      border-radius: 6px;
      box-shadow: 0 6px 18px rgba(0,0,0,0.18);
      object-fit: cover;
    }

    /* Правая колонка — панель с красной рамкой и внутренними синими блоками */
    .panel {
      flex: 0 0 480px;
      border: 4px solid #e23;
      padding: 18px;
      box-sizing: border-box;
      display: flex;
      flex-direction: column;
      gap: 22px;
      background: #fff;
    }

    .panel .box {
      border: 3px solid #1655ff;
      padding: 12px;
      box-sizing: border-box;
      background: #fafcff;
    }

    /* Верхняя узкая плитка для заголовка */
    .header-box {
      height: 46px;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 600;
      font-size: 18px;
    }

    /* Блок "фото" внутри правой панели — квадрат по центру */
    .photo-box {
      height: 220px;
      display: flex;
      align-items: center;
      justify-content: center;
    }

    /* Сам блок смены цвета (пример:

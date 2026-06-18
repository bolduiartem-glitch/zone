<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Зона-40 — Падший ангел</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      background: #3b3a36;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 2rem 1.5rem;
      font-family: 'Courier New', Courier, monospace;
    }

    /* главная "фотография" — винтажный polaroid-эффект */
    .photo-frame {
      background: #f3efe8;
      padding: 1.2rem 1.2rem 1.8rem 1.2rem;
      box-shadow: 0 12px 32px rgba(0,0,0,0.7), 0 0 0 1px #c9c3b6 inset, 0 0 0 2px #e5dfd4 inset;
      border-radius: 3px 3px 20px 20px;
      transform: rotate(-0.6deg);
      transition: transform 0.2s;
      max-width: 700px;
      width: 100%;
    }

    .photo-frame:hover {
      transform: rotate(0deg);
    }

    /* бумага с лёгкой текстурой */
    .doc {
      background: #fcf9f2;
      border: 0.5px solid #d6cebe;
      border-radius: 6px;
      padding: 1.5rem 1.8rem;
      box-shadow: 0 1px 4px rgba(0,0,0,0.03);
      position: relative;
      transition: all 0.15s;
    }

    /* имитация старой фотобумаги: лёгкая зернистость */
    .doc::before {
      content: '';
      position: absolute;
      inset: 0;
      background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="100" height="100" viewBox="0 0 100 100"><filter id="n"><feTurbulence type="fractalNoise" baseFrequency="0.85" numOctaves="1" stitchTiles="stitch"/></filter><rect width="100" height="100" filter="url(%23n)" opacity="0.04"/></svg>');
      background-size: 200px 200px;
      pointer-events: none;
      border-radius: 6px;
      mix-blend-mode: multiply;
    }

    /* эффект выцветшей фотографии */
    .doc::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at 20% 30%, rgba(255, 240, 200, 0.06), transparent 70%);
      pointer-events: none;
      border-radius: 6px;
    }

    .header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      border-bottom: 0.5px solid #cbc3b2;
      padding-bottom: 0.9rem;
      margin-bottom: 1rem;
    }

    .header-left p { margin: 0; }
    .header-left .title {
      font-size: 10px;
      color: #7a7262;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      margin-bottom: 3px;
      font-weight: 600;
    }
    .header-left .sub {
      font-size: 9px;
      color: #a09683;
      letter-spacing: 0.05em;
    }

    .badge {
      background: #f5e3e0;
      color: #a53f3a;
      font-size: 10px;
      padding: 3px 12px;
      border-radius: 30px;
      font-weight: 700;
      letter-spacing: 0.08em;
      border: 0.5px solid #dbb6b0;
      box-shadow: 0 1px 2px rgba(160, 60, 50, 0.1);
    }

    .grid2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 1rem;
    }

    .cell {
      background: #f3efe7;
      border-radius: 5px;
      padding: 7px 12px;
      border: 0.5px solid #e0d8cb;
    }
    .cell .label {
      font-size: 9px;
      color: #a09683;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      margin-bottom: 1px;
    }
    .cell .val {
      font-size: 12px;
      color: #2f2b24;
      font-weight: 500;
    }

    .alert {
      border-left: 2.5px solid #b14a44;
      padding-left: 1rem;
      margin-bottom: 1.2rem;
      font-size: 12.5px;
      color: #2f2b24;
      line-height: 1.7;
      background: #fcf7f0;
      padding: 0.7rem 1rem;
      border-radius: 0 6px 6px 0;
    }

    .section-label {
      font-size: 9px;
      color: #a09683;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      margin-bottom: 6px;
      font-weight: 600;
    }

    .section { margin-bottom: 1.1rem; }
    .section p {
      font-size: 12.5px;
      color: #2f2b24;
      line-height: 1.7;
      margin-bottom: 8px;
    }

    .warning-box {
      background: #f7f2e2;
      border: 0.5px solid #cdbc8c;
      border-radius: 8px;
      padding: 1rem 1.2rem;
      margin-bottom: 1.2rem;
      box-shadow: inset 0 1px 4px rgba(180, 150, 70, 0.06);
    }
    .warning-box .wlabel {
      font-size: 9px;
      color: #8f7a42;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      font-weight: 700;
      margin-bottom: 6px;
    }
    .warning-box p {
      font-size: 12.5px;
      color: #2f2b24;
      line-height: 1.7;
      margin-bottom: 8px;
    }
    .warning-box ul {
      font-size: 12.5px;
      color: #2f2b24;
      line-height: 1.8;
      padding-left: 1.2rem;
      list-style-type: square;
    }
    .warning-box ul li::marker {
      color: #b14a44;
    }

    .grid-tasks {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
      font-size: 11px;
      margin-top: 6px;
    }
    .task-cell {
      background: #f3efe7;
      border-radius: 5px;
      padding: 7px 10px;
      color: #2f2b24;
      border: 0.5px solid #e0d8cb;
      font-weight: 450;
    }

    .footer {
      border-top: 0.5px solid #cbc3b2;
      padding-top: 1rem;
      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      margin-top: 4px;
    }
    .footer-left {
      font-size: 11px;
      color: #7a7262;
      line-height: 1.6;
    }
    .footer-right { text-align: right; }
    .footer-right .sig {
      font-size: 12px;
      color: #3d362e;
      font-weight: 500;
    }
    .footer-right .org {
      font-size: 10px;
      color: #a09683;
      margin-top: 2px;
      letter-spacing: 0.03em;
    }

    .bottom-note {
      font-size: 9px;
      color: #b0a697;
      text-align: center;
      margin-top: 1rem;
      border-top: 0.5px dashed #d6cebe;
      padding-top: 0.8rem;
      letter-spacing: 0.03em;
    }

    /* "уголки" как на старой фотографии */
    .photo-tag {
      display: flex;
      justify-content: space-between;
      margin-top: 0.8rem;
      padding: 0 0.2rem;
      font-size: 8px;
      color: #b9af9d;
      letter-spacing: 0.1em;
      text-transform: uppercase;
    }

    .photo-tag span {
      background: #eae3d6;
      padding: 0.1rem 0.8rem;
      border-radius: 30px;
      border: 0.5px solid #d6cebe;
    }

    /* лёгкая тень "на столе" */
    .shadow-bottom {
      filter: drop-shadow(0 8px 12px rgba(0,0,0,0.25));
    }

    /* для very small экранов */
    @media (max-width: 520px) {
      .photo-frame { padding: 0.8rem 0.8rem 1.4rem 0.8rem; }
      .doc { padding: 1rem; }
      .grid2 { grid-template-columns: 1fr; }
      .grid-tasks { grid-template-columns: 1fr; }
      .header { flex-wrap: wrap; gap: 8px; }
      .badge { margin-left: auto; }
    }
  </style>
</head>
<body>

<div class="photo-frame shadow-bottom">
  <div class="doc">

    <!-- шапка -->
    <div class="header">
      <div class="header-left">
        <p class="title">SCP FOUNDATION — ВНУТРЕННИЙ МЕМОРАНДУМ</p>
        <p class="sub">ГРИФ: ТОП-СЕКРЕТ / ДОСТУП: УРОВЕНЬ 4+</p>
      </div>
      <span class="badge">ЭКСТРЕННЫЙ</span>
    </div>

    <!-- сетка получатель/отправитель -->
    <div class="grid2">
      <div class="cell"><div class="label">КОМУ</div><div class="val">M.L. / Оперативное управление</div></div>
      <div class="cell"><div class="label">ОТ КОГО</div><div class="val">O5-3</div></div>
      <div class="cell"><div class="label">ДАТА</div><div class="val">██.██.████ — ██:██ UTC</div></div>
      <div class="cell"><div class="label">КАСАЕТСЯ</div><div class="val">Зона-40 / Объект-██ / Антарктида</div></div>
    </div>

    <!-- алерт -->
    <div class="alert">
      В ██:██ UTC зафиксировано массовое событие класса <strong>НОУС</strong> на территории Зоны-40. Степень повреждений инфраструктуры — критическая. Протоколы сдерживания нарушены в секторах ██, ██ и ██. Погибших среди персонала: [<em>ДАННЫЕ ЗАСЕКРЕЧЕНЫ</em>]. Уцелевший состав — <strong>██ сотрудников</strong> — эвакуирован через <strong>Ворота Браво</strong> в течение ██ минут с момента срабатывания тревоги.
    </div>

    <!-- распоряжение -->
    <div class="section">
      <div class="section-label">Распоряжение о переводе</div>
      <p>Принимая во внимание невозможность возврата персонала на объект Зоны-40 в обозримой перспективе, а также с учётом имеющихся оперативных ресурсов — весь эвакуированный состав <strong>временно переводится на Объект-██</strong>, расположенный в секторе ██, Антарктида, координаты [<em>ЗАСЕКРЕЧЕНО</em>].</p>
      <p style="margin-bottom:0;">Перевод носит временный характер. Ориентировочный срок присутствия — до завершения первичной фазы исследований либо до особого распоряжения Совета O5.</p>
    </div>

    <!-- warning-box: Падший ангел -->
    <div class="warning-box">
      <div class="wlabel">Кодовое обозначение: «Падший ангел»</div>
      <p>Объект-██ является местом локализации аномалии, в настоящее время проходящей под кодовым наименованием <strong>«ПАДШИЙ АНГЕЛ»</strong>. Класс объекта, предварительные характеристики и степень опасности на данный момент не установлены. Аномалия расположена внутри <strong>айсберга</strong>; Объект-██ возведён непосредственно вокруг него с целью изоляции и наблюдения. Первичные наблюдения выявили следующее:</p>
      <ul>
        <li>Объект обнаружен ████ года группой геологической разведки. Все члены группы впоследствии [<em>ЗАСЕКРЕЧЕНО</em>].</li>
        <li>Визуальный профиль аномалии не поддаётся стандартной классификации.</li>
        <li>Попытки приближения на расстояние менее ██ метров приводили к [<em>ДАННЫЕ УДАЛЕНЫ</em>].</li>
      </ul>
    </div>

    <!-- задачи -->
    <div class="section">
      <div class="section-label">Задача переведённого персонала</div>
      <p>Эвакуированные специалисты Зоны-40 обязаны в течение <strong>██ часов</strong> с момента прибытия приступить к составлению первичного описания и исследованию аномалии «Падший ангел». От персонала требуется:</p>
      <div class="grid-tasks">
        <div class="task-cell">Визуальная документация объекта</div>
        <div class="task-cell">Сбор физических образцов (при возможности)</div>
        <div class="task-cell">Предложение класса и протоколов сдерживания</div>
        <div class="task-cell">Ежесуточная сводка на имя M.L.</div>
      </div>
    </div>

    <!-- футер -->
    <div class="footer">
      <div class="footer-left">Безопасность прежде всего.<br>Мы наблюдаем. Мы сдерживаем. Мы защищаем.</div>
      <div class="footer-right">
        <div class="sig">— <strong>O5-3</strong></div>
        <div class="org">Совет O5 / SCP Foundation</div>
      </div>
    </div>

    <div class="bottom-note">Несанкционированное распространение данного документа карается по Протоколу ██-Омега</div>

  </div>

  <!-- маленькая "подпись" как на фото -->
  <div class="photo-tag">
    <span>⚡ архивная копия</span>
    <span>▸ зона-40 • падший ангел</span>
  </div>
</div>

</body>
</html>

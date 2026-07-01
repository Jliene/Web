<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>August - Monthly Celebration Calendar</title>
<style>

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Segoe UI', Verdana, Arial, sans-serif;
      background-color: #fdf6ec;
      color: #3a3a3a;
    }
    header.site-header {
      background-color: #2a6f6f;
      color: white;
      text-align: center;
      padding: 18px 10px;
    }
    header.site-header h1 { margin: 4px 0; font-size: 26px; }
    header.site-header p { margin: 2px 0; font-size: 14px; }
    main { max-width: 1000px; margin: 0 auto; padding: 20px; }
    .welcome-box {
      background-color: #ffffff;
      border: 2px solid #2a6f6f;
      border-radius: 12px;
      padding: 20px;
      margin-top: 20px;
      text-align: center;
    }
    .welcome-box p { font-size: 16px; line-height: 1.6; }
    .month-grid {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin-top: 24px;
    }
    .month-card {
      background-color: #ffffff;
      border: 2px solid #ff8c42;
      border-radius: 10px;
      width: 140px;
      text-align: center;
      padding: 14px 0;
      text-decoration: none;
      color: #2a6f6f;
      font-weight: bold;
      font-size: 16px;
      transition: background-color 0.3s, transform 0.2s;
    }
    .month-card:hover { background-color: #ff8c42; color: white; transform: scale(1.05); }
    .banner-img {
      width: 100%;
      height: 300px;
      object-fit: cover;
      border-radius: 14px;
      border: 4px solid #2a6f6f;
      margin-top: 16px;
    }
    .month-title {
      text-align: center;
      color: #2a6f6f;
      font-size: 30px;
      font-weight: bold;
      margin-bottom: 4px;
    }
    .month-year { text-align: center; color: #ff8c42; font-size: 18px; margin-top: 0; }
    .trivia-box {
      background-color: #fff4e6;
      border: 2px solid #ff8c42;
      border-radius: 12px;
      padding: 18px 22px;
      margin-top: 20px;
    }
    .trivia-box h2 { color: #2a6f6f; margin-top: 0; }
    .trivia-box p { font-size: 15px; line-height: 1.6; text-align: justify; }
    table.calendar {
      border-collapse: collapse;
      width: 100%;
      margin-top: 24px;
      background-color: #ffffff;
    }
    table.calendar th {
      background-color: #2a6f6f;
      color: white;
      padding: 10px;
      text-align: center;
      border: 1px solid #1f5454;
      font-size: 14px;
    }
    table.calendar td {
      border: 1px solid #cccccc;
      text-align: center;
      vertical-align: top;
      height: 90px;
      width: 14.28%;
      padding: 4px;
      font-size: 13px;
    }
    table.calendar td:hover { background-color: #fff4e6; }
    .day-num { font-weight: bold; color: #555555; }
    .birthday-cell { background-color: #ffe0b2; }
    .birthday-cell .day-num { color: #d35400; }
    .student-photo {
      width: 70px;
      height: 70px;
      object-fit: cover;
      border-radius: 50%;
      border: 2px solid #ff8c42;
      display: block;
      margin: 2px auto;
    }
    .student-name { font-size: 11px; font-weight: bold; color: #333333; }
    .cake { font-size: 13px; }
    .nav-buttons {
      display: flex;
      justify-content: space-between;
      margin-top: 30px;
      flex-wrap: wrap;
      gap: 10px;
    }
    .nav-buttons a {
      background-color: #2a6f6f;
      color: white;
      text-decoration: none;
      padding: 10px 18px;
      border-radius: 8px;
      font-weight: bold;
      font-size: 14px;
      transition: background-color 0.3s;
    }
    .nav-buttons a:hover { background-color: #ff8c42; }
    footer {
      text-align: center;
      background-color: #1f5454;
      color: white;
      padding: 16px;
      margin-top: 40px;
      font-size: 13px;
    }
    footer p { margin: 3px 0; }

</style>
</head>
<body>
  <header class="site-header">
    <h1>📅 Monthly Celebration Calendar</h1>
    <p>Student: Maria Santos | ICT 10 - Aristotle</p>
  </header>

  <main>
    <h2 class="month-title">August 2026</h2>
    <p class="month-year">Buwan ng Wika</p>
    <img class="banner-img" src="images/august.jpg" alt="August banner">

    <div class="trivia-box">
      <h2>Did You Know?</h2>
      <p>Buwan ng Wika, or National Language Month, is celebrated every August to honor the Filipino language. Schools hold poetry recitations, essay writing contests, and cultural shows. The celebration also coincides with the birth month of President Manuel L. Quezon, known as the Father of the National Language. It strengthens national identity and pride in Filipino heritage.</p>
    </div>

    <table class="calendar">
<tr><th>Sunday</th><th>Monday</th><th>Tuesday</th><th>Wednesday</th><th>Thursday</th><th>Friday</th><th>Saturday</th></tr>
<tr><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td><span class="day-num">1</span></td></tr>
<tr><td><span class="day-num">2</span></td><td><span class="day-num">3</span></td><td><span class="day-num">4</span></td><td><span class="day-num">5</span></td><td><span class="day-num">6</span></td><td><span class="day-num">7</span></td><td><span class="day-num">8</span></td></tr>
<tr><td><span class="day-num">9</span></td><td><span class="day-num">10</span></td><td><span class="day-num">11</span></td><td><span class="day-num">12</span></td><td><span class="day-num">13</span></td><td><span class="day-num">14</span></td><td class="birthday-cell"><span class="day-num">15</span><br><img class="student-photo" src="images/student7.jpg" alt="Samantha Cruz"><span class="student-name">Samantha Cruz</span><br><span class="cake">🎂 Birthday</span></td></tr>
<tr><td><span class="day-num">16</span></td><td><span class="day-num">17</span></td><td><span class="day-num">18</span></td><td><span class="day-num">19</span></td><td><span class="day-num">20</span></td><td><span class="day-num">21</span></td><td><span class="day-num">22</span></td></tr>
<tr><td><span class="day-num">23</span></td><td><span class="day-num">24</span></td><td><span class="day-num">25</span></td><td class="birthday-cell"><span class="day-num">26</span><br><img class="student-photo" src="images/student8.jpg" alt="Adrian Domingo"><span class="student-name">Adrian Domingo</span><br><span class="cake">🎂 Birthday</span></td><td><span class="day-num">27</span></td><td><span class="day-num">28</span></td><td><span class="day-num">29</span></td></tr>
<tr><td><span class="day-num">30</span></td><td><span class="day-num">31</span></td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td><td>&nbsp;</td></tr>
</table>

    <div class="nav-buttons">
      <a href="july.html">⬅ Previous: July</a>
      <a href="index.html">🏠 Home</a>
      <a href="september.html">Next: September ➡</a>
    </div>
  </main>

  <footer>
    <p>Maria Santos</p>
    <p>ICT 10 - Aristotle</p>
    <p>Date Submitted: June 30, 2026</p>
  </footer>
</body>
</html>

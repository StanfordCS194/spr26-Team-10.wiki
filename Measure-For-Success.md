<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Measure For Success</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      font-size: 13px;
      padding: 30px;
      color: #000;
    }

    table {
      border-collapse: collapse;
      margin-bottom: 36px;
    }

    th, td {
      border: 1px solid #999;
      padding: 6px 10px;
      text-align: left;
      vertical-align: top;
    }

    /* ── Score Key ── */
    .score-key-title {
      background-color: #f3f3f3;
      text-align: center;
      font-weight: bold;
    }

    .score-not-started    { background-color: #f4cccc; text-align: center; }
    .score-tbd            { background-color: #fce5cd; text-align: center; }
    .score-on-track       { background-color: #fff2cc; text-align: center; }
    .score-delivered      { background-color: #d9ead3; text-align: center; }
    .score-beyond         { background-color: #b6d7a8; text-align: center; }

    /* ── OKR Table ── */
    .okr-header {
      background-color: #f3f3f3;
      font-weight: bold;
      text-align: center;
    }

    .okr-o   td:nth-child(2), .okr-o   td:nth-child(3) { background-color: #d9ead3; }
    .okr-kr1 td:nth-child(2), .okr-kr1 td:nth-child(3) { background-color: #d9ead3; }
    .okr-kr2 td:nth-child(2), .okr-kr2 td:nth-child(3) { background-color: #fff2cc; }
    .okr-kr3 td:nth-child(2), .okr-kr3 td:nth-child(3) { background-color: #f4cccc; }

    /* ── KPI Table ── */
    .kpi-header {
      background-color: #f3f3f3;
      font-weight: bold;
    }

    .kpi-green  { background-color: #d9ead3; }
    .kpi-yellow { background-color: #fff2cc; }
    .kpi-purple { background-color: #d9d2e9; }
    .kpi-plain  { background-color: #ffffff; }
  </style>
</head>
<body>

  <!-- ── Score Key ── -->
  <table>
    <tr>
      <td colspan="5" class="score-key-title">Score Key</td>
    </tr>
    <tr>
      <td class="score-not-started">0 - Not Started</td>
      <td class="score-tbd">0.3 - To Be Determined</td>
      <td class="score-on-track">0.5 - On Track</td>
      <td class="score-delivered">1.0 - Delivered</td>
      <td class="score-beyond">1.0 - Beyond Expectations</td>
    </tr>
  </table>

  <!-- ── OKR Table ── -->
  <table>
    <tr>
      <td style="border:1px solid #999; background:#fff;"></td>
      <th class="okr-header" style="width:300px;">Objectives and Key Results (OKRs)</th>
      <th class="okr-header" style="width:200px;">Scores and Notes</th>
    </tr>
    <tr class="okr-o">
      <td><strong>O</strong></td>
      <td></td>
      <td></td>
    </tr>
    <tr class="okr-kr1">
      <td><strong>KR1</strong></td>
      <td></td>
      <td></td>
    </tr>
    <tr class="okr-kr2">
      <td><strong>KR2</strong></td>
      <td></td>
      <td></td>
    </tr>
    <tr class="okr-kr3">
      <td><strong>KR3</strong></td>
      <td></td>
      <td></td>
    </tr>
  </table>

  <!-- ── KPI Table ── -->
  <table>
    <tr>
      <th class="kpi-header" style="width:220px;">Key Performance Indicators (KPIs)</th>
      <th class="kpi-header" style="width:280px;">Details</th>
      <th class="kpi-header" style="width:250px;">Relevant Metrics and Notes</th>
    </tr>
    <tr>
      <td class="kpi-plain">Avg session duration</td>
      <td class="kpi-green">Time tracked from application launch to 10+ minutes of inactivity, subtracting the period of time from total time - last action to account for inactivity (we assume the user forgot to exit app)</td>
      <td class="kpi-green">In external playtests of live experiences, users spent an average of 190 seconds doing X which exceeded our goal</td>
    </tr>
    <tr>
      <td class="kpi-plain">% of users who return within 1st week of use</td>
      <td class="kpi-plain"></td>
      <td class="kpi-plain"></td>
    </tr>
    <tr>
      <td class="kpi-plain"># of clicks clicks/# of options selected per session per user</td>
      <td class="kpi-yellow">We believe that clicking or choosing more options is a measure of user engagement</td>
      <td class="kpi-yellow">Using rapid prototypes we determined users like options presented in list form. We implemented this and saw a 30% increase in clicks per session.</td>
    </tr>
    <tr>
      <td class="kpi-plain">&lt;Anything you can measure that shows you are progressing toward your OKR&gt;</td>
      <td class="kpi-plain">&lt;The user behaviors examples above are great, but KPIs can also be performance or functionality related if that rolls up to your OKR&gt;</td>
      <td class="kpi-plain">&lt;any measurable thing that gives you signal toward achieving your OKR&gt;</td>
    </tr>
    <tr>
      <td class="kpi-purple"></td>
      <td class="kpi-purple"></td>
      <td class="kpi-purple"></td>
    </tr>
  </table>

</body>
</html>
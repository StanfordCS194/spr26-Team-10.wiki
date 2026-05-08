<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
</head>

<body>

  <!-- ── OKR Table ── -->
  <table>
    <tr>
      <td style="border:1px solid #999; background:#fff;"></td>
      <th class="okr-header" style="width:300px;">Objectives and Key Results (OKRs)</th>
      <th class="okr-header" style="width:200px;">Scores and Notes</th>
    </tr>

    <tr class="okr-o">
      <td><strong>O</strong></td>
      <td>Make completing forms and understanding daily government correspondence accessible and easy for everyone.</td>
      <td>0.6, MVP done.</td>
    </tr>

    <tr class="okr-kr1">
      <td><strong>KR1</strong></td>
      <td>Research the users' biggest pain points: what specifically makes completing forms hard? Is it the language barrier, the legal jargon, or the sheer amount of text?</td>
      <td>0.8, customer research analysis done. Sample pool is a little small, so we want to grow it to get a more accurate picture.</td>
    </tr>

    <tr class="okr-kr2">
      <td><strong>KR2</strong></td>
      <td>Identify 3+ features we can use to tackle these pain points while providing an easy-to-use and frictionless platform.</td>
      <td>0.7, PRD completed and reiterated upon; features are clearly outlined and identified.</td>
    </tr>

    <tr class="okr-kr3">
      <td><strong>KR3</strong></td>
      <td>Deploy platform to users and measure reactions to it. How frictionless is its use? How much time is it saving for users? How confident are our users with the platform without needing to ask somebody else for clarification?</td>
      <td>0.5, platform has been deployed on Vercel. I showed the form-completion flow to my roommate as an informal early user test. They were able to understand the main flow, but more testing is needed with additional users to measure completion time, confusion points, and confidence more accurately.</td>
    </tr>

    <tr class="okr-kr4">
      <td><strong>KR4</strong></td>
      <td>Establish persistent backend storage so that all user chat sessions and messages are captured in a structured database, enabling future personalization and analytics.</td>
      <td>0.7, Supabase schema deployed (documents, chat_sessions, messages tables); chat route now writes every message to DB.</td>
    </tr>

    <tr class="okr-kr5">
      <td><strong>KR5</strong></td>
      <td>Build a government form content pipeline that grounds AI responses in verified official sources, reducing hallucination and improving answer accuracy.</td>
      <td>0.6, scraper rewired to write directly to Supabase form_reference table; chat route retrieves relevant sections per query.</td>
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
      <td class="kpi-plain"># of prompts sent per section/question on the form per user</td>
      <td class="kpi-green">The scraper digests the blank form and is able to know how many sections/questions there are. This KPI tracks the number of prompts per section/question on the form per user. The more a user has to prompt the platform for more information, the more friction there is in the user experience.</td>
      <td class="kpi-green">Target: &lt;1.5 prompts per field. More often than not, a field should be filled with just one prompt.</td>
    </tr>

    <tr>
      <td class="kpi-plain">% of users who use platform for more than 1 form</td>
      <td class="kpi-plain">We believe that a user returning to use the platform again is a measure of user satisfaction.</td>
      <td class="kpi-plain">Target: &gt;80% of users who filled a form return.</td>
    </tr>

    <tr>
      <td class="kpi-plain">Average time to complete one form section</td>
      <td class="kpi-yellow">Measures how long it takes a user to complete a section of a government form using the platform. To get an early signal, I walked through the form-completion flow with my roommate and observed where they slowed down, hesitated, or needed clarification.</td>
      <td class="kpi-yellow">Target: users complete each section in under 5 minutes on average. Current note: initial roommate walkthrough showed the flow was understandable, but more testing is needed with additional users to confirm timing and friction points.</td>
    </tr>

    <tr>
      <td class="kpi-plain">AI model factual accuracy rate (%age)</td>
      <td class="kpi-plain">We believe that it is extremely important that the model is highly accurate in the responses it gives and the user guidance it provides.</td>
      <td class="kpi-plain">Target: &gt;95% of AI responses have no errors that would cause an incorrect form field.</td>
    </tr>

    <tr>
      <td class="kpi-purple">Task completion rate (%age)</td>
      <td class="kpi-purple">We believe that it will be important for users to start and finish the task of filling their government forms or return to complete the task.</td>
      <td class="kpi-purple">Target: &gt;80% of tasks started by a user are completed within 48 hours.</td>
    </tr>

    <tr>
      <td class="kpi-plain">% of chat sessions successfully persisted to the database</td>
      <td class="kpi-plain">Every chat session and message should be reliably stored in Supabase. A high persistence rate confirms backend stability and enables future features like session history and personalization.</td>
      <td class="kpi-plain">Target: &gt;99% persistence rate; currently tracking via messages table.</td>
    </tr>

    <tr>
      <td class="kpi-plain">% of AI responses grounded in official form reference content</td>
      <td class="kpi-plain">Measures how often the chat route successfully retrieves relevant content from the form_reference table to include in the AI prompt, reducing hallucination and improving answer reliability.</td>
      <td class="kpi-plain">Target: &gt;80% of queries return at least one matching reference row.</td>
    </tr>
  </table>

</body>
</html>
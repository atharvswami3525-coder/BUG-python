<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>🐍 My Python Learning Journey | CodeWithHarry</title>
  <style>
    /* Root Theme Color Variables */
    :root {
      --bg: #0d1117;
      --card: #161b22;
      --border: #30363d;
      --text: #e6edf3;
      --muted: #8b949e;
      --accent: #3fb950;
      --blue: #58a6ff;
      --yellow: #e3b341;
      --purple: #bc8cff;
    }

    /* Global Box-Sizing and Reset */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem 1rem;
    }

    .container {
      max-width: 960px;
      margin: 0 auto;
    }

    /* Header Hero */
    header {
      background: linear-gradient(135deg, #161b22 0%, #1f2937 100%);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 2.5rem 2rem;
      margin-bottom: 2rem;
      text-align: center;
    }

    header h1 {
      font-size: 2.1rem;
      margin-bottom: 0.5rem;
    }

    header p {
      color: var(--muted);
      font-size: 1.05rem;
      max-width: 680px;
      margin: 0 auto 1.25rem;
    }

    .badges {
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
      gap: 0.6rem;
    }

    .pill {
      background: #21262d;
      border: 1px solid var(--border);
      padding: 0.35rem 0.85rem;
      border-radius: 999px;
      font-size: 0.85rem;
      color: var(--text);
    }

    /* Section Styling */
    section {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 1.75rem;
      margin-bottom: 1.75rem;
    }

    h2 {
      font-size: 1.35rem;
      margin-bottom: 1rem;
      padding-bottom: 0.5rem;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    /* Progress Bar */
    .progress-wrap {
      background: #21262d;
      border-radius: 999px;
      height: 14px;
      overflow: hidden;
      margin: 0.75rem 0 0.4rem;
      border: 1px solid var(--border);
    }

    .progress-fill {
      background: linear-gradient(90deg, var(--blue), var(--accent));
      width: 35%; /* Update this % as you progress! */
      height: 100%;
    }

    .progress-label {
      font-size: 0.85rem;
      color: var(--muted);
      display: flex;
      justify-content: space-between;
    }

    /* Table */
    table {
      width: 100%;
      border-collapse: collapse;
      margin-top: 0.5rem;
      font-size: 0.93rem;
    }

    th, td {
      text-align: left;
      padding: 0.75rem 0.85rem;
      border-bottom: 1px solid var(--border);
    }

    th {
      color: var(--blue);
      font-weight: 600;
      background: #1c2128;
    }

    tr:hover {
      background: rgba(88, 166, 255, 0.05);
    }

    code {
      background: #21262d;
      color: var(--yellow);
      padding: 0.15rem 0.4rem;
      border-radius: 5px;
      font-family: "Fira Code", Consolas, monospace;
      font-size: 0.85rem;
    }

    .badge-done {
      background: rgba(63, 185, 80, 0.15);
      color: var(--accent);
      border: 1px solid rgba(63, 185, 80, 0.4);
      padding: 0.2rem 0.6rem;
      border-radius: 6px;
      font-size: 0.8rem;
      font-weight: 600;
    }

    .badge-pending {
      background: rgba(227, 179, 65, 0.15);
      color: var(--yellow);
      border: 1px solid rgba(227, 179, 65, 0.4);
      padding: 0.2rem 0.6rem;
      border-radius: 6px;
      font-size: 0.8rem;
      font-weight: 600;
    }

    /* Project Cards Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 1rem;
    }

    .project-card {
      background: #1c2128;
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 1.1rem;
      transition: transform 0.2s ease, border-color 0.2s ease;
    }

    .project-card:hover {
      transform: translateY(-3px);
      border-color: var(--blue);
    }

    .project-card h3 {
      font-size: 1.05rem;
      margin-bottom: 0.4rem;
      color: var(--purple);
    }

    .project-card p {
      font-size: 0.88rem;
      color: var(--muted);
    }

    /* Setup Pre Block */
    pre {
      background: #010409;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1rem;
      overflow-x: auto;
      font-size: 0.88rem;
      color: #c9d1d9;
    }

    pre code {
      background: transparent;
      color: inherit;
      padding: 0;
    }

    a {
      color: var(--blue);
      text-decoration: none;
    }

    a:hover {
      text-decoration: underline;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.88rem;
      margin-top: 2rem;
    }
  </style>
</head>
<body>
  <div class="container">

    <!-- HERO HEADER -->
    <header>
      <h1>🐍 My Python Learning Repository</h1>
      <p>
        Documenting my hands-on coding journey, practice sets, handwritten notes, and real-world AI projects while learning from <strong>CodeWithHarry's Complete Python Course</strong>.
      </p>
      <div class="badges">
        <span class="pill">🎯 Status: Actively Learning</span>
        <span class="pill">💻 Python 3.12+</span>
        <span class="pill">📘 13 Chapters + 13 Practice Sets</span>
        <span class="pill">🤖 4 Real-World Projects</span>
      </div>
    </header>

    <!-- LEARNING PROGRESS -->
    <section>
      <h2>📊 Course Progress Tracker</h2>
      <p>Tracking my completion across all 10 hours and 53 minutes of the course:</p>
      <div class="progress-wrap">
        <div class="progress-fill"></div>
      </div>
      <div class="progress-label">
        <span>Chapters 0 – 5 Completed</span>
        <span>35% Complete 🚀</span>
      </div>
    </section>

    <!-- CHAPTER SYLLABUS TABLE -->
    <section>
      <h2>📚 Chapter-Wise Notes &amp; Timestamps</h2>
      <table>
        <thead>
          <tr>
            <th>Time</th>
            <th>Chapter &amp; Topic</th>
            <th>Key Concepts Learned</th>
            <th>Status</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><code>00:02:05</code></td>
            <td><strong>Ch 0:</strong> Setup &amp; Basics</td>
            <td>Python installation, PATH config, VS Code setup</td>
            <td><span class="badge-done">Completed ✅</span></td>
          </tr>
          <tr>
            <td><code>00:09:41</code></td>
            <td><strong>Ch 1:</strong> Modules &amp; pip</td>
            <td><code>pip</code>, REPL, comments, <code>pyjokes</code>, <code>pyttsx3</code></td>
            <td><span class="badge-done">Completed ✅</span></td>
          </tr>
          <tr>
            <td><code>00:34:55</code></td>
            <td><strong>Ch 2:</strong> Variables &amp; Data Types</td>
            <td><code>int</code>, <code>float</code>, <code>str</code>, <code>bool</code>, operators, <code>input()</code></td>
            <td><span class="badge-done">Completed ✅</span></td>
          </tr>
          <tr>
            <td><code>01:15:57</code></td>
            <td><strong>Ch 3:</strong> Strings</td>
            <td>Slicing <code>[start:end:step]</code>, string methods, f-strings</td>
            <td><span class="badge-done">Completed ✅</span></td>
          </tr>
          <tr>
            <td><code>01:50:53</code></td>
            <td><strong>Ch 4:</strong> Lists &amp; Tuples</td>
            <td>Mutable lists vs. immutable tuples, sorting &amp; indexing</td>
            <td><span class="badge-done">Completed ✅</span></td>
          </tr>
          <tr>
            <td><code>02:25:56</code></td>
            <td><strong>Ch 5:</strong> Dictionary &amp; Sets</td>
            <td>Key-value pairs, <code>.get()</code>, unique sets, union &amp; intersection</td>
            <td><span class="badge-done">Completed ✅</span></td>
          </tr>
          <tr>
            <td><code>03:09:41</code></td>
            <td><strong>Ch 6:</strong> Conditionals</td>
            <td><code>if</code>, <code>elif</code>, <code>else</code>, logical &amp; membership operators</td>
            <td><span class="badge-pending">Up Next ⏳</span></td>
          </tr>
          <tr>
            <td><code>03:58:17</code></td>
            <td><strong>Ch 7:</strong> Loops</td>
            <td><code>while</code>, <code>for</code>, <code>range()</code>, <code>break</code>, <code>continue</code>, <code>pass</code></td>
            <td><span class="badge-pending">Pending 📌</span></td>
          </tr>
          <tr>
            <td><code>04:50:53</code></td>
            <td><strong>Ch 8:</strong> Functions &amp; Recursion</td>
            <td><code>def</code>, default args, <code>return</code>, recursive base cases</td>
            <td><span class="badge-pending">Pending 📌</span></td>
          </tr>
          <tr>
            <td><code>05:54:50</code></td>
            <td><strong>Ch 9:</strong> File I/O</td>
            <td>Reading/writing files with <code>with open()</code></td>
            <td><span class="badge-pending">Pending 📌</span></td>
          </tr>
          <tr>
            <td><code>06:42:22</code></td>
            <td><strong>Ch 10 &amp; 11:</strong> OOP &amp; Inheritance</td>
            <td>Classes, objects, <code>__init__</code>, <code>super()</code>, dunder methods</td>
            <td><span class="badge-pending">Pending 📌</span></td>
          </tr>
          <tr>
            <td><code>08:00:00+</code></td>
            <td><strong>Ch 12 &amp; 13:</strong> Advanced Python</td>
            <td>Walrus <code>:=</code>, <code>try-except</code>, list comprehensions, <code>venv</code>, <code>lambda</code></td>
            <td><span class="badge-pending">Pending 📌</span></td>
          </tr>
        </tbody>
      </table>
    </section>

    <!-- PROJECTS SHOWCASE -->
    <section>
      <h2>🛠️ Projects Built in This Course</h2>
      <div class="grid">
        <div class="project-card">
          <h3>🎮 1. Snake, Water, Gun</h3>
          <p>CLI game built at <code>05:34:55</code> using Python's <code>random</code> module and conditional logic.</p>
        </div>
        <div class="project-card">
          <h3>🎯 2. The Perfect Guess</h3>
          <p>Number guessing game using <code>while</code> loops, <code>randint()</code>, and attempt tracking.</p>
        </div>
        <div class="project-card">
          <h3>🤖 3. Jarvis AI Assistant</h3>
          <p>Voice-activated assistant using <code>SpeechRecognition</code>, <code>pyttsx3</code>, and OpenAI API.</p>
        </div>
        <div class="project-card">
          <h3>💬 4. Auto-Reply AI Bot</h3>
          <p>Screen automation bot using <code>pyautogui</code>, <code>pyperclip</code>, and AI chat responses.</p>
        </div>
      </div>
    </section>

    <!-- HOW TO RUN -->
    <section>
      <h2>⚡ Quick Start &amp; Environment Setup</h2>
      <pre><code># 1. Clone my repository
git clone https://github.com/your-username/python-learning-journey.git

# 2. Create &amp; activate a virtual environment
python -m venv venv
venv\Scripts\activate   # Windows

# 3. Install packages used in chapters &amp; AI projects
pip install pyjokes pyttsx3 SpeechRecognition pyautogui pyperclip openai</code></pre>
    </section>

    <!-- FOOTER -->
    <footer>
      <p>
        🎓 Student Learning Log • Reference Course:
        <a href="https://youtu.be/UrsmFxEIp5k" target="_blank">CodeWithHarry Python Full Course</a> |
        <a href="https://github.com/CodeWithHarry/The-Ultimate-Python-Course" target="_blank">Official GitHub Notes</a>
      </p>
    </footer>

  </div>
</body>
</html>

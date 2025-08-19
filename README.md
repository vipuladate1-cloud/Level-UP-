# Level-UP-
Level UP 
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Gamified Task Tracker</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #121212;
      color: #fff;
      margin: 0;
      padding: 20px;
    }
    h1, h2 {
      text-align: center;
    }
    .time-bar {
      text-align: center;
      margin-bottom: 20px;
    }
    .streak {
      font-size: 18px;
      margin-top: 10px;
      color: #ffcc00;
    }
    .task-section {
      margin: 20px 0;
    }
    .task {
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: #1e1e1e;
      padding: 10px;
      margin: 5px 0;
      border-radius: 5px;
    }
    .progress-container {
      margin: 20px 0;
    }
    .progress-bar {
      background: #333;
      border-radius: 10px;
      overflow: hidden;
      margin: 10px 0;
    }
    .progress {
      height: 20px;
      background: linear-gradient(90deg, #00ff88, #00ccff);
      width: 0%;
      transition: width 0.5s;
    }
    .level-bar {
      width: 100%;
      height: 25px;
      background: #444;
      border-radius: 10px;
      overflow: hidden;
      margin: 10px 0;
    }
    .level-progress {
      height: 100%;
      background: linear-gradient(90deg, #ff4444, #ff8800);
      width: 0%;
      transition: width 0.5s;
    }
    button {
      background: #00ccff;
      border: none;
      padding: 5px 10px;
      border-radius: 5px;
      cursor: pointer;
    }
    button:hover {
      background: #0099cc;
    }
    .insights {
      margin-top: 20px;
      padding: 10px;
      background: #222;
      border-radius: 10px;
    }
  </style>
</head>
<body>
  <h1>⚡ Gamified Task Tracker</h1>

  <div class="time-bar">
    <div id="datetime"></div>
    <div class="streak">🔥 Streak: <span id="streak">0</span> days</div>
  </div>

  <div class="task-section">
    <h2>80% Important Tasks</h2>
    <div id="importantTasks"></div>
    <button onclick="addTask('important')">+ Add Important Task</button>
  </div>

  <div class="task-section">
    <h2>20% Other Tasks</h2>
    <div id="otherTasks"></div>
    <button onclick="addTask('other')">+ Add Other Task</button>
  </div>

  <h2>🎮 Level Progress</h2>
  <div class="level-bar"><div id="levelProgress" class="level-progress"></div></div>
  <div>Level: <span id="level">1</span> | Points: <span id="points">0</span></div>

  <h2>📊 Progress Bars</h2>
  <div class="progress-container">
    Overall Progress
    <div class="progress-bar"><div id="overallProgress" class="progress"></div></div>
    Business Progress
    <div class="progress-bar"><div id="businessProgress" class="progress"></div></div>
    Personal Growth
    <div class="progress-bar"><div id="personalProgress" class="progress"></div></div>
  </div>

  <div class="insights">
    <h2>📌 Daily Insights</h2>
    <div id="insightsLog">Complete tasks to see insights...</div>
  </div>

  <script>
    let streak = 0;
    let points = 0;
    let level = 1;
    let tasks = { important: [], other: [] };

    function updateDateTime() {
      const now = new Date();
      document.getElementById("datetime").innerText = now.toLocaleString();
    }
    setInterval(updateDateTime, 1000);
    updateDateTime();

    function addTask(type) {
      const taskName = prompt("Enter task name:");
      if (!taskName) return;
      const task = { name: taskName, done: false, type: type };
      tasks[type].push(task);
      renderTasks();
    }

    function toggleTask(type, index) {
      tasks[type][index].done = !tasks[type][index].done;
      updatePoints();
      renderTasks();
    }

    function removeTask(type, index) {
      tasks[type].splice(index, 1);
      renderTasks();
    }

    function renderTasks() {
      ["important", "other"].forEach(type => {
        const container = document.getElementById(type + "Tasks");
        container.innerHTML = "";
        tasks[type].forEach((task, i) => {
          container.innerHTML += `
            <div class="task">
              <span style="text-decoration:${task.done ? 'line-through' : 'none'}">
                ${task.name}
              </span>
              <div>
                <button onclick="toggleTask('${type}', ${i})">${task.done ? 'Undo' : 'Done'}</button>
                <button onclick="removeTask('${type}', ${i})">❌</button>
              </div>
            </div>`;
        });
      });
    }

    function updatePoints() {
      points = 0;
      let totalTasks = 0, completed = 0;

      for (let type in tasks) {
        tasks[type].forEach(t => {
          totalTasks++;
          if (t.done) {
            if (type === "important") points += 10;
            else points += 6;
            completed++;
          }
        });
      }

      let neededPoints = level * 50;
      if (points >= neededPoints) {
        level++;
        points = 0;
        alert("🎉 Level Up! You reached Level " + level);
      }

      document.getElementById("points").innerText = points;
      document.getElementById("level").innerText = level;
      document.getElementById("levelProgress").style.width = (points / neededPoints * 100) + "%";

      document.getElementById("overallProgress").style.width = (completed / (totalTasks || 1) * 100) + "%";
      document.getElementById("businessProgress").style.width = (Math.random() * 100) + "%";
      document.getElementById("personalProgress").style.width = (Math.random() * 100) + "%";

      document.getElementById("insightsLog").innerText = `You completed ${completed}/${totalTasks} tasks today. Keep improving!`;
    }
  </script>
</body>
</html>

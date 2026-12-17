<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>집중 타이머 & 할 일</title>
  <style>
    :root {
      --bg: #f5f7fb;
      --card: #ffffff;
      --text: #222222;
      --muted: #666666;
      --border: #e5e7eb;
      --primary: #2563eb;
      --secondary-bg: #e5e7eb;
      --secondary-text: #111111;
      --shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
    }

    body.dark {
      --bg: #111827;
      --card: #1f2937;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --border: #374151;
      --primary: #3b82f6;
      --secondary-bg: #374151;
      --secondary-text: #f3f4f6;
      --shadow: 0 2px 10px rgba(0, 0, 0, 0.35);
    }

    body {
      font-family: Arial, sans-serif;
      max-width: 480px;
      margin: 32px auto;
      padding: 20px;
      background: var(--bg);
      color: var(--text);
      transition: background 0.2s ease, color 0.2s ease;
    }

    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 16px;
    }

    .top-bar h1 {
      font-size: 20px;
      margin: 0;
    }

    .card {
      background: var(--card);
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 16px;
      box-shadow: var(--shadow);
      border: 1px solid var(--border);
    }

    .card h2 {
      margin-top: 0;
      font-size: 18px;
    }

    .timer {
      font-size: 44px;
      font-weight: bold;
      text-align: center;
      margin: 14px 0;
      letter-spacing: 1px;
    }

    .row {
      display: flex;
      gap: 8px;
      justify-content: center;
      flex-wrap: wrap;
      margin-bottom: 10px;
    }

    .preset-row {
      display: flex;
      gap: 6px;
      justify-content: center;
      flex-wrap: wrap;
      margin-top: 12px;
    }

    button {
      padding: 8px 14px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      background: var(--primary);
      color: #fff;
      font-size: 14px;
      transition: opacity 0.15s ease;
    }

    button:hover {
      opacity: 0.9;
    }

    button.secondary {
      background: var(--secondary-bg);
      color: var(--secondary-text);
    }

    button.small {
      padding: 6px 10px;
      font-size: 13px;
    }

    input[type="text"],
    input[type="number"] {
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 14px;
      background: var(--card);
      color: var(--text);
    }

    input[type="text"] {
      flex: 1;
    }

    input[type="number"] {
      width: 72px;
      text-align: center;
    }

    ul {
      list-style: none;
      padding: 0;
      margin-top: 12px;
      margin-bottom: 0;
    }

    li {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 4px;
      border-bottom: 1px solid var(--border);
      gap: 8px;
    }

    li:last-child {
      border-bottom: none;
    }

    .done {
      text-decoration: line-through;
      color: var(--muted);
    }

    .todo-text {
      cursor: pointer;
      flex: 1;
      word-break: break-word;
    }

    .helper {
      font-size: 12px;
      color: var(--muted);
      text-align: center;
      margin-top: 6px;
    }
  </style>
</head>
<body>
  <div class="top-bar">
    <h1>집중 타이머 & 할 일</h1>
    <button id="themeBtn" class="secondary small">다크 모드</button>
  </div>

  <div class="card">
    <h2>집중 타이머</h2>
    <div class="timer" id="timer">25:00</div>
    <div class="row">
      <button id="startBtn">시작</button>
      <button class="secondary" id="pauseBtn">일시정지</button>
      <button class="secondary" id="resetBtn">초기화</button>
    </div>

    <div class="preset-row">
      <button class="secondary small preset-btn" data-min="10">10분</button>
      <button class="secondary small preset-btn" data-min="25">25분</button>
      <button class="secondary small preset-btn" data-min="50">50분</button>
      <input type="number" id="customMinutes" min="1" max="180" value="25" />
      <button class="small" id="applyMinBtn">적용</button>
    </div>
    <div class="helper">1~180분 사이로 직접 설정할 수 있어요.</div>
  </div>

  <div class="card">
    <h2>오늘 할 일</h2>
    <div class="row">
      <input type="text" id="todoInput" placeholder="할 일을 입력하세요" />
      <button id="addBtn">추가</button>
    </div>
    <ul id="todoList"></ul>
  </div>

  <script>
    // 1. 다크 모드 설정 및 저장
    const themeBtn = document.getElementById("themeBtn");
    const savedTheme = localStorage.getItem("theme");

    function applyTheme(theme) {
      if (theme === "dark") {
        document.body.classList.add("dark");
        themeBtn.textContent = "라이트 모드";
      } else {
        document.body.classList.remove("dark");
        themeBtn.textContent = "다크 모드";
      }
      localStorage.setItem("theme", theme);
    }

    applyTheme(savedTheme === "dark" ? "dark" : "light");

    themeBtn.addEventListener("click", () => {
      const isDark = document.body.classList.contains("dark");
      applyTheme(isDark ? "light" : "dark");
    });

    // 2. 타이머 및 시간 설정
    let defaultMinutes = Number(localStorage.getItem("timer_minutes")) || 25;
    let secondsLeft = defaultMinutes * 60;
    let intervalId = null;

    const timerEl = document.getElementById("timer");
    const startBtn = document.getElementById("startBtn");
    const pauseBtn = document.getElementById("pauseBtn");
    const resetBtn = document.getElementById("resetBtn");
    const customMinutesInput = document.getElementById("customMinutes");
    const applyMinBtn = document.getElementById("applyMinBtn");
    const presetBtns = document.querySelectorAll(".preset-btn");

    customMinutesInput.value = defaultMinutes;

    function renderTimer() {
      const mins = String(Math.floor(secondsLeft / 60)).padStart(2, "0");
      const secs = String(secondsLeft % 60).padStart(2, "0");
      timerEl.textContent = `${mins}:${secs}`;
    }

    function stopTimer() {
      clearInterval(intervalId);
      intervalId = null;
    }

    function setTimerMinutes(minutes) {
      const validMinutes = Math.min(180, Math.max(1, Math.floor(minutes)));
      defaultMinutes = validMinutes;
      secondsLeft = validMinutes * 60;
      customMinutesInput.value = validMinutes;
      localStorage.setItem("timer_minutes", String(validMinutes));
      stopTimer();
      renderTimer();
    }

    startBtn.addEventListener("click", () => {
      if (intervalId) return;
      intervalId = setInterval(() => {
        if (secondsLeft > 0) {
          secondsLeft -= 1;
          renderTimer();
        } else {
          stopTimer();
          alert("집중 시간이 끝났어요!");
        }
      }, 1000);
    });

    pauseBtn.addEventListener("click", stopTimer);

    resetBtn.addEventListener("click", () => {
      stopTimer();
      secondsLeft = defaultMinutes * 60;
      renderTimer();
    });

    presetBtns.forEach((btn) => {
      btn.addEventListener("click", () => {
        setTimerMinutes(Number(btn.dataset.min));
      });
    });

    applyMinBtn.addEventListener("click", () => {
      const value = Number(customMinutesInput.value);
      if (!value || value < 1) {
        alert("1분 이상의 숫자를 입력해 주세요.");
        return;
      }
      setTimerMinutes(value);
    });

    customMinutesInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") applyMinBtn.click();
    });

    // 3. 할 일 목록
    const todoInput = document.getElementById("todoInput");
    const addBtn = document.getElementById("addBtn");
    const todoList = document.getElementById("todoList");
    let todos = JSON.parse(localStorage.getItem("my_todos") || "[]");

    function saveAndRenderTodos() {
      localStorage.setItem("my_todos", JSON.stringify(todos));
      todoList.innerHTML = "";
      todos.forEach((todo, index) => {
        const li = document.createElement("li");
        const span = document.createElement("span");
        span.textContent = todo.text;
        span.className = todo.done ? "todo-text done" : "todo-text";
        span.addEventListener("click", () => {
          todos[index].done = !todos[index].done;
          saveAndRenderTodos();
        });

        const delBtn = document.createElement("button");
        delBtn.textContent = "삭제";
        delBtn.className = "secondary small";
        delBtn.addEventListener("click", () => {
          todos.splice(index, 1);
          saveAndRenderTodos();
        });

        li.appendChild(span);
        li.appendChild(delBtn);
        todoList.appendChild(li);
      });
    }

    addBtn.addEventListener("click", () => {
      const text = todoInput.value.trim();
      if (!text) return;
      todos.push({ text, done: false });
      todoInput.value = "";
      saveAndRenderTodos();
    });

    todoInput.addEventListener("keydown", (e) => {
      if (e.key === "Enter") addBtn.click();
    });

    renderTimer();
    saveAndRenderTodos();
  </script>
</body>
</html>

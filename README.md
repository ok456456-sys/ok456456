 <!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>진로별 핵심역량 어휘사전 (샘플)</title>
  <!-- CSV 파싱 라이브러리 (구글 시트 연동용) -->
  <script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"></script>
  <style>
    :root {
      --bg: #f4f6fa;
      --card: #ffffff;
      --primary: #2563eb;
      --primary-dark: #1d4ed8;
      --text: #1e293b;
      --muted: #64748b;
      --border: #e2e8f0;
      --accent-bg: #eff6ff;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, 'Malgun Gothic', sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
    }

    /* 비밀번호 잠금 화면 */
    #lock-screen {
      position: fixed;
      inset: 0;
      background: linear-gradient(135deg, #1e293b 0%, #0f172a 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      z-index: 9999;
      padding: 20px;
    }
    .lock-box {
      background: #ffffff;
      width: 100%;
      max-width: 380px;
      padding: 36px 28px;
      border-radius: 18px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.3);
      text-align: center;
    }
    .lock-box h2 { font-size: 1.35rem; margin-bottom: 8px; color: #0f172a; }
    .lock-box p { font-size: 0.9rem; color: var(--muted); margin-bottom: 22px; }
    .lock-box input {
      width: 100%;
      padding: 12px 14px;
      font-size: 1rem;
      border: 1.5px solid var(--border);
      border-radius: 10px;
      margin-bottom: 12px;
      text-align: center;
      letter-spacing: 2px;
    }
    .lock-box input:focus { outline: none; border-color: var(--primary); }
    .lock-box button {
      width: 100%;
      padding: 12px;
      background: var(--primary);
      color: white;
      border: none;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: background 0.2s;
    }
    .lock-box button:hover { background: var(--primary-dark); }
    #lock-error {
      color: #dc2626;
      font-size: 0.85rem;
      margin-top: 10px;
      min-height: 20px;
    }

    /* 메인 앱 레이아웃 */
    #app { display: none; max-width: 1240px; margin: 0 auto; padding: 24px 20px 48px; }
    header {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
      margin-bottom: 20px;
    }
    .title-area h1 { font-size: 1.5rem; font-weight: 700; color: #0f172a; }
    .title-area p { font-size: 0.9rem; color: var(--muted); margin-top: 4px; }
    .header-actions { display: flex; align-items: center; gap: 10px; }
    .badge-status {
      font-size: 0.8rem;
      padding: 6px 12px;
      border-radius: 999px;
      background: #e0f2fe;
      color: #0369a1;
      font-weight: 600;
    }
    .btn-outline {
      padding: 7px 14px;
      border: 1px solid var(--border);
      background: white;
      border-radius: 8px;
      font-size: 0.85rem;
      cursor: pointer;
      color: var(--text);
    }
    .btn-outline:hover { background: #f8fafc; }

    /* 분야 선택 탭 */
    .major-bar {
      background: var(--card);
      padding: 14px 18px;
      border-radius: 14px;
      border: 1px solid var(--border);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 10px;
      margin-bottom: 20px;
    }
    .major-label { font-weight: 700; font-size: 0.92rem; color: var(--muted); margin-right: 6px; }
    .major-btn {
      padding: 8px 18px;
      border-radius: 999px;
      border: 1.5px solid var(--border);
      background: #f8fafc;
      font-size: 0.95rem;
      font-weight: 600;
      color: var(--text);
      cursor: pointer;
      transition: all 0.18s;
    }
    .major-btn:hover { border-color: var(--primary); color: var(--primary); }
    .major-btn.active {
      background: var(--primary);
      border-color: var(--primary);
      color: #ffffff;
      box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
    }

    /* 2단 메인 그리드 */
    .main-grid {
      display: grid;
      grid-template-columns: 1.15fr 0.85fr;
      gap: 20px;
    }
    @media (max-width: 900px) {
      .main-grid { grid-template-columns: 1fr; }
    }

    .panel {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 20px;
      box-shadow: 0 2px 8px rgba(15, 23, 42, 0.04);
    }
    .panel-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
    }
    .panel-header h2 { font-size: 1.1rem; font-weight: 700; }
    .panel-hint { font-size: 0.82rem; color: var(--muted); }

    /* 방사형 시각화 캔버스 */
    #radar-canvas {
      position: relative;
      width: 100%;
      height: 460px;
      background: radial-gradient(circle at center, #f8fafc 0%, #eff6ff 55%, #e2e8f0 100%);
      border-radius: 14px;
      overflow: hidden;
      border: 1px solid #dbeafe;
    }
    .orbit-ring {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      border-radius: 50%;
      border: 1px dashed rgba(37, 99, 235, 0.22);
      pointer-events: none;
    }
    .center-node {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 112px;
      height: 112px;
      border-radius: 50%;
      background: #0f172a;
      color: #ffffff;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      font-weight: 700;
      font-size: 1rem;
      padding: 10px;
      box-shadow: 0 8px 24px rgba(15, 23, 42, 0.28);
      z-index: 10;
    }
    .center-node span {
      font-size: 0.72rem;
      font-weight: 400;
      color: #94a3b8;
      margin-top: 3px;
    }
    .skill-bubble {
      position: absolute;
      transform: translate(-50%, -50%);
      border-radius: 50%;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      color: #ffffff;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.22s ease, box-shadow 0.22s ease, outline 0.15s;
      padding: 8px;
      user-select: none;
      z-index: 20;
    }
    .skill-bubble:hover {
      transform: translate(-50%, -50%) scale(1.08);
      z-index: 30;
    }
    .skill-bubble.selected {
      outline: 4px solid #f59e0b;
      box-shadow: 0 0 0 8px rgba(245, 158, 11, 0.22);
      z-index: 35;
    }
    .skill-bubble .score {
      font-size: 0.72rem;
      font-weight: 500;
      opacity: 0.9;
      margin-top: 2px;
    }
    .connector-line {
      position: absolute;
      top: 50%;
      left: 50%;
      height: 2px;
      background: rgba(37, 99, 235, 0.22);
      transform-origin: 0 50%;
      pointer-events: none;
      z-index: 5;
    }

    /* 우측 활용 예문 패널 */
    .example-header-box {
      background: var(--accent-bg);
      border-left: 4px solid var(--primary);
      padding: 14px 16px;
      border-radius: 10px;
      margin-bottom: 16px;
    }
    .example-header-box h3 { font-size: 1.05rem; color: var(--primary-dark); }
    .example-header-box p { font-size: 0.85rem; color: var(--muted); margin-top: 4px; }

    .example-list {
      display: flex;
      flex-direction: column;
      gap: 12px;
      max-height: 410px;
      overflow-y: auto;
      padding-right: 4px;
    }
    .example-card {
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 14px 16px;
      background: #ffffff;
      transition: border-color 0.15s;
    }
    .example-card:hover { border-color: #93c5fd; }
    .subject-tag {
      display: inline-block;
      font-size: 0.78rem;
      font-weight: 700;
      padding: 3px 10px;
      border-radius: 6px;
      background: #eff6ff;
      color: var(--primary-dark);
      margin-bottom: 8px;
    }
    .example-text {
      font-size: 0.94rem;
      line-height: 1.62;
      color: #1e293b;
    }
    .empty-state {
      text-align: center;
      padding: 60px 20px;
      color: var(--muted);
      font-size: 0.92rem;
      line-height: 1.6;
    }
  </style>
</head>
<body>

  <!-- 1. 입장 비밀번호 화면 -->
  <div id="lock-screen">
    <div class="lock-box">
      <h2>진로별 역량 어휘사전</h2>
      <p>열람을 위해 안내받은 비밀번호를 입력하세요.</p>
      <input type="password" id="pw-input" placeholder="비밀번호 입력" onkeyup="if(event.key==='Enter') checkPassword()" />
      <button onclick="checkPassword()">입장하기</button>
      <div id="lock-error"></div>
    </div>
  </div>

  <!-- 2. 메인 화면 -->
  <div id="app">
    <header>
      <div class="title-area">
        <h1>진로별 핵심역량 어휘사전</h1>
        <p>희망 계열을 선택하고, 중심에 가까운 핵심 역량 원을 클릭해 생기부 활용 문장을 확인하세요.</p>
      </div>
      <div class="header-actions">
        <span class="badge-status" id="data-source-badge">샘플 데이터 모드</span>
        <button class="btn-outline" onclick="lockApp()">잠금</button>
      </div>
    </header>

    <!-- 분야 선택 버튼 영역 -->
    <div class="major-bar">
      <span class="major-label">진로/학과 선택:</span>
      <div id="major-buttons" style="display:flex; flex-wrap:wrap; gap:8px;"></div>
    </div>

    <!-- 시각화 + 활용예문 2단 영역 -->
    <div class="main-grid">
      <!-- 왼쪽: 상관도 시각화 -->
      <div class="panel">
        <div class="panel-header">
          <h2>핵심역량 상관도 맵</h2>
          <span class="panel-hint">상관도가 높을수록 크고 중심에 가깝게 표시됩니다 (0점 제외)</span>
        </div>
        <div id="radar-canvas"></div>
      </div>

      <!-- 오른쪽: 역추적 생기부 활용 예시 -->
      <div class="panel">
        <div class="panel-header">
          <h2>생기부 우수 문장 활용 예</h2>
          <span class="panel-hint" id="example-count"></span>
        </div>
        <div id="example-container">
          <div class="empty-state">
            왼쪽 맵에서 궁금한 <b>역량 원</b>을 클릭하면<br/>
            해당 역량이 드러난 실제 생기부 문장 예시가 표시됩니다.
          </div>
        </div>
      </div>
    </div>
  </div>

  <script>
    // =========================================================================
    // [설정 영역] 나중에 구글 스프레드시트 CSV 링크가 준비되면 아래 두 줄에 넣으세요!
    // 비워두면 아래에 내장된 샘플 데이터로 자동 작동합니다.
    // =========================================================================
    const SHEET_CORR_URL = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTdKw1JWwxe_KUD2v3ZOeR3-osINMAx0BMq6efXwJU4kTVsOvsJpoZASJK5JIEeHIngpCPyqFYr6feD/pub?gid=0&single=true&output=csv"; // 시트1(상관도) 웹에 게시 CSV URL
    const SHEET_EX_URL   = "https://docs.google.com/spreadsheets/d/e/2PACX-1vTdKw1JWwxe_KUD2v3ZOeR3-osINMAx0BMq6efXwJU4kTVsOvsJpoZASJK5JIEeHIngpCPyqFYr6feD/pub?gid=38635161&single=true&output=csv"; // 시트2(활용예시) 웹에 게시 CSV URL
    const ACCESS_PASS    = "ok456456";

    // =========================================================================
    // [내장 샘플 데이터]
    // =========================================================================
    const SAMPLE_CORRELATIONS = [
      { 분야: "수학교육", 역량: "분석력", 상관도: 90 },
      { 분야: "수학교육", 역량: "문해력", 상관도: 50 },
      { 분야: "수학교육", 역량: "과제집착력", 상관도: 70 },
      { 분야: "수학교육", 역량: "문제해결력", 상관도: 87 },
      { 분야: "수학교육", 역량: "공동체 정신", 상관도: 85 },

      { 분야: "기계공학", 역량: "분석력", 상관도: 90 },
      { 분야: "기계공학", 역량: "문해력", 상관도: 30 },
      { 분야: "기계공학", 역량: "과제집착력", 상관도: 85 },
      { 분야: "기계공학", 역량: "문제해결력", 상관도: 95 },
      { 분야: "기계공학", 역량: "공동체 정신", 상관도: 0 },

      { 분야: "역사학과", 역량: "분석력", 상관도: 65 },
      { 분야: "역사학과", 역량: "문해력", 상관도: 92 },
      { 분야: "역사학과", 역량: "과제집착력", 상관도: 25 },
      { 분야: "역사학과", 역량: "문제해결력", 상관도: 0 },
      { 분야: "역사학과", 역량: "공동체 정신", 상관도: 68 }
    ];

    const SAMPLE_EXAMPLES = [
      { 역량: "분석력", 영역: "수학Ⅰ", 예시문장: "지수함수와 로그함수의 그래프 개형 변화를 매개변수의 범위에 따라 체계적으로 분류하여 그 성질을 명료하게 분석함." },
      { 역량: "분석력", 영역: "물리학Ⅰ", 예시문장: "자유낙하 운동 실험에서 발생한 오차의 원인을 공기 저항과 측정 시간 지연 요인으로 세분화하여 정량적으로 분석함." },
      { 역량: "문해력", 영역: "독서", 예시문장: "사회과학 지문의 핵심 논지를 정확히 파악하고, 상반된 두 학자의 관점을 비교·대조하여 비판적 서평을 작성함." },
      { 역량: "문해력", 영역: "한국사", 예시문장: "근현대사 사료에 담긴 시대적 배경과 서술자의 의도를 맥락에 맞게 해석하여 당시 사회상을 입체적으로 재구성함." },
      { 역량: "과제집착력", 영역: "자율활동", 예시문장: "교내 수학 탐구 프로젝트에서 난관에 부딪힌 미해결 문제를 포기하지 않고 3주간 다양한 풀이 전략을 시도하여 끝내 해결함." },
      { 역량: "과제집착력", 영역: "화학Ⅰ", 예시문장: "중화 적정 실험에서 반복적으로 발생한 데이터 편차를 줄이기 위해 변인 통제 조건을 재설계하며 끝까지 정밀한 결과를 도출함." },
      { 역량: "문제해결력", 영역: "정보", 예시문장: "학교 급식실 대기 시간 단축을 주제로 데이터를 수집하고, 알고리즘을 최적화하여 실질적인 배식 동선 개선안을 제시함." },
      { 역량: "문제해결력", 영역: "기하", 예시문장: "공간도형의 단면 넓이를 구하는 과정에서 기존 방식의 한계를 인식하고, 벡터의 내적을 활용한 창의적인 해법을 고안함." },
      { 역량: "공동체 정신", 영역: "진로활동", 예시문장: "모둠별 학습 멘토링에서 개념 이해에 어려움을 겪는 친구들의 눈높이에 맞춰 풀이 과정을 친절히 안내하며 학급 전체의 학습 분위기를 이끎." },
      { 역량: "공동체 정신", 영역: "체육", 예시문장: "학급 대항 구기 종목 경기에서 개인 기록보다 팀의 호흡을 우선시하며, 소외되는 친구 없이 모두가 참여할 수 있도록 역할을 조율함." }
    ];

    let correlationsData = [];
    let examplesData = [];
    let currentMajor = "";
    let selectedSkill = "";

    // 비밀번호 검증
    function checkPassword() {
      const input = document.getElementById("pw-input").value.trim();
      const err = document.getElementById("lock-error");
      if (input === ACCESS_PASS) {
        sessionStorage.setItem("vocab_unlocked", "true");
        document.getElementById("lock-screen").style.display = "none";
        document.getElementById("app").style.display = "block";
        initApp();
      } else {
        err.textContent = "비밀번호가 일치하지 않습니다.";
        document.getElementById("pw-input").value = "";
        document.getElementById("pw-input").focus();
      }
    }

    function lockApp() {
      sessionStorage.removeItem("vocab_unlocked");
      location.reload();
    }

    // 페이지 로드시 세션 체크
    window.addEventListener("DOMContentLoaded", () => {
      if (sessionStorage.getItem("vocab_unlocked") === "true") {
        document.getElementById("lock-screen").style.display = "none";
        document.getElementById("app").style.display = "block";
        initApp();
      } else {
        document.getElementById("pw-input").focus();
      }
    });

    // CSV 파싱 헬퍼
    function fetchCSV(url) {
      return new Promise((resolve, reject) => {
        Papa.parse(url, {
          download: true,
          header: true,
          skipEmptyLines: true,
          complete: (res) => resolve(res.data),
          error: (err) => reject(err)
        });
      });
    }

    // 데이터 초기화 (구글 시트 URL이 있으면 로드, 없으면 샘플 사용)
    async function initApp() {
      const badge = document.getElementById("data-source-badge");
      if (SHEET_CORR_URL && SHEET_EX_URL) {
        try {
          badge.textContent = "구글 시트 데이터 불러오는 중...";
          const [corr, ex] = await Promise.all([
            fetchCSV(SHEET_CORR_URL),
            fetchCSV(SHEET_EX_URL)
          ]);
          correlationsData = corr.map(r => ({
            분야: (r["분야"] || "").trim(),
            역량: (r["역량"] || "").trim(),
            상관도: Number(r["상관도"] || 0)
          })).filter(r => r.분야 && r.역량);

          examplesData = ex.map(r => ({
            역량: (r["역량"] || "").trim(),
            영역: (r["영역"] || "").trim(),
            예시문장: (r["예시문장"] || "").trim()
          })).filter(r => r.역량 && r.예시문장);

          badge.textContent = "구글 시트 실시간 연동됨";
          badge.style.background = "#dcfce7";
          badge.style.color = "#166534";
        } catch (e) {
          console.error(e);
          badge.textContent = "시트 연동 오류 (샘플 표시)";
          correlationsData = SAMPLE_CORRELATIONS;
          examplesData = SAMPLE_EXAMPLES;
        }
      } else {
        correlationsData = SAMPLE_CORRELATIONS;
        examplesData = SAMPLE_EXAMPLES;
      }

      renderMajorButtons();
    }

    // 상단 분야 버튼 생성
    function renderMajorButtons() {
      const majors = [...new Set(correlationsData.map(d => d.분야))];
      const container = document.getElementById("major-buttons");
      container.innerHTML = "";

      majors.forEach((major, idx) => {
        const btn = document.createElement("button");
        btn.className = "major-btn" + (idx === 0 ? " active" : "");
        btn.textContent = major;
        btn.onclick = () => selectMajor(major, btn);
        container.appendChild(btn);
      });

      if (majors.length > 0) {
        selectMajor(majors[0], container.children[0]);
      }
    }

    // 분야 선택 시 방사형 시각화 렌더링
    function selectMajor(major, clickedBtn) {
      currentMajor = major;
      document.querySelectorAll(".major-btn").forEach(b => b.classList.remove("active"));
      if (clickedBtn) clickedBtn.classList.add("active");

      const canvas = document.getElementById("radar-canvas");
      canvas.innerHTML = "";

      const w = canvas.clientWidth || 560;
      const h = canvas.clientHeight || 460;
      const cx = w / 2;
      const cy = h / 2;

      // 배경 동심원 가이드 (상관도 높음 -> 안쪽, 낮음 -> 바깥쪽)
      [170, 270, 370].forEach(d => {
        const ring = document.createElement("div");
        ring.className = "orbit-ring";
        ring.style.width = d + "px";
        ring.style.height = d + "px";
        canvas.appendChild(ring);
      });

      // 중앙 노드 (선택된 학과/분야)
      const center = document.createElement("div");
      center.className = "center-node";
      center.innerHTML = `${major}<span>핵심역량 맵</span>`;
      canvas.appendChild(center);

      // 상관도 > 0 인 항목만 필터링 후 내림차순 정렬
      const items = correlationsData
        .filter(d => d.분야 === major && d.상관도 > 0)
        .sort((a, b) => b.상관도 - a.상관도);

      const maxRadius = Math.min(cx, cy) - 52;
      const minRadius = 96;

      items.forEach((item, index) => {
        const score = Math.max(1, Math.min(100, item.상관도));
        // 상관도가 클수록 거리(dist)는 작아지고, 원 크기(size)는 커짐
        const ratio = (100 - score) / 100;
        const dist = minRadius + ratio * (maxRadius - minRadius);
        const size = 56 + (score / 100) * 44; // 56px ~ 100px

        // 각도 균등 배치 (위쪽 -90도부터 시작)
        const angle = (-Math.PI / 2) + (2 * Math.PI * index) / items.length;
        const x = cx + dist * Math.cos(angle);
        const y = cy + dist * Math.sin(angle);

        // 중심과 연결선
        const line = document.createElement("div");
        line.className = "connector-line";
        line.style.width = dist + "px";
        line.style.transform = `rotate(${(angle * 180) / Math.PI}deg)`;
        canvas.appendChild(line);

        // 역량 버블 생성
        const bubble = document.createElement("div");
        bubble.className = "skill-bubble" + (selectedSkill === item.역량 ? " selected" : "");
        bubble.style.width = size + "px";
        bubble.style.height = size + "px";
        bubble.style.left = x + "px";
        bubble.style.top = y + "px";
        bubble.style.fontSize = (score >= 80 ? "0.9rem" : "0.78rem");

        // 상관도에 따라 색상 농도 조절
        if (score >= 85) {
          bubble.style.background = "linear-gradient(135deg, #1d4ed8, #2563eb)";
          bubble.style.boxShadow = "0 6px 18px rgba(37, 99, 235, 0.35)";
        } else if (score >= 60) {
          bubble.style.background = "linear-gradient(135deg, #0284c7, #38bdf8)";
          bubble.style.boxShadow = "0 4px 12px rgba(2, 132, 199, 0.25)";
        } else {
          bubble.style.background = "linear-gradient(135deg, #64748b, #94a3b8)";
          bubble.style.boxShadow = "0 3px 10px rgba(100, 116, 139, 0.2)";
        }

        bubble.innerHTML = `<div>${item.역량}</div><div class="score">상관도 ${score}</div>`;
        bubble.onclick = () => showExamples(item.역량, bubble);
        canvas.appendChild(bubble);
      });

      // 가장 상관도 높은 역량 자동 선택
      if (items.length > 0) {
        const firstBubble = canvas.querySelector(".skill-bubble");
        showExamples(items[0].역량, firstBubble);
      }
    }

    // 역량 클릭 시 우측에 활용 예문 표시
    function showExamples(skillName, clickedBubble) {
      selectedSkill = skillName;
      document.querySelectorAll(".skill-bubble").forEach(b => b.classList.remove("selected"));
      if (clickedBubble) clickedBubble.classList.add("selected");

      const matched = examplesData.filter(e => e.역량 === skillName);
      const container = document.getElementById("example-container");
      const countEl = document.getElementById("example-count");
      countEl.textContent = `총 ${matched.length}건`;

      if (matched.length === 0) {
        container.innerHTML = `
          <div class="example-header-box">
            <h3>[${skillName}] 활용 문장 예시</h3>
            <p>이 역량과 연결된 생기부 문장 꾸러미입니다.</p>
          </div>
          <div class="empty-state">아직 등록된 활용 예문이 없습니다.<br/>스프레드시트의 '활용예시' 탭에 문장을 추가해 보세요.</div>
        `;
        return;
      }

      const cardsHtml = matched.map(item => `
        <div class="example-card">
          <span class="subject-tag">${item.영역 || "기타 영역"}</span>
          <div class="example-text">${item.예시문장}</div>
        </div>
      `).join("");

      container.innerHTML = `
        <div class="example-header-box">
          <h3>[${skillName}] 생기부 활용 예문</h3>
          <p>해당 역량이 효과적으로 드러난 우수 기록 사례입니다.</p>
        </div>
        <div class="example-list">${cardsHtml}</div>
      `;
    }

    // 창 크기 변경 시 맵 재배치
    window.addEventListener("resize", () => {
      if (currentMajor) {
        const activeBtn = document.querySelector(".major-btn.active");
        selectMajor(currentMajor, activeBtn);
      }
    });
  </script>
</body>
</html>

<!doctype html>
<html lang="ko">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>우리 가족 주간 시간표</title>
<style>
:root{
  --ink:#18243a;
  --muted:#738096;
  --line:#e8edf3;
  --blue:#4268ed;
  --hour:56px;
}
*{box-sizing:border-box}
body{
  margin:0;
  background:#f5f7fb;
  color:var(--ink);
  font-family:system-ui,-apple-system,BlinkMacSystemFont,"Segoe UI",sans-serif;
  line-height:1.5;
}
button,input,select{font:inherit}
button{cursor:pointer;touch-action:manipulation}
.shell{max-width:1240px;margin:auto;padding:32px 24px 60px}

/* 상단 바 */
.top{display:flex;justify-content:space-between;align-items:center;gap:16px;margin-bottom:24px;flex-wrap:wrap}
.brand{display:flex;align-items:center;gap:12px;font-size:15px;font-weight:800;letter-spacing:-.03em}
.brand-icon{width:36px;height:36px;border-radius:12px;background:#e5ebff;color:var(--blue);display:flex;align-items:center;justify-content:center}
.brand-icon svg{width:19px;height:19px}
.top-right{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.sync-pill{display:inline-flex;align-items:center;gap:6px;font-size:12px;font-weight:700;padding:6px 12px;border-radius:999px;background:#fff;border:1px solid #e2e8f2;color:#526078}
.sync-dot{width:8px;height:8px;border-radius:50%;background:#16a34a}
.sync-pill.syncing .sync-dot{background:#f59e0b}
.sync-pill.local-only .sync-dot{background:#64748b}

.ghost-btn{
  border:1px solid #dce3ef;
  background:#fff;
  color:#3c4a63;
  border-radius:10px;
  padding:8px 14px;
  font-size:12.5px;
  font-weight:700;
  display:inline-flex;
  align-items:center;
  gap:6px;
}
.ghost-btn:hover{background:#f0f4ff;border-color:#c6d4ff;color:var(--blue)}
.ghost-btn.admin-active{background:#1e293b;border-color:#1e293b;color:#fff}

/* 인트로 헤더 */
.intro{display:flex;justify-content:space-between;align-items:flex-end;gap:24px;margin-bottom:22px;flex-wrap:wrap}
.eyebrow{margin:0 0 6px;color:var(--blue);font-size:12px;font-weight:800;letter-spacing:.1em}
.intro h1{margin:0;font-size:clamp(26px,4vw,35px);letter-spacing:-.05em;line-height:1.2}
.intro p.desc{margin:8px 0 0;color:var(--muted);font-size:14px}
.primary{
  border:0;
  border-radius:12px;
  padding:13px 20px;
  background:var(--blue);
  color:#fff;
  font-weight:750;
  box-shadow:0 5px 12px rgba(66,104,237,0.2);
  white-space:nowrap;
}
.primary:hover{background:#3157d7}
.plus{font-size:20px;line-height:0;vertical-align:-1px;margin-right:7px;font-weight:400}

/* 패널 */
.panel{background:#fff;border:1px solid #e8edf4;border-radius:20px;box-shadow:0 10px 35px rgba(38,63,104,0.06);overflow:hidden}
.panel-top{padding:20px 24px 16px;display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:wrap}
.panel-top h2{font-size:16px;margin:0;letter-spacing:-.03em}
.panel-top p{margin:3px 0 0;color:var(--muted);font-size:13px}
.count{font-size:12px;color:#5870ba;background:#f0f4ff;border-radius:30px;padding:6px 12px;font-weight:700;white-space:nowrap}

/* 가족 구성원 필터 바 */
.member-bar{
  padding:0 24px 16px;
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}
.member-chip{
  border:1px solid #e2e8f2;
  background:#f8fafd;
  color:#475569;
  border-radius:999px;
  padding:6px 13px;
  font-size:12.5px;
  font-weight:700;
  display:inline-flex;
  align-items:center;
  gap:7px;
}
.member-chip:hover{background:#eef3fc}
.member-chip.active{
  background:var(--chip-bg, #4268ed);
  border-color:var(--chip-bg, #4268ed);
  color:#fff;
}
.member-dot{width:9px;height:9px;border-radius:50%;background:var(--dot-color,#4268ed)}
.member-chip.active .member-dot{background:#fff}

/* 새 시간 추가 폼 */
.form-wrap{
  display:none;
  margin:0 24px 22px;
  padding:22px;
  background:#f7f9ff;
  border:2px solid #c7d6ff;
  border-radius:16px;
}
.form-heading{display:flex;justify-content:space-between;align-items:center;margin-bottom:16px}
.form-heading h3{font-size:15.5px;margin:0}
.close{border:0;background:none;color:#758198;font-size:22px;line-height:1;padding:4px 8px;border-radius:6px}
.close:hover{background:#e7edff;color:#18243a}

.form-grid{display:grid;grid-template-columns:1fr 1fr 1.25fr 1.25fr;gap:14px}
.field label{display:block;margin-bottom:6px;font-size:12px;font-weight:750;color:#4f5d73}
.field input[type="text"],.field select{
  width:100%;
  min-width:0;
  height:42px;
  border:1px solid #dce3ef;
  border-radius:10px;
  background:#fff;
  color:var(--ink);
  padding:0 11px;
}

/* 오전/오후 커스텀 시간 선택기 */
.ampm-picker{display:grid;grid-template-columns:72px 1fr 1fr;gap:6px}
.ampm-picker select{padding:0 6px;text-align:center;font-weight:600}

/* 카테고리 선택 영역 */
.category-section{margin-top:16px;padding-top:16px;border-top:1px dashed #dce5fa}
.cat-tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px}
.cat-tab{
  border:1px solid #d5dff7;
  background:#fff;
  color:#4c5c78;
  border-radius:10px;
  padding:9px 16px;
  font-size:13px;
  font-weight:750;
  display:inline-flex;
  align-items:center;
  gap:6px;
}
.cat-tab:hover{background:#edf2ff}
.cat-tab.active{background:var(--blue);border-color:var(--blue);color:#fff}

.cat-detail-box{
  background:#fff;
  border:1px solid #e1e8f8;
  border-radius:12px;
  padding:14px;
}
.subject-grid{display:flex;gap:8px;flex-wrap:wrap}
.subj-btn{
  border:1px solid #dce3ef;
  background:#f8fafd;
  color:#3c4a63;
  border-radius:9px;
  padding:8px 15px;
  font-size:13px;
  font-weight:700;
}
.subj-btn:hover{background:#eef3ff;border-color:#b8c8ff}
.subj-btn.active{background:#1e3a8a;border-color:#1e3a8a;color:#fff}
.sub-note{margin-top:10px}
.sub-note input{
  width:100%;
  height:40px;
  border:1px solid #dce3ef;
  border-radius:9px;
  padding:0 12px;
  font-size:13.5px;
}

.form-actions{display:flex;align-items:center;justify-content:space-between;gap:12px;margin-top:16px;flex-wrap:wrap}
.form-actions .primary{padding:11px 22px;font-size:14px}
.form-hint{font-size:12px;color:#738096;margin:0}
.error{color:#c63f4c;font-size:13px;font-weight:700;margin:10px 0 0}
.error:empty{display:none}

/* 시간표 그리드 */
.calendar-scroll{overflow:auto;max-height:600px;border-top:1px solid var(--line)}
.calendar{min-width:880px}
.cal-head,.cal-body{display:grid;grid-template-columns:86px repeat(7,minmax(105px,1fr))}
.cal-head{position:sticky;top:0;z-index:4;background:#fff;border-bottom:1px solid var(--line)}
.cal-head div{padding:13px 6px;text-align:center;font-size:13px;font-weight:750;color:#526078}
.cal-head .weekend{color:#9ca8b8}
.cal-head .time-title{font-size:11px;color:#9ca8b8;font-weight:600}
.cal-body{position:relative;min-height:1008px}
.axis{position:relative;border-right:1px solid var(--line);background:#fcfdff}
.hour-label{position:absolute;right:10px;transform:translateY(-50%);font-size:11px;color:#475569;white-space:nowrap;font-weight:700}
.hour-label:first-child{transform:none;top:4px!important}
.day-column{
  position:relative;
  border-right:1px solid #eff2f7;
  background:repeating-linear-gradient(to bottom,transparent 0,transparent calc(var(--hour) - 1px),#edf1f6 calc(var(--hour) - 1px),#edf1f6 var(--hour));
}
.day-column:last-child{border-right:0}
.day-column.weekend{background-color:#fafbfc}

/* 일정 블록 */
.event{
  position:absolute;
  border:1px solid rgba(0,0,0,0.08);
  border-left:4px solid var(--ev-color, #4268ed);
  border-radius:8px;
  background:var(--ev-bg, #eaf0ff);
  color:var(--ev-ink, #1e3a8a);
  padding:5px 22px 5px 7px;
  overflow:hidden;
  min-height:28px;
  box-shadow:0 2px 5px rgba(15,23,42,0.05);
}
.event:hover{z-index:3;box-shadow:0 5px 14px rgba(15,23,42,0.12)}
.ev-badges{display:flex;align-items:center;gap:4px;margin-bottom:2px;flex-wrap:nowrap;overflow:hidden}
.ev-member{
  font-size:10px;
  font-weight:800;
  padding:1px 5px;
  border-radius:4px;
  background:var(--ev-color, #4268ed);
  color:#fff;
  white-space:nowrap;
}
.ev-cat{
  font-size:10px;
  font-weight:700;
  padding:1px 5px;
  border-radius:4px;
  background:rgba(255,255,255,0.8);
  color:var(--ev-ink, #1e3a8a);
  white-space:nowrap;
}
.event strong,.event .ev-time{display:block;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.event strong{font-size:12px;line-height:1.25}
.event .ev-time{font-size:10.5px;margin-top:2px;opacity:.9;font-weight:700}
.event button{
  position:absolute;
  right:3px;
  top:3px;
  border:0;
  background:rgba(255,255,255,0.75);
  color:var(--ev-ink, #3452a3);
  font-size:15px;
  line-height:1;
  width:18px;
  height:18px;
  display:flex;
  align-items:center;
  justify-content:center;
  border-radius:4px;
}
.event button:hover{background:#fff;color:#dc2626}

.footer-note{display:flex;justify-content:space-between;gap:15px;padding:14px 24px;color:#8e9bae;font-size:12px;flex-wrap:wrap}
.footer-note span:first-child:before{content:"";display:inline-block;width:7px;height:7px;border-radius:50%;background:#7894f5;margin-right:7px}

/* 모달 공통 */
.modal-backdrop{
  display:none;
  position:fixed;
  inset:0;
  background:rgba(15,23,42,0.52);
  align-items:center;
  justify-content:center;
  padding:16px;
  z-index:9999;
}
.modal-card{
  width:100%;
  max-width:520px;
  background:#fff;
  border-radius:20px;
  border:1px solid #e2e8f2;
  box-shadow:0 24px 60px rgba(15,23,42,0.25);
  overflow:hidden;
  max-height:90vh;
  display:flex;
  flex-direction:column;
}
.modal-head{
  padding:18px 22px;
  border-bottom:1px solid #edf1f7;
  display:flex;
  justify-content:space-between;
  align-items:center;
}
.modal-head h3{margin:0;font-size:16px;letter-spacing:-.02em}
.modal-body{padding:20px 22px;overflow-y:auto}

/* 관리자 패널 내부 */
.admin-section{margin-bottom:22px;padding-bottom:18px;border-bottom:1px solid #eef2f7}
.admin-section:last-child{margin-bottom:0;padding-bottom:0;border-bottom:0}
.admin-section h4{margin:0 0 10px;font-size:13.5px;color:#1e293b}
.admin-row{display:flex;gap:8px;align-items:center;flex-wrap:wrap}
.admin-row input[type="text"]{flex:1;min-width:130px;height:38px;border:1px solid #dce3ef;border-radius:9px;padding:0 11px;font-size:13px}
.admin-row select{height:38px;border:1px solid #dce3ef;border-radius:9px;padding:0 10px;font-size:13px;background:#fff}
.color-palette{display:flex;gap:6px;align-items:center}
.color-swatch{width:24px;height:24px;border-radius:50%;border:2px solid transparent;padding:0}
.color-swatch.selected{border-color:#0f172a;transform:scale(1.12)}
.member-list{display:flex;flex-direction:column;gap:8px;margin-top:12px}
.member-item{
  display:flex;justify-content:space-between;align-items:center;
  padding:8px 12px;border-radius:10px;background:#f8fafd;border:1px solid #e6ecf5;font-size:13px;font-weight:700;
}
.member-item-left{display:flex;align-items:center;gap:8px}
.del-mini{border:0;background:#fee2e2;color:#b91c1c;border-radius:6px;padding:4px 9px;font-size:11.5px;font-weight:700}
.del-mini:hover{background:#fecaca}
.danger-btn{border:1px solid #fecaca;background:#fef2f2;color:#b91c1c;border-radius:10px;padding:9px 14px;font-size:12.5px;font-weight:700}
.danger-btn:hover{background:#fee2e2}
.small-primary{border:0;background:var(--blue);color:#fff;border-radius:9px;padding:0 14px;height:38px;font-size:13px;font-weight:700}
.small-primary:hover{background:#3157d7}

/* 공간 코드 복사 박스 */
.room-box{
  display:flex;
  gap:8px;
  align-items:center;
  background:#f4f7ff;
  border:1px solid #dbe4ff;
  padding:8px 10px;
  border-radius:10px;
  margin-bottom:8px;
}
.room-code-input{
  flex:1;
  min-width:0;
  border:0;
  background:transparent;
  font-family:ui-monospace,SFMono-Regular,Menlo,monospace;
  font-weight:800;
  font-size:14px;
  color:var(--blue);
  padding:4px 6px;
  outline:none;
}

@media(max-width:900px){
  .form-grid{grid-template-columns:1fr 1fr}
}
@media(max-width:640px){
  .shell{padding:22px 14px 40px}
  .intro{align-items:flex-start;flex-direction:column;gap:14px}
  .intro .primary{width:100%}
  .form-grid{grid-template-columns:1fr}
}
</style>
</head>
<body>
<main class="shell">
  <!-- 상단 바 -->
  <div class="top">
    <div class="brand">
      <span class="brand-icon" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
          <rect x="3" y="5" width="18" height="16" rx="3"/><path d="M7 3v4M17 3v4M3 10h18M8 14h2M14 14h2M8 17h2"/>
        </svg>
      </span>
      <span id="brand-title">우리 가족 주간 시간표</span>
    </div>
    <div class="top-right">
      <span class="sync-pill" id="sync-status">
        <span class="sync-dot"></span>
        <span id="sync-text">클라우드 + 브라우저 준비됨</span>
      </span>
      <button type="button" class="ghost-btn" onclick="openShareModal()">☁️ 가족 공간 공유</button>
      <button type="button" class="ghost-btn" id="open-admin-btn" onclick="openAdminAuth()">🔒 관리자 모드</button>
    </div>
  </div>

  <!-- 타이틀 영역 -->
  <section class="intro">
    <div>
      <p class="eyebrow">GITHUB FAMILY PLANNER</p>
      <h1 id="page-title">한눈에 보는 주간 시간표</h1>
      <p class="desc">가족 구성원별 일주일 일정을 클라우드와 브라우저에 함께 저장해요.</p>
    </div>
    <button class="primary" id="open-form-btn" type="button" onclick="toggleAddForm()">
      <span class="plus">+</span>시간 추가하기
    </button>
  </section>

  <!-- 메인 시간표 패널 -->
  <section class="panel">
    <div class="panel-top">
      <div>
        <h2>주간 시간표</h2>
        <p>가족 구성원을 눌러 필터링하거나 전체 일정을 한눈에 비교해요.</p>
      </div>
      <span class="count" id="count">총 0개 시간</span>
    </div>

    <!-- 가족 구성원 필터 탭 -->
    <div class="member-bar" id="member-filter-bar"></div>

    <!-- 새 시간 추가 폼 -->
    <div class="form-wrap" id="form-wrap">
      <div class="form-heading">
        <h3>새 시간 추가</h3>
        <button class="close" type="button" onclick="closeAddForm()" aria-label="입력창 닫기">×</button>
      </div>
      <form id="schedule-form" onsubmit="submitSchedule(event)">
        <div class="form-grid">
          <div class="field">
            <label for="member-select">가족 구성원</label>
            <select id="member-select"></select>
          </div>
          <div class="field">
            <label for="day">요일</label>
            <select id="day">
              <option value="0">월요일</option>
              <option value="1">화요일</option>
              <option value="2">수요일</option>
              <option value="3">목요일</option>
              <option value="4">금요일</option>
              <option value="5">토요일</option>
              <option value="6">일요일</option>
            </select>
          </div>
          <div class="field">
            <label>시작 시간</label>
            <div class="ampm-picker">
              <select id="start-ampm">
                <option value="AM">오전</option>
                <option value="PM" selected>오후</option>
              </select>
              <select id="start-hour"></select>
              <select id="start-min"></select>
            </div>
          </div>
          <div class="field">
            <label>종료 시간</label>
            <div class="ampm-picker">
              <select id="end-ampm">
                <option value="AM">오전</option>
                <option value="PM" selected>오후</option>
              </select>
              <select id="end-hour"></select>
              <select id="end-min"></select>
            </div>
          </div>
        </div>

        <!-- 활동 분류 선택 (공부 / 운동 / 기타) -->
        <div class="category-section">
          <label style="display:block;margin-bottom:8px;font-size:12px;font-weight:750;color:#4f5d73">활동 선택</label>
          <div class="cat-tabs">
            <button type="button" class="cat-tab active" id="tab-study" onclick="selectCategory('study')">📚 공부</button>
            <button type="button" class="cat-tab" id="tab-exercise" onclick="selectCategory('exercise')">🏀 운동</button>
            <button type="button" class="cat-tab" id="tab-etc" onclick="selectCategory('etc')">✏️ 기타</button>
          </div>

          <!-- 공부 세부 선택 -->
          <div class="cat-detail-box" id="detail-study">
            <div class="subject-grid" id="subject-buttons">
              <button type="button" class="subj-btn active" onclick="selectSubject('국어', this)">국어</button>
              <button type="button" class="subj-btn" onclick="selectSubject('수학', this)">수학</button>
              <button type="button" class="subj-btn" onclick="selectSubject('사회', this)">사회</button>
              <button type="button" class="subj-btn" onclick="selectSubject('과학', this)">과학</button>
              <button type="button" class="subj-btn" onclick="selectSubject('영어', this)">영어</button>
            </div>
            <div class="sub-note">
              <input type="text" id="study-note" maxlength="25" placeholder="세부 내용 (선택, 예: 수학 문제풀이 / 영어 단어)">
            </div>
          </div>

          <!-- 운동 세부 입력 -->
          <div class="cat-detail-box" id="detail-exercise" style="display:none">
            <input type="text" id="exercise-input" maxlength="30" placeholder="어떤 스포츠인지 자세히 적어주세요 (예: 농구 학원, 줄넘기, 수영, 축구)" style="width:100%;height:42px;border:1px solid #dce3ef;border-radius:9px;padding:0 12px;">
          </div>

          <!-- 기타 직접 입력 -->
          <div class="cat-detail-box" id="detail-etc" style="display:none">
            <input type="text" id="etc-input" maxlength="30" placeholder="일정 이름을 직접 적어주세요 (예: 독서, 피아노 학원, 가족 식사)" style="width:100%;height:42px;border:1px solid #dce3ef;border-radius:9px;padding:0 12px;">
          </div>
        </div>

        <p class="error" id="error" role="alert"></p>
        <div class="form-actions">
          <p class="form-hint">시작 시간과 종료 시간을 오전·오후로 선택한 뒤 추가하세요.</p>
          <button class="primary" type="submit">시간 추가</button>
        </div>
      </form>
    </div>

    <!-- 주간 그리드 -->
    <div class="calendar-scroll" id="calendar-scroll">
      <div class="calendar">
        <div class="cal-head">
          <div class="time-title">시간</div>
          <div>월</div>
          <div>화</div>
          <div>수</div>
          <div>목</div>
          <div>금</div>
          <div class="weekend">토</div>
          <div class="weekend">일</div>
        </div>
        <div class="cal-body" id="cal-body"></div>
      </div>
    </div>

    <div class="footer-note">
      <span>일정 블록 우측 상단의 ×를 누르면 삭제되며 클라우드와 브라우저에 저장됩니다.</span>
      <span>다른 기기에서도 같은 공간 코드로 연결해 함께 볼 수 있어요.</span>
    </div>
  </section>
</main>

<!-- 클라우드 가족 공간 공유 모달 -->
<div class="modal-backdrop" id="share-modal" onclick="if(event.target===this) closeModal('share-modal')">
  <div class="modal-card">
    <div class="modal-head">
      <h3>☁️ 클라우드 가족 공간 연결</h3>
      <button type="button" class="close" onclick="closeModal('share-modal')">×</button>
    </div>
    <div class="modal-body">
      <p style="margin:0 0 12px;font-size:13.5px;color:#3c4a63;line-height:1.6">
        현재 사용 중인 <strong>가족 공간 코드</strong>입니다.<br>
        다른 기기나 태블릿에서도 같은 코드를 입력하고 <strong>연결하기</strong>를 누르면 클라우드와 브라우저가 함께 연동됩니다.
      </p>
      <div class="room-box">
        <input type="text" class="room-code-input" id="current-room-display" readonly onclick="this.select()">
        <button type="button" class="small-primary" onclick="copyRoomCode()">코드 복사</button>
      </div>
      <p style="margin:0 0 14px;font-size:12px;color:#738096">
        복사가 안 되면 코드 칸을 터치해 직접 복사해 주세요.
      </p>

      <label for="room-input" style="display:block;margin:14px 0 6px;font-size:13px;font-weight:700;color:#1e293b">다른 공간 코드 입력 또는 새 공간 만들기</label>
      <div class="admin-row">
        <input type="text" id="room-input" placeholder="예: our-family-2026" onkeydown="if(event.key==='Enter'){event.preventDefault();joinRoomCode();}">
        <button type="button" class="small-primary" onclick="joinRoomCode()">연결하기</button>
      </div>
      <p id="share-msg" style="margin:10px 0 0;font-size:13px;color:#16a34a;font-weight:700"></p>
    </div>
  </div>
</div>

<!-- 관리자 비밀번호 인증 모달 -->
<div class="modal-backdrop" id="admin-auth-modal" onclick="if(event.target===this) closeModal('admin-auth-modal')">
  <div class="modal-card" style="max-width:400px">
    <div class="modal-head">
      <h3>🔒 관리자 모드 인증</h3>
      <button type="button" class="close" onclick="closeModal('admin-auth-modal')">×</button>
    </div>
    <div class="modal-body">
      <form onsubmit="verifyAdmin(event)">
        <label for="admin-pw-input" style="display:block;margin-bottom:8px;font-size:13px;font-weight:700;color:#4f5d73">관리자 비밀번호를 입력하세요</label>
        <div class="admin-row">
          <input type="password" id="admin-pw-input" inputmode="numeric" placeholder="비밀번호 입력" required style="flex:1;height:42px;border:1px solid #dce3ef;border-radius:10px;padding:0 12px">
          <button type="submit" class="small-primary" style="height:42px">확인</button>
        </div>
        <p class="error" id="admin-auth-error"></p>
      </form>
    </div>
  </div>
</div>

<!-- 관리자 설정 패널 모달 -->
<div class="modal-backdrop" id="admin-modal" onclick="if(event.target===this) closeModal('admin-modal')">
  <div class="modal-card">
    <div class="modal-head">
      <h3>⚙️ 관리자 설정</h3>
      <button type="button" class="close" onclick="closeModal('admin-modal')">×</button>
    </div>
    <div class="modal-body">
      <div class="admin-section">
        <h4>👨‍👩‍👧‍👦 가족 구성원 추가 및 관리</h4>
        <div class="admin-row">
          <input type="text" id="new-member-name" maxlength="12" placeholder="이름 (예: 엄마, 아빠, 동생)">
          <div class="color-palette" id="color-palette"></div>
          <button type="button" class="small-primary" onclick="addFamilyMember()">추가</button>
        </div>
        <p class="error" id="member-admin-error"></p>
        <div class="member-list" id="admin-member-list"></div>
      </div>

      <div class="admin-section">
        <h4>🛠️ 전체 시간표 설정</h4>
        <div style="display:flex;flex-direction:column;gap:10px">
          <div>
            <label for="setting-title" style="display:block;font-size:12px;font-weight:700;color:#58667b;margin-bottom:4px">시간표 상단 제목</label>
            <input type="text" id="setting-title" maxlength="25" style="width:100%;height:38px;border:1px solid #dce3ef;border-radius:9px;padding:0 11px;font-size:13px">
          </div>
          <div class="admin-row">
            <div style="flex:1">
              <label for="setting-start-hour" style="display:block;font-size:12px;font-weight:700;color:#58667b;margin-bottom:4px">표시 시작 시각</label>
              <select id="setting-start-hour" style="width:100%"></select>
            </div>
            <div style="flex:1">
              <label for="setting-end-hour" style="display:block;font-size:12px;font-weight:700;color:#58667b;margin-bottom:4px">표시 종료 시각</label>
              <select id="setting-end-hour" style="width:100%"></select>
            </div>
          </div>
          <label style="display:flex;align-items:center;gap:8px;font-size:13px;font-weight:600;color:#334155;cursor:pointer;margin-top:2px">
            <input type="checkbox" id="setting-allow-overlap">
            같은 가족 구성원의 겹치는 시간 등록 허용하기
          </label>
          <div>
            <button type="button" class="small-primary" onclick="saveAdminSettings()">전체 설정 저장</button>
            <span id="settings-saved-msg" style="margin-left:8px;font-size:12px;color:#16a34a;font-weight:700"></span>
          </div>
        </div>
      </div>

      <div class="admin-section">
        <h4>🧹 시간표 데이터 초기화</h4>
        <p style="margin:0 0 10px;font-size:12.5px;color:#64748b">저장된 모든 일정을 비우거나 초기 예시 상태로 되돌립니다.</p>
        <div class="admin-row">
          <button type="button" class="danger-btn" onclick="resetAllEmpty()">전체 일정 모두 비우기</button>
          <button type="button" class="ghost-btn" onclick="resetAllDefault()">기본 예시로 복원</button>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
var ADMIN_PASS = "20140710";
var DAYS = ['월요일','화요일','수요일','목요일','금요일','토요일','일요일'];
var HOUR_HEIGHT = 56;
// 깃허브 호스팅 환경용 클라우드 저장소 엔드포인트
var CLOUD_OBJECTS_API = "https://api.restful-api.dev/objects";

var COLOR_PRESETS = [
  { name: '블루', main: '#4268ed', bg: '#eaf0ff', ink: '#253f9e' },
  { name: '에메랄드', main: '#0d9488', bg: '#e6f7f5', ink: '#115e59' },
  { name: '코랄', main: '#e11d48', bg: '#ffeef2', ink: '#9f1239' },
  { name: '바이올렛', main: '#7c3aed', bg: '#f1ebff', ink: '#5b21b6' },
  { name: '앰버', main: '#d97706', bg: '#fef5e6', ink: '#92400e' },
  { name: '스카이', main: '#0284c7', bg: '#e6f4fe', ink: '#075985' }
];

var DEFAULT_MEMBERS = [
  { id: 'm_me', name: '나', color: COLOR_PRESETS[0] },
  { id: 'm_mom', name: '엄마', color: COLOR_PRESETS[2] },
  { id: 'm_dad', name: '아빠', color: COLOR_PRESETS[1] }
];

var DEFAULT_SETTINGS = {
  title: '우리 가족 주간 시간표',
  startHour: 6,
  endHour: 24,
  allowOverlap: false
};

var DEFAULT_EVENTS = [
  { id: 'ev_1', memberId: 'm_me', day: 0, start: 960, end: 1050, category: 'study', subject: '수학', title: '수학 (복습)', detail: '복습' },
  { id: 'ev_2', memberId: 'm_me', day: 1, start: 1020, end: 1110, category: 'exercise', subject: '', title: '농구 학원', detail: '농구 학원' },
  { id: 'ev_3', memberId: 'm_me', day: 2, start: 960, end: 1050, category: 'study', subject: '영어', title: '영어 (단어 암기)', detail: '단어 암기' }
];

var roomId = '';
try {
  var params = new URLSearchParams(window.location.search);
  roomId = params.get('room') || localStorage.getItem('family_planner_room_id') || '';
} catch (e) {}
if (!roomId) {
  roomId = 'family-' + Math.random().toString(36).substring(2, 8);
  try { localStorage.setItem('family_planner_room_id', roomId); } catch (e) {}
}

var appState = {
  members: JSON.parse(JSON.stringify(DEFAULT_MEMBERS)),
  settings: JSON.parse(JSON.stringify(DEFAULT_SETTINGS)),
  events: JSON.parse(JSON.stringify(DEFAULT_EVENTS)),
  updatedAt: 0
};

var selectedFilterMember = 'ALL';
var selectedCategory = 'study';
var selectedSubject = '국어';
var selectedPaletteIndex = 3;
var isAdminUnlocked = false;
var livePollTimer = null;

function normalizeStateData(parsed) {
  if (!parsed || typeof parsed !== 'object') return null;
  var membersArr = Array.isArray(parsed.members) && parsed.members.length
    ? parsed.members
    : JSON.parse(JSON.stringify(DEFAULT_MEMBERS));
  var settingsObj = Object.assign({}, DEFAULT_SETTINGS, parsed.settings || {});
  var eventsArr = Array.isArray(parsed.events) ? parsed.events : [];
  return {
    members: membersArr,
    settings: settingsObj,
    events: eventsArr,
    updatedAt: Number(parsed.updatedAt || 0)
  };
}

/* ====== 1. 브라우저 저장 ====== */
function saveBrowserData(targetRoom, stateObj) {
  try {
    localStorage.setItem('family_planner_data_' + targetRoom, JSON.stringify(stateObj));
    localStorage.setItem('family_planner_room_id', targetRoom);
  } catch (e) {}
}

function loadBrowserData(targetRoom) {
  try {
    var saved = localStorage.getItem('family_planner_data_' + targetRoom);
    if (saved) {
      var norm = normalizeStateData(JSON.parse(saved));
      if (norm) return norm;
    }
  } catch (e) {}
  return null;
}

function getRoomCloudObjectId(targetRoom) {
  try {
    return localStorage.getItem('family_planner_cloud_obj_' + targetRoom) || '';
  } catch (e) {
    return '';
  }
}

function setRoomCloudObjectId(targetRoom, objId) {
  try {
    if (objId) localStorage.setItem('family_planner_cloud_obj_' + targetRoom, objId);
  } catch (e) {}
}

/* ====== 2. 클라우드 서버 저장 및 불러오기 ====== */
function saveCloudData(targetRoom, stateObj, callback) {
  setSyncBadge('syncing', '클라우드 + 브라우저 저장 중...');
  var payloadData = {
    roomCode: targetRoom,
    members: stateObj.members,
    settings: stateObj.settings,
    events: stateObj.events,
    updatedAt: stateObj.updatedAt || Date.now()
  };

  if (typeof window.__cloudSave === 'function') {
    window.__cloudSave(targetRoom, payloadData);
  }

  var existingObjId = getRoomCloudObjectId(targetRoom);
  var url = existingObjId ? (CLOUD_OBJECTS_API + '/' + encodeURIComponent(existingObjId)) : CLOUD_OBJECTS_API;
  var method = existingObjId ? 'PUT' : 'POST';

  fetch(url, {
    method: method,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      name: 'fp_room_' + targetRoom,
      data: payloadData
    })
  }).then(function(res) {
    if (!res.ok) throw new Error('cloud_fail');
    return res.json();
  }).then(function(json) {
    if (json && json.id) {
      setRoomCloudObjectId(targetRoom, json.id);
    }
    setSyncBadge('', '클라우드 + 브라우저 연동됨 (' + targetRoom + ')');
    if (callback) callback(true);
  }).catch(function() {
    setSyncBadge('local-only', '브라우저 저장됨 (' + targetRoom + ')');
    if (callback) callback(false);
  });
}

function pullCloudOnce(targetRoom, forceOverwrite, onDone) {
  var objId = getRoomCloudObjectId(targetRoom);
  var targetUrl = objId
    ? (CLOUD_OBJECTS_API + '/' + encodeURIComponent(objId) + '?t=' + Date.now())
    : (CLOUD_OBJECTS_API + '?t=' + Date.now());

  fetch(targetUrl, {
    method: 'GET',
    cache: 'no-store'
  }).then(function(res) {
    if (!res.ok) throw new Error('fetch_fail');
    return res.json();
  }).then(function(body) {
    var matchedItem = null;
    if (objId && body && body.data) {
      matchedItem = body;
    } else if (Array.isArray(body)) {
      for (var i = body.length - 1; i >= 0; i--) {
        var it = body[i];
        if (it && it.name === 'fp_room_' + targetRoom && it.data) {
          matchedItem = it;
          if (it.id) setRoomCloudObjectId(targetRoom, it.id);
          break;
        }
      }
    }

    if (matchedItem && matchedItem.data) {
      var norm = normalizeStateData(matchedItem.data);
      if (norm) {
        if (forceOverwrite || norm.updatedAt >= (appState.updatedAt || 0)) {
          appState = norm;
          saveBrowserData(targetRoom, appState);
          renderAll();
        }
        setSyncBadge('', '클라우드 + 브라우저 연동됨 (' + targetRoom + ')');
        if (onDone) onDone(norm, true);
        return;
      }
    }
    setSyncBadge('', '클라우드 + 브라우저 준비 (' + targetRoom + ')');
    if (onDone) onDone(null, true);
  }).catch(function() {
    setSyncBadge('local-only', '브라우저 저장됨 (' + targetRoom + ')');
    if (onDone) onDone(null, false);
  });
}

function startLiveSync(targetRoom) {
  if (livePollTimer) {
    clearInterval(livePollTimer);
    livePollTimer = null;
  }
  pullCloudOnce(targetRoom, false);
  livePollTimer = setInterval(function() {
    if (document.hidden) return;
    pullCloudOnce(targetRoom, false);
  }, 4000);
}

var initialLocal = loadBrowserData(roomId);
if (initialLocal) {
  appState = initialLocal;
}

function setSyncBadge(status, text) {
  var el = document.getElementById('sync-status');
  var tx = document.getElementById('sync-text');
  if (el) el.className = 'sync-pill ' + status;
  if (tx) tx.textContent = text;
}

function formatAmPmTime(totalMins) {
  var h24 = Math.floor(totalMins / 60);
  var m = totalMins % 60;
  var period = h24 < 12 ? '오전' : '오후';
  var h12 = h24 % 12;
  if (h12 === 0) h12 = 12;
  return period + ' ' + h12 + ':' + (m < 10 ? '0' + m : m);
}

function formatAxisHour(h24) {
  if (h24 === 0 || h24 === 24) return '오전 12시';
  if (h24 === 12) return '오후 12시';
  return h24 < 12 ? ('오전 ' + h24 + '시') : ('오후 ' + (h24 - 12) + '시');
}

function initTimePickers() {
  var prefixes = ['start', 'end'];
  for (var p = 0; p < prefixes.length; p++) {
    var prefix = prefixes[p];
    var hourSel = document.getElementById(prefix + '-hour');
    var minSel = document.getElementById(prefix + '-min');
    hourSel.innerHTML = '';
    minSel.innerHTML = '';
    for (var h = 1; h <= 12; h++) {
      var opt = document.createElement('option');
      opt.value = String(h);
      opt.textContent = h + '시';
      if ((prefix === 'start' && h === 4) || (prefix === 'end' && h === 5)) opt.selected = true;
      hourSel.appendChild(opt);
    }
    for (var m = 0; m < 60; m += 5) {
      var mOpt = document.createElement('option');
      mOpt.value = String(m);
      mOpt.textContent = (m < 10 ? '0' + m : m) + '분';
      minSel.appendChild(mOpt);
    }
  }

  var sStart = document.getElementById('setting-start-hour');
  var sEnd = document.getElementById('setting-end-hour');
  sStart.innerHTML = '';
  sEnd.innerHTML = '';
  for (var sh = 0; sh <= 23; sh++) {
    var sOpt = document.createElement('option');
    sOpt.value = String(sh);
    sOpt.textContent = formatAxisHour(sh);
    sStart.appendChild(sOpt);
  }
  for (var eh = 1; eh <= 24; eh++) {
    var eOpt = document.createElement('option');
    eOpt.value = String(eh);
    eOpt.textContent = eh === 24 ? '밤 12시 (24시)' : formatAxisHour(eh);
    sEnd.appendChild(eOpt);
  }
}

function getPickerMinutes(prefix) {
  var ampm = document.getElementById(prefix + '-ampm').value;
  var h = Number(document.getElementById(prefix + '-hour').value);
  var m = Number(document.getElementById(prefix + '-min').value);
  if (ampm === 'AM') {
    if (h === 12) h = 0;
  } else {
    if (h !== 12) h += 12;
  }
  return h * 60 + m;
}

function persistState() {
  appState.updatedAt = Date.now();
  saveBrowserData(roomId, appState);
  saveCloudData(roomId, appState);
}

function renderAll() {
  document.getElementById('page-title').textContent = appState.settings.title || DEFAULT_SETTINGS.title;
  document.getElementById('brand-title').textContent = appState.settings.title || DEFAULT_SETTINGS.title;
  renderMemberControls();
  renderCalendar();
  if (isAdminUnlocked) renderAdminMemberList();
}

function renderMemberControls() {
  var filterBar = document.getElementById('member-filter-bar');
  var memberSelect = document.getElementById('member-select');
  var prevSelected = memberSelect.value;

  filterBar.innerHTML = '';
  memberSelect.innerHTML = '';

  var allChip = document.createElement('button');
  allChip.type = 'button';
  allChip.className = 'member-chip' + (selectedFilterMember === 'ALL' ? ' active' : '');
  allChip.style.setProperty('--chip-bg', '#1e293b');
  allChip.textContent = '👨‍👩‍👧‍👦 전체 가족';
  allChip.onclick = function() {
    selectedFilterMember = 'ALL';
    renderAll();
  };
  filterBar.appendChild(allChip);

  var exists = appState.members.some(function(m) { return m.id === selectedFilterMember; });
  if (selectedFilterMember !== 'ALL' && !exists) selectedFilterMember = 'ALL';

  appState.members.forEach(function(m) {
    var c = m.color || COLOR_PRESETS[0];
    var chip = document.createElement('button');
    chip.type = 'button';
    chip.className = 'member-chip' + (selectedFilterMember === m.id ? ' active' : '');
    chip.style.setProperty('--chip-bg', c.main);
    chip.style.setProperty('--dot-color', c.main);

    var dot = document.createElement('span');
    dot.className = 'member-dot';
    chip.appendChild(dot);
    chip.appendChild(document.createTextNode(m.name));
    chip.onclick = function() {
      selectedFilterMember = m.id;
      renderAll();
    };
    filterBar.appendChild(chip);

    var opt = document.createElement('option');
    opt.value = m.id;
    opt.textContent = m.name;
    memberSelect.appendChild(opt);
  });

  if (prevSelected && appState.members.some(function(m) { return m.id === prevSelected; })) {
    memberSelect.value = prevSelected;
  }
}

function layoutDayEvents(dayEvents) {
  var sorted = dayEvents.slice().sort(function(a, b) {
    return a.start - b.start || (b.end - b.start) - (a.end - a.start);
  });
  var columns = [];
  sorted.forEach(function(ev) {
    var placed = false;
    for (var i = 0; i < columns.length; i++) {
      var lastInCol = columns[i][columns[i].length - 1];
      if (lastInCol.end <= ev.start) {
        columns[i].push(ev);
        ev._col = i;
        placed = true;
        break;
      }
    }
    if (!placed) {
      ev._col = columns.length;
      columns.push([ev]);
    }
  });
  var totalCols = Math.max(1, columns.length);
  return sorted.map(function(ev) {
    return Object.assign({}, ev, { _totalCols: totalCols });
  });
}

function renderCalendar() {
  var bodyEl = document.getElementById('cal-body');
  var startH = Number(appState.settings.startHour != null ? appState.settings.startHour : 6);
  var endH = Number(appState.settings.endHour != null ? appState.settings.endHour : 24);
  var totalHours = Math.max(1, endH - startH);
  var startMinBound = startH * 60;
  var endMinBound = endH * 60;

  bodyEl.style.height = (totalHours * HOUR_HEIGHT) + 'px';
  bodyEl.innerHTML = '';

  var axis = document.createElement('div');
  axis.className = 'axis';
  for (var h = startH; h < endH; h++) {
    var label = document.createElement('span');
    label.className = 'hour-label';
    label.style.top = ((h - startH) * HOUR_HEIGHT) + 'px';
    label.textContent = formatAxisHour(h);
    axis.appendChild(label);
  }
  bodyEl.appendChild(axis);

  var visibleEvents = selectedFilterMember === 'ALL'
    ? appState.events
    : appState.events.filter(function(e) { return e.memberId === selectedFilterMember; });

  var memberMap = {};
  appState.members.forEach(function(m) { memberMap[m.id] = m; });

  DAYS.forEach(function(dayName, dayIdx) {
    var col = document.createElement('div');
    col.className = 'day-column' + (dayIdx > 4 ? ' weekend' : '');

    var dayEvs = visibleEvents.filter(function(e) {
      return e.day === dayIdx && e.end > startMinBound && e.start < endMinBound;
    });
    var laidOut = layoutDayEvents(dayEvs);

    laidOut.forEach(function(e) {
      var clampedStart = Math.max(e.start, startMinBound);
      var clampedEnd = Math.min(e.end, endMinBound);
      var topPx = ((clampedStart - startMinBound) / 60) * HOUR_HEIGHT;
      var heightPx = Math.max(28, ((clampedEnd - clampedStart) / 60) * HOUR_HEIGHT);

      var member = memberMap[e.memberId] || { name: '가족', color: COLOR_PRESETS[0] };
      var c = member.color || COLOR_PRESETS[0];

      var block = document.createElement('div');
      block.className = 'event';
      block.style.top = topPx + 'px';
      block.style.height = heightPx + 'px';

      var widthPct = 100 / e._totalCols;
      var leftPct = e._col * widthPct;
      block.style.left = 'calc(' + leftPct + '% + 3px)';
      block.style.width = 'calc(' + widthPct + '% - 6px)';

      block.style.setProperty('--ev-color', c.main);
      block.style.setProperty('--ev-bg', c.bg);
      block.style.setProperty('--ev-ink', c.ink);

      var catLabel = e.category === 'study' ? '공부' : e.category === 'exercise' ? '운동' : '기타';

      var badges = document.createElement('div');
      badges.className = 'ev-badges';
      var mBadge = document.createElement('span');
      mBadge.className = 'ev-member';
      mBadge.textContent = member.name;
      var cBadge = document.createElement('span');
      cBadge.className = 'ev-cat';
      cBadge.textContent = catLabel;
      badges.appendChild(mBadge);
      badges.appendChild(cBadge);

      var titleEl = document.createElement('strong');
      titleEl.textContent = e.title;

      var timeEl = document.createElement('span');
      timeEl.className = 'ev-time';
      timeEl.textContent = formatAmPmTime(e.start) + ' – ' + formatAmPmTime(e.end);

      var delBtn = document.createElement('button');
      delBtn.type = 'button';
      delBtn.textContent = '×';
      delBtn.onclick = (function(targetId) {
        return function() {
          appState.events = appState.events.filter(function(item) { return item.id !== targetId; });
          renderAll();
          persistState();
        };
      })(e.id);

      block.appendChild(badges);
      block.appendChild(titleEl);
      block.appendChild(timeEl);
      block.appendChild(delBtn);
      col.appendChild(block);
    });

    bodyEl.appendChild(col);
  });

  document.getElementById('count').textContent = '총 ' + visibleEvents.length + '개 시간';
}

/* ====== 버튼 직접 실행 전역 함수 ====== */

window.toggleAddForm = function() {
  var wrap = document.getElementById('form-wrap');
  var isHidden = (wrap.style.display === '' || wrap.style.display === 'none');
  wrap.style.display = isHidden ? 'block' : 'none';
  document.getElementById('error').textContent = '';
  if (isHidden) {
    if (selectedFilterMember !== 'ALL') {
      document.getElementById('member-select').value = selectedFilterMember;
    }
    wrap.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
  }
};

window.closeAddForm = function() {
  document.getElementById('form-wrap').style.display = 'none';
  document.getElementById('error').textContent = '';
};

window.selectCategory = function(cat) {
  selectedCategory = cat;
  document.getElementById('tab-study').classList.toggle('active', cat === 'study');
  document.getElementById('tab-exercise').classList.toggle('active', cat === 'exercise');
  document.getElementById('tab-etc').classList.toggle('active', cat === 'etc');

  document.getElementById('detail-study').style.display = (cat === 'study') ? 'block' : 'none';
  document.getElementById('detail-exercise').style.display = (cat === 'exercise') ? 'block' : 'none';
  document.getElementById('detail-etc').style.display = (cat === 'etc') ? 'block' : 'none';
  document.getElementById('error').textContent = '';
};

window.selectSubject = function(subj, btnEl) {
  selectedSubject = subj;
  var btns = document.querySelectorAll('#subject-buttons .subj-btn');
  for (var i = 0; i < btns.length; i++) {
    btns[i].classList.remove('active');
  }
  if (btnEl) btnEl.classList.add('active');
};

window.submitSchedule = function(ev) {
  if (ev) ev.preventDefault();
  var errorEl = document.getElementById('error');
  var memberId = document.getElementById('member-select').value;
  var day = Number(document.getElementById('day').value);
  var start = getPickerMinutes('start');
  var end = getPickerMinutes('end');

  if (end <= start) {
    errorEl.textContent = '종료 시간은 시작 시간보다 늦어야 해요. (오전/오후를 확인해 주세요)';
    return;
  }

  if (!appState.settings.allowOverlap) {
    var hasConflict = appState.events.some(function(e) {
      return e.memberId === memberId && e.day === day && start < e.end && end > e.start;
    });
    if (hasConflict) {
      errorEl.textContent = '선택한 가족 구성원의 같은 요일에 이미 겹치는 시간이 있어요.';
      return;
    }
  }

  var title = '';
  var detail = '';
  var subject = '';

  if (selectedCategory === 'study') {
    subject = selectedSubject;
    var note = document.getElementById('study-note').value.trim();
    title = note ? (subject + ' (' + note + ')') : (subject + ' 공부');
    detail = note;
  } else if (selectedCategory === 'exercise') {
    var sport = document.getElementById('exercise-input').value.trim();
    if (!sport) {
      errorEl.textContent = '어떤 스포츠인지 운동 종목을 입력해 주세요.';
      document.getElementById('exercise-input').focus();
      return;
    }
    title = sport;
    detail = sport;
  } else {
    var etcText = document.getElementById('etc-input').value.trim();
    if (!etcText) {
      errorEl.textContent = '기타 일정 내용을 입력해 주세요.';
      document.getElementById('etc-input').focus();
      return;
    }
    title = etcText;
    detail = etcText;
  }

  appState.events.push({
    id: 'ev_' + Date.now() + '_' + Math.random().toString(36).substring(2, 6),
    memberId: memberId,
    day: day,
    start: start,
    end: end,
    category: selectedCategory,
    subject: subject,
    title: title,
    detail: detail
  });

  document.getElementById('study-note').value = '';
  document.getElementById('exercise-input').value = '';
  document.getElementById('etc-input').value = '';
  window.closeAddForm();
  renderAll();
  persistState();

  var startH = Number(appState.settings.startHour != null ? appState.settings.startHour : 6);
  document.getElementById('calendar-scroll').scrollTop = Math.max(0, ((start / 60) - startH) * HOUR_HEIGHT - 80);
};

window.closeModal = function(id) {
  var el = document.getElementById(id);
  if (el) el.style.display = 'none';
};

window.openShareModal = function() {
  var displayInput = document.getElementById('current-room-display');
  displayInput.value = roomId;
  document.getElementById('share-msg').textContent = '';
  document.getElementById('share-modal').style.display = 'flex';
  setTimeout(function() {
    displayInput.focus();
    displayInput.select();
  }, 60);
};

window.copyRoomCode = function() {
  var inputEl = document.getElementById('current-room-display');
  var msgEl = document.getElementById('share-msg');
  inputEl.value = roomId;
  inputEl.focus();
  inputEl.select();
  try {
    inputEl.setSelectionRange(0, inputEl.value.length);
  } catch (e) {}

  var copied = false;
  try {
    copied = document.execCommand('copy');
  } catch (e) {
    copied = false;
  }

  if (copied) {
    msgEl.style.color = '#16a34a';
    msgEl.textContent = '공간 코드가 복사되었습니다. 다른 기기에 붙여넣어 주세요.';
    return;
  }

  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(roomId).then(function() {
      msgEl.style.color = '#16a34a';
      msgEl.textContent = '공간 코드가 복사되었습니다. 다른 기기에 붙여넣어 주세요.';
    }).catch(function() {
      msgEl.style.color = '#2563eb';
      msgEl.textContent = '코드가 선택되었습니다. 복사(Ctrl+C 또는 길게 누르기)를 눌러 주세요.';
    });
  } else {
    msgEl.style.color = '#2563eb';
    msgEl.textContent = '코드가 선택되었습니다. 복사(Ctrl+C 또는 길게 누르기)를 눌러 주세요.';
  }
};

window.joinRoomCode = function() {
  var val = document.getElementById('room-input').value.trim().replace(/[^a-zA-Z0-9-_]/g, '');
  var msgEl = document.getElementById('share-msg');
  if (!val) {
    msgEl.style.color = '#dc2626';
    msgEl.textContent = '영문, 숫자, 하이픈(-)으로 된 공간 코드를 입력해 주세요.';
    return;
  }

  roomId = val;
  document.getElementById('current-room-display').value = roomId;
  document.getElementById('room-input').value = '';

  var existingLocal = loadBrowserData(roomId);
  if (existingLocal) {
    appState = existingLocal;
    renderAll();
  }
  saveBrowserData(roomId, appState);

  if (typeof window.__cloudJoin === 'function') {
    window.__cloudJoin(roomId);
  }

  msgEl.style.color = '#2563eb';
  msgEl.textContent = "'" + val + "' 공간 클라우드 + 브라우저 연동 중...";

  pullCloudOnce(roomId, true, function(cloudData, cloudOk) {
    if (cloudOk && cloudData) {
      msgEl.style.color = '#16a34a';
      msgEl.textContent = "'" + val + "' 공간 연동 완료! 클라우드와 브라우저에 저장되었습니다.";
    } else if (cloudOk && !cloudData) {
      appState.updatedAt = Date.now();
      saveBrowserData(roomId, appState);
      saveCloudData(roomId, appState, function(savedOk) {
        if (savedOk) {
          msgEl.style.color = '#16a34a';
          msgEl.textContent = "'" + val + "' 새 공간 생성 및 클라우드 + 브라우저 저장 완료!";
        } else {
          msgEl.style.color = '#2563eb';
          msgEl.textContent = "'" + val + "' 브라우저에 저장되었습니다.";
        }
      });
    } else {
      msgEl.style.color = '#2563eb';
      msgEl.textContent = "'" + val + "' 브라우저에 저장되었습니다.";
    }
  });
  startLiveSync(roomId);
};

window.openAdminAuth = function() {
  if (isAdminUnlocked) {
    openAdminPanel();
  } else {
    document.getElementById('admin-pw-input').value = '';
    document.getElementById('admin-auth-error').textContent = '';
    document.getElementById('admin-auth-modal').style.display = 'flex';
    setTimeout(function() { document.getElementById('admin-pw-input').focus(); }, 50);
  }
};

window.verifyAdmin = function(e) {
  if (e) e.preventDefault();
  var pw = document.getElementById('admin-pw-input').value.trim();
  if (pw === ADMIN_PASS) {
    isAdminUnlocked = true;
    var adminBtn = document.getElementById('open-admin-btn');
    adminBtn.classList.add('admin-active');
    adminBtn.textContent = '🔓 관리자 설정';
    window.closeModal('admin-auth-modal');
    openAdminPanel();
  } else {
    document.getElementById('admin-auth-error').textContent = '비밀번호가 일치하지 않습니다.';
  }
};

function initPalette() {
  var pal = document.getElementById('color-palette');
  pal.innerHTML = '';
  COLOR_PRESETS.forEach(function(c, idx) {
    var sw = document.createElement('button');
    sw.type = 'button';
    sw.className = 'color-swatch' + (idx === selectedPaletteIndex ? ' selected' : '');
    sw.style.background = c.main;
    sw.title = c.name;
    sw.onclick = function() {
      selectedPaletteIndex = idx;
      var all = pal.querySelectorAll('.color-swatch');
      for (var i = 0; i < all.length; i++) {
        all[i].classList.toggle('selected', i === idx);
      }
    };
    pal.appendChild(sw);
  });
}

function openAdminPanel() {
  document.getElementById('member-admin-error').textContent = '';
  document.getElementById('settings-saved-msg').textContent = '';
  document.getElementById('setting-title').value = appState.settings.title || DEFAULT_SETTINGS.title;
  document.getElementById('setting-start-hour').value = String(appState.settings.startHour != null ? appState.settings.startHour : 6);
  document.getElementById('setting-end-hour').value = String(appState.settings.endHour != null ? appState.settings.endHour : 24);
  document.getElementById('setting-allow-overlap').checked = Boolean(appState.settings.allowOverlap);
  renderAdminMemberList();
  document.getElementById('admin-modal').style.display = 'flex';
}

function renderAdminMemberList() {
  var list = document.getElementById('admin-member-list');
  list.innerHTML = '';
  appState.members.forEach(function(m) {
    var item = document.createElement('div');
    item.className = 'member-item';

    var left = document.createElement('div');
    left.className = 'member-item-left';
    var dot = document.createElement('span');
    dot.style.cssText = 'width:12px;height:12px;border-radius:50%;background:' + (m.color && m.color.main ? m.color.main : '#4268ed') + ';display:inline-block';
    left.appendChild(dot);
    left.appendChild(document.createTextNode(m.name));

    var del = document.createElement('button');
    del.type = 'button';
    del.className = 'del-mini';
    del.textContent = '삭제';
    del.onclick = (function(targetMId) {
      return function() {
        if (appState.members.length <= 1) {
          document.getElementById('member-admin-error').textContent = '최소 1명의 가족 구성원은 남아 있어야 합니다.';
          return;
        }
        appState.members = appState.members.filter(function(x) { return x.id !== targetMId; });
        appState.events = appState.events.filter(function(ev) { return ev.memberId !== targetMId; });
        renderAll();
        persistState();
      };
    })(m.id);

    item.appendChild(left);
    item.appendChild(del);
    list.appendChild(item);
  });
}

window.addFamilyMember = function() {
  var nameInput = document.getElementById('new-member-name');
  var name = nameInput.value.trim();
  var err = document.getElementById('member-admin-error');
  err.textContent = '';

  if (!name) {
    err.textContent = '추가할 가족 구성원 이름을 입력하세요.';
    return;
  }
  if (appState.members.some(function(m) { return m.name === name; })) {
    err.textContent = '이미 등록된 이름입니다.';
    return;
  }

  var color = COLOR_PRESETS[selectedPaletteIndex] || COLOR_PRESETS[0];
  appState.members.push({ id: 'm_' + Date.now(), name: name, color: color });
  nameInput.value = '';
  selectedPaletteIndex = (selectedPaletteIndex + 1) % COLOR_PRESETS.length;
  var swatches = document.querySelectorAll('#color-palette .color-swatch');
  for (var i = 0; i < swatches.length; i++) {
    swatches[i].classList.toggle('selected', i === selectedPaletteIndex);
  }
  renderAll();
  persistState();
};

window.saveAdminSettings = function() {
  var title = document.getElementById('setting-title').value.trim() || DEFAULT_SETTINGS.title;
  var startHour = Number(document.getElementById('setting-start-hour').value);
  var endHour = Number(document.getElementById('setting-end-hour').value);
  var allowOverlap = document.getElementById('setting-allow-overlap').checked;

  if (endHour <= startHour) {
    document.getElementById('settings-saved-msg').style.color = '#dc2626';
    document.getElementById('settings-saved-msg').textContent = '종료 시각은 시작 시각보다 늦어야 합니다.';
    return;
  }
  appState.settings = { title: title, startHour: startHour, endHour: endHour, allowOverlap: allowOverlap };
  renderAll();
  persistState();
  document.getElementById('settings-saved-msg').style.color = '#16a34a';
  document.getElementById('settings-saved-msg').textContent = '설정이 저장되었습니다.';
};

window.resetAllEmpty = function() {
  appState.events = [];
  renderAll();
  persistState();
  document.getElementById('settings-saved-msg').style.color = '#16a34a';
  document.getElementById('settings-saved-msg').textContent = '모든 일정이 비워졌습니다.';
};

window.resetAllDefault = function() {
  appState.members = JSON.parse(JSON.stringify(DEFAULT_MEMBERS));
  appState.settings = JSON.parse(JSON.stringify(DEFAULT_SETTINGS));
  appState.events = JSON.parse(JSON.stringify(DEFAULT_EVENTS));
  openAdminPanel();
  renderAll();
  persistState();
  document.getElementById('settings-saved-msg').style.color = '#16a34a';
  document.getElementById('settings-saved-msg').textContent = '기본 예시 상태로 복원되었습니다.';
};

window.__applyRemoteState = function(remoteData) {
  var norm = normalizeStateData(remoteData);
  if (!norm) return;
  if (norm.updatedAt >= (appState.updatedAt || 0)) {
    appState = norm;
    saveBrowserData(roomId, appState);
    renderAll();
  }
};
window.__getCurrentState = function() { return appState; };
window.__getRoomId = function() { return roomId; };
window.__setSyncBadge = setSyncBadge;

// 초기 실행
initTimePickers();
initPalette();
renderAll();
saveBrowserData(roomId, appState);
setSyncBadge('', '클라우드 + 브라우저 준비 (' + roomId + ')');
startLiveSync(roomId);
document.getElementById('calendar-scroll').scrollTop = Math.max(0, (14 - appState.settings.startHour) * HOUR_HEIGHT - 20);
</script>

<!-- Firebase SDK 클라우드 동기화 모듈 -->
<script type="module">
(async function initFirebaseCloud() {
  try {
    var rawConfig = typeof __firebase_config !== 'undefined' ? __firebase_config : '{}';
    var firebaseConfig = JSON.parse(rawConfig);
    var appId = typeof __app_id !== 'undefined' ? __app_id : 'default-family-planner';
    if (!firebaseConfig || !firebaseConfig.apiKey) return;

    var mods = await Promise.all([
      import("https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js"),
      import("https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js"),
      import("https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js")
    ]);

    var app = mods[0].initializeApp(firebaseConfig);
    var auth = mods[1].getAuth(app);
    var db = mods[2].getFirestore(app);
    var doc = mods[2].doc;
    var setDoc = mods[2].setDoc;
    var onSnapshot = mods[2].onSnapshot;

    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
      await mods[1].signInWithCustomToken(auth, __initial_auth_token);
    } else {
      await mods[1].signInAnonymously(auth);
    }

    var unsubscribe = null;
    var currentDocRef = null;

    function connectRoom(targetRoom) {
      if (unsubscribe) unsubscribe();
      window.__setSyncBadge('syncing', '클라우드 연결 중...');
      currentDocRef = doc(db, 'artifacts', appId, 'public', 'data', 'family_schedules', targetRoom);

      unsubscribe = onSnapshot(currentDocRef, function(snap) {
        if (snap.exists()) {
          window.__applyRemoteState(snap.data());
          window.__setSyncBadge('', '클라우드 + 브라우저 연동됨 (' + targetRoom + ')');
        } else {
          window.__cloudSave(targetRoom, window.__getCurrentState());
        }
      }, function() {
        window.__setSyncBadge('', '브라우저 저장 사용 중 (' + targetRoom + ')');
      });
    }

    window.__cloudSave = async function(targetRoom, dataState) {
      var ref = currentDocRef || doc(db, 'artifacts', appId, 'public', 'data', 'family_schedules', targetRoom);
      try {
        window.__setSyncBadge('syncing', '클라우드 저장 중...');
        await setDoc(ref, {
          members: dataState.members,
          settings: dataState.settings,
          events: dataState.events,
          updatedAt: dataState.updatedAt || Date.now()
        });
        window.__setSyncBadge('', '클라우드 + 브라우저 연동됨 (' + targetRoom + ')');
      } catch (e) {
        window.__setSyncBadge('', '브라우저 저장 사용 중 (' + targetRoom + ')');
      }
    };

    window.__cloudJoin = function(newRoom) {
      connectRoom(newRoom);
    };

    mods[1].onAuthStateChanged(auth, function(user) {
      if (user) {
        connectRoom(window.__getRoomId());
      }
    });
  } catch (err) {}
})();
</script>
</body>
</html>


<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>W924 암호화 도구</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      font-family: Arial, sans-serif;
      background: #f3f5fa;
      margin: 0;
      padding: 40px 20px;
      color: #222;
    }

    .container {
      max-width: 600px;
      margin: auto;
      background: white;
      padding: 30px;
      border-radius: 16px;
      box-shadow: 0 4px 20px #00000010;
    }

    h1 {
      text-align: center;
      color: #263b70;
      user-select: none;
    }

    h1 span {
      cursor: pointer;
    }

    .subtitle {
      text-align: center;
      color: #777;
      margin-bottom: 30px;
    }

    textarea {
      width: 100%;
      height: 120px;
      padding: 14px;
      border: 1px solid #ccc;
      border-radius: 9px;
      font-size: 16px;
      resize: vertical;
    }

    button {
      width: 100%;
      padding: 14px;
      margin-top: 12px;
      border: none;
      border-radius: 9px;
      background: #304b91;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background: #20376e;
    }

    button:disabled {
      opacity: 0.6;
      cursor: default;
    }

    .copy {
      background: #606b80;
    }

    .section-title {
      margin-top: 25px;
      font-weight: bold;
    }

    #output {
      min-height: 80px;
      padding: 14px;
      background: #f0f2f7;
      border-radius: 9px;
      overflow-wrap: anywhere;
      line-height: 1.7;
      white-space: pre-wrap;
    }

    #status {
      text-align: center;
      color: #304b91;
      margin-top: 12px;
    }
    
    #loginScreen {
      max-width: 570px;
      min-height: 420px;
      margin: 0 auto;
      background: white;
      padding: 45px;
      border-radius: 22px;
      box-shadow: 0 4px 30px #00000010;
      text-align: center;
    }

    #loginScreen h2 {
      color: #263b70;
      margin-top: 20px;
    }

    #passwordInput {
      width: 100%;
      padding: 17px;
      border: 1px solid #ccc;
      border-radius: 12px;
      font-size: 17px;
      margin-top: 35px;
    }

    #loginStatus {
      color: #b33;
      margin-top: 15px;
      min-height: 20px;
    }

    #hintArea {
      margin-top: 18px;
    }

    #hintButton {
      background: #606b80;
    }

    #hintText {
      display: none;
      margin-top: 14px;
      padding: 15px;
      background: #f0f2f7;
      border-radius: 9px;
      color: #304b91;
    }

    #warningText {
      position: fixed;
      bottom: 14px;
      right: 16px;
      font-size: 12px;
      color: #555;
      opacity: 0.25;
      pointer-events: none;
      display: none;
    }

    #finalNotice {
      display: none;
      margin-top: 25px;
      padding: 15px;
      background: #f0f2f7;
      border-radius: 9px;
      font-size: 13px;
      line-height: 1.8;
      color: #666;
    }

    #secretMessage {
      position: fixed;
      bottom: 12px;
      left: 14px;
      font-size: 11px;
      line-height: 1.6;
      color: #777;
      opacity: 0;
      pointer-events: none;
      transition: opacity 1.5s;
    }

    #secretMessage.show {
      opacity: 0.45;
    }

    #horrorScreen {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 9999;
      background: #080808;
      overflow: hidden;
    }

    .horrorRow {
      position: absolute;
      left: 0;
      width: 100%;
      min-height: 44px;
      display: flex;
      align-items: center;
      justify-content: flex-start;
      gap: 12px;
      padding: 0 12px;
      overflow: visible;
      white-space: nowrap;
    }

    .horrorRow.center {
      justify-content: center;
    }

    .horrorText {
      color: #ff1717;
      font-weight: 900;
      font-size: clamp(17px, 3.5vw, 32px);
      white-space: nowrap;
      flex-shrink: 0;
    }

    .chaosText {
      position: absolute;
      color: #ff1717;
      font-weight: 900;
      white-space: nowrap;
      font-size: clamp(20px, 4vw, 42px);
      animation: chaosShake 0.1s infinite alternate;
      user-select: none;
    }

    #horrorTitle {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      color: #ff1717;
      font-size: clamp(28px, 7vw, 65px);
      font-weight: 900;
      white-space: nowrap;
      z-index: 2;
      animation: titleShake 0.09s infinite;
    }

    @keyframes titleShake {
      0% {
        transform: translate(-50%, -50%) rotate(-1deg);
      }
      25% {
        transform: translate(-51%, -49%) rotate(1deg);
      }
      50% {
        transform: translate(-49%, -51%) rotate(-1.5deg);
      }
      75% {
        transform: translate(-50%, -50%) rotate(1deg);
      }
      100% {
        transform: translate(-51%, -50%) rotate(0deg);
      }
    }

    @keyframes chaosShake {
      0% {
        transform: translate(0, 0) rotate(-2deg);
      }
      25% {
        transform: translate(3px, -2px) rotate(2deg);
      }
      50% {
        transform: translate(-3px, 2px) rotate(-1deg);
      }
      75% {
        transform: translate(2px, 3px) rotate(2deg);
      }
      100% {
        transform: translate(-2px, -3px) rotate(-2deg);
      }
    }


    #secretVault {
      margin-top: 30px;
      padding-top: 20px;
      border-top: 1px solid #e3e6ee;
    }

    .secret-item {
      margin-top: 10px;
      border: 1px solid #dce1eb;
      border-radius: 10px;
      overflow: hidden;
      background: #fff;
    }

    .secret-title {
      width: 100%;
      margin: 0;
      border-radius: 0;
      text-align: left;
      background: #eef1f8;
      color: #263b70;
      font-weight: bold;
    }

    .secret-title:hover {
      background: #e2e7f2;
    }

    .secret-content {
      padding: 12px;
    }

    .secret-code {
      padding: 12px;
      border-radius: 8px;
      background: #f0f2f7;
      overflow-wrap: anywhere;
      white-space: pre-wrap;
      line-height: 1.6;
    }

    .secret-copy {
      margin-top: 8px;
      padding: 10px;
      font-size: 14px;
    }

    .vault-empty {
      color: #777;
      font-size: 14px;
      text-align: center;
      padding: 14px 5px;
    }

    [hidden] {
      display: none !important;
    }

    @media (max-width: 500px) {
      #loginScreen {
        padding: 30px 22px;
        min-height: 380px;
      }

      .horrorRow {
        gap: 6px;
        padding: 0 5px;
      }

      .horrorRow .horrorText {
        font-size: 17px;
      }
    }
  </style>
</head>

<body>

  <div id="loginScreen">
    <h2>W924</h2>
    <p class="subtitle">PRIVATE ACCESS</p>

    <input
      type="password"
      id="passwordInput"
      placeholder="비밀번호를 입력하세요."
      autocomplete="off"
      onkeydown="if(event.key === 'Enter') checkPassword()"
    >

    <button onclick="checkPassword()">입장하기</button>

    <p id="loginStatus"></p>

    <div id="hintArea" hidden>
      <button id="hintButton" onclick="showHint()">힌트 보기</button>
      <div id="hintText">힌트: 1234입니다.</div>
    </div>

    <div id="finalNotice">
      힌트를 더 알고 싶으신가요?<br>
      지금 화면을 캡처하여 원호에게 물어보세요!
    </div>
  </div>

  <div id="warningText">입력하면 안 돼</div>

  <div class="container" id="mainApp" hidden>
    <h1>
      W<span onclick="secretClick('9')">9</span><span onclick="secretClick('2')">2</span><span onclick="secretClick('4')">4</span>
    </h1>

    <p class="subtitle">W924 TEXT ENCRYPTION</p>

    <p class="section-title">원문 또는 암호문 입력</p>

    <textarea
      id="input"
      placeholder="암호화하거나 복호화할 문장을 입력하세요."
    ></textarea>

    <button onclick="encrypt()">암호화</button>
    <button onclick="decrypt()">복호화</button>

    <p class="section-title">결과</p>
    <div id="output">결과가 여기에 표시됩니다.</div>

    <button class="copy" onclick="copyResult()">결과 복사</button>

    <p id="status"></p>

    <div id="secretVault">
      <p class="section-title">암호 보관함</p>
      <p class="subtitle">제목을 누르면 암호문을 확인할 수 있습니다.</p>
      <div id="secretCodeList"></div>
    </div>
  </div>

  <div id="horrorScreen">
    <div id="horrorTitle">안 된다고 했잖아.</div>
    <div id="horrorRows"></div>
    <div id="chaosTexts"></div>
  </div>

  <div id="secretMessage">
    이스터에그!<br>
    이원호는 아직 민채를 좋아합니다.<br>
    언제까지일지는 모르겠지만, 영원했으면 좋겠어요.
  </div>

  <script>

    const secretCodes = [
      { title: "내가 유일하게 외운 암호", code: "BFBC C4C4" },
      { title: "처음 만든 암호", code: "BFBC C4C4 C75C B018 A0C0 AFD8 BA9C CC6C" },
      { title: "암호 3", code: "C180 C180 A1C0 C185 C774 CD2D CB54 A0C0" },
      { title: "암호 4", code: "BE24 CD2C CD2C C971 D55C BE24 B7A4" },
      { title: "암호 5", code: "BE24 CD2C BC9C B908 AEC0 CF26 BE24" },
      { title: "암호 6", code: "C880 C878 C47C D60C BA9C CA24 BC98 CA24" },
      { title: "암호 7", code: "ACF8 CD50 C11C BFBC C4C4 B908 C364 0201" },
      { title: "이거 만들기 전에 사용했던 암호'이 사이트로 복호화 X'", code: "C0AC B791 D574 C5B8 C81C B098 2764 FE0F" },
      { title: "전암호 2", code: "C0AC B791 D574 C5B8 C81C B098 ADF8 B0A0" },
      { title: "전암호 3", code: "ADF8 B0A0 B3C4 B108 B97C C0AC B791 D574" },
      { title: "전암호 4", code: "B098 B294 C9C0 AE08 C744 AE30 B2E4 B824" },
      { title: "전암호 5", code: "B9C8 C9C0 B9C9 D76C B9DD C744 AC00 C838" },
      { title: "전암호 6", code: "B098 C544 C9C1 B108 B97C C88B C544 D574" }
      
    ];
    
      
      

    function renderSecretCodes() {
      const list = document.getElementById("secretCodeList");
      list.innerHTML = "";

      if (secretCodes.length === 0) {
        const empty = document.createElement("p");
        empty.className = "vault-empty";
        empty.textContent = "아직 등록된 암호가 없습니다.";
        list.appendChild(empty);
        return;
      }

      secretCodes.forEach((item, index) => {
        const card = document.createElement("div");
        card.className = "secret-item";

        const titleButton = document.createElement("button");
        titleButton.className = "secret-title";
        titleButton.type = "button";
        titleButton.textContent = item.title || `암호 ${String(index + 1).padStart(3, "0")}`;
        titleButton.setAttribute("aria-expanded", "false");

        const content = document.createElement("div");
        content.className = "secret-content";
        content.hidden = true;

        const codeText = document.createElement("div");
        codeText.className = "secret-code";
        codeText.textContent = item.code ?? "";

        const copyButton = document.createElement("button");
        copyButton.className = "copy secret-copy";
        copyButton.type = "button";
        copyButton.textContent = "암호문 복사";

        titleButton.addEventListener("click", () => {
          content.hidden = !content.hidden;
          titleButton.setAttribute("aria-expanded", String(!content.hidden));
        });

        copyButton.addEventListener("click", async () => {
          try {
            await navigator.clipboard.writeText(String(item.code ?? ""));
            copyButton.textContent = "복사 완료!";
            setTimeout(() => {
              copyButton.textContent = "암호문 복사";
            }, 1400);
          } catch (error) {
            copyButton.textContent = "복사 실패";
            setTimeout(() => {
              copyButton.textContent = "암호문 복사";
            }, 1400);
          }
        });

        content.appendChild(codeText);
        content.appendChild(copyButton);
        card.appendChild(titleButton);
        card.appendChild(content);
        list.appendChild(card);
      });
    }

    let hintUsed = false;
    let confirmationMode = false;
    let horrorStarted = false;

    function checkPassword() {
      if (horrorStarted) return;

      const input = document.getElementById("passwordInput");
      const password = input.value.trim().toUpperCase();
      const loginStatus = document.getElementById("loginStatus");

      if (password === "BFBC C4C4") {
        enterSite();
        return;
      }

      if (password === "1234" && hintUsed && !confirmationMode) {
        confirmationMode = true;

        loginStatus.textContent = "한 번 더 입력해주세요.";
        input.value = "";
        input.placeholder = "한 번 더 입력해주세요.";

        document.getElementById("warningText").style.display = "block";
        return;
      }

      if (password === "1234" && confirmationMode) {
        startHorror();
        return;
      }

      loginStatus.textContent = "비밀번호가 올바르지 않습니다.";
      document.getElementById("hintArea").hidden = false;
    }

    function showHint() {
      hintUsed = true;

      document.getElementById("hintText").style.display = "block";
      document.getElementById("hintButton").textContent = "힌트 확인 완료";
      document.getElementById("hintButton").disabled = true;
    }

    function enterSite() {
      document.getElementById("loginScreen").hidden = true;
      document.getElementById("warningText").style.display = "none";
      document.getElementById("mainApp").hidden = false;
      renderSecretCodes();
    }

    function createHorrorText(parent, className) {
      const text = document.createElement("div");
      text.className = className;
      text.textContent = "안 된다고 했잖아.";
      parent.appendChild(text);
      return text;
    }

    function startHorror() {
      horrorStarted = true;

      const loginStatus = document.getElementById("loginStatus");
      const horrorScreen = document.getElementById("horrorScreen");
      const horrorRows = document.getElementById("horrorRows");
      const chaosTexts = document.getElementById("chaosTexts");
      const horrorTitle = document.getElementById("horrorTitle");

      loginStatus.textContent = "입력 완료";

      setTimeout(() => {
        document.getElementById("loginScreen").hidden = true;
        horrorScreen.style.display = "block";

        horrorRows.innerHTML = "";
        chaosTexts.innerHTML = "";
        horrorTitle.style.display = "none";

        runOrderedHorror();
      }, 650);
    }

    function runOrderedHorror() {
      const horrorRows = document.getElementById("horrorRows");
      const horrorTitle = document.getElementById("horrorTitle");

      let rowNumber = 0;
      const rowHeight = 46;

      function addRow() {
        const y = 12 + rowNumber * rowHeight;

        if (y + rowHeight > window.innerHeight - 12) {
          runChaosHorror();
          return;
        }

        const row = document.createElement("div");
        row.className = "horrorRow";

        if (rowNumber % 2 === 1) {
          row.classList.add("center");
        }

        row.style.top = y + "px";

        const count = rowNumber + 1;

        for (let i = 0; i < count; i++) {
          createHorrorText(row, "horrorText");
        }

        horrorRows.appendChild(row);
        rowNumber++;

        const delay = Math.max(65, 520 - rowNumber * 28);

        setTimeout(addRow, delay);
      }

      addRow();
    }

    function runChaosHorror() {
      const horrorRows = document.getElementById("horrorRows");
      const chaosTexts = document.getElementById("chaosTexts");
      const horrorTitle = document.getElementById("horrorTitle");

      horrorTitle.style.display = "block";

      for (let i = 0; i < 45; i++) {
        const text = createHorrorText(chaosTexts, "chaosText");

        text.style.left = Math.random() * 90 + "%";
        text.style.top = Math.random() * 95 + "%";
        text.style.fontSize = (20 + Math.random() * 35) + "px";
        text.style.animationDuration =
          (0.06 + Math.random() * 0.14) + "s";
        text.style.animationDelay = Math.random() * 0.3 + "s";
      }

      setTimeout(() => {
        finishHorror();
      }, 2800);
    }

    function finishHorror() {
      document.getElementById("horrorScreen").style.display = "none";
      document.getElementById("horrorRows").innerHTML = "";
      document.getElementById("chaosTexts").innerHTML = "";
      document.getElementById("horrorTitle").style.display = "none";

      document.getElementById("loginScreen").hidden = false;

      const input = document.getElementById("passwordInput");
      input.value = "";
      input.placeholder = "비밀번호를 입력하세요.";

      document.getElementById("loginStatus").textContent = "";
      document.getElementById("warningText").style.display = "none";

      document.getElementById("finalNotice").style.display = "block";

      confirmationMode = false;
      horrorStarted = false;
    }

    function encryptW924(text) {
      const result = [];

      for (const char of text) {
        const code = char.codePointAt(0);

        if (code > 0xFFFF) {
          throw new Error(
            "4자리 유니코드 범위를 벗어난 문자가 포함되어 있습니다."
          );
        }

        const hex = code
          .toString(16)
          .toUpperCase()
          .padStart(4, "0");

        const encrypted =
          hex[0] + hex[2] + hex[1] + hex[3];

        result.push(encrypted);
      }

      return result.join(" ");
    }

    function decryptW924(text) {
      const result = [];
      const tokens = text.trim().split(/\s+/);

      for (const token of tokens) {
        if (!/^[0-9A-Fa-f]{4}$/.test(token)) {
          throw new Error(
            "올바르지 않은 암호문입니다. 4자리 16진수인지 확인해주세요."
          );
        }

        const hex =
          token[0] + token[2] + token[1] + token[3];

        result.push(String.fromCharCode(parseInt(hex, 16)));
      }

      return result.join("");
    }

    function showResult(action) {
      const input = document.getElementById("input").value;
      const output = document.getElementById("output");
      const status = document.getElementById("status");

      if (input.length === 0) {
        output.textContent = "문장을 먼저 입력해주세요.";
        status.textContent = "";
        return;
      }

      try {
        output.textContent =
          action === "encrypt"
            ? encryptW924(input)
            : decryptW924(input);

        status.textContent =
          action === "encrypt"
            ? "암호화 완료!"
            : "복호화 완료!";
      } catch (error) {
        output.textContent = error.message;
        status.textContent = "";
      }
    }

    function encrypt() {
      showResult("encrypt");
    }

    function decrypt() {
      showResult("decrypt");
    }

    async function copyResult() {
      const output = document.getElementById("output").textContent;
      const status = document.getElementById("status");

      if (
        output === "결과가 여기에 표시됩니다." ||
        output === "문장을 먼저 입력해주세요." ||
        output.startsWith("4자리 유니코드") ||
        output.startsWith("올바르지 않은 암호문")
      ) {
        status.textContent = "복사할 결과가 없습니다.";
        return;
      }

      try {
        await navigator.clipboard.writeText(output);
        status.textContent = "결과를 복사했습니다!";
      } catch (error) {
        status.textContent =
          "복사에 실패했습니다. 브라우저 권한을 확인해주세요.";
      }
    }

    let secretStep = 0;
    let clickCount = 0;

    const secretSequence = [
      { number: "9", count: 9 },
      { number: "2", count: 2 },
      { number: "4", count: 4 }
    ];

    function secretClick(number) {
      if (secretStep >= secretSequence.length) return;

      const current = secretSequence[secretStep];

      if (number === current.number) {
        clickCount++;

        if (clickCount === current.count) {
          secretStep++;
          clickCount = 0;

          if (secretStep === secretSequence.length) {
            document
              .getElementById("secretMessage")
              .classList.add("show");
          }
        }
      } else {
        secretStep = 0;
        clickCount = number === "9" ? 1 : 0;
      }
    }
  </script>

</body>
</html>

</body>
</html>

# simple markdown editor
> powershell은 C# base 프로그래밍이 가능하다. 그런 점에서 간단한 윈도우 유틸리티 프로그램을 만들고자 한다면 powershell이 유리할 때가 많다.


![](1.jpg)


|내용|설명|
|--|--|
|의도| 간단한 Markdown Editor 만들기|
|기능| 1. preview 2. html로 export하기|
|결과| 1. html export만 유용함 2. editor로는 매우 불안함|

- vibe coding으로 70% 이상 작성함
- vibe coding의 장단점 
    - 장점: 초기 뼈대만들기 기능으로는 대만족
    - 단점: 부가기능 추가시 코드관리가 불가능해짐
- 참고:
    - 완성된 소스코드도 맥락상 애매한 부분이 존재함
    - 원인: 
        - 개발자(나님)가 구조적으로 잘못된 선택을 했음.
        - (짧은코드임에도) 프롬프트에 의존하다보니 
            - 기능을 추가삭제하며 코드구조가 비효율적이 되었음
- 결론: 
    - 소스코드의 백본을 유지하려면 vibe coding은 극초반에 참고만 해야 함
    - 소스코드를 개발자가 만들지 않으면 유지보수나 추가기능에서 문제발생
    - `vibe coding으로는 절대로 완성된 프로그램 만들지 못함`
        - 개발자가 소스코드를 관리할 능력이 필요함
        - 개발자가 전체구조를 설계할 능력이 필요함

[👨‍💻📕 powershell 빠르게 시작하기](https://github.com/VintageAppMaker/QuickPowershell)

## 1.전체 구조


- **WinForms UI**
    - 상단 `ToolStrip` 메뉴: 파일(새로/열기/저장/HTML 내보내기), Live(브라우저 선택/시작/종료/강제 새로고침), 실행 취소/다시하기, 찾기(이전/다음/대소문자/단어단위)
    -   본문: `RichTextBox`(Consolas 12pt, word wrap, IME 고려)
    -   하단 상태 라벨: 현재 상태/에러 메시지 표기
-   **HTML 프리뷰 템플릿** (내장, `<!doctype html>`부터 시작)
    -   `github-markdown-css` + `highlight.js`(CDN) 사용
    -   테마: 밝은 톤의 “Monokai Sand Light” 커스텀 (CSS 변수 다수)
    -   Markdown → HTML 변환은 브라우저 템플릿에서 처리(코드 하이라이트 포함)
-   **Live 프리뷰(브라우저 제어)**
    -   Edge/Chrome 중 선택 → **원격 디버깅 포트**(`--remote-debugging-port`)로 실행
    -   대상 탭(`preview.html`)을 **DevTools 리스트**(`http://127.0.0.1:<port>/json/list`)에서 찾고, **WebSocket**으로 `Page.reload` 전송하여 - 
- **강제 새로고침** 구현
    -   기존 브라우저 창이 떠 있을 때는 **격리 프로필**(`--user-data-dir=<로컬 경로>`)을 생성해 충돌 방지
-   **IME 안전화(C# 네이티브 헬퍼)**
    -   `Add-Type`로 C# 코드 주입
    -   `ImeCompositionWatcher : IMessageFilter`
        -   `WM_IME_STARTCOMPOSITION / END / COMPOSITION` 감지, 한글 등 조합 중 끊김 방지
    -   `RtbNative.WM_SETREDRAW`로 RTB 대량 업데이트 시 깜빡임 최소화
-   **파일 I/O & 내보내기**
    -   열기/저장: 텍스트 파일(UTF-8 BOM)
    -   “HTML 내보내기”: Markdown 내 **로컬 이미지 경로**를 감지 → 존재하면 파일을 읽어 **data:URL**(Base64)로 인라인 치환하여 **단일 HTML**로 저장(배포/공유 시 편리)
    -   `BASE_HREF` 기반으로 **상대경로**도 안전하게 동작
-   **검색 기능**
    -   `Regex` 기반: 대소문자, **단어 경계**(whole word) 옵션 지원
    -   이전/다음 탐색, 선택 영역으로 스크롤 이동
-   **하이라이트**
    -   함수 `Apply-SyntaxHighlight`는 현재 **즉시 반환**(IME 안정성 우선). 필요하면 이 곳에서 RTF 컬러링을 추가하도록 확장 가능

## 2. 핵심 함수

-   `Build-PreviewHtml` / `Write-PreviewHtml`  
    HTML 템플릿 구성 및 파일로 쓰기, `BASE_HREF` 주입(상대경로 처리)
-   `Get-BrowserExe`, `Start-BrowserLive`, `Reload-BrowserPreview`  
    브라우저 위치 탐색 → 원격 디버깅 포트로 실행 → DevTools WebSocket을 통해 강제 새로고침
-   `Get-DefaultUserDataDir`, `Get-PersistentAltProfileDir`, `Test-BrowserRunning`  
    기본 프로필/격리 프로필 디렉터리 계산, 실행 여부 판단
-   `Get-DevToolsTargets`, `Get-PreviewTargetWsUrl`, `Wait-DevToolsTarget`  
    DevTools 대상 탭 탐색/대기 로직
-   `Get-RegexForFind`, `Do-FindPrev`, `Do-FindNext`  
    검색 정규식 생성과 이전/다음 탐색

## 3.실행환경
-   **운영체제**: Windows 10/11 (x64 권장)
-   **PowerShell**:
    -   **5.1 권장**(Windows 내장) — ps2exe 패키징 호환성 최상
    -   PowerShell 7.x에서도 동작하도록 `System.Windows.Forms.Primitives.dll`까지 참조 시도
-   **.NET/어셈블리**:
    -   `System.Windows.Forms`, `System.Drawing` (스크립트에서 `Add-Type` 로드)
-   **브라우저(실시간 프리뷰용)**:
    -   **Microsoft Edge**(기본) 또는 **Google Chrome** 설치 필요
    -   원격 디버깅 포트 사용을 허용해야 하며, 회사 정책/보안툴에 의해 차단되지 않아야 함
-   **네트워크(선택)**:
    -   템플릿은 CDN(`github-markdown-css`, `highlight.js`)에 의존 → **오프라인 내보내기(Export HTML)** 시에는 이미지만 data:URL로 인라인, CSS/JS는 CDN을 계속 사용
    -   완전한 오프라인 배포를 원하면 CSS/JS를 로컬 포함하도록 템플릿을 수정하기


## 4. EXE 빌드 방법

### 준비

1.  **ps2exe 설치** (PowerShell 5.1 콘솔 관리자 권한 권장)

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
Install-Module ps2exe -Scope CurrentUser
```

2.  **아이콘(Optional)**  
    `app.ico`가 있다면 같은 폴더에 위치.

### 기본 빌드(콘솔 숨김, x64)

```powershell
# 현재 폴더에 mdEditor.exe 생성
Invoke-ps2exe `
  -inputFile ".파일명.ps1" `
  -outputFile ".\mdEditor.exe" `
  -noConsole `
  -requireAdmin:$false `
  -x64 `
  -title "Markdown Editor — Live Preview" `
  -iconFile ".\app.ico"
```

### 옵션 설명

-   `-noConsole` : 콘솔 창 숨김(WinForms만 표시)
-   `-x64` : 64비트 대상(브라우저/WinForms 호환성 ↑)
-   `-iconFile` : EXE 아이콘
-   `-title` : 파일 속성 설명
-   `-requireAdmin:$false` : 관리자 권한 불필요(기본)

> **주의**: 이전에 ps2exe로 빌드하며 `? :`(삼항), `??`(null 병합) 때문에 실패했던 적이 있다면,  
> 이 스크립트는 **PS 5.1 호환 문법**만 사용하도록 이미 수정되어 있으므로 동일 이슈가 발생하지 않는다.

### 빌드 후 테스트 체크리스트

-   실행 시 에디터와 상단 툴스트립이 정상 표시되는지
-   **Live 시작** → 브라우저 창이 열리며 `preview.html` 표시되는지
-   편집 내용이 자동으로 **강제 새로고침**되는지(상태 라벨에 포트/메시지 표시)
-   **파일 열기/저장/HTML 내보내기** 동작 확인  
    (내보낸 HTML을 별도 PC에서 열어 이미지가 보이는지)

## 5.참고사항(트러블슈팅 & 커스터마이징)

### 브라우저/Live 관련
-   **“DevTools 탭을 찾지 못했습니다.”**
    -   해결 1) **모든 브라우저 창을 닫은 뒤 재시도**(기존 프로필과 충돌 시 격리 프로필 사용 안내)
    -   해결 2) 보안툴/방화벽이 `127.0.0.1:<port>/json/list` 접근을 막지 않는지 확인
    -   해결 3) `Edge/Chrome` 실행 파일 경로를 찾지 못하는 경우 설치/경로 점검
-   회사 PC 정책으로 **원격 디버깅 포트가 차단**될 수 있다. 이 경우 Live 기능이 제한됩니다.

### IME(한글 입력) 안전화
-   C# `IMessageFilter`로 조합 중 상태를 추적하여 **하이라이트/리로드 타이밍을 지연**
-   현재 `Apply-SyntaxHighlight`는 **비활성(빈 구현)** → 조합 중 깜빡임/점프 최소화
    -   문법 하이라이트가 꼭 필요하면 `RichTextBox` RTF 컬러링을 **포스트-입력 타이머**에 연결해 부분 적용.

### 내보내기(HTML)
-   로컬 이미지(`![alt](./img.png "opt")`)는 존재 시 **data:URL 인라인**
-   경로 뒤쪽의 `"제목"`은 자동 제거 후 파일 경로만 해석
-   CDN을 로컬로 바꾸고 싶으면 `Build-PreviewHtml` 템플릿에서 링크를 **상대 경로**로 변경하고, 같은 폴더에 CSS/JS 파일을 포함.

### 파일 인코딩


-   읽기/쓰기: **UTF-8 BOM**
-   다른 에디터에서 저장 시 인코딩이 다르면 글자가 깨질 수 있으니 통일필요

### 권한/보안

-   EXE 첫 실행 시 SmartScreen 경고가 뜰 수 있다. 사내 배포 시 **코드 서명**을 고려.
-   관리자 권한이 필요하지 않지만, 회사 정책/보안 솔루션에 따라 폴더 접근/네트워크 호출이 제한될 수 있음.

#### 성능 팁

-   대용량 문서에서 자동 Live 갱신이 잦으면 부담. 툴스트립의 **Live 종료** 후 수동 **강제 새로고침**을 사용.
-   타이머 간격(`$timer.Interval`, `$postImeTimer.Interval`)은 입력/갱신 부하에 맞춰 조정 가능.

#### 커스텀 포인트
-------

-   기본 브라우저: `$script:Browser = "edge"` 를 `"chrome"`으로 변경 가능
-   테마 색상: 템플릿 CSS의 `:root` 변수(예: `--sand-bg`) 변경
-   에디터 폰트/크기: RTB 생성부에서 Font 수정
-   탐색 UX: 찾기 상자의 단축키/상태 메시지 문자열을 필요에 맞게 변경


## 6. 전체소스

```powershell
#requires -Version 5.1
Add-Type -AssemblyName System.Windows.Forms
Add-Type -AssemblyName System.Drawing
[System.Windows.Forms.Application]::EnableVisualStyles()

# ========================= IME 조합 감지 & RTB 최적화 네이티브 헬퍼 =========================
# (PS 5.1 / 7.x 겸용: Primitives 어셈블리까지 참조)
$refs = @()
$wfAsmPath = [System.Windows.Forms.Application].Assembly.Location
if ($wfAsmPath -and (Test-Path $wfAsmPath)) { $refs += $wfAsmPath }
$wfDir = [System.IO.Path]::GetDirectoryName($wfAsmPath)
$wfPrimPath = Join-Path $wfDir 'System.Windows.Forms.Primitives.dll'
if (Test-Path $wfPrimPath) { $refs += $wfPrimPath }
try {
  $drAsmPath = [System.Drawing.Color].Assembly.Location
  if ($drAsmPath -and (Test-Path $drAsmPath)) { $refs += $drAsmPath }
} catch {}

if (-not ('WinFormsIme.ImeCompositionWatcher' -as [type])) {
  Add-Type -TypeDefinition @"
using System;
using System.Windows.Forms;
using System.Runtime.InteropServices;

namespace WinFormsIme
{
    public class ImeCompositionWatcher : IMessageFilter
    {
        const int WM_IME_STARTCOMPOSITION = 0x010D;
        const int WM_IME_ENDCOMPOSITION   = 0x010E;
        const int WM_IME_COMPOSITION      = 0x010F;

        private IntPtr _target;
        public bool IsComposing { get; private set; }

        public ImeCompositionWatcher(IntPtr targetHandle) { _target = targetHandle; }

        public bool PreFilterMessage(ref System.Windows.Forms.Message m)
        {
            if (m.HWnd == _target)
            {
                if (m.Msg == WM_IME_STARTCOMPOSITION)      IsComposing = true;
                else if (m.Msg == WM_IME_ENDCOMPOSITION)   IsComposing = false;
                else if (m.Msg == WM_IME_COMPOSITION) { /* composing */ }
            }
            return false; // 메시지는 삼키지 않음
        }
    }

    public static class RtbNative
    {
        public const int WM_SETREDRAW = 0x000B;
        [DllImport("user32.dll")]
        public static extern IntPtr SendMessage(IntPtr hWnd, int msg, IntPtr wParam, IntPtr lParam);
    }
}
"@ -ReferencedAssemblies $refs
}

function Disable-Redraw([System.Windows.Forms.Control]$c){
    [WinFormsIme.RtbNative]::SendMessage($c.Handle, [WinFormsIme.RtbNative]::WM_SETREDRAW, [IntPtr]::Zero, [IntPtr]::Zero) | Out-Null
}
function Enable-Redraw([System.Windows.Forms.Control]$c){
    [WinFormsIme.RtbNative]::SendMessage($c.Handle, [WinFormsIme.RtbNative]::WM_SETREDRAW, [IntPtr]::new(1), [IntPtr]::Zero) | Out-Null
    $c.Invalidate(); $c.Update()
}

# ========= (가능성 대비) WebSockets 타입 로드 시도 =========
if (-not ("System.Net.WebSockets.ClientWebSocket" -as [type])) {
  foreach ($asm in @("System.Net.WebSockets","System.Net.WebSockets.Client","System")) {
    try { Add-Type -AssemblyName $asm -ErrorAction Stop; break } catch {}
  }
}

# ========================= 경로/파일 =========================
$PreviewDir      = Join-Path $env:TEMP "ps-md-preview"
$PreviewHtmlPath = Join-Path $PreviewDir "preview.html"
New-Item -ItemType Directory -Force -Path $PreviewDir | Out-Null

# ========================= HTML 템플릿 (Light 강제 + Monokai Sand + BaseHref 보정) =========================
$HtmlTemplate = @'
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta name="color-scheme" content="light">
<meta name="supported-color-schemes" content="light">
<meta name="theme-color" content="#ffffff">
<base href="{{BASE_HREF}}">
<title>Markdown Preview (Live - Monokai Sand Light)</title>

<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/github-markdown-css@5.5.1/github-markdown-light.min.css">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/styles/github.min.css">

<style>
  :root {
    color-scheme: light;
    --sand-bg:#f7f3e8; --sand-surface:#efe6d6; --sand-surface-2:#e9dfcc; --sand-border:#ddceb2;
    --text:#1f2328; --muted:#6f665b;
    --tok-keyword:#c72585; --tok-func:#3a8f2e; --tok-string:#a05a00; --tok-const:#2a8fbd; --tok-number:#7a5cff; --tok-comment:#8a826f;
    --link:#2a7ac5; --link-hover:#1f64a2;
  }
  html,body{background:var(--sand-bg)!important;color:var(--text)!important} body{margin:0}
  .markdown-body{box-sizing:border-box;min-width:200px;max-width:980px;margin:0 auto;padding:24px;background:var(--sand-bg)!important;color:var(--text)!important}
  .markdown-body a{color:var(--link)} .markdown-body a:hover{color:var(--link-hover)}
  .markdown-body hr,.markdown-body table,.markdown-body blockquote{border-color:var(--sand-border)!important}
  .markdown-body blockquote{background:var(--sand-surface-2);color:var(--muted);border-left:4px solid var(--sand-border)}
  .markdown-body table{border-collapse:collapse}
  .markdown-body th,.markdown-body td{border:1px solid var(--sand-border);padding:6px 10px}
  .markdown-body thead th{background:var(--sand-surface-2)}
  .markdown-body tbody tr:nth-child(odd){background:color-mix(in srgb, var(--sand-surface) 55%, var(--sand-bg))}
  code{background:var(--sand-surface)!important;border:1px solid var(--sand-border);border-radius:4px;padding:0 .25em}
  pre{background:var(--sand-surface)!important;border:1px solid var(--sand-border);border-radius:8px} pre code{background:transparent!important}
  .hljs{background:var(--sand-surface)!important;color:var(--text)!important}
  .hljs-comment,.hljs-quote{color:var(--tok-comment)!important;font-style:italic}
  .hljs-keyword,.hljs-selector-tag,.hljs-doctag{color:var(--tok-keyword)!important;font-weight:600}
  .hljs-title,.hljs-section{color:var(--tok-func)!important}
  .hljs-string,.hljs-bullet{color:var(--tok-string)!important}
  .hljs-number,.hljs-literal,.hljs-symbol,.hljs-type{color:var(--tok-number)!important}
  .hljs-attribute,.hljs-built_in,.hljs-builtin-name{color:var(--tok-const)!important}
  .markdown-body img{box-shadow:0 1px 2px rgba(0,0,0,.06);border-radius:6px}
  @media (prefers-color-scheme: dark){html,body,.markdown-body{background:var(--sand-bg)!important;color:var(--text)!important}.hljs{background:var(--sand-surface)!important;color:var(--text)!important}}
  .err{white-space:pre-wrap;color:#b00020;font-family:ui-monospace, SFMono-Regular, Menlo, Consolas, "Liberation Mono", monospace}
</style>
</head>
<body>
<main id="app" class="markdown-body">Rendering…</main>

<script>
window.onerror = function(msg, src, line, col, err){
  const el = document.getElementById('app');
  el.classList.add('err');
  el.textContent = "JS Error: " + msg + (err && err.stack ? "\n" + err.stack : "");
  return true;
};
</script>

<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js" crossorigin="anonymous"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/highlight.js/11.9.0/highlight.min.js" crossorigin="anonymous"></script>
<script>
(function(){
  const app = document.getElementById('app');
  if (typeof window.marked === 'undefined') {
    app.classList.add('err'); app.textContent = "marked.js가 로드되지 않았습니다. (네트워크/방화벽 확인)";
    return;
  }
  // 이미지/링크 토큰 경로 보정
  marked.use({ walkTokens(token) {
    if (!token || !(token.type === 'image' || token.type === 'link')) return;
    let href = token.href; if (!href) return;
    const hasScheme=/^[a-zA-Z][a-zA-Z0-9+.\-]*:/.test(href), isAbsUnix=href.startsWith('/'), isAnchor=href.startsWith('#'), isData=href.startsWith('data:');
    const isWinDrive=/^[A-Za-z]:[\\/]/.test(href), isUNC=/^\\\\[^\\]+\\[^\\]+/.test(href);
    if (isWinDrive){ let p=href.replace(/\\/g,'/'); p='file:///'+p; token.href=encodeURI(p); return; }
    if (isUNC){ let p=href.replace(/\\/g,'/').replace(/^\/\//,''); p='file://'+p; token.href=encodeURI(p); return; }
    if (!hasScheme && !isAbsUnix && !isAnchor && !isData){ token.href=href.replace(/\\/g,'/'); }
  }});
  marked.setOptions({
    gfm:true, breaks:true, headerIds:true, mangle:false,
    highlight:(code,lang)=>{ try{
      if (window.hljs && lang && hljs.getLanguage(lang)) return hljs.highlight(code,{language:lang}).value;
      if (window.hljs) return hljs.highlightAuto(code).value;
    }catch(e){} return code; }
  });
  try{
    const b64="{{BASE64_MD}}", bin=atob(b64), bytes=new Uint8Array(bin.length);
    for (let i=0;i<bin.length;i++) bytes[i]=bin.charCodeAt(i);
    const md=new TextDecoder('utf-8').decode(bytes);
    app.innerHTML=marked.parse(md);
    if (window.hljs) hljs.highlightAll();
  }catch(e){ app.classList.add('err'); app.textContent="렌더링 실패: "+(e&&e.message?e.message:e); }
})();
</script>
</body>
</html>
'@


# ========================= BaseHref/HTML 생성 =========================
function Get-BaseHref([string]$BasePathOverride) {
    $dir = if ($BasePathOverride) { $BasePathOverride }
           elseif ($script:currentFile) { Split-Path -Parent $script:currentFile }
           else { $PreviewDir }
    $full = [IO.Path]::GetFullPath($dir) -replace '\\','/'
    if (-not $full.EndsWith('/')) { $full += '/' }
    "file:///$full"
}
function Build-PreviewHtml([string]$markdown, [string]$BasePathOverride) {
    $b64  = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($markdown))
    $base = Get-BaseHref $BasePathOverride
    $HtmlTemplate.Replace('{{BASE64_MD}}',$b64).Replace('{{BASE_HREF}}',$base)
}
function Write-PreviewHtml([string]$markdown, [string]$BasePathOverride) {
    $html = Build-PreviewHtml -markdown $markdown -BasePathOverride $BasePathOverride
    [IO.File]::WriteAllText($PreviewHtmlPath, $html, [Text.UTF8Encoding]::new($true))
}

# ========================= 브라우저 유틸 =========================
$script:DevToolsPort = $null
$script:Browser      = "edge"   # UI로 변경
$script:BrowserProc  = $null

function Get-BrowserExe([string]$browser) {
    if ($browser -eq "chrome") {
        $candidates = @(
            "$env:ProgramFiles\Google\Chrome\Application\chrome.exe",
            "$env:ProgramFiles (x86)\Google\Chrome\Application\chrome.exe",
            "$env:LOCALAPPDATA\Google\Chrome\Application\chrome.exe",
            "$env:ProgramFiles\Google\Chrome Beta\Application\chrome.exe",
            "$env:ProgramFiles (x86)\Google\Chrome Beta\Application\chrome.exe",
            "$env:ProgramFiles\Google\Chrome Dev\Application\chrome.exe",
            "$env:ProgramFiles (x86)\Google\Chrome Dev\Application\chrome.exe",
            "$env:LOCALAPPDATA\Google\Chrome SxS\Application\chrome.exe"
        )
    } else {
        $candidates = @(
            "$env:ProgramFiles\Microsoft\Edge\Application\msedge.exe",
            "$env:ProgramFiles (x86)\Microsoft\Edge\Application\msedge.exe"
        )
    }
    foreach ($p in $candidates) { if (Test-Path $p) { return $p } }
    return $null
}
function Get-DefaultUserDataDir([string]$browser) {
    if ($browser -eq "chrome") { Join-Path $env:LOCALAPPDATA "Google\Chrome\User Data" }
    else { Join-Path $env:LOCALAPPDATA "Microsoft\Edge\User Data" }
}
function Get-PersistentAltProfileDir([string]$browser) {
    Join-Path $env:LOCALAPPDATA ("ps-md-" + $browser + "-profile")
}
function Test-BrowserRunning([string]$browser) {
    if ($browser -eq "chrome") { $name = "chrome" } else { $name = "msedge" }
    try { @(Get-Process $name -ErrorAction SilentlyContinue).Count -gt 0 } catch { $false }
}
function Get-FreeTcpPort {
    $l = New-Object System.Net.Sockets.TcpListener([System.Net.IPAddress]::Loopback,0)
    $l.Start(); $p = ([System.Net.IPEndPoint]$l.LocalEndpoint).Port; $l.Stop(); $p
}
function Get-DevToolsTargets([int]$port) {
    try { Invoke-RestMethod -Uri "http://127.0.0.1:$port/json/list" -TimeoutSec 2 } catch { @() }
}
function Get-PreviewTargetWsUrl([string]$filePath, [int]$port) {
    $uri = (New-Object System.Uri($filePath)).AbsoluteUri
    $targets = Get-DevToolsTargets $port
    if (-not $targets) { return $null }
    foreach ($t in $targets) {
        if ($t.type -eq 'page' -and $t.url -like "*preview.html*") {
            if ($t.url -eq $uri -or ($t.url -replace '%20',' ') -eq $uri) { return $t.webSocketDebuggerUrl }
        }
    }
    ($targets | Where-Object { $_.type -eq 'page' -and $_.url -like "*preview.html*" } | Select-Object -First 1).webSocketDebuggerUrl
}
function Wait-DevToolsTarget([string]$filePath, [int]$port, [int]$timeoutMs = 5000) {
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    while ($sw.ElapsedMilliseconds -lt $timeoutMs) {
        if (Get-PreviewTargetWsUrl -filePath $filePath -port $port) { return $true }
        Start-Sleep -Milliseconds 150
    }
    $false
}
function Start-BrowserLive([string]$filePath, [string]$browser) {
    if ($script:BrowserProc -and -not $script:BrowserProc.HasExited) { return }
    $script:DevToolsPort = Get-FreeTcpPort
    $exe  = Get-BrowserExe $browser
    if (-not $exe) { throw "브라우저 실행 파일을 찾을 수 없습니다. ($browser)" }
    $uri  = (New-Object System.Uri($filePath)).AbsoluteUri
    $args = @("--remote-debugging-port=$($script:DevToolsPort)", "--new-window")
    $isRunning = Test-BrowserRunning $browser
    if (-not $isRunning) {
        $args += "--user-data-dir=""$(Get-DefaultUserDataDir $browser)"""
        $args += "--profile-directory=""Default"""
    } else {
        $altUD = Get-PersistentAltProfileDir $browser
        New-Item -ItemType Directory -Force -Path $altUD | Out-Null
        $args += "--user-data-dir=""$altUD"""
        $args += "--profile-directory=""Default"""
    }
    $args += $uri
    $script:BrowserProc = Start-Process -FilePath $exe -ArgumentList ($args -join ' ') -PassThru
    if (-not (Wait-DevToolsTarget -filePath $filePath -port $script:DevToolsPort -timeoutMs 6000)) {
        if ($isRunning) { throw "DevTools 탭을 찾지 못했습니다. (기존 브라우저와 격리 프로필 사용 중) — 브라우저 창을 모두 닫고 재시도하세요." }
        else { throw "DevTools 탭을 찾지 못했습니다. (port $($script:DevToolsPort))" }
    }
}
function Reload-BrowserPreview([string]$filePath, [int]$port) {
    $wsUrl = Get-PreviewTargetWsUrl -filePath $filePath -port $port
    if (-not $wsUrl) {
        if (-not (Wait-DevToolsTarget -filePath $filePath -port $port -timeoutMs 1500)) { return $false }
        $wsUrl = Get-PreviewTargetWsUrl -filePath $filePath -port $port
        if (-not $wsUrl) { return $false }
    }
    $ws = New-Object System.Net.WebSockets.ClientWebSocket
    $ct = [System.Threading.CancellationToken]::None
    try {
        $ws.ConnectAsync([Uri]$wsUrl, $ct).Wait()
        $msg = '{"id":1,"method":"Page.reload","params":{"ignoreCache":true}}'
        $bytes = [Text.Encoding]::UTF8.GetBytes($msg)
        $seg = New-Object System.ArraySegment[byte] -ArgumentList (,$bytes)
        $ws.SendAsync($seg,[System.Net.WebSockets.WebSocketMessageType]::Text,$true,$ct).Wait()
        $ws.CloseAsync([System.Net.WebSockets.WebSocketCloseStatus]::NormalClosure,"done",$ct).Wait()
        $true
    } catch { $false } finally { $ws.Dispose() }
}
function Is-BrowserRunning { $script:BrowserProc -and -not $script:BrowserProc.HasExited }

# ========================= UI =========================
$form               = New-Object System.Windows.Forms.Form
$form.Text          = "Markdown Editor — Live Preview (IME-safe, Light)"
$form.StartPosition = "CenterScreen"
$form.Size          = New-Object System.Drawing.Size(1080,840)
$form.KeyPreview    = $true

$tool      = New-Object System.Windows.Forms.ToolStrip
# ===== 파일/Live 드롭다운 메뉴 추가 =====
$ddFile    = New-Object System.Windows.Forms.ToolStripDropDownButton("파일")
$miNew     = New-Object System.Windows.Forms.ToolStripMenuItem("새로")
$miOpen    = New-Object System.Windows.Forms.ToolStripMenuItem("열기")
$miSave    = New-Object System.Windows.Forms.ToolStripMenuItem("저장")
$miExport  = New-Object System.Windows.Forms.ToolStripMenuItem("HTML 내보내기")
$ddFile.DropDownItems.AddRange(@($miNew,$miOpen,$miSave,$miExport))

$ddLive    = New-Object System.Windows.Forms.ToolStripDropDownButton("Live")
$miBrowsers= New-Object System.Windows.Forms.ToolStripMenuItem("브라우저 선택")
$miEdge    = New-Object System.Windows.Forms.ToolStripMenuItem("Edge");   $miEdge.CheckOnClick=$true
$miChrome  = New-Object System.Windows.Forms.ToolStripMenuItem("Chrome"); $miChrome.CheckOnClick=$true
$miBrowsers.DropDownItems.AddRange(@($miEdge,$miChrome))

$miLiveOn  = New-Object System.Windows.Forms.ToolStripMenuItem("Live 시작")
$miLiveOff = New-Object System.Windows.Forms.ToolStripMenuItem("Live 종료")
$miLiveRef = New-Object System.Windows.Forms.ToolStripMenuItem("강제 새로고침")
$ddLive.DropDownItems.AddRange(@($miBrowsers,$miLiveOn,$miLiveOff,$miLiveRef))

$cbBrowser = New-Object System.Windows.Forms.ToolStripComboBox; $cbBrowser.DropDownStyle = 'DropDownList'
[void]$cbBrowser.Items.AddRange(@("Edge","Chrome")); $cbBrowser.SelectedIndex = 0

$btnLiveOn = New-Object System.Windows.Forms.ToolStripButton("Live 시작")
$btnLiveOff= New-Object System.Windows.Forms.ToolStripButton("Live 종료")
$btnLiveRef= New-Object System.Windows.Forms.ToolStripButton("강제 새로고침")

$sep3      = New-Object System.Windows.Forms.ToolStripSeparator
$btnUndo   = New-Object System.Windows.Forms.ToolStripButton("되돌리기"); $btnUndo.ToolTipText="Ctrl+Z"
$btnRedo   = New-Object System.Windows.Forms.ToolStripButton("다시하기"); $btnRedo.ToolTipText="Ctrl+Y"

$sep4      = New-Object System.Windows.Forms.ToolStripSeparator
$lblFind   = New-Object System.Windows.Forms.ToolStripLabel("찾기:")
$tbFind    = New-Object System.Windows.Forms.ToolStripTextBox; $tbFind.AutoSize = $false; $tbFind.Width = 220
$btnFindPrev = New-Object System.Windows.Forms.ToolStripButton("이전"); $btnFindPrev.ToolTipText="Shift+F3"
$btnFindNext = New-Object System.Windows.Forms.ToolStripButton("다음"); $btnFindNext.ToolTipText="F3"
$btnMatchCase= New-Object System.Windows.Forms.ToolStripButton("Aa"); $btnMatchCase.CheckOnClick=$true; $btnMatchCase.ToolTipText="대/소문자 구분"
$btnWhole    = New-Object System.Windows.Forms.ToolStripButton("단어"); $btnWhole.CheckOnClick=$true; $btnWhole.ToolTipText="단어 단위"

$tool.Items.AddRange(@($ddFile,$ddLive
  $sep3,$btnUndo,$btnRedo,
  $sep4,$lblFind,$tbFind,$btnFindPrev,$btnFindNext,$btnMatchCase,$btnWhole))
# 기본 브라우저 상태를 메뉴 체크로 반영
if ($script:Browser -eq "edge") { $miEdge.Checked = $true; $miChrome.Checked = $false } else { $miEdge.Checked = $false; $miChrome.Checked = $true }
$miEdge.Add_Click({
    $miEdge.Checked = $true; $miChrome.Checked = $false
    $script:Browser = "edge"
    if (Is-BrowserRunning) { $lbl.Text = "브라우저 선택: Edge (Live 재시작 필요)" } else { $lbl.Text = "브라우저 선택: Edge" }
})
$miChrome.Add_Click({
    $miEdge.Checked = $false; $miChrome.Checked = $true
    $script:Browser = "chrome"
    if (Is-BrowserRunning) { $lbl.Text = "브라우저 선택: Chrome (Live 재시작 필요)" } else { $lbl.Text = "브라우저 선택: Chrome" }
})

$miLiveOn.Add_Click({

  try {
    $baseOverride = if ($script:currentFile) { Split-Path -Parent $script:currentFile } else { $null }
    Write-PreviewHtml -markdown $tb.Text -BasePathOverride $baseOverride
    Start-BrowserLive -filePath $PreviewHtmlPath -browser $script:Browser
    if (Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort) {
        $lbl.Text = "Live 시작됨: $($script:Browser) (port $($script:DevToolsPort))"
    } else { $lbl.Text = "Live 시작 — 탭 찾기 실패 (브라우저 모두 닫고 재시도)" }
  } catch { $lbl.Text = "시작 실패: $($_.Exception.Message)" }

})

$miLiveOff.Add_Click({

  try { if (Is-BrowserRunning) { $script:BrowserProc.Kill() | Out-Null }; $script:BrowserProc=$null; $lbl.Text="Live 종료됨" }
  catch { $lbl.Text = "종료 오류: $($_.Exception.Message)" }

})

$miLiveRef.Add_Click({

  if (Is-BrowserRunning) {
    if (Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort) { $lbl.Text = "강제 새로고침 완료" }
    else { $lbl.Text = "새로고침 실패 (연결 확인)" }
  } else { $lbl.Text = "Live가 꺼져 있습니다." }

})

$tool.GripStyle = 'Hidden'; $tool.Dock = 'Top'

$tb = New-Object System.Windows.Forms.RichTextBox
$tb.Dock = 'Fill'; $tb.Font = New-Object System.Drawing.Font("Consolas",12)
$tb.AcceptsTab = $true; $tb.WordWrap = $true; $tb.HideSelection = $false
$tb.BackColor = [System.Drawing.ColorTranslator]::FromHtml("#f7f3e8")  # --sand-bg
$tb.ForeColor = [System.Drawing.ColorTranslator]::FromHtml("#1f2328")  # --text

$form.Controls.Add($tb); $form.Controls.Add($tool)

$status = New-Object System.Windows.Forms.StatusStrip
$lbl = New-Object System.Windows.Forms.ToolStripStatusLabel; $lbl.Spring = $true
$status.Items.Add($lbl) | Out-Null
$form.Controls.Add($status)

# ========================= 상태 =========================
$script:currentFile      = $null
$script:lastHash         = ""
$script:isHighlighting   = $false
$script:ImeWatcher       = $null
$script:PendingHighlight = $false

function Compute-Hash([string]$s) {
    $sha = [System.Security.Cryptography.SHA256]::Create()
    ($sha.ComputeHash([Text.Encoding]::UTF8.GetBytes($s)) | ForEach-Object { $_.ToString("x2") }) -join ''
}

# ========================= 검색 =========================
function Get-RegexForFind() {
    $pattern = [Text.RegularExpressions.Regex]::Escape($tbFind.Text)
    if ([string]::IsNullOrEmpty($pattern)) { return $null }
    if ($btnWhole.Checked) { $pattern = "(?<!\w)" + $pattern + "(?!\w)" }
    $opt = [Text.RegularExpressions.RegexOptions]::Multiline
    if (-not $btnMatchCase.Checked) { $opt = $opt -bor [Text.RegularExpressions.RegexOptions]::IgnoreCase }
    New-Object Text.RegularExpressions.Regex($pattern, $opt)
}
function Do-FindNext {
    $rx = Get-RegexForFind; if ($null -eq $rx) { return }
    $start = $tb.SelectionStart + $tb.SelectionLength
    $m = $rx.Match($tb.Text, [Math]::Min($start, [Math]::Max(0,$tb.TextLength-1)))
    if (-not $m.Success) { $m = $rx.Match($tb.Text, 0) }
    if ($m.Success) { $tb.Select($m.Index,$m.Length); $tb.ScrollToCaret(); $tb.Focus(); $lbl.Text = "다음 찾기: 위치 $($m.Index)" } else { $lbl.Text = "찾을 수 없음" }
}
function Do-FindPrev {
    $rx = Get-RegexForFind; if ($null -eq $rx) { return }
    $limit = [Math]::Max(0, $tb.SelectionStart - 1)
    $text  = if ($limit -gt 0) { $tb.Text.Substring(0,$limit) } else { "" }
    $ms = $rx.Matches($text); if ($ms.Count -eq 0) { $ms = $rx.Matches($tb.Text) }
    if ($ms.Count -gt 0) { $m = $ms[$ms.Count-1]; $tb.Select($m.Index,$m.Length); $tb.ScrollToCaret(); $tb.Focus(); $lbl.Text = "이전 찾기: 위치 $($m.Index)" }
    else { $lbl.Text = "찾을 수 없음" }
}

# ========================= 하이라이팅 (IME 안전) =========================
function Apply-SyntaxHighlight {
    param([System.Windows.Forms.RichTextBox]$rtb)
    return
}


# ========================= 파일 IO =========================
function Do-New { $tb.Clear(); $script:currentFile = $null }
function Do-Open {
    $dlg = New-Object System.Windows.Forms.OpenFileDialog
    $dlg.Filter = "Markdown (*.md;*.markdown)|*.md;*.markdown|All files (*.*)|*.*"
    if ($dlg.ShowDialog() -eq 'OK') {
        $tb.Text = [IO.File]::ReadAllText($dlg.FileName)
        $script:currentFile = $dlg.FileName
        Write-PreviewHtml -markdown $tb.Text -BasePathOverride (Split-Path -Parent $script:currentFile)
        if (Is-BrowserRunning) { Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort | Out-Null }
        if ($btnSyntax.Checked) { Apply-SyntaxHighlight $tb }
    }
}
function Do-Save {
    if (-not $script:currentFile) {
        $dlg = New-Object System.Windows.Forms.SaveFileDialog
        $dlg.Filter = "Markdown (*.md)|*.md|All files (*.*)|*.*"; $dlg.FileName = "note.md"
        if ($dlg.ShowDialog() -ne 'OK') { return }
        $script:currentFile = $dlg.FileName
    }
    [IO.File]::WriteAllText($script:currentFile, $tb.Text, [Text.UTF8Encoding]::new($true))
    Write-PreviewHtml -markdown $tb.Text -BasePathOverride (Split-Path -Parent $script:currentFile)
    if (Is-BrowserRunning) { Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort | Out-Null }
}
function Inline-LocalImagesInMarkdown {
    param(
        [string]$markdown,
        [string]$baseDir = $null
    )
    if ([string]::IsNullOrEmpty($markdown)) { return $markdown }
    if (-not $baseDir -and $script:currentFile) { $baseDir = Split-Path -Parent $script:currentFile }

    $pattern = '!\[([^\]]*)\]\(([^)]+)\)'
    return [regex]::Replace($markdown, $pattern, {
        param($m)
        $alt = $m.Groups[1].Value
        $path = $m.Groups[2].Value.Trim()

        if ($path -match '^(?i)(data:|https?://)') { return $m.Value }

        # Remove optional title e.g. ("...")
        $path_only = $path
        $q = $path.IndexOf(' "')
        if ($q -gt 0) { $path_only = $path.Substring(0, $q) }

        if ($baseDir -and -not ([IO.Path]::IsPathRooted($path_only))) {
            $path_resolved = Join-Path $baseDir $path_only
        } else {
            $path_resolved = $path_only
        }

        if (-not (Test-Path -LiteralPath $path_resolved)) { return $m.Value }

        try {
            $bytes = [IO.File]::ReadAllBytes($path_resolved)
            $ext = [IO.Path]::GetExtension($path_resolved)
            if ($null -eq $ext) { $ext = "" }
            $ext = $ext.ToLower()
            $mime = switch ($ext) {
                ".png"  { "image/png" }
                ".jpg"  { "image/jpeg" }
                ".jpeg" { "image/jpeg" }
                ".gif"  { "image/gif" }
                ".webp" { "image/webp" }
                ".svg"  { "image/svg+xml" }
                default { "application/octet-stream" }
            }
            $b64 = [Convert]::ToBase64String($bytes)
            return "![${alt}](data:${mime};base64,${b64})"
        } catch {
            return $m.Value
        }
    })
}

# ...existing code...
function Do-ExportHtml {
    $baseForExport = if ($script:currentFile) { Split-Path -Parent $script:currentFile } else { $null }
    $md = $tb.Text
    $md = Inline-LocalImagesInMarkdown -markdown $md -baseDir $baseForExport

    $dlg = New-Object System.Windows.Forms.SaveFileDialog
    $dlg.Filter = "HTML (*.html)|*.html|All files (*.*)|*.*"
    $dlg.FileName = "preview.html"
    if ($dlg.ShowDialog() -ne 'OK') { return }
    $baseForExport = if ($script:currentFile) { Split-Path -Parent $script:currentFile } else { Split-Path -Parent $dlg.FileName }
    $html = Build-PreviewHtml -markdown $md -BasePathOverride $baseForExport
    [IO.File]::WriteAllText($dlg.FileName, $html, [Text.UTF8Encoding]::new($true))
}
# ...existing code...

# ========================= Live + IME 안전 반영 =========================
function Update-LiveIfChanged {
    param([switch]$AfterIme)
    if ($script:isHighlighting) { return }
    if (-not $AfterIme) {
        if ($script:ImeWatcher -and $script:ImeWatcher.IsComposing) {
            $script:PendingHighlight = $true
            $lbl.Text = "한글 입력 중… 하이라이트/미리보기 보류"
            return
        }
    }
    $md = $tb.Text; $hash = Compute-Hash $md
    if ($hash -ne $script:lastHash -or $AfterIme) {
        $script:lastHash = $hash
        $baseOverride = if ($script:currentFile) { Split-Path -Parent $script:currentFile } else { $null }
        Write-PreviewHtml -markdown $md -BasePathOverride $baseOverride
        if (Is-BrowserRunning) {
            if (Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort) { $lbl.Text = "Live reloaded: $(Get-Date -Format 'HH:mm:ss')" }
            else { $lbl.Text = "DevTools 연결 대기…" }
        } else { $lbl.Text = "변경됨 (Live 꺼짐)" }
        if ($btnSyntax.Checked) { Apply-SyntaxHighlight $tb }
    }
}

$timer = New-Object System.Windows.Forms.Timer
$timer.Interval = 450   # IME와 충돌 줄이기 위해 살짝 여유
$timer.Add_Tick({ $timer.Stop(); Update-LiveIfChanged })

$postImeTimer = New-Object System.Windows.Forms.Timer
$postImeTimer.Interval = 120
$postImeTimer.Add_Tick({
    if ($script:ImeWatcher -and -not $script:ImeWatcher.IsComposing) {
        if ($script:PendingHighlight) { $script:PendingHighlight = $false; Update-LiveIfChanged -AfterIme }
        $postImeTimer.Stop()
    }
})

# ========================= 이벤트 =========================
$tb.Add_TextChanged({
    $timer.Stop(); $timer.Start()
    if ($script:ImeWatcher -and $script:ImeWatcher.IsComposing) { $postImeTimer.Start() }
})

$miNew.Add_Click({ Do-New })
$miOpen.Add_Click({ Do-Open })
$miSave.Add_Click({ Do-Save })
$miExport.Add_Click({ Do-ExportHtml })

$btnLiveOn.Add_Click({
  try {
    $baseOverride = if ($script:currentFile) { Split-Path -Parent $script:currentFile } else { $null }
    Write-PreviewHtml -markdown $tb.Text -BasePathOverride $baseOverride
    Start-BrowserLive -filePath $PreviewHtmlPath -browser $script:Browser
    if (Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort) {
        $lbl.Text = "Live 시작됨: $($cbBrowser.SelectedItem) (port $($script:DevToolsPort))"
    } else { $lbl.Text = "Live 시작 — 탭 찾기 실패 (브라우저 모두 닫고 재시도)" }
  } catch { $lbl.Text = "시작 실패: $($_.Exception.Message)" }
})
$btnLiveOff.Add_Click({
  try { if (Is-BrowserRunning) { $script:BrowserProc.Kill() | Out-Null }; $script:BrowserProc=$null; $lbl.Text="Live 종료됨" }
  catch { $lbl.Text = "종료 오류: $($_.Exception.Message)" }
})
$btnLiveRef.Add_Click({
  if (Is-BrowserRunning) {
    if (Reload-BrowserPreview -filePath $PreviewHtmlPath -port $script:DevToolsPort) { $lbl.Text = "강제 새로고침 완료" }
    else { $lbl.Text = "새로고침 실패 (연결 확인)" }
  } else { $lbl.Text = "Live가 꺼져 있습니다." }
})

$btnFindNext.Add_Click({ Do-FindNext })
$btnFindPrev.Add_Click({ Do-FindPrev })
$tbFind.Add_KeyDown({ param($s,$e) if ($e.KeyCode -eq [System.Windows.Forms.Keys]::Enter) { Do-FindNext; $e.Handled=$true } })
$btnUndo.Add_Click({ if ($tb.CanUndo) { $tb.Undo() } })
$btnRedo.Add_Click({ if ($tb.CanRedo) { $tb.Redo() } })
$form.Add_KeyDown({
  param($s,$e)
  if     ($e.Control -and $e.KeyCode -eq [System.Windows.Forms.Keys]::F) { $tbFind.Focus(); $tbFind.SelectAll(); $e.Handled=$true }
  elseif ($e.KeyCode -eq [System.Windows.Forms.Keys]::F3 -and $e.Shift) { Do-FindPrev; $e.Handled=$true }
  elseif ($e.KeyCode -eq [System.Windows.Forms.Keys]::F3)               { Do-FindNext; $e.Handled=$true }
  elseif ($e.Control -and $e.KeyCode -eq [System.Windows.Forms.Keys]::Z) { if ($tb.CanUndo) { $tb.Undo(); $e.Handled=$true } }
  elseif ($e.Control -and $e.KeyCode -eq [System.Windows.Forms.Keys]::Y) { if ($tb.CanRedo) { $tb.Redo(); $e.Handled=$true } }
})

# ========================= 초기화 =========================
$form.Add_Shown({
    $script:ImeWatcher = New-Object WinFormsIme.ImeCompositionWatcher($tb.Handle)
    [System.Windows.Forms.Application]::AddMessageFilter($script:ImeWatcher)

    # Undo 스택 초기화 및 현재 상태 저장
    $script:UndoStack = @()
    $script:RedoStack = @()
    $script:UndoStack += $tb.Text

    Write-PreviewHtml -markdown $tb.Text -BasePathOverride $null

    # 텍스트 변경 시 Undo 스택에 저장
    $tb.Add_TextChanged({
        if ($script:isHighlighting) { return }
        if ($script:UndoStack.Count -eq 0 -or $tb.Text -ne $script:UndoStack[-1]) {
            $script:UndoStack += $tb.Text
            $script:RedoStack = @()
        }
    })

    # Ctrl+Z: Undo
    $form.Add_KeyDown({
        param($s,$e)
        if ($e.Control -and $e.KeyCode -eq [System.Windows.Forms.Keys]::Z) {
            if ($script:UndoStack.Count -gt 1) {
                $script:RedoStack += $script:UndoStack[-1]
                $script:UndoStack = $script:UndoStack[0..($script:UndoStack.Count-2)]
                $tb.Text = $script:UndoStack[-1]
                $tb.SelectionStart = $tb.TextLength
                $lbl.Text = "되돌리기 완료"
                $e.Handled = $true
            }
        }
        elseif ($e.Control -and $e.KeyCode -eq [System.Windows.Forms.Keys]::Y) {
            if ($script:RedoStack.Count -gt 0) {
                $tb.Text = $script:RedoStack[-1]
                $script:UndoStack += $script:RedoStack[-1]
                $script:RedoStack = $script:RedoStack[0..($script:RedoStack.Count-2)]
                $tb.SelectionStart = $tb.TextLength
                $lbl.Text = "다시하기 완료"
                $e.Handled = $true
            }
        }
    })
    if ($btnSyntax.Checked) { Apply-SyntaxHighlight $tb }
})

# ========================= 종료 정리 =========================
$form.Add_FormClosed({
  try { if (Is-BrowserRunning) { $script:BrowserProc.Kill() | Out-Null } } catch {}
  $timer.Dispose(); $postImeTimer.Dispose(); $tb.Dispose(); $tool.Dispose(); $status.Dispose(); $form.Dispose()
})

[void]$form.ShowDialog()
```


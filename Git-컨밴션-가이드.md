<h2>Git moji</h2>
<pre><code class="language-markdown">
🎉 init: 초기 설정
 
✨ feat: 새로운 기능 추가 

🚧 cont : 진행중인 작업

♻️ refactor : 코드 리펙토링

🔥 remove : 파일이나 코드 삭제

🚚 rename: 파일명 수정/이동

⚰️ cleanup : 코드 정리

🎨 style: UI/Style/Img 추가/수정

🐞 fix: 버그 수정

📝 docs: 문서 추가/수정

🔧 conf: 설정파일 추가/수정

🧪 test: 테스트

✅ merge : 커밋내용 #이슈번호 
</code></pre>
<h2>Git commit message 규칙</h2>
<ul>
<li>제목 상세 내용은 한글로 적어주세요</li>
</ul>
<p>→  예시 :  <code>🎉 init: 초기 설정</code></p>
<ul>
<li>제목과 본문을 한 줄 띄어 구분</li>
<li>제목은 50자 이내</li>
<li>제목 첫 글자는 대문자</li>
<li>제목 끝에 마침표 X</li>
<li>제목은 명령문으로, 과거형 X</li>
<li>본문의 각 행은 72자 이내 (줄바꿈 사용)</li>
<li>본문은 어떻게 보다 무엇을, 왜에 대하여 설명</li>
</ul>
<h2>git commit message 구조</h2>
<pre><code>&lt;type&gt;: &lt;subject&gt;

&lt;body&gt;

&lt;footer&gt;
</code></pre>
<ul>
<li>gitmoj + type : 상세 내용은 한글로 적어주세요</li>
</ul>
<p>→  예시 :  <code>🎉 init: 초기 설정</code>   ,  <code>♻️ refactor : 밥 먹기 기능 리펙토링</code></p>
<ul>
<li>기본적으로 commit message 는 제목 - 본문 - 꼬리말로 구성합니다.</li>
<li>제목은 필수사항이며 본문과 꼬리말은 선택사항입니다.</li>
</ul>
<h2>1.2 Git Branch</h2>
<hr>
<h3>💡 브랜치 전략 : Git flow</h3>

브랜치 이름 | 설명
-- | --
main | 실제 서비스에 배포되는 브랜치
develop | 다음 배포를 위한 통합 브랜치 (여러 기능 브랜치를 병합)
이슈번호-작업내용-이니셜 | 기능별로 분리된 작업용 브랜치 - 브랜치명 영어로 작성


<h3>작업흐름</h3>
<ol>
<li>main →  Develop 브랜치 생성</li>
<li>Develop → 이슈마다 새로운 브랜치 생성</li>
<li>각자 브랜치에서 기능 개발 후 Develop에 PR</li>
<li>완료된 브랜치 삭제</li>
</ol>
<p>최종. QA/테스트 후 <code>develop</code> → <code>main</code> 병합 (배포)</p>
<!-- notionvc: aa68cd92-9b73-4a1f-bf8e-a559ee9a1962 -->
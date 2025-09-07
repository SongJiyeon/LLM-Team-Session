---
marp: true
theme: default
paginate: true
backgroundColor: #fff
style: |
  section {
    font-size: 24px;
    padding: 40px;
    line-height: 1.4;
  }
  h1 {
    color: #2E86AB;
    font-size: 2.2em;
    border-bottom: 3px solid #2E86AB;
    padding-bottom: 10px;
    margin-bottom: 20px;
  }
  h2 {
    color: #A23B72;
    font-size: 1.8em;
    border-bottom: 2px solid #A23B72;
    margin-bottom: 15px;
    margin-top: 20px;
  }
  h3 {
    color: #2E86AB;
    font-size: 1.4em;
    margin-bottom: 10px;
  }
  .columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin: 15px 0;
  }
  .highlight {
    background: linear-gradient(45deg, #F18F01, #C73E1D);
    color: white;
    padding: 15px;
    border-radius: 8px;
    margin: 10px 0;
    font-size: 1.1em;
  }
  .value-box {
    background: #E8F4F8;
    padding: 12px;
    border-left: 5px solid #2E86AB;
    margin: 8px 0;
  }
  ul, ol {
    margin: 10px 0;
  }
  li {
    margin: 5px 0;
  }
---

# 🤖 LLM 입문: AI의 현재와 미래

## 누구나 쉽게 배우는 LLM 가이드

**발표자:** 송지연  
**일시:** 2025년 9월 7일  
**대상:** 모든 팀원

---

# 📋 오늘의 아젠더

1. **LLM 기초 이해** (3분)
   - LLM이 무엇이고 왜 중요한지

2. **MCP 프로토콜 심화** (8분)  
   - MCP 작동 원리와 실제 구현 방법

3. **오픈 LLM 활용법** (7분)
   - 로컬 LLM 설치, 실행, 커스터마이징

4. **실습과 구현 방향** (2분)
   - 바로 시작할 수 있는 기술적 접근법

---

# 🧠 LLM이란 무엇인가?

<div class="highlight">
LLM = 인간처럼 이해하고 추론하는 AI (ChatGPT, Claude, Gemini)
</div>

### 🏆 놀라운 성과들
- 구글 AI: **수학 올림피아드 금메달**
- Claude: **과학 논문 작성**  
- **코딩 + 실험 + 분석**까지 자동화

### 📈 핵심 변화
작년 1등 → 지금 10위권 (급속한 발전!)

---

# 🤔 LLM이 똑똑해진 비밀

<div class="highlight">
핵심: "생각하는 시간"을 갖게 됨!
</div>

### 변화 비교
- **옛날**: 질문 → 바로 답변 (반사적)
- **지금**: 질문 → **67초 생각** → 답변

### 생각 과정
- 큰 문제 → 작은 문제로 분할
- 답변 → 스스로 검토 및 수정

---

# 🔗 MCP 프로토콜 완전 분석

<div class="highlight">
MCP = LLM이 외부 도구를 조작하는 표준 프로토콜
</div>

### 아키텍처
```
LLM ←→ MCP Server ←→ External Tools
```

### 구성 요소
- **Resources**: 파일, DB, API 접근
- **Tools**: 함수 호출
- **Prompts**: 템플릿

---

# 🛠️ MCP 실제 구현하기

### Python MCP Server
```python
from mcp import Server
app = Server("git-mcp")

@app.tool("git_status")  
def git_status():
    return subprocess.run(['git', 'status']).stdout
```

### 클라이언트 연결
```json
{"mcpServers": {"git": {"command": "python", "args": ["git-mcp-server.py"]}}}
```

---

# 🌟 멀티모달: LLM이 눈과 귀를 얻다

<div class="highlight">
텍스트 + 이미지 + 음성 + 동영상 모두 이해 가능!
</div>

### 가능한 작업들
- 사진 → 레시피 추천
- 수학 문제 사진 → 풀이 과정
- 음성 → 실시간 대화  
- 동영상 → 요약 분석

### 구조
```
이미지/음성/동영상 → 인코더 → LLM → 텍스트 답변
```

---

# 🏗️ RAG: LLM이 최신 정보를 찾는 방법

<div class="highlight">
RAG = 실시간 검색 + LLM 답변 조합 기술
</div>

### 필요한 이유
LLM은 훈련 시점 데이터만 알고 있음 → 최신 정보 부족

### 작동 과정
```
질문 → DB 검색 → 관련 자료 → LLM → 답변
```

### 결과
실시간 정보 + 우리 데이터 활용한 정확한 답변

---

# 🤖 AI Agent: 혼자 일하는 AI 직원

<div class="highlight">
Agent = 목표만 주면 스스로 계획하고 도구 사용해 작업 완성
</div>

### 비교
- **일반 LLM**: 질문→답변 (상담원)
- **AI Agent**: 목표→자동실행 (직원)

### 가능한 일
- 데이터 분석 → 보고서 → 이메일 발송  
- 코드 작성 → 테스트 → 배포
- 문서 읽기 → 요약 → PPT 제작

---

# 🔓 오픈 LLM 로컬 실행 가이드

<div class="highlight">
내 컴퓨터에서 LLM 직접 실행하고 커스터마이징
</div>

### Ollama (쉬운 설치)
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5:7b
ollama run qwen2.5:7b
```

### 메모리 절약 (양자화)
```bash
ollama pull qwen2.5:7b-q4_K_M  # 14GB→4.4GB
```

---

# 🔧 MCP + 오픈 LLM 통합 구현

<div class="highlight">
Ollama + MCP로 자동화 시스템 구축
</div>

### 구성도
```
Ollama ←→ MCP Server ←→ Custom Tools
```

### Python 연결 코드
```python
import ollama
client = ollama.Client()

def create_file(filename, content):
    with open(filename, 'w') as f: f.write(content)
    return f"Created {filename}"

tools = {"create_file": create_file}
```

---

# 🚀 기술적 구현 로드맵

<div class="highlight">
MCP + 오픈 LLM 마스터 가이드
</div>

### 1주차: 환경 구축  
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5:7b
```

### 2-4주차: MCP 개발
```python  
@app.tool("query_db")
def query_db(sql): return execute_query(sql)
```

### 1-2개월: 프로덕션
Docker + API Gateway + 모니터링

---

# 📊 궁금한 점들: 비용과 보안

### 💰 비용
- **유료 API**: ChatGPT/Claude Pro 월 $20
- **오픈 모델**: 무료 (GPU 필요)
- **자체 서버**: 초기 투자 후 고정비

### 🔒 보안
- **민감 정보**: 입력 금지
- **회사 데이터**: 온프레미스/프라이빗 클라우드
- **금융권**: 주로 자체 서버 구축

---

# 📈 기대 효과

<div class="highlight">
MCP + 오픈 LLM 활용 시 예상 효과
</div>

### 개발 생산성
- **자동화**: 반복 작업 80% 감소
- **코드 품질**: 버그 발견률 40% 향상
- **배포 속도**: CI/CD 파이프라인 자동화

### 비즈니스 가치
- **비용 절감**: API 의존도 감소
- **보안 강화**: 내부 데이터 통제
- **커스터마이징**: 업무 특화 모델

---

# ✨ 바로 시작할 수 있는 실습

<div class="highlight">
MCP + 오픈 LLM 첫 번째 프로젝트 만들기
</div>

### Ollama 설정 (5분)
```bash
curl -fsSL https://ollama.com/install.sh | sh
ollama run qwen2.5:7b-instruct
```

### MCP 도구 만들기
```python
from mcp import Server
app = Server("file-manager")

@app.tool("list_files")
def list_files(directory: str = "."):
    return os.listdir(directory)
```

---

# 🙋‍♀️ 질문과 토론

### 💬 자주 나오는 질문들
- "정말 내 업무에도 도움이 될까요?"
- "어떤 것부터 시작하면 좋을까요?"
- "실수하거나 잘못 쓸까봐 걱정돼요"

### 🗣️ 여러분의 생각
- 가장 흥미로웠던 부분은?
- 당장 적용해보고 싶은 것은?
- 걱정되거나 우려되는 점은?

---

# 🎯 감사합니다!

<div class="highlight">
LLM 입문자를 위한 여정이 여기서 시작됩니다!
</div>

### 📱 연락처
- **이메일:** songjiyeon@company.com
- **발표 자료:** 팀 공유 폴더에 업로드 예정

### 🌟 마지막 한 마디
**"어려워 보이지만 시작해보면 생각보다 쉬워요.  
오늘이 여러분의 AI 활용 첫걸음이 되길 바랍니다!"** ✨

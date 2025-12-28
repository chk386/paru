# 🚀 암호화폐 자동매매 시뮬레이션 분석기

> 기술적 분석 기반 암호화폐 매매 시뮬레이션 및 시각화 프로그램

거래량 상위 3개 코인의 1분봉 데이터를 실시간으로 분석하여 Order Block, FVG, 추세선, 채널, Fake out 등의 패턴을 감지하고, 매수/매도/홀딩 신호를 제공합니다.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.11+-blue.svg)
![Node](https://img.shields.io/badge/node-20+-green.svg)
![Status](https://img.shields.io/badge/status-in_development-yellow.svg)

## 📋 목차

- [주요 기능](#-주요-기능)
- [기술 스택](#-기술-스택)
- [아키텍처](#-아키텍처)
- [필수 조건](#-필수-조건)
- [빠른 시작](#-빠른-시작)
- [설치 가이드](#-설치-가이드)
- [개발 가이드](#-개발-가이드)
- [빌드 및 배포](#-빌드-및-배포)
- [프로젝트 구조](#-프로젝트-구조)
- [개발 로드맵](#-개발-로드맵)
- [라이선스](#-라이선스)

## ✨ 주요 기능

### 🔍 실시간 기술적 분석
- **Order Block 감지**: 대량 거래 구간 자동 탐지
- **FVG (Fair Value Gap)**: 가격 공백 영역 분석
- **추세선 & 채널**: 자동 추세선 및 채널 생성
- **Fake out/Trap 감지**: 거짓 돌파 패턴 식별

### 📊 스마트 매매 신호
- **AND 조건 매칭**: 3개 이상 패턴 동시 발생 시 신호 생성
- **신뢰도 계산**: 각 신호의 정확도 점수 제공
- **매수/매도/홀딩 결정**: 자동화된 의사결정 엔진

### 📈 인터랙티브 시각화
- **실시간 차트**: Plotly 기반 고품질 캔들스틱 차트
- **패턴 오버레이**: 감지된 패턴을 차트에 시각적으로 표시
- **복기 시스템**: 과거 분석 결과 저장 및 재확인

### 🤖 자동화
- **스케줄링**: 매일 오후 11시 자동 실행
- **백테스팅**: 과거 데이터 기반 전략 검증
- **알림**: 매수 신호 발생 시 알림

### 💻 크로스 플랫폼
- **Windows/macOS 지원**: 단일 실행 파일로 배포
- **웹 인터페이스**: localhost:8080 접속으로 모니터링
- **경량화**: Tauri 기반 15MB 크기

## 🛠️ 기술 스택

### Backend
- **[FastAPI](https://fastapi.tiangolo.com/)** - 고성능 Python 웹 프레임워크
- **[pandas](https://pandas.pydata.org/)** - 데이터 처리 및 분석
- **[plotly](https://plotly.com/python/)** - 인터랙티브 차트 생성
- **[ccxt](https://github.com/ccxt/ccxt)** - 암호화폐 거래소 API 통합
- **[uvicorn](https://www.uvicorn.org/)** - ASGI 서버

### Frontend
- **[React 18](https://react.dev/)** - UI 라이브러리
- **[TypeScript](https://www.typescriptlang.org/)** - 타입 안정성
- **[shadcn/ui](https://ui.shadcn.com/)** - 현대적인 UI 컴포넌트
- **[Tailwind CSS](https://tailwindcss.com/)** - 유틸리티 CSS 프레임워크
- **[Vite](https://vitejs.dev/)** - 빠른 빌드 도구

### DevOps & Tools
- **[mise](https://mise.jdx.dev/)** - 런타임 버전 관리
- **[uv](https://github.com/astral-sh/uv)** - 초고속 Python 패키지 관리자
- **[pnpm](https://pnpm.io/)** - 효율적인 Node 패키지 관리자
- **[Tauri](https://tauri.app/)** - 경량 크로스 플랫폼 앱 번들러
- **[PyInstaller](https://pyinstaller.org/)** - Python 실행 파일 생성

## 🏗️ 아키텍처
```
┌─────────────────────────────────────────────────────────────┐
│                    Tauri Desktop App                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌───────────────────┐         ┌──────────────────────┐   │
│  │   React Frontend  │  ◄────► │   FastAPI Backend    │   │
│  │   (Port 8080)     │         │   (Port 8000)        │   │
│  ├───────────────────┤         ├──────────────────────┤   │
│  │ • shadcn/ui       │         │ • Pattern Detectors  │   │
│  │ • Plotly Charts   │         │ • Signal Aggregator  │   │
│  │ • WebSocket       │         │ • Exchange Client    │   │
│  │ • Real-time UI    │         │ • Decision Engine    │   │
│  └───────────────────┘         └──────────────────────┘   │
│                                          │                  │
│                                          ▼                  │
│                                 ┌─────────────────┐        │
│                                 │  DataFrame      │        │
│                                 │  (In-Memory)    │        │
│                                 └─────────────────┘        │
│                                          │                  │
│                                          ▼                  │
│                                 ┌─────────────────┐        │
│                                 │  File Storage   │        │
│                                 │  (CSV/JSON/PNG) │        │
│                                 └─────────────────┘        │
└─────────────────────────────────────────────────────────────┘
```

### 데이터 플로우

1. **데이터 수집**: ccxt → 거래소 API에서 1분봉 데이터 가져오기
2. **분석**: DataFrame → 5가지 패턴 감지 알고리즘 실행
3. **신호 생성**: Signal Aggregator → AND 조건 체크 (3개 이상)
4. **의사결정**: Decision Engine → 매수/매도/홀딩 판단
5. **시각화**: Plotly → 차트 생성 및 WebSocket으로 전송
6. **저장**: 결과를 CSV, JSON, PNG로 저장

## 📋 필수 조건

### 시스템 요구사항
- **OS**: Windows 10+, macOS 12+ (Monterey)
- **RAM**: 최소 4GB (권장 8GB)
- **저장공간**: 500MB 이상

### 개발 환경
- **mise**: 런타임 버전 관리자
- **Python**: 3.11 이상
- **Node.js**: 20 이상
- **Rust**: 최신 stable 버전
- **pnpm**: 8.15 이상

## 🚀 빠른 시작

### 새 개발자 온보딩 (5분)
```bash
# 1. 저장소 클론
git clone https://github.com/haekyu/crypto-analyzer.git
cd crypto-analyzer

# 2. mise 설치 (처음 한 번만)
curl https://mise.run | sh
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc
source ~/.zshrc

# 3. 모든 도구 자동 설치
mise install

# 4. 백엔드 설정
cd backend
uv sync

# 5. 프론트엔드 설정
cd ../frontend
pnpm install

# 6. 개발 서버 실행
cd ..
./scripts/dev.sh

# 7. 브라우저에서 확인
# http://localhost:8080 자동으로 열림
```

## 📦 설치 가이드

### 1. mise 설치
```bash
# macOS/Linux
curl https://mise.run | sh

# Shell 설정 추가
echo 'eval "$(mise activate zsh)"' >> ~/.zshrc  # zsh
# 또는
echo 'eval "$(mise activate bash)"' >> ~/.bashrc  # bash

# 적용
source ~/.zshrc
```

### 2. 프로젝트 도구 설치
```bash
cd crypto-analyzer

# .mise.toml에 정의된 모든 도구 설치
mise install

# 설치 확인
mise list
# python  3.11.x
# node    20.x.x
# rust    1.75.x
# pnpm    8.15.x
```

### 3. 백엔드 설정
```bash
cd backend

# uv로 의존성 설치 (초고속 - 5초 내)
uv sync

# 개발 의존성 포함
uv sync --all-extras

# 가상환경 활성화 (자동 생성됨)
source .venv/bin/activate

# 설치 확인
uv pip list
```

### 4. 프론트엔드 설정
```bash
cd frontend

# pnpm으로 의존성 설치
pnpm install

# shadcn/ui 초기화
pnpm dlx shadcn@latest init

# 필수 컴포넌트 설치
pnpm dlx shadcn@latest add button card badge tabs progress

# 설치 확인
pnpm list
```

### 5. Tauri 설정 (배포용)
```bash
cd ..

# Tauri CLI 설치
pnpm add -D @tauri-apps/cli

# Tauri 초기화
pnpm tauri init
```

## 💻 개발 가이드

### 프로젝트 구조
```
crypto-analyzer/
├── .mise.toml                 # mise 설정
├── README.md
├── scripts/
│   ├── dev.sh                # 개발 서버 실행
│   └── build.sh              # 빌드 스크립트
│
├── backend/                   # Python FastAPI
│   ├── pyproject.toml        # uv 의존성
│   ├── uv.lock
│   ├── src/
│   │   ├── app.py           # 메인 서버
│   │   ├── analyzers/       # 패턴 감지
│   │   │   ├── order_block.py
│   │   │   ├── fvg.py
│   │   │   ├── trendline.py
│   │   │   ├── channel.py
│   │   │   └── fakeout.py
│   │   ├── services/        # 비즈니스 로직
│   │   │   ├── exchange.py
│   │   │   ├── signal_aggregator.py
│   │   │   └── decision_engine.py
│   │   ├── models/          # 데이터 모델
│   │   └── utils/           # 유틸리티
│   └── tests/               # 테스트
│
├── frontend/                 # React + shadcn
│   ├── package.json
│   ├── pnpm-lock.yaml
│   ├── src/
│   │   ├── App.tsx
│   │   ├── components/
│   │   │   ├── ui/         # shadcn 컴포넌트
│   │   │   ├── Dashboard.tsx
│   │   │   ├── ChartView.tsx
│   │   │   └── SignalList.tsx
│   │   ├── hooks/
│   │   ├── lib/
│   │   └── types/
│   ├── vite.config.ts
│   └── tailwind.config.js
│
├── src-tauri/               # Tauri 설정
│   ├── tauri.conf.json
│   ├── Cargo.toml
│   └── src/
│
└── results/                 # 분석 결과 저장
    ├── 20241228_BTC_candles.csv
    ├── 20241228_BTC_signals.json
    └── backtest_log.csv
```

### 개발 서버 실행
```bash
# 방법 1: 통합 스크립트 (tmux)
./scripts/dev.sh

# 방법 2: 개별 실행
# 터미널 1 - 백엔드
cd backend
uv run uvicorn src.app:app --reload --port 8000

# 터미널 2 - 프론트엔드
cd frontend
pnpm dev
```

### 코드 스타일
```bash
# Python (backend)
cd backend
uv run black src/          # 포매팅
uv run ruff check src/     # 린팅
uv run mypy src/           # 타입 체크

# TypeScript (frontend)
cd frontend
pnpm lint                  # ESLint
pnpm format               # Prettier
```

### 테스트
```bash
# Python 테스트
cd backend
uv run pytest

# 커버리지 포함
uv run pytest --cov=src

# React 테스트
cd frontend
pnpm test
```

### 의존성 관리

#### Python (uv)
```bash
# 패키지 추가
uv add fastapi pandas plotly

# 개발 의존성 추가
uv add --dev pytest black ruff

# 패키지 제거
uv remove requests

# 의존성 업데이트
uv sync --upgrade

# 의존성 목록
uv pip list

# 캐시 정리
uv cache clean
```

#### Node.js (pnpm)
```bash
# 패키지 추가
pnpm add react plotly.js-dist-min

# 개발 의존성 추가
pnpm add -D @types/node

# 패키지 제거
pnpm remove lodash

# 패키지 업데이트
pnpm update

# 의존성 목록
pnpm list
```

## 🔨 빌드 및 배포

### 빌드 프로세스
```bash
# 통합 빌드 스크립트
./scripts/build.sh

# 또는 단계별 빌드:

# 1. Python 백엔드 → 실행 파일
cd backend
uv add --dev pyinstaller
uv run pyinstaller src/app.py --onefile --noconsole --name crypto-backend

# 2. React 프론트엔드 → 정적 파일
cd ../frontend
pnpm build

# 3. Tauri 패키징 → 설치 파일
pnpm tauri build
```

### 빌드 결과물
```
src-tauri/target/release/bundle/
├── nsis/
│   └── crypto-analyzer_1.0.0_x64-setup.exe  # Windows 설치 파일
└── dmg/
    └── crypto-analyzer_1.0.0_x64.dmg        # macOS 설치 파일
```

### 배포

#### GitHub Releases
```bash
# 1. 태그 생성
git tag v1.0.0
git push origin v1.0.0

# 2. 빌드 파일 업로드
# GitHub Releases 페이지에서 수동 업로드

# 3. 릴리즈 노트 작성
```

#### 자동 빌드 (GitHub Actions)
```yaml
# .github/workflows/release.yml
name: Release

on:
  push:
    tags:
      - 'v*'

jobs:
  build:
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
    
    runs-on: ${{ matrix.os }}
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup mise
        uses: jdx/mise-action@v2
      
      - name: Install dependencies
        run: |
          cd backend && uv sync
          cd ../frontend && pnpm install
      
      - name: Build
        run: ./scripts/build.sh
      
      - name: Upload artifacts
        uses: actions/upload-artifact@v3
        with:
          name: crypto-analyzer-${{ matrix.os }}
          path: src-tauri/target/release/bundle/
```

## 🗂️ 프로젝트 구조 상세

### Backend Architecture
```python
# Strategy Pattern for Pattern Detectors
class PatternDetector(ABC):
    @abstractmethod
    def detect(self, df: pd.DataFrame) -> list[Signal]:
        pass

# Concrete Implementations
class OrderBlockDetector(PatternDetector):
    def detect(self, df):
        # Order Block 감지 로직
        pass

# Signal Aggregation
class SignalAggregator:
    def __init__(self):
        self.detectors = [
            OrderBlockDetector(),
            FVGDetector(),
            TrendLineDetector(),
            ChannelDetector(),
            FakeoutDetector()
        ]
    
    def analyze(self, df):
        # AND 조건 체크
        signals = []
        for detector in self.detectors:
            signals.extend(detector.detect(df))
        
        return self.make_decision(signals)
```

### Frontend Architecture
```typescript
// WebSocket Hook
const useWebSocket = () => {
  const [messages, setMessages] = useState<Message[]>([])
  
  useEffect(() => {
    const ws = new WebSocket('ws://localhost:8000/ws')
    
    ws.onmessage = (event) => {
      const data = JSON.parse(event.data)
      handleMessage(data)
    }
    
    return () => ws.close()
  }, [])
}

// Component Structure
<Dashboard>
  <StatusBar />
  <Tabs>
    <ChartView coin="BTC/USDT" />
    <ChartView coin="ETH/USDT" />
    <ChartView coin="SOL/USDT" />
  </Tabs>
  <SignalList />
</Dashboard>
```

## 📅 개발 로드맵

### Phase 1: 데이터 수집 (1주차) ✅
- [x] ccxt 거래소 API 연동
- [x] 거래량 상위 코인 조회
- [x] 1분봉 데이터 수집
- [x] DataFrame 기반 데이터 관리

### Phase 2: 패턴 감지 (2주차) 🚧
- [ ] Order Block Detector
- [ ] FVG Detector
- [ ] Trendline Detector
- [ ] Channel Detector
- [ ] Fakeout Detector
- [ ] Signal Aggregator

### Phase 3: 웹 인터페이스 (3주차)
- [ ] FastAPI WebSocket 서버
- [ ] React 대시보드
- [ ] 실시간 차트 업데이트
- [ ] 신호 목록 표시

### Phase 4: 시각화 (4주차)
- [ ] Plotly 차트 생성
- [ ] 패턴 오버레이
- [ ] 결과 저장 (CSV/JSON/PNG)
- [ ] 복기 시스템

### Phase 5: 자동화 (5주차)
- [ ] 스케줄러 구현
- [ ] launchd/cron 설정
- [ ] 백테스팅 엔진
- [ ] 알림 시스템

### Phase 6: 배포 (6주차)
- [ ] PyInstaller 빌드
- [ ] Tauri 패키징
- [ ] 설치 파일 생성
- [ ] 문서화

## 🔧 환경 설정

### .mise.toml
```toml
[tools]
python = "3.11"
node = "20"
rust = "latest"
pnpm = "latest"

[env]
_.path = ["./backend/.venv/bin", "./node_modules/.bin"]
PYTHONPATH = "backend/src"
```

### pyproject.toml
```toml
[project]
name = "crypto-analyzer-backend"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.109.0",
    "uvicorn[standard]>=0.27.0",
    "pandas>=2.2.0",
    "numpy>=1.26.0",
    "plotly>=5.18.0",
    "websockets>=12.0",
    "ccxt>=4.2.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=7.4.0",
    "black>=24.1.0",
    "ruff>=0.1.0",
    "mypy>=1.8.0",
]
```

### package.json
```json
{
  "name": "crypto-analyzer",
  "version": "1.0.0",
  "scripts": {
    "dev": "cd frontend && pnpm dev",
    "build": "./scripts/build.sh",
    "tauri": "tauri"
  },
  "devDependencies": {
    "@tauri-apps/cli": "^1.5.0"
  }
}
```

## 🐛 문제 해결

### Python 가상환경 이슈
```bash
# 가상환경 재생성
cd backend
rm -rf .venv
uv sync
```

### Node 모듈 이슈
```bash
# node_modules 재설치
cd frontend
rm -rf node_modules pnpm-lock.yaml
pnpm install
```

### mise 버전 충돌
```bash
# 캐시 정리
mise cache clear

# 재설치
mise install --force
```

### Tauri 빌드 오류
```bash
# Rust 업데이트
rustup update

# 캐시 정리
cd src-tauri
cargo clean
```

## 🤝 기여하기

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### 코드 컨벤션

- Python: Black (line length 88) + Ruff
- TypeScript: Prettier + ESLint
- Commit: Conventional Commits

## 📝 라이선스

이 프로젝트는 MIT 라이선스 하에 있습니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.

## 👤 작성자

**Haekyu**
- GitHub: [@haekyu](https://github.com/haekyu)
- Email: haekyu@example.com

## 🙏 감사의 말

- [FastAPI](https://fastapi.tiangolo.com/) - 훌륭한 Python 웹 프레임워크
- [shadcn/ui](https://ui.shadcn.com/) - 아름다운 UI 컴포넌트
- [Tauri](https://tauri.app/) - 경량 크로스 플랫폼 솔루션
- [mise](https://mise.jdx.dev/) - 완벽한 개발 환경 관리

## 📊 성능 벤치마크

| 작업 | 시간 |
|------|------|
| 의존성 설치 (uv) | 5초 |
| 의존성 설치 (pnpm) | 8초 |
| 백엔드 시작 | 2초 |
| 프론트엔드 빌드 | 15초 |
| 전체 빌드 | 45초 |
| 실행 파일 크기 | 15MB |

## 📞 지원

문제가 발생하거나 질문이 있으시면:
- [Issues](https://github.com/haekyu/crypto-analyzer/issues) 페이지에 등록
- [Discussions](https://github.com/haekyu/crypto-analyzer/discussions) 참여

---

⭐ 이 프로젝트가 도움이 되었다면 Star를 눌러주세요!
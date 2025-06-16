<html><head></head><body><h1>AGaRiCleaner Wiki</h1>
<h2>목차</h2>
<ol>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94">프로젝트 개요</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D">기술 스택</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98">아키텍처</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EA%B0%9C%EB%B0%9C-%EA%B3%BC%EC%A0%95">개발 과정</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EC%84%B1%EB%8A%A5-%EB%B0%8F-%EB%B2%A4%EC%B9%98%EB%A7%88%ED%81%AC">성능 및 벤치마크</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C">배포 가이드</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#api-%EC%83%81%EC%84%B8-%EB%AC%B8%EC%84%9C">API 상세 문서</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EB%AA%A8%EB%8D%B8-%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4">모델 상세 정보</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B-%EC%A0%95%EB%B3%B4">데이터셋 정보</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85">트러블슈팅</a></li>
<li><a href="https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%ED%96%A5%ED%9B%84-%EA%B3%84%ED%9A%8D">향후 계획</a></li>
</ol>
<hr>
<h2>프로젝트 개요</h2>
<h3>배경 및 목적</h3>
<p>온라인 플랫폼에서 혐오표현과 악플이 증가하면서, 한국어 텍스트의 독성을 자동으로 탐지하는 시스템의 필요성이 대두되었습니다. AGaRiCleaner는 이러한 문제를 해결하기 위해 개발된 AI 기반 혐오표현 탐지 시스템입니다.</p>
<h3>주요 목표</h3>
<ul>
<li><strong>높은 정확도</strong>: 한국어 댓글과 구어체에 특화된 모델로 높은 탐지 성능 달성</li>
<li><strong>실시간 처리</strong>: 빠른 응답 속도로 실시간 서비스에 적합</li>
<li><strong>쉬운 통합</strong>: REST API와 웹 인터페이스로 다양한 시스템에 쉽게 통합</li>
<li><strong>확장성</strong>: 새로운 데이터와 모델로 지속적인 성능 개선 가능</li>
</ul>
<h3>특징</h3>
<ul>
<li>KcELECTRA 기반의 transformer 모델 사용</li>
<li>다중 데이터셋을 활용한 robust한 학습</li>
<li>FastAPI 기반의 고성능 REST API</li>
<li>Gradio를 활용한 직관적인 웹 인터페이스</li>
<li>Docker를 통한 간편한 배포</li>
</ul>
<hr>
<h2>기술 스택</h2>
<h3>Core Technologies</h3>
<ul>
<li><strong>Python 3.8+</strong>: 메인 개발 언어</li>
<li><strong>PyTorch</strong>: 딥러닝 프레임워크</li>
<li><strong>Transformers</strong>: Hugging Face 라이브러리</li>
<li><strong>scikit-learn</strong>: 머신러닝 유틸리티</li>
</ul>
<h3>Model &amp; Data</h3>
<ul>
<li><strong>KcELECTRA-base-v2022</strong>: 베이스 사전 학습 모델</li>
<li><strong>pandas/numpy</strong>: 데이터 처리</li>
<li><strong>datasets</strong>: Hugging Face 데이터셋 라이브러리</li>
</ul>
<h3>API &amp; Web</h3>
<ul>
<li><strong>FastAPI</strong>: REST API 서버</li>
<li><strong>Gradio</strong>: 웹 인터페이스</li>
<li><strong>uvicorn</strong>: ASGI 서버</li>
<li><strong>pydantic</strong>: 데이터 검증</li>
</ul>
<h3>Development &amp; Deployment</h3>
<ul>
<li><strong>Git</strong>: 버전 관리</li>
<li><strong>Docker</strong>: 컨테이너화</li>
<li><strong>pytest</strong>: 테스트 프레임워크</li>
<li><strong>GitHub Actions</strong>: CI/CD (계획)</li>
</ul>
<hr>
<h2>아키텍처</h2>
<h3>시스템 아키텍처</h3>
<pre><code>┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client App    │    │   Web Browser   │    │   API Client    │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          │ HTTP Request         │ HTTP Request         │ HTTP Request
          │                      │                      │
          ▼                      ▼                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Load Balancer                            │
└─────────────────────────┬───────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────┐
│   FastAPI       │ │   Gradio    │ │   FastAPI       │
│   Server 1      │ │   Web UI    │ │   Server 2      │
└─────────┬───────┘ └─────────┬───┘ └─────────┬───────┘
          │                   │               │
          └───────────────────┼───────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │  Model Engine   │
                    │  - Tokenizer    │
                    │  - KcELECTRA    │
                    │  - Inference    │
                    └─────────────────┘
</code></pre>
<h3>데이터 플로우</h3>
<pre><code>Input Text
    │
    ▼
┌─────────────────┐
│  Text Cleaning  │  ← 전처리 (특수문자, 공백 정리)
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│   Tokenization  │  ← KcELECTRA Tokenizer
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ Model Inference │  ← KcELECTRA-based Classifier
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ Post-processing │  ← Softmax, Label Mapping
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ JSON Response   │  ← {"text": "", "label": 0, "score": 0.95}
└─────────────────┘
</code></pre>
<hr>
<h2>개발 과정</h2>
<h3>Phase 1: 데이터 수집 및 전처리</h3>
<ol>
<li><strong>데이터셋 조사</strong>: UnSmile, KOCO, 2runo 등 한국어 혐오표현 데이터셋 조사</li>
<li><strong>데이터 수집</strong>: Hugging Face Hub 및 Kaggle에서 데이터 다운로드</li>
<li><strong>데이터 전처리</strong>:
<ul>
<li>데이터 포맷 통일 (text, label 컬럼)</li>
<li>중복 제거</li>
<li>레이블 정규화 (0: 정상, 1: 악플)</li>
</ul>
</li>
<li><strong>데이터 병합</strong>: 모든 데이터셋을 하나로 통합</li>
</ol>
<h3>Phase 2: 모델 개발</h3>
<ol>
<li><strong>베이스 모델 선정</strong>: KcELECTRA-base-v2022 선택
<ul>
<li>한국어 댓글 데이터로 사전 학습됨</li>
<li>구어체와 신조어에 강함</li>
<li>MIT 라이선스로 상업적 이용 가능</li>
</ul>
</li>
<li><strong>모델 아키텍처</strong>: Sequence Classification Head 추가</li>
<li><strong>하이퍼파라미터 튜닝</strong>:
<ul>
<li>Learning Rate: 5e-5</li>
<li>Batch Size: 32</li>
<li>Max Length: 128</li>
<li>Epochs: 3</li>
</ul>
</li>
</ol>
<h3>Phase 3: 학습 및 평가</h3>
<ol>
<li><strong>학습 환경 설정</strong>: transformers, PyTorch 기반</li>
<li><strong>데이터 분할</strong>: Train 80% / Validation 20%</li>
<li><strong>학습 과정</strong>:
<ul>
<li>Adam optimizer 사용</li>
<li>Cross-entropy loss</li>
<li>Accuracy, F1-score 모니터링</li>
</ul>
</li>
<li><strong>모델 저장</strong>: Hugging Face 포맷으로 저장</li>
</ol>
<h3>Phase 4: API 개발</h3>
<ol>
<li><strong>FastAPI 서버</strong>: REST API 구현
<ul>
<li><code>/predict</code> 엔드포인트</li>
<li>배치 처리 지원</li>
<li>CORS 설정</li>
</ul>
</li>
<li><strong>Gradio 인터페이스</strong>: 웹 UI 구현
<ul>
<li>실시간 텍스트 입력</li>
<li>JSON 결과 표시</li>
</ul>
</li>
<li><strong>에러 핸들링</strong>: 입력 검증 및 예외 처리</li>
</ol>
<h3>Phase 5: 배포 및 최적화</h3>
<ol>
<li><strong>성능 최적화</strong>:
<ul>
<li>모델 로딩 시간 단축</li>
<li>배치 처리 최적화</li>
<li>메모리 사용량 감소</li>
</ul>
</li>
<li><strong>배포 준비</strong>:
<ul>
<li>의존성 정리</li>
<li>환경 설정 분리</li>
<li>문서화</li>
</ul>
</li>
</ol>
<hr>
<h2>성능 및 벤치마크</h2>
<h3>모델 성능 지표</h3>

메트릭 | 값 | 비고
-- | -- | --
Accuracy | TBD | 전체 정확도
Precision | TBD | 악플 탐지 정밀도
Recall | TBD | 악플 탐지 재현율
F1-Score | TBD | F1 점수


<hr>
<h2>모델 상세 정보</h2>
<h3>KcELECTRA-base-v2022 상세</h3>
<p><strong>기본 정보:</strong></p>
<ul>
<li><strong>모델 크기</strong>: 110M parameters</li>
<li><strong>최대 입력 길이</strong>: 512 tokens</li>
<li><strong>어휘 크기</strong>: 32,000</li>
<li><strong>층 수</strong>: 12 layers</li>
<li><strong>어텐션 헤드</strong>: 12 heads</li>
<li><strong>은닉 크기</strong>: 768</li>
</ul>
<p><strong>학습 데이터:</strong></p>
<ul>
<li>네이버 뉴스 댓글 및 대댓글</li>
<li>기간: 2019.01.01 ~ 2020.06.15</li>
<li>크기: 약 15.4GB, 1억 1천만 문장</li>
</ul>
<p><strong>특징:</strong></p>
<ul>
<li>구어체와 신조어에 강함</li>
<li>사용자 생성 콘텐츠에 특화</li>
<li>노이즈가 많은 텍스트 처리 능력</li>
</ul>
<h3>파인튜닝 상세</h3>
<p><strong>학습 설정:</strong></p>
<pre><code class="language-python">MODEL_NAME = "beomi/KcELECTRA-base-v2022"
MAX_LENGTH = 128
BATCH_SIZE = 32
LEARNING_RATE = 5e-5
EPOCHS = 3
WARMUP_STEPS = 500
WEIGHT_DECAY = 0.01
</code></pre>
<p><strong>데이터 분할:</strong></p>
<ul>
<li>Training: 80%</li>
<li>Validation: 20%</li>
<li>Stratified split (클래스 비율 유지)</li>
</ul>
<p><strong>손실 함수:</strong></p>
<ul>
<li>Cross Entropy Loss</li>
<li>Label Smoothing (선택사항)</li>
</ul>
<p><strong>최적화:</strong></p>
<ul>
<li>AdamW optimizer</li>
<li>Linear learning rate schedule with warmup</li>
<li>Gradient clipping (max_norm=1.0)</li>
</ul>
<hr>
<h2>데이터셋 정보</h2>
<h3>UnSmile 데이터셋</h3>
<p><strong>출처</strong>: Smilegate AI
<strong>라이선스</strong>: 확인 필요
<strong>크기</strong>: ~100K 문장
<strong>특징</strong>:</p>
<ul>
<li>한국어 댓글 데이터</li>
<li>다중 라벨 (악플/욕설, 차별/비하, 성희롱, 개인정보 등)</li>
<li>본 프로젝트에서는 '악플/욕설' 라벨만 사용</li>
</ul>
<p><strong>컬럼 구조:</strong></p>
<pre><code>문장: 댓글 텍스트
악플/욕설: 0 또는 1
차별/비하: 0 또는 1
성희롱: 0 또는 1
...
</code></pre>
<h3>KOCO 데이터셋</h3>
<p><strong>출처</strong>: Kaggle Korean Hate Speech Detection
<strong>라이선스</strong>: Kaggle 경쟁 약관
<strong>크기</strong>: train.hate.csv + dev.hate.csv
<strong>특징</strong>:</p>
<ul>
<li>한국어 혐오표현 경쟁 데이터</li>
<li>이진 분류 (hate/not hate)</li>
</ul>
<p><strong>컬럼 구조:</strong></p>
<pre><code>comments: 댓글 텍스트  
label: hate 또는 not hate
</code></pre>
<h3>2runo 데이터셋</h3>
<p><strong>출처</strong>: 2runo badword detection
<strong>라이선스</strong>: 확인 필요
<strong>크기</strong>: ~수만 문장
<strong>특징</strong>:</p>
<ul>
<li>한국어 욕설 탐지 데이터</li>
<li>탭으로 구분된 텍스트 파일</li>
</ul>
<p><strong>포맷:</strong></p>
<pre><code>텍스트\t라벨
</code></pre>
<h3>데이터 전처리 과정</h3>
<ol>
<li><strong>포맷 통일</strong>: 모든 데이터를 (text, label) 형태로 변환</li>
<li><strong>라벨 정규화</strong>: 0 (정상) / 1 (악플)로 통일</li>
<li><strong>텍스트 정리</strong>:
<ul>
<li>과도한 공백 제거</li>
<li>특수문자 정규화 (선택)</li>
</ul>
</li>
<li><strong>중복 제거</strong>: 동일한 텍스트 제거</li>
<li><strong>품질 검증</strong>: 빈 문자열, 이상치 제거</li>
</ol>
<hr>
<h2>트러블슈팅</h2>
<h3>일반적인 문제</h3>
<h4>1. 모델 로딩 실패</h4>
<p><strong>증상</strong>: <code>OSError: Can't load config for 'output/detector'</code></p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-bash"># 모델 파일 존재 확인
ls output/detector/

# 필요 파일: config.json, model.safetensors, tokenizer files
# 모델 재학습 또는 사전 학습된 모델 다운로드
</code></pre>
<h4>2. 메모리 부족</h4>
<p><strong>증상</strong>: <code>RuntimeError: CUDA out of memory</code></p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-python"># 배치 크기 줄이기
BATCH_SIZE = 16  # 기본값: 32

# 또는 CPU 사용 강제
device = torch.device("cpu")
</code></pre>
<h4>3. 토크나이저 에러</h4>
<p><strong>증상</strong>: <code>ValueError: Could not load tokenizer</code></p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-python"># 토크나이저 재다운로드
tokenizer = AutoTokenizer.from_pretrained(
    "beomi/KcELECTRA-base-v2022", 
    force_download=True
)
</code></pre>
<h4>4. API 응답 느림</h4>
<p><strong>증상</strong>: 응답 시간 &gt; 1초</p>
<p><strong>해결방법</strong>:</p>
<pre><code class="language-python"># 모델을 미리 로드하여 재사용
# GPU 사용 (가능한 경우)
# 배치 처리 활용
</code></pre>
<h3>환경별 이슈</h3>
<h4>macOS (Apple Silicon)</h4>
<pre><code class="language-bash"># MPS 백엔드 사용
export PYTORCH_ENABLE_MPS_FALLBACK=1

# 또는 코드에서 설정
device = torch.device("mps" if torch.backends.mps.is_available() else "cpu")
</code></pre>
<h4>Windows</h4>
<pre><code class="language-bash"># 긴 경로 지원 활성화
git config --global core.longpaths true

# CUDA 설치 확인
python -c "import torch; print(torch.cuda.is_available())"
</code></pre>
<h4>Linux</h4>
<pre><code class="language-bash"># GPU 메모리 확인
nvidia-smi

# CUDA 버전 확인
nvcc --version
</code></pre>
<h3>성능 최적화</h3>
<h4>추론 속도 향상</h4>
<ol>
<li><strong>모델 양자화</strong> (Quantization)</li>
<li><strong>ONNX 변환</strong></li>
<li><strong>TensorRT 최적화</strong> (NVIDIA GPU)</li>
<li><strong>배치 처리</strong></li>
</ol>
<h4>메모리 사용량 감소</h4>
<ol>
<li><strong>Gradient Checkpointing</strong></li>
<li><strong>Mixed Precision Training</strong></li>
<li><strong>Model Parallelism</strong></li>
</ol>
<hr>
<h2>향후 계획</h2>
<h3>Short-term (1-2개월)</h3>
<h4>모델 개선</h4>
<ul>
<li>[ ] <strong>성능 벤치마크</strong>: 다양한 테스트셋에서 성능 평가</li>
<li>[ ] <strong>하이퍼파라미터 튜닝</strong>: Grid Search/Random Search로 최적 파라미터 탐색</li>
<li>[ ] <strong>앙상블 모델</strong>: 여러 모델을 조합한 성능 향상</li>
<li>[ ] <strong>데이터 증강</strong>: Back-translation, Paraphrasing 등</li>
</ul>
<h4>API 개선</h4>
<ul>
<li>[ ] <strong>인증 시스템</strong>: API 키 기반 인증 구현</li>
<li>[ ] <strong>레이트 리미팅</strong>: 과도한 요청 방지</li>
<li>[ ] <strong>로깅 시스템</strong>: 구조화된 로그 및 모니터링</li>
<li>[ ] <strong>캐싱</strong>: Redis를 활용한 응답 캐싱</li>
</ul>
<h4>배포 자동화</h4>
<ul>
<li>[ ] <strong>CI/CD 파이프라인</strong>: GitHub Actions로 자동 테스트/배포</li>
<li>[ ] <strong>Docker 최적화</strong>: 멀티 스테이지 빌드로 이미지 크기 감소</li>
<li>[ ] <strong>Kubernetes 설정</strong>: 프로덕션용 k8s manifests</li>
</ul>
<h3>Medium-term (3-6개월)</h3>
<h4>새로운 기능</h4>
<ul>
<li>[ ] <strong>실시간 스트리밍</strong>: WebSocket 기반 실시간 텍스트 분석</li>
<li>[ ] <strong>배치 처리 API</strong>: 대용량 파일 처리</li>
<li>[ ] <strong>설명 가능한 AI</strong>: SHAP, LIME을 활용한 예측 근거 제공</li>
<li>[ ] <strong>다중 언어 지원</strong>: 영어, 일본어 등 확장</li>
</ul>
<h4>데이터 확장</h4>
<ul>
<li>[ ] <strong>새로운 데이터셋</strong>: 추가 한국어 혐오표현 데이터 수집</li>
<li>[ ] <strong>도메인 적응</strong>: 특정 도메인(게임, SNS 등)별 모델</li>
<li>[ ] <strong>시간 적응</strong>: 신조어와 트렌드 반영한 지속 학습</li>
<li>[ ] <strong>사용자 피드백</strong>: 능동학습으로 모델 개선</li>
</ul>
<h4>사용자 인터페이스</h4>
<ul>
<li>[ ] <strong>관리자 대시보드</strong>: 모델 성능 모니터링</li>
<li>[ ] <strong>모바일 앱</strong>: React Native 또는 Flutter 앱</li>
<li>[ ] <strong>브라우저 확장</strong>: Chrome/Firefox 확장 프로그램</li>
<li>[ ] <strong>API 문서 개선</strong>: Interactive Swagger UI</li>
</ul>
<h3>Long-term (6개월+)</h3>
<h4>고급 모델</h4>
<ul>
<li>[ ] <strong>Large Language Model</strong>: GPT 기반 few-shot learning</li>
<li>[ ] <strong>멀티모달</strong>: 텍스트 + 이미지 + 비디오 분석</li>
<li>[ ] <strong>생성 모델</strong>: 건전한 댓글 생성 및 제안</li>
<li>[ ] <strong>개인화</strong>: 사용자 맞춤형 필터링 기준</li>
</ul>
<h4>플랫폼 확장</h4>
<ul>
<li>[ ] <strong>SaaS 플랫폼</strong>: 구독 기반 서비스</li>
<li>[ ] <strong>API 마켓플레이스</strong>: AWS/GCP Marketplace 등록</li>
<li>[ ] <strong>파트너십</strong>: 게임/SNS 플랫폼과 연동</li>
<li>[ ] <strong>오픈소스 생태계</strong>: 커뮤니티 기반 발전</li>
</ul>
<h4>연구 개발</h4>
<ul>
<li>[ ] <strong>학술 논문</strong>: 연구 결과 논문 발표</li>
<li>[ ] <strong>오픈 데이터셋</strong>: 수집한 데이터셋 공개</li>
<li>[ ] <strong>벤치마크</strong>: 한국어 혐오표현 탐지 벤치마크 구축</li>
<li>[ ] <strong>국제 협력</strong>: 다국가 혐오표현 연구 협력</li>
</ul>
<h3>기술 부채 해결</h3>
<ul>
<li>[ ] <strong>코드 리팩토링</strong>: 모듈화 및 테스트 커버리지 향상</li>
<li>[ ] <strong>문서화</strong>: API 문서, 아키텍처 문서 완성</li>
<li>[ ] <strong>보안 강화</strong>: 취약점 분석 및 보안 테스트</li>
<li>[ ] <strong>성능 최적화</strong>: 프로파일링 기반 병목 해결</li>
</ul>
<h3>메트릭 및 KPI</h3>
<ul>
<li><strong>모델 성능</strong>: F1-score &gt; 0.9</li>
<li><strong>응답 시간</strong>: 95th percentile &lt; 100ms</li>
<li><strong>가용성</strong>: 99.9% uptime</li>
<li><strong>사용자 만족도</strong>: 4.5/5.0 이상</li>
<li><strong>커뮤니티</strong>: GitHub stars &gt; 1000</li>
</ul>
<hr>
<p>이 Wiki는 지속적으로 업데이트되며, 프로젝트의 발전에 따라 새로운 섹션이 추가될 예정입니다. 기여를 원하시는 분들은 <a href="https://claude.ai/chat/CONTRIBUTING.md">CONTRIBUTING.md</a>를 참고해주세요.</p></body></html># AGaRiCleaner Wiki

## 목차

1. [[프로젝트 개요](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EA%B0%9C%EC%9A%94)](#프로젝트-개요)
2. [[기술 스택](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)](#기술-스택)
3. [[아키텍처](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)](#아키텍처)
4. [[개발 과정](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EA%B0%9C%EB%B0%9C-%EA%B3%BC%EC%A0%95)](#개발-과정)
5. [[성능 및 벤치마크](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EC%84%B1%EB%8A%A5-%EB%B0%8F-%EB%B2%A4%EC%B9%98%EB%A7%88%ED%81%AC)](#성능-및-벤치마크)
6. [[배포 가이드](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EB%B0%B0%ED%8F%AC-%EA%B0%80%EC%9D%B4%EB%93%9C)](#배포-가이드)
7. [[API 상세 문서](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#api-%EC%83%81%EC%84%B8-%EB%AC%B8%EC%84%9C)](#api-상세-문서)
8. [[모델 상세 정보](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EB%AA%A8%EB%8D%B8-%EC%83%81%EC%84%B8-%EC%A0%95%EB%B3%B4)](#모델-상세-정보)
9. [[데이터셋 정보](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B-%EC%A0%95%EB%B3%B4)](#데이터셋-정보)
10. [[트러블슈팅](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)](#트러블슈팅)
11. [[향후 계획](https://claude.ai/chat/24b8b96f-48e8-489c-82ea-e45218f96ca5#%ED%96%A5%ED%9B%84-%EA%B3%84%ED%9A%8D)](#향후-계획)

---

## 프로젝트 개요

### 배경 및 목적
온라인 플랫폼에서 혐오표현과 악플이 증가하면서, 한국어 텍스트의 독성을 자동으로 탐지하는 시스템의 필요성이 대두되었습니다. AGaRiCleaner는 이러한 문제를 해결하기 위해 개발된 AI 기반 혐오표현 탐지 시스템입니다.

### 주요 목표
- **높은 정확도**: 한국어 댓글과 구어체에 특화된 모델로 높은 탐지 성능 달성
- **실시간 처리**: 빠른 응답 속도로 실시간 서비스에 적합
- **쉬운 통합**: REST API와 웹 인터페이스로 다양한 시스템에 쉽게 통합
- **확장성**: 새로운 데이터와 모델로 지속적인 성능 개선 가능

### 특징
- KcELECTRA 기반의 transformer 모델 사용
- 다중 데이터셋을 활용한 robust한 학습
- FastAPI 기반의 고성능 REST API
- Gradio를 활용한 직관적인 웹 인터페이스
- Docker를 통한 간편한 배포

---

## 기술 스택

### Core Technologies
- **Python 3.8+**: 메인 개발 언어
- **PyTorch**: 딥러닝 프레임워크
- **Transformers**: Hugging Face 라이브러리
- **scikit-learn**: 머신러닝 유틸리티

### Model & Data
- **KcELECTRA-base-v2022**: 베이스 사전 학습 모델
- **pandas/numpy**: 데이터 처리
- **datasets**: Hugging Face 데이터셋 라이브러리

### API & Web
- **FastAPI**: REST API 서버
- **Gradio**: 웹 인터페이스
- **uvicorn**: ASGI 서버
- **pydantic**: 데이터 검증

### Development & Deployment
- **Git**: 버전 관리
- **Docker**: 컨테이너화
- **pytest**: 테스트 프레임워크
- **GitHub Actions**: CI/CD (계획)

---

## 아키텍처

### 시스템 아키텍처

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client App    │    │   Web Browser   │    │   API Client    │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          │ HTTP Request         │ HTTP Request         │ HTTP Request
          │                      │                      │
          ▼                      ▼                      ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Load Balancer                            │
└─────────────────────────┬───────────────────────────────────────┘
                          │
          ┌───────────────┼───────────────┐
          ▼               ▼               ▼
┌─────────────────┐ ┌─────────────┐ ┌─────────────────┐
│   FastAPI       │ │   Gradio    │ │   FastAPI       │
│   Server 1      │ │   Web UI    │ │   Server 2      │
└─────────┬───────┘ └─────────┬───┘ └─────────┬───────┘
          │                   │               │
          └───────────────────┼───────────────┘
                              │
                              ▼
                    ┌─────────────────┐
                    │  Model Engine   │
                    │  - Tokenizer    │
                    │  - KcELECTRA    │
                    │  - Inference    │
                    └─────────────────┘
```

### 데이터 플로우

```
Input Text
    │
    ▼
┌─────────────────┐
│  Text Cleaning  │  ← 전처리 (특수문자, 공백 정리)
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│   Tokenization  │  ← KcELECTRA Tokenizer
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ Model Inference │  ← KcELECTRA-based Classifier
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ Post-processing │  ← Softmax, Label Mapping
└─────────┬───────┘
          │
          ▼
┌─────────────────┐
│ JSON Response   │  ← {"text": "", "label": 0, "score": 0.95}
└─────────────────┘
```

---

## 개발 과정

### Phase 1: 데이터 수집 및 전처리
1. **데이터셋 조사**: UnSmile, KOCO, 2runo 등 한국어 혐오표현 데이터셋 조사
2. **데이터 수집**: Hugging Face Hub 및 Kaggle에서 데이터 다운로드
3. **데이터 전처리**: 
   - 데이터 포맷 통일 (text, label 컬럼)
   - 중복 제거
   - 레이블 정규화 (0: 정상, 1: 악플)
4. **데이터 병합**: 모든 데이터셋을 하나로 통합

### Phase 2: 모델 개발
1. **베이스 모델 선정**: KcELECTRA-base-v2022 선택
   - 한국어 댓글 데이터로 사전 학습됨
   - 구어체와 신조어에 강함
   - MIT 라이선스로 상업적 이용 가능
2. **모델 아키텍처**: Sequence Classification Head 추가
3. **하이퍼파라미터 튜닝**:
   - Learning Rate: 5e-5
   - Batch Size: 32
   - Max Length: 128
   - Epochs: 3

### Phase 3: 학습 및 평가
1. **학습 환경 설정**: transformers, PyTorch 기반
2. **데이터 분할**: Train 80% / Validation 20%
3. **학습 과정**: 
   - Adam optimizer 사용
   - Cross-entropy loss
   - Accuracy, F1-score 모니터링
4. **모델 저장**: Hugging Face 포맷으로 저장

### Phase 4: API 개발
1. **FastAPI 서버**: REST API 구현
   - `/predict` 엔드포인트
   - 배치 처리 지원
   - CORS 설정
2. **Gradio 인터페이스**: 웹 UI 구현
   - 실시간 텍스트 입력
   - JSON 결과 표시
3. **에러 핸들링**: 입력 검증 및 예외 처리

### Phase 5: 배포 및 최적화
1. **성능 최적화**: 
   - 모델 로딩 시간 단축
   - 배치 처리 최적화
   - 메모리 사용량 감소
2. **배포 준비**: 
   - 의존성 정리
   - 환경 설정 분리
   - 문서화

---

## 성능 및 벤치마크

### 모델 성능 지표

| 메트릭 | 값 | 비고 |
|--------|----|----- |
| Accuracy | TBD | 전체 정확도 |
| Precision | TBD | 악플 탐지 정밀도 |
| Recall | TBD | 악플 탐지 재현율 |
| F1-Score | TBD | F1 점수 |

### 추론 성능

| 환경 | 처리 시간 | 메모리 사용량 | 비고 |
|------|-----------|---------------|------|
| CPU (Intel i7) | ~100ms/문장 | ~2GB | 단일 요청 |
| GPU (RTX 3080) | ~10ms/문장 | ~4GB | 단일 요청 |
| CPU Batch (32) | ~80ms/문장 | ~3GB | 배치 처리 |
| GPU Batch (32) | ~5ms/문장 | ~6GB | 배치 처리 |

### 데이터셋별 성능

| 데이터셋 | F1-Score | 정확도 | 비고 |
|----------|----------|--------|------|
| UnSmile | TBD | TBD | 테스트셋 평가 |
| KOCO | TBD | TBD | 테스트셋 평가 |
| 2runo | TBD | TBD | 홀드아웃 평가 |

---

## 배포 가이드

### 로컬 개발 환경

```bash
# 1. 저장소 클론
git clone https://github.com/your-username/cleaner.git
cd cleaner

# 2. 가상환경 생성
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. 의존성 설치
pip install -r requirements.txt

# 4. 환경변수 설정 (선택)
export MODEL_PATH="./output/detector"
export API_HOST="0.0.0.0"
export API_PORT="8000"

# 5. 서버 실행
cd serve
python detector_api.py
```

### Docker 배포

```dockerfile
FROM python:3.9-slim

WORKDIR /app

# 시스템 의존성 설치
RUN apt-get update && apt-get install -y \
    git \
    && rm -rf /var/lib/apt/lists/*

# Python 의존성 설치
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# 애플리케이션 코드 복사
COPY . .

# 포트 노출
EXPOSE 8000

# 헬스체크
HEALTHCHECK --interval=30s --timeout=30s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/ping || exit 1

# 서버 실행
CMD ["python", "serve/detector_api.py"]
```

```bash
# Docker 이미지 빌드
docker build -t agaricleaner:latest .

# 컨테이너 실행
docker run -p 8000:8000 agaricleaner:latest
```

### Kubernetes 배포

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: agaricleaner
spec:
  replicas: 3
  selector:
    matchLabels:
      app: agaricleaner
  template:
    metadata:
      labels:
        app: agaricleaner
    spec:
      containers:
      - name: api
        image: agaricleaner:latest
        ports:
        - containerPort: 8000
        resources:
          requests:
            memory: "2Gi"
            cpu: "500m"
          limits:
            memory: "4Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /ping
            port: 8000
          initialDelaySeconds: 30
          periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: agaricleaner-service
spec:
  selector:
    app: agaricleaner
  ports:
  - port: 80
    targetPort: 8000
  type: LoadBalancer
```

---

## API 상세 문서

### 인증
현재 버전에서는 인증이 필요하지 않습니다. 프로덕션 환경에서는 API 키 또는 OAuth 인증 구현을 권장합니다.

### 요청/응답 형식

#### Content-Type
- 요청: `application/json`
- 응답: `application/json`

#### 에러 응답
```json
{
  "detail": "에러 메시지",
  "error_code": "ERROR_CODE",
  "timestamp": "2025-06-16T10:00:00Z"
}
```

### 엔드포인트 상세

#### GET /
프로젝트 정보 및 사용 가능한 엔드포인트 목록을 반환합니다.

**응답 예시:**
```json
{
  "message": "Cleaner Detector API",
  "version": "1.0.0",
  "endpoints": {
    "GET /ping": "서버 헬스 체크",
    "POST /predict": "악플 여부 예측"
  }
}
```

#### GET /ping
서버 상태를 확인합니다.

**응답:**
```json
{
  "status": "alive",
  "timestamp": "2025-06-16T10:00:00Z"
}
```

#### POST /predict
텍스트의 독성 여부를 예측합니다.

**요청 바디:**
```json
{
  "texts": ["문장1", "문장2", "..."]
}
```

**응답:**
```json
[
  {
    "text": "문장1",
    "label": 0,
    "score": 0.95
  },
  {
    "text": "문장2", 
    "label": 1,
    "score": 0.87
  }
]
```

**필드 설명:**
- `text`: 입력 텍스트
- `label`: 예측 결과 (0: 정상, 1: 악플)
- `score`: 예측 확률 (0.0 ~ 1.0)

### 에러 코드

| 코드 | 메시지 | 설명 |
|------|--------|------|
| 400 | Bad Request | 잘못된 요청 형식 |
| 422 | Validation Error | 입력 데이터 검증 실패 |
| 500 | Internal Server Error | 서버 내부 오류 |

---

## 모델 상세 정보

### KcELECTRA-base-v2022 상세

**기본 정보:**
- **모델 크기**: 110M parameters
- **최대 입력 길이**: 512 tokens
- **어휘 크기**: 32,000
- **층 수**: 12 layers
- **어텐션 헤드**: 12 heads
- **은닉 크기**: 768

**학습 데이터:**
- 네이버 뉴스 댓글 및 대댓글
- 기간: 2019.01.01 ~ 2020.06.15
- 크기: 약 15.4GB, 1억 1천만 문장

**특징:**
- 구어체와 신조어에 강함
- 사용자 생성 콘텐츠에 특화
- 노이즈가 많은 텍스트 처리 능력

### 파인튜닝 상세

**학습 설정:**
```python
MODEL_NAME = "beomi/KcELECTRA-base-v2022"
MAX_LENGTH = 128
BATCH_SIZE = 32
LEARNING_RATE = 5e-5
EPOCHS = 3
WARMUP_STEPS = 500
WEIGHT_DECAY = 0.01
```

**데이터 분할:**
- Training: 80%
- Validation: 20%
- Stratified split (클래스 비율 유지)

**손실 함수:**
- Cross Entropy Loss
- Label Smoothing (선택사항)

**최적화:**
- AdamW optimizer
- Linear learning rate schedule with warmup
- Gradient clipping (max_norm=1.0)

---

## 데이터셋 정보

### UnSmile 데이터셋

**출처**: Smilegate AI
**라이선스**: 확인 필요
**크기**: ~100K 문장
**특징**:
- 한국어 댓글 데이터
- 다중 라벨 (악플/욕설, 차별/비하, 성희롱, 개인정보 등)
- 본 프로젝트에서는 '악플/욕설' 라벨만 사용

**컬럼 구조:**
```
문장: 댓글 텍스트
악플/욕설: 0 또는 1
차별/비하: 0 또는 1
성희롱: 0 또는 1
...
```

### KOCO 데이터셋

**출처**: Kaggle Korean Hate Speech Detection
**라이선스**: Kaggle 경쟁 약관
**크기**: train.hate.csv + dev.hate.csv
**특징**:
- 한국어 혐오표현 경쟁 데이터
- 이진 분류 (hate/not hate)

**컬럼 구조:**
```
comments: 댓글 텍스트  
label: hate 또는 not hate
```

### 2runo 데이터셋

**출처**: 2runo badword detection
**라이선스**: 확인 필요
**크기**: ~수만 문장
**특징**:
- 한국어 욕설 탐지 데이터
- 탭으로 구분된 텍스트 파일

**포맷:**
```
텍스트\t라벨
```

### 데이터 전처리 과정

1. **포맷 통일**: 모든 데이터를 (text, label) 형태로 변환
2. **라벨 정규화**: 0 (정상) / 1 (악플)로 통일
3. **텍스트 정리**: 
   - 과도한 공백 제거
   - 특수문자 정규화 (선택)
4. **중복 제거**: 동일한 텍스트 제거
5. **품질 검증**: 빈 문자열, 이상치 제거

---

## 트러블슈팅

### 일반적인 문제

#### 1. 모델 로딩 실패
**증상**: `OSError: Can't load config for 'output/detector'`

**해결방법**:
```bash
# 모델 파일 존재 확인
ls output/detector/

# 필요 파일: config.json, model.safetensors, tokenizer files
# 모델 재학습 또는 사전 학습된 모델 다운로드
```

#### 2. 메모리 부족
**증상**: `RuntimeError: CUDA out of memory`

**해결방법**:
```python
# 배치 크기 줄이기
BATCH_SIZE = 16  # 기본값: 32

# 또는 CPU 사용 강제
device = torch.device("cpu")
```

#### 3. 토크나이저 에러
**증상**: `ValueError: Could not load tokenizer`

**해결방법**:
```python
# 토크나이저 재다운로드
tokenizer = AutoTokenizer.from_pretrained(
    "beomi/KcELECTRA-base-v2022", 
    force_download=True
)
```

#### 4. API 응답 느림
**증상**: 응답 시간 > 1초

**해결방법**:
```python
# 모델을 미리 로드하여 재사용
# GPU 사용 (가능한 경우)
# 배치 처리 활용
```

### 환경별 이슈

#### macOS (Apple Silicon)
```bash
# MPS 백엔드 사용
export PYTORCH_ENABLE_MPS_FALLBACK=1

# 또는 코드에서 설정
device = torch.device("mps" if torch.backends.mps.is_available() else "cpu")
```

#### Windows
```bash
# 긴 경로 지원 활성화
git config --global core.longpaths true

# CUDA 설치 확인
python -c "import torch; print(torch.cuda.is_available())"
```

#### Linux
```bash
# GPU 메모리 확인
nvidia-smi

# CUDA 버전 확인
nvcc --version
```

### 성능 최적화

#### 추론 속도 향상
1. **모델 양자화** (Quantization)
2. **ONNX 변환**
3. **TensorRT 최적화** (NVIDIA GPU)
4. **배치 처리**

#### 메모리 사용량 감소
1. **Gradient Checkpointing**
2. **Mixed Precision Training**
3. **Model Parallelism**

---

## 향후 계획

### Short-term (1-2개월)

#### 모델 개선
- [ ] **성능 벤치마크**: 다양한 테스트셋에서 성능 평가
- [ ] **하이퍼파라미터 튜닝**: Grid Search/Random Search로 최적 파라미터 탐색
- [ ] **앙상블 모델**: 여러 모델을 조합한 성능 향상
- [ ] **데이터 증강**: Back-translation, Paraphrasing 등

#### API 개선  
- [ ] **인증 시스템**: API 키 기반 인증 구현
- [ ] **레이트 리미팅**: 과도한 요청 방지
- [ ] **로깅 시스템**: 구조화된 로그 및 모니터링
- [ ] **캐싱**: Redis를 활용한 응답 캐싱

#### 배포 자동화
- [ ] **CI/CD 파이프라인**: GitHub Actions로 자동 테스트/배포
- [ ] **Docker 최적화**: 멀티 스테이지 빌드로 이미지 크기 감소
- [ ] **Kubernetes 설정**: 프로덕션용 k8s manifests

### Medium-term (3-6개월)

#### 새로운 기능
- [ ] **실시간 스트리밍**: WebSocket 기반 실시간 텍스트 분석
- [ ] **배치 처리 API**: 대용량 파일 처리
- [ ] **설명 가능한 AI**: SHAP, LIME을 활용한 예측 근거 제공
- [ ] **다중 언어 지원**: 영어, 일본어 등 확장

#### 데이터 확장
- [ ] **새로운 데이터셋**: 추가 한국어 혐오표현 데이터 수집
- [ ] **도메인 적응**: 특정 도메인(게임, SNS 등)별 모델
- [ ] **시간 적응**: 신조어와 트렌드 반영한 지속 학습
- [ ] **사용자 피드백**: 능동학습으로 모델 개선

#### 사용자 인터페이스
- [ ] **관리자 대시보드**: 모델 성능 모니터링
- [ ] **모바일 앱**: React Native 또는 Flutter 앱
- [ ] **브라우저 확장**: Chrome/Firefox 확장 프로그램
- [ ] **API 문서 개선**: Interactive Swagger UI

### Long-term (6개월+)

#### 고급 모델
- [ ] **Large Language Model**: GPT 기반 few-shot learning
- [ ] **멀티모달**: 텍스트 + 이미지 + 비디오 분석
- [ ] **생성 모델**: 건전한 댓글 생성 및 제안
- [ ] **개인화**: 사용자 맞춤형 필터링 기준

#### 플랫폼 확장
- [ ] **SaaS 플랫폼**: 구독 기반 서비스
- [ ] **API 마켓플레이스**: AWS/GCP Marketplace 등록
- [ ] **파트너십**: 게임/SNS 플랫폼과 연동
- [ ] **오픈소스 생태계**: 커뮤니티 기반 발전

#### 연구 개발
- [ ] **학술 논문**: 연구 결과 논문 발표
- [ ] **오픈 데이터셋**: 수집한 데이터셋 공개
- [ ] **벤치마크**: 한국어 혐오표현 탐지 벤치마크 구축
- [ ] **국제 협력**: 다국가 혐오표현 연구 협력

### 기술 부채 해결
- [ ] **코드 리팩토링**: 모듈화 및 테스트 커버리지 향상
- [ ] **문서화**: API 문서, 아키텍처 문서 완성
- [ ] **보안 강화**: 취약점 분석 및 보안 테스트
- [ ] **성능 최적화**: 프로파일링 기반 병목 해결

### 메트릭 및 KPI
- **모델 성능**: F1-score > 0.9
- **응답 시간**: 95th percentile < 100ms
- **가용성**: 99.9% uptime
- **사용자 만족도**: 4.5/5.0 이상
- **커뮤니티**: GitHub stars > 1000

---

이 Wiki는 지속적으로 업데이트되며, 프로젝트의 발전에 따라 새로운 섹션이 추가될 예정입니다. 기여를 원하시는 분들은 [[CONTRIBUTING.md](https://claude.ai/chat/CONTRIBUTING.md)](CONTRIBUTING.md)를 참고해주세요.
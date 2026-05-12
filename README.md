# 🎓 LangGraph AI Edu Generator

<div align="left">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/LangGraph-0052CC?style=flat-square&logo=git&logoColor=white"/>
  <img src="https://img.shields.io/badge/Gradio-FF7C00?style=flat-square&logo=gradio&logoColor=white"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
</div>

<br/>

> **OpenAI와 LangGraph를 활용한 PPT 기반 자동 강의 영상 생성 웹 서비스 (Intelligent Customized Education Solution)**

---

## 📖 프로젝트 개요
**LangGraph AI Edu Generator**는 PowerPoint(PPT) 파일을 입력으로 받아 자동으로 고품질의 강의형 영상을 생성하는 AI 기반 맞춤형 교육 솔루션입니다.

슬라이드 내부의 다중 모달 정보를 정밀하게 분석하고, 외부 지식 검색을 통해 내용을 보완하여 핵심 요약 및 발표 스크립트를 자동 생성합니다. 특히 사용자가 설정한 **강의 톤과 목소리**에 맞춰 대본이 작성되고 TTS(Text-to-Speech)로 음성화됩니다. 최종적으로 개별 슬라이드 영상들과 전체 내용을 요약하는 마무리 영상이 병합되어 **하나의 완성된 강의 콘텐츠로 제공**됩니다.

이러한 전 과정을 **LangGraph 기반으로 모듈화**하여 자동화와 확장성을 확보하였으며, 직관적인 **Gradio 웹 UI**를 통해 누구나 손쉽게 강의 영상을 제작할 수 있습니다.

---

## ✨ 핵심 기능 및 개선 사항

### 1. 🔄 State 및 그래프 구조 최적화
* **양방향 문맥 참조:** 단방향 검색만 가능했던 기존 구조의 한계를 극복하고, 전체 페이지 선행 요약 및 양방향 문맥 참조를 통해 자연스러운 강의 흐름을 구성합니다.
* **State 구조 단순화:** 복잡했던 State 구조를 `TypedDict`를 활용해 직관적으로 최적화하고, 데이터 누적 노드를 효율적으로 통합했습니다.
* **내용 자동 검토(Review):** 생성된 페이지별 내용과 스크립트를 비교하여 흐름이 적절한지 AI가 스스로 검토하는 파이프라인을 구축했습니다.

### 2. 🎛️ 사용자 맞춤형 강의 스타일 제어
* **강의 톤 커스터마이징:** 단순 요약을 넘어 *"친절하고 명료한 강의 톤"*, *"예시와 핵심 요점 중심"* 등 사용자가 원하는 프롬프트 지침을 직접 입력하여 대본의 스타일을 제어할 수 있습니다.
* **다양한 TTS 보이스 지원:** OpenAI의 다양한 음성 옵션(Alloy, Echo, Fable, Onyx, Nova, Shimmer)을 웹 인터페이스에서 간편하게 선택할 수 있습니다.

### 3. 📑 총괄 요약본 비디오 생성 기능
* **핵심 내용 반복 강조:** 긴 강의 내용으로 인해 핵심 파악이 어려웠던 점을 개선하고자, 강의 전체를 자동으로 요약하는 파이널 노드를 추가했습니다.
* **학습 효율 극대화:** 최종 결과물 후반부에 전체 요약 비디오를 삽입하여 학습 시간을 단축하고 복습 효율을 극대화했습니다.

### 4. 🖥️ 사용자 친화적 웹 인터페이스 (Gradio)
* **간편한 GUI 제공:** 코드 실행 환경에 익숙하지 않은 사용자도 파일 드래그 앤 드롭 및 손쉬운 옵션 선택만으로 강의 영상을 즉시 제작할 수 있도록 **Gradio 기반의 웹 UI**를 구축했습니다.

---

## 🛠️ 기술 스택 (Tech Stack)

* **Core AI & Framework:** OpenAI API (GPT-4o / TTS-1), LangChain, LangGraph
* **External Knowledge:** 웹 검색 Tool (SerpAPI / Tavily Search)
* **Media Processing:** MoviePy, gTTS / OpenAI TTS, PDF2Image
* **Frontend/Web:** Gradio

---

## ⚙️ 파이프라인 구조 (Workflow)

1. **설정 및 업로드:** Gradio UI를 통해 `.pptx` 파일 업로드 및 강의 톤/목소리 선택
2. **정보 분석 및 확장:** 슬라이드 이미지 변환, 텍스트 추출 및 외부 지식 검색 노드(`tool_search`) 실행
3. **스크립트 생성 및 검토:** 전체 흐름을 참조하여 페이지별 대본 작성 후, 스크립트의 적절성 검토 노드 실행
4. **미디어 렌더링:** 최종 통과된 스크립트를 바탕으로 TTS 음성 합성 및 개별 슬라이드 비디오 생성
5. **최종 병합:** 총괄 요약 영상 생성 후, 전체 개별 영상을 하나로 병합(`final_video`)하여 사용자에게 다운로드 제공

---

## 🚀 향후 전망 (Future Work)
* **UI/UX 고도화:** 대시보드 기능 확장 및 관리자 페이지 연동
* **다양한 포맷 지원:** 영상 전환 효과(Transition) 및 자막 자동 생성(SRT) 기능 추가
* **실시간 편집 기능:** 생성된 스크립트 및 슬라이드별 영상을 웹상에서 즉각 수정·반영할 수 있는 기능 도입

---

## 👥 프로젝트 팀원 (KT AIVLE School)
* **팀명:** AI 2반 4조
* **팀원:** 소한민, 김규민, 고영빈, 신동준, 이동현, 임현수, 정원제, 정찬진
* **최종 릴리즈:** 2026. 04. 28

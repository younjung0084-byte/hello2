# 🌌 Hello World — 별자리 UI

> 순수 HTML, 바닐라 CSS, 바닐라 JavaScript로 만든 인터랙티브 Hello World 페이지

[![버전](https://img.shields.io/badge/버전-v4.0-7eb8f7?style=flat-square)](https://github.com)
[![라이선스](https://img.shields.io/badge/라이선스-MIT-a5b4fc?style=flat-square)](#라이선스)
[![기술](https://img.shields.io/badge/기술-HTML%20%7C%20CSS%20%7C%20JS-c084fc?style=flat-square)](#기술-스택)

---

## ✨ 주요 기능

| 기능 | 설명 |
|------|------|
| 🌟 **별자리 하늘 배경** | 220개 이상의 별과 별자리 연결선이 실시간으로 반짝이는 캔버스 배경 |
| 🔤 **파티클 텍스트** | "HELLO WORLD" 문자를 수천 개의 파티클로 표현 |
| 🖱️ **마우스 인터랙션** | 마우스를 글자 위에 올리면 파티클이 흩어지고, 벗어나면 다시 복귀 |
| 💥 **클릭 폭발 효과** | 캔버스 위에서 클릭 시 파티클이 크게 폭발하듯 흩어짐 |
| 🃏 **3D 카드 틸트** | 마우스 위치에 따라 카드가 3D로 기울어지는 효과 |
| 🔮 **성운(Nebula) 레이어** | 보라·파랑 색감의 은은한 성운 글로우 효과 |
| 🌊 **유리형 카드 (Glassmorphism)** | 반투명 유리 질감의 컨테이너 디자인 |

---

## 🚀 시작하기

별도의 빌드 과정이나 패키지 설치가 필요 없습니다.

```bash
# 저장소 클론
git clone https://github.com/younjung0084-byte/hello2.git

# 폴더 이동
cd hello2
```

`index.html` 파일을 브라우저로 바로 열면 됩니다.

---

## 📁 프로젝트 구조

```
hello2/
├── index.html      # 전체 소스 (HTML + CSS + JS 통합)
├── .gitignore      # Git 제외 파일 목록
└── README.md       # 프로젝트 소개 (현재 파일)
```

---

## 🛠️ 기술 스택

- **HTML5** — 시맨틱 마크업
- **CSS3** — 변수, 애니메이션, Glassmorphism, 반응형 레이아웃
- **Vanilla JavaScript** — Canvas API, 파티클 시스템, 마우스 이벤트
- **Google Fonts** — [Outfit](https://fonts.google.com/specimen/Outfit) 폰트

> 외부 라이브러리 및 프레임워크를 전혀 사용하지 않는 순수 웹 기술로 구현되었습니다.

---

## 📌 버전 히스토리

| 버전 | 내용 |
|------|------|
| **v4.0** | 별자리 하늘 배경 추가, 파티클 유휴 상태(idle) 고정 수정 |
| **v2.0** | 인터랙티브 파티클 텍스트 시스템 구현 |
| **v1.0** | 프로젝트 초기 세팅 |

---

## 🎮 사용 방법

1. 브라우저에서 `index.html`을 열기
2. **마우스를 HELLO WORLD 글자 위**에 올리면 파티클이 흩어짐
3. **클릭**하면 더 강하게 폭발
4. 글자에서 마우스를 **벗어나면** 파티클이 원래 글자 모양으로 복귀
5. **Initialize System** 버튼을 클릭하면 시스템 연결 애니메이션 실행

---

## 📄 라이선스

MIT License © 2026 younjung0084-byte

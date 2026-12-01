# 👋 안녕하세요, 이재혁입니다

컴퓨터공학을 전공하며 **소프트웨어 개발자 / 게임 개발자**를 목표로 공부하고 있는 대학교 1학년입니다.
문제를 해결하고, 눈에 보이는 결과물을 만드는 개발자가 되고 싶습니다.

---

## 🎮 AI 멀티미디어 작품: Debug Quest

> 개발자는 매일 버그와 싸운다. 그렇다면 그 싸움을 게임으로 만들면 어떨까?

### 이미지

![Debug Quest 이미지]

<img width="1024" height="572" alt="artwork" src="https://github.com/user-attachments/assets/89cb1dc7-b1ea-4244-ab24-6b1421b7ff33" />


### 영상



https://github.com/user-attachments/assets/7a5fb32f-949a-4669-89b2-55689787c958



---

## 💡 제작 의도

저는 컴퓨터공학을 전공하며 소프트웨어 개발자, 그중에서도 게임 개발자를 꿈꾸고 있습니다.
아직 직접 게임을 완성해 본 적은 없지만, **앞으로 만들고 싶은 게임을 먼저 이미지와 영상으로 그려 보고 싶었습니다.**

개발자는 매일 버그와 싸우는 직업이라고 생각했습니다. 그래서 오류(bug)를 벌레 모양의 몬스터로,
이를 해결하는 개발자를 코드 검을 든 기사로 표현했습니다. 몬스터가 쓰러질 때 `ERR`, `404` 같은
오류 메시지가 부서지고 초록색 `FIXED!` 문구가 뜨는 장면에는 **문제를 해결했을 때의 성취감**을 담았습니다.

또한 AI에게 원하는 장면을 전달하는 과정은 개발에서 요구사항을 정확하게 전달하는 일과 닮아 있었습니다.
이 작품을 시작으로, 언젠가 게임 엔진(Unity 등)으로 실제 게임을 만들어 보는 것이 목표입니다.

---

## 🛠️ 사용한 AI 도구

| 용도 | 도구 | 선택 이유 |
|------|------|-----------|
| 이미지 생성 | Gemini | 대화하듯 수정 요청을 할 수 있어서 버전별 비교가 쉬움 |
| 영상 생성 | Gemini | 완성한 이미지를 그대로 영상으로 이어서 만들 수 있음 |

---

## 🧭 제작 과정

### 0단계. 주제 정하기
처음에는 "클라우드 위에서 보안을 지키는 개발자"를 주제로 이미지를 만들어 보았습니다.
하지만 제가 희망하는 진로가 소프트웨어/게임 개발자라는 점을 다시 정리하면서,
**"버그와 싸우는 게임"**으로 주제를 바꾸었습니다. 이 과정에서 작품의 주제는
내 진로와 직접 연결되어야 설득력이 있다는 것을 느꼈습니다.

### 1단계. 이미지 v1 생성
**프롬프트**
> Create a digital illustration of a game concept art in quarter-view 3D
> action game style. A small knight with a glowing blue code-sword fights
> glitchy bug monsters made of broken code fragments and red error symbols.
> The arena floor is a floating platform with lines of code scattered
> around. Fantasy meets neon cyber atmosphere, dynamic battle pose, magical
> hit effects, polished game concept art, wide shot, high detail, 16:9 ratio.

- **결과**: 쿼터뷰 시점의 떠 있는 전투 플랫폼, 코드 검을 든 기사, 벌레 모양의 적이
  `ERR`, `404` 문구와 함께 부서지는 장면이 의도대로 표현되었습니다. 체력바(HP bar)까지 들어가 실제 게임 화면 같은 느낌이 났습니다.
- **아쉬웠던 점**: 적을 물리쳤을 때의 보상감(해결됐다는 표시)이 없었고, 주인공이 작게 표현되었습니다.

![v1 이미지]

<img width="1024" height="572" alt="v1" src="https://github.com/user-attachments/assets/7b64f07c-a6d2-404b-9934-db8054cf4a6c" />


### 2단계. 이미지 v2 수정
**수정 프롬프트**
> 기사를 화면 높이의 약 40% 크기로 키우고 화면 중앙에 배치해줘.
> 적이 맞는 지점에 초록색으로 "FIXED!" 문구와 체크 표시 이펙트를
> 추가해줘. 나머지 구도와 색감은 그대로 유지해줘.

- **결과**: 적이 쓰러지는 지점에 초록색 `FIXED!`와 체크 표시가 추가되었고, 적의 파편 색도 빨강에서 초록으로 바뀌어 "에러가 고쳐지는" 느낌이 분명해졌습니다.
- **한계**: 기사의 크기와 위치를 바꾸는 요청은 거의 반영되지 않았습니다.
  한 번에 두 가지를 요청하면 일부만 반영된다는 것을 알게 되었습니다.
- **최종본 선택 이유**: "버그를 고친다"는 작품의 핵심 메시지가 `FIXED!` 문구로 분명하게 드러나 v2를 최종 이미지로 선택했습니다.

![v2 이미지]

<img width="1024" height="572" alt="artwork" src="https://github.com/user-attachments/assets/22b5002e-9fe9-476b-9ab5-279fe7fff523" />


### 3단계. 영상 제작
최종 이미지를 영상으로 만들었습니다.

**프롬프트**
> The knight swings the glowing code-sword, bug monsters shatter into
> green and red pixels, the green "FIXED!" text with a checkmark pulses
> with light, cyan slash trails glow, floating code lines drift slowly,
> slight camera push-in, 5 seconds, smooth motion

- **결과**: 이미지 한 장이 "전투 → 승리 → 마무리 포즈"로 이어지는 약 10초 영상이 되었습니다.
  기사가 검을 휘두르면 `FIXED!`가 터지고, 몬스터가 사라진 뒤 초록색 0과 1 입자가 흩날리며 끝납니다.
  이미지의 배경과 색감도 영상에서 일관되게 유지되었습니다.
  



- **아쉬웠던 점**
  - 프롬프트에는 5초라고 썼지만 결과는 약 10초로 나와, 길이 지시가 그대로 반영되지 않았습니다.
  - 처음에는 쿼터뷰 시점이었지만 뒤로 갈수록 카메라가 낮아지고 기사가 크게 보이면서 시점이 달라졌습니다.
  - 이미지 속 기사와 영상 끝의 기사는 갑옷 디테일이 조금 다르게 보였습니다.

---

## 📝 느낀 점

- **프롬프트는 명세서와 비슷하다.** 막연하게 쓰면 결과도 막연했고, 구체적으로 쓸수록 의도에 가까워졌습니다.
- **수정은 한 번에 하나씩.** 여러 가지를 한꺼번에 요청하면 일부만 반영되어, 원인을 찾기 어려웠습니다. 버그를 고칠 때 한 번에 하나씩 바꿔 보는 것과 같다고 느꼈습니다.
- **AI 결과는 검증이 필요하다.** 요청한 내용이 반영됐는지, 일관성이 유지되는지 직접 확인하고 기록하는 과정이 필요했습니다.
- **다음에 해 보고 싶은 것**: 이 컨셉을 바탕으로 게임 엔진에서 간단한 전투 프로토타입을 직접 만들어 보고 싶습니다.

---

## 🔧 Tech Stack / Contact

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)

### About
- **Major**: Computer Science
- **Interests**: Software Development, Game Development
- **GitHub**: [@wogur0703](https://github.com/wogur0703)

<!--
**wogur0703/wogur0703** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

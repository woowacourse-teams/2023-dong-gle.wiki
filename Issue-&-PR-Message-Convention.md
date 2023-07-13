# Issue & PR Message Convention

## Issue

- title: `기능 요구사항` 

  - 개조식으로 제목 작성

    ex) `로그인 기능 구현`
    
- 담당자 추가하기

- 라벨
    - `backend`, `frontend`
    - `feature`, `refactor`, `test`,  `bug`, `setting`, `infra`, `UI`
    - `docs`
        
- 세부 메시지 (템플릿 사용)
    
    ```markdown
    ⏰ Estimated Time(예상 소요 시간, (시간 단위))

    🛠️ Description(기능 개발 맥락, 배경: optional)
    
    ✅ Tasks(구현할 사항들을 명시한다)
    
    📝 Note(참고 사항: optional)
    
    ```
  - 참고 예시

    <image src="https://github.com/woowacourse-teams/2023-dong-gle/assets/50096374/15f9c357-8746-470e-aafb-97038f77958b" width = 500px/>

---

## PR Message
- Merge title
    - feature → develop: `[FE | BE | All] type: subject`
    - develop → main: `{요구사항 이름}`?
- 라벨
    - `backend`, `frontend`
    - `feature`, `refactor`, `test`,  `bug`, `setting`, `infra`, `UI`
    - `docs`
- 세부 메시지
    
    ```markdown
    ### 🛠️ Issue
    - closed: #3
    
    ### ✅ Tasks
    - 
    
    ### ⏰ Time Difference
    - `기존 예상 시간` -> `실제 소요 시간`
    
    ### 📝 Note (optional)
    - 
    ```
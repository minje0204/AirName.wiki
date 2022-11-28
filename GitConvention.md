# Git Convention

## Git Branch

- Sub Pjt 1은 개인 프젝이므로 깃 플로우 전략 선택 안함

- 팀원들 기존 깃 전략
    
    염수홍 : main > develop > fe develop,be develop >feature
    
    전선영 : main > fe,be > feature
    
    김상협 : main > develop > fe,be > feature
    
    윤여빈: main > dev > backend/feature/기능, frontend/feature/기능
    
    정지은: master > develop > feature (FE_미팅룸)
    

### 깃 전략

- main > dev > feature/BE/기능명, feature/FE/기능명
- Pascal 케이스

## Git Commit message

- 커밋 메시지는 `[지라 이슈] 태그값: 커밋 설명` 로 해주세요.
    - 태그 값
        
        feat : 새로운 기능에 대한 커밋
        fix : 버그 수정에 대한 커밋
        build : 빌드 관련 파일 수정에 대한 커밋
        chore : 그 외 자잘한 수정에 대한 커밋
        ci : CI관련 설정 수정에 대한 커밋
        docs : 문서 수정에 대한 커밋
        style : 코드 스타일 혹은 포맷 등에 관한 커밋
        refactor :  코드 리팩토링에 대한 커밋
        test : 테스트 코드 수정에 대한 커밋
        
    
    <aside>
    💡 $ git commit -m [#S07P12A506-415] fix: 검색할 때 돌려주는 데이터에 memberLink로 보내주기(유저가 작성한 Post찾을 때)
    
    </aside>
    

## Git Merge Request

- **Title**
    - Merge Request 메시지 제목을 `[브랜치명] 상태값` 로 통일해주세요.
    - 상태값
        - feature 병합
        - 버그 수정
        - 코드 개선
        - 기타
    
    ![Untitled](https://user-images.githubusercontent.com/32082727/204177006-b798eaf4-53fa-4a1b-856b-f16d2905e6da.png)
    
- **description**
    - Template 사용
        
        ## 어떤 이유로 MR를 하셨나요?
        
        - [ ]  feature 병합(feature issue #를 남겨주세요)
        - [ ]  버그 수정(아래에 issue #를 남겨주세요)
        - [ ]  코드 개선
        - [ ]  기타(아래에 자세한 내용 기입해주세요
        
        ## Relevant issue number
        
        - 관련된 이슈 넘버가 있으면 이곳에 기입해주세요
        
        ## 스크린샷 및 세부 내용 - 왜 해당 MR이 필요한지 자세하게 설명해주세요 → 버그 수정, 코드 개선일 경우에 작성
        
        - 세부사항을 항목으로 설명해주세요
    

```markdown
## 😀 제목PR 제목과 똑같이 작성 (태스크 이름)

## ⛅️ 내용> 이 PR의 작업 요약여기에 작성

```

## 🎸특이사항

---

> 리뷰시 참고할만한 내용, 주의깊게 봐줬으면 하는 내용여기에 작성
> 

## 🎸테스트

---

> 어떻게 테스트 할 수 있을까요?여기에 작성
>
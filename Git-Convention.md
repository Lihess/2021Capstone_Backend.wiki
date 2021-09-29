📜 github 초기 설정

    git init  
    git add .  
    git commit -m '내용'   
    git remote add origin https://github.com/Lihess/2021Capstone_Backend
    git push -u origin master
    git clone 

📜 github 사용법

    1. 푸시 : 작업 내용 깃허브에 올리기
        git add 파일명  
        git add . : 작업한 파일 전체 업로드
        git commit -m '커밋 내용'
        git push origin 브랜치 명
    2. 풀 : 깃허브에 올라온 것 받기
        git pull origin 받을브랜치명
    3. 브랜치 관련
        git branch 브랜치명 : 브랜치 생성  
        git checkout 브랜치명 : 브랜치 전환, 코드가꼬이는 것을 막기 위해 해당 브랜치에서 작업합니당  
    4. 브랜치 병합
        git checkout 상위브랜치
        git merge 병합할브랜치 

🌱 github branchs  

    master : 최종 작업 상태 (배포버전)  
    test : 개인 작업을 합치기 위한 브랜치  
    seo : 서상균님의 개인 브랜치  
    lee : 이은비님의 개인 브랜치
 
🌕 commit rule

    키워드 : 내용 
    (#이슈번호)

    - 커밋 키워드
    feat    : 기능 (새로운 기능)
    fix     : 버그 (버그 수정)
    refactor  : 리팩토링
    style   : 스타일 (코드 형식, 세미콜론 추가: 비즈니스 로직에 변경 없음)
    docs    : 문서 (문서 추가, 수정, 삭제)
    test    : 테스트 (테스트 코드 추가, 수정, 삭제: 비즈니스 로직에 변경 없음)
    chore   : 기타 변경사항 (빌드 스크립트 수정 등)


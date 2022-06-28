## 기본 세팅
1. develop 브랜치 생성
2. 로컬과 원격 연결
```
git push --set-upstream origin develop
```
3. develop 브랜치 디폴트로 설정
<br>

## 작업시
### 1. 이슈 생성
- 커밋할 때처럼 기능 단위로 작게!
- 예) [Feat] 헤더 컴포넌트 개발
<br>

### 2. 로컬에서 브랜치 생성 후 작업
- ❗ 주의: main이 아니라 develop에 있는 상태에서 만들기
```
git branch Feat/<issue_number>/<짧은 설명>
```
   - 예) git branch Feat/#12/헤더 컴포넌트
   - 브랜치 이동: git switch Feat/#12/헤더 컴포넌트 (조금만 쓰고 탭 누르면 자동완성 됩니다!)
<br>

### 3. commit & push
```
git add .
git commit -m '#이슈 번호 - 키워드: 상세 설명'
git push origin 브랜치명
```
키워드는 [25일 회의록](https://github.com/Likelion-Project-3/yeondu-market/wiki/6%EC%9B%94-25%EC%9D%BC-%ED%9A%8C%EC%9D%98#%ED%82%A4%EC%9B%8C%EB%93%9C) 컨벤션 참고

<br>

### 4. 깃헙에서 PR 날리고 브랜치 삭제
PR 템플릿 (PR 제목은 자동으로 써있을 거예요!)
```
제목 | (예시_#1 - Feat: 버튼 컴포넌트 개발)
본문 | 내용 + close #이슈번호 (close, closes, closed 다 상관 X/ 
       이 내용을 쓰면 프로젝트 칸반에서 자동으로 in progress 단계로 옮겨지고, 머지되면 자동으로 done으로 이동)
```
<br>

### 5. PR 코멘트 받으면 머지하기
<br>

### 6. 원격에서 브랜치 삭제
<br>

### 7. 로컬에서 브랜치 삭제
   - ❗ 주의: develop 브랜치에서 삭제하기
```
git branch -D Feat/#12
```
<br>

### 8. git fetch, pull로 동기화 확인 후 1부터 반복 작업
<br>

## ❗ 주의할 점
- 항상 git fetch로 원격과 로컬 동기화 확인 (내 develop과 origin이 나란히 있는지 확인하기)
- 안맞다면 develop 브랜치에서 git pull
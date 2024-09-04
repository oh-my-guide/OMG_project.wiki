# 📌 PR Convention

### 1. `title`: **[#관련이슈번호] 제목** 형식으로 명확하고 간결하게 작성
### 2. `description`: PR 템플릿 양식에 맞게 작성
- **PR 템플릿 양식**
```java
### 설명

### 관련 이슈
Closes 

### 변경 유형
- [ ] 버그 수정
- [ ] 새로운 기능
- [ ] 코드 개선
- [ ] 문서 업데이트

### 체크리스트
- [ ] 이 프로젝트의 코딩 스타일 가이드를 준수했습니다.
- [ ] 제가 작성한 코드를 스스로 리뷰했습니다.
- [ ] 이해하기 어려운 부분에 주석을 추가했습니다.
- [ ] 문서에 변경 사항을 반영했습니다.
- [ ] 새로운 경고를 생성하지 않습니다.
- [ ] 변경 사항이 효과적임을 증명하는 테스트를 추가했습니다.
- [ ] 새로운 기능이나 수정 사항이 기존 테스트와 충돌하지 않음을 확인했습니다.

### 추가 설명

```

- **PR 템플릿 작성 예시**
```java
### 설명
로그인 기능을 구현했습니다. 이 기능에는 로그인 폼과 인증 로직이 포함됩니다.
    
### 관련 이슈
Closes #1
    
### 변경 유형
- [ ] 버그 수정
- [x] 새로운 기능
- [ ] 코드 개선
- [ ] 문서 업데이트
    
### 체크리스트
- [x] 이 프로젝트의 코딩 스타일 가이드를 준수했습니다.
- [x] 제가 작성한 코드를 스스로 리뷰했습니다.
- [x] 이해하기 어려운 부분에 주석을 추가했습니다.
- [x] 문서에 변경 사항을 반영했습니다.
- [x] 새로운 경고를 생성하지 않습니다.
- [x] 변경 사항이 효과적임을 증명하는 테스트를 추가했습니다.
- [x] 새로운 기능이나 수정 사항이 기존 테스트와 충돌하지 않음을 확인했습니다.
    
### 추가 설명
- 로그인 폼은 이메일과 비밀번호 입력 필드로 구성됩니다.
- 인증 로직은 JWT를 사용하여 구현되었습니다.
- 추가로 필요한 기능이나 수정 사항이 있으면 알려주세요.
    
```

### 3. `Reviewers`: PR을 리뷰하고 피드백을 제공하며, 변경 사항을 승인하거나 요청할 수 있는 담당자
- 코드 리뷰와 피드백 제공 
- 승인/거부: 리뷰어는 PR을 승인하거나 수정이 필요하다 판단되면 변경을 요청할 수 있음 
- 병합 요청: 리뷰어가 PR을 승인하면 PR을 메인 브랜치에 병합할 수 있음
### 4. **`Assignees`**: 해당 PR을 책임지고 처리할 담당자
### 5. **`Labels`**: PR의 유형, 우선 순위, 상태 등을 구분
- PR 라벨 목록
    - 유형 라벨

        | 라벨 이름 | 설명 |
        | --- | --- |
        | feature | 새로운 기능 추가 |
        | bugfix | 버그 수정 |
        | refactor | 코드 리팩토링을 포함 |
        | documentation | 문서 업데이트를 포함 |
    - 우선 순위 라벨
        
        | 라벨 이름 | 설명 |
        | --- | --- |
        | priority:high | 높은 우선순위 |
        | priority:medium | 중간 우선순위 |
        | priority:low | 낮은 우선순위 |
    - 상태 라벨
        
        | 라벨 이름 | 설명 |
        | --- | --- |
        | ready for review | 리뷰가 준비된 상태 |
        | in review | 현재 리뷰 중인 상태 |
        | awaiting changes | 리뷰어의 피드백에 따라 수정이 필요한 상태 |
        | approved | 승인된 상태 |
### 6. **`Projects`**: 현재 프로젝트로 지정
💡 **PR 생성 시 자동으로 PR 템플릿 양식 지정하는 방법**
- 프로젝트에 `.github` 디렉토리 생성 후 `pull_request_template.md` 파일 생성

    ![Untitled (1)](https://github.com/user-attachments/assets/7b2a4d24-f017-4066-aa3e-a3b249878cf3)

- `pull_request_template.md` 파일 내부에 템플릿 작성 후 push하면 끝

<br/>

# 📌 PR 생성 절차

## 1. 기능 구현에 필요한 작업은 개인 브랜치에서 진행하며 Commit Convention 형식을 지켜 Commit 후 원격 저장소에 Push 한다.
> 예시
1. 인텔리제이에서 Commit 메시지 작성

   ![Untitled (2)](https://github.com/user-attachments/assets/65fcc259-8d29-49c3-8e28-a13711e04151)

2. GitHub에서 커밋 내역을 확인할 수 있다.

    ![Untitled (3)](https://github.com/user-attachments/assets/2fe747fb-20a2-4c22-83ce-3b8c50b38f03)

3. GitHub에서 커밋 내역을 확인할 수 있다.

   ![Untitled (4)](https://github.com/user-attachments/assets/a11195b4-d89a-4146-afdd-aef4acf86883)

4. 커밋이 관련 Issue에 자동으로 추가된 것을 볼 수 있다.

   ![Untitled (5)](https://github.com/user-attachments/assets/f3d5bcf4-f61d-4b8e-82c0-597947ac8f6e)


## 2. 기능이 완전히 구현되었을 때 GitHub에서 PR을 생성한다.
> 예시
1. GitHub에서 PR 탭으로 가서 PR을 생성한다.

   ![Untitled (6)](https://github.com/user-attachments/assets/3b727c0b-9dfb-4e6d-9357-1a412533e036)

2. 개인 브랜치에서 작업한 Commit들이 나타나있다.

   ![Untitled (7)](https://github.com/user-attachments/assets/c61fd4da-95c5-471a-9c49-1acab1292ad1)

## 3. base 브랜치(develop 브랜치)와 compare 브랜치(개인 브랜치)를 선택한 뒤, PR Convention 형식을 지켜 작성한다.
> 예시
1. PR 템플릿 양식에 맞춰서 작성한 모습 (다른 커밋으로 작성한거라 위 커밋 예시와 관련 이슈가 다름)

   ![Untitled (8)](https://github.com/user-attachments/assets/e94d92fd-5c41-4324-8ca7-3455670483c2)

## 4. 팀원(Reviewers)들이 PR을 리뷰하고 피드백한다. 필요 시 추가 커밋을 통해 PR을 업데이트한다.

## 5. 리뷰가 완료되고 승인되면 Merge Pull Request 버튼을 눌러 PR을 병합한다.
- PR 내용에 Closes #이슈번호 키워드가 포함되어 있어 병합 시 해당 이슈가 자동으로 닫힌다.
> 예시
1. 리뷰와 승인을 받고 병합한다.

   ![Untitled (9)](https://github.com/user-attachments/assets/7d9b993f-c89b-43f9-a6bb-06c39e47a056)

2. PR 내의 Closes #1 키워드로 인해 이슈가 자동으로 닫힌다.

   ![Untitled (10)](https://github.com/user-attachments/assets/51e6e744-ec81-4689-9afc-e59dcad80030)

3. 프로젝트 탭에서도 확인할 수 있다.

   ![Untitled (11)](https://github.com/user-attachments/assets/e4271c0d-5254-492a-93cb-23fd7e413416)

## 6. 병합이 완료된 후 Delete branch 버튼을 누르면 원격 저장소에서 해당 브랜치가 삭제된다. 로컬 저장소에서도 직접 해당 브랜치를 삭제한 뒤, 새로운 브랜치를 만들어 작업하도록 한다.
> 예시

![Untitled (12)](https://github.com/user-attachments/assets/5372a2a6-1431-47b2-969b-360134fc374e)

<br/>
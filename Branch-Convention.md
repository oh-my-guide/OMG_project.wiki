# 📌 Branch Convention

## 🌵 GitHub Flow + develop branch
<br/>
<br/>

<p align="center">
<img src="https://github.com/user-attachments/assets/ded5f21d-4245-4309-ae7c-c43866345a4c" width="350" height="300")
</p>

<br/>
<br/>

GitHub Flow 전략에 develop 브랜치를 더해 **`main`, `develop`, `feat` 총 세 종류의 브랜치를 사용**한다.

예시: **`develop/feat/register`**
<br/>

1. **`main`: 제품 출시 브랜치**
  - main 브랜치의 경우, 제품의 안정된 버전이 유지되는 메인 브랜치이다.
  - 즉, 배포 가능한 상태의 코드가 있는 브랜치로, 실제로 배포되는 코드는 main 브랜치에서 가져온다. 따라서 main 브랜치에는 안정적이고 테스트가 완료된 버전의 코드만이 반영되어야 한다.
2. **`develop`: 출시를 위해 개발하는 브랜치**
  - develop 브랜치는 개발단계에서 필요한 메인 브랜치로, 말 그대로 개발 작업이 진행되는 곳이다. 새로운 기능을 개발하고, 버그를 수정하고, 코드를 리팩토링하는 등의 작업이 develop 브랜치에서 이루어질 수 있다.
  - 그렇기 때문에 develop 브랜치는 지속적으로 업데이트되지만, 기능의 안정성이 보장되지는 않는 상태이다.
  - 즉, 최신 코드가 merge되는 브랜치이긴 하나, 개발 과정에서의 실험적인 기능이 추가될 수도 있기 때문에 배포되어 실제로 운영되고 있는 안정화 버전과는 얼마든지 내용이 다를 수 있다.
3. **`feat/{기능명}`: 새로운 기능을 개발하는 브랜치**
  - 기능을 개발할 때 feature 브랜치를 만들고, 브랜치를 이동할 때 check out 한다.
  - feature branch를 사용하여 병렬적 개발 체제를 확립할 수 있다. 
  - 기능 개발이 완료되면 develop 브랜치에 merge 한다.

<br/>
<br/>

# 📌 브랜치 보호 규칙

### ✅ 팀원 모두의 승인을 받아야 PR merge 가능하도록 설정
<p align="center">
<img src="https://github.com/user-attachments/assets/2baad54c-ec42-448d-bafa-b82db94240bd")
</p>

<br/>
<br/>
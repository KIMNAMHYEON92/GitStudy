안녕하세요. 김남현 입니다.

# 🚀 Git & GitHub Mastery Storage

> **"지속적인 기록은 완벽보다 위대하다."** \> Git의 기초부터 고급 워크플로우까지, 학습한 모든 내용을 체계적으로 정리하는 공간입니다.

-----

## 📑 목차

1.  [학습 목표](https://www.google.com/search?q=%23-%ED%95%99%EC%8A%B5-%EB%AA%A9%ED%91%9C)
2.  [기술 스택](https://www.google.com/search?q=%23-%EA%B8%B0%EC%88%A0-%EC%8A%A4%ED%83%9D)
3.  [커리큘럼 및 진행 상황](https://www.google.com/search?q=%23-%EC%BB%A4%EB%A6%AC%ED%81%98%EB%9F%BC-%EB%B0%8F-%EC%A7%84%ED%96%89-%EC%83%81%ED%99%A9)
4.  [오늘의 핵심 요약 (TIL)](https://www.google.com/search?q=%23-%EC%98%A4%EB%8A%98%EC%9D%98-%ED%95%B5%EC%8B%AC-%EC%9A%94%EC%95%BD-til)
5.  [나만의 Git 명령어 사전](https://www.google.com/search?q=%23-%EB%82%98%EB%A7%8C%EC%9D%98-git-%EB%AA%85%EB%A0%B9%EC%96%B4-%EC%82%AC%EC%A0%84)

-----

## 🎯 학습 목표

  * Git의 내부 동작 원리(Index, Head, Object) 이해
  * 다양한 브랜치 전략(Git Flow, GitHub Flow) 숙달
  * 협업 시 충돌(Conflict) 해결 능력 배양
  * GitHub Actions를 활용한 간단한 CI/CD 경험

-----

## 🛠 기술 스택

-----

## 📈 커리큘럼 및 진행 상황

| 단계 | 주제 | 상태 | 관련 문서 |
| :-- | :--- | :--: | :--: |
| 01 | Git 기초 (add, commit, log) | ✅ | [보러가기](https://www.google.com/search?q=./docs/01-basics.md) |
| 02 | Branch & Merge 전략 | 🏗️ | [보러가기](https://www.google.com/search?q=./docs/02-branching.md) |
| 03 | Remote Repository & Pull Request | ⏳ | - |
| 04 | Git Rebase & Cherry-pick | ⏳ | - |
| 05 | GitHub Actions 기초 | ⏳ | - |

-----

## 💡 오늘의 핵심 요약 (TIL)

> 매일 배운 내용 중 가장 중요했던 한 줄을 기록합니다.

  * **2024-05-20**: `git commit --amend`는 마지막 커밋 메시지를 수정할 뿐만 아니라 깜빡하고 빠뜨린 파일도 추가할 수 있다.
  * **2024-05-21**: `git rebase`는 커밋 히스토리를 깔끔하게 유지해주지만, 이미 Push된 브랜치에는 사용을 자제해야 한다.

-----

## 📓 나만의 Git 명령어 사전

### 자주 발생하는 상황별 해결책

  * **방금 한 커밋 취소하기 (파일은 유지)**
    ```bash
    git reset --soft HEAD~1
    ```
  * **작업 중 다른 브랜치로 잠시 이동해야 할 때**
    ```bash
    git stash
    git checkout <branch-name>
    ```
  * **특정 커밋만 현재 브랜치로 가져오기**
    ```bash
    git cherry-pick <commit-hash>
    ```

-----

## 📂 폴더 구조

```text
.
├── docs/               # 상세 이론 정리 문서
├── exercises/          # 실습용 더미 프로젝트
└── README.md           # 메인 대시보드
```

-----

### 🙌 Contact & Feedback

  * **Email**: your-email@example.com
  * **Blog**: [나의 기술 블로그 링크]

-----

### 💡 작성 팁:

1.  **Shields.io**: 위 템플릿의 기술 스택 부분처럼 배지를 사용하면 시각적으로 훨씬 예뻐집니다.
2.  **Emoji 활용**: 섹션 제목 앞에 이모지를 붙이면 가독성이 좋아집니다.
3.  **상대 경로 링크**: `[보러가기](./docs/01-basics.md)` 처럼 내부 문서로 연결되는 링크를 적극 활용하세요.
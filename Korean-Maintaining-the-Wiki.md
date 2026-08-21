# 위키 유지 관리

GitHub 위키는 별도의 Git 저장소입니다. GitHub 명령줄 인터페이스(`gh`)는 Git 인증, 위키 활성화 또는 열기, 저장소 컨텍스트 제공을 할 수 있지만, 현재 위키 페이지를 생성하거나 편집하는 기본 명령은 포함되어 있지 않습니다.

## 한 번 설정

GitHub가 복제를 위해 위키 저장소를 노출하기 전에 첫 번째 페이지가 존재해야 합니다. 이 위키는 이미 초기화되어 있으므로, 유지 관리자는 로컬 워크플로를 직접 사용할 수 있습니다.

Git 인증 및 자격 증명 관리를 구성합니다:

```powershell
gh auth login
gh auth setup-git
```

위키 저장소를 복제합니다:

```powershell
git clone https://github.com/Appshines/Voice2Win.wiki.git
Set-Location Voice2Win.wiki
```

## 편집 및 게시

각 마크다운 파일은 한 페이지입니다. 파일 이름이 페이지 주소가 됩니다. 예를 들어, `Getting-Started.md`는 `Getting-Started`로 게시됩니다. `_Sidebar.md`는 네비게이션 사이드바를 제어합니다.

편집 후:

```powershell
git add --all
git commit -m "Update Voice2Win user guide"
git push
```

위키 저장소의 기본 브랜치에 푸시된 변경 사항만 독자에게 보입니다.

## 유용한 GitHub CLI 명령어

위키 열기:

```powershell
gh browse --wiki --repo Appshines/Voice2Win
```

기능이 활성화되어 있는지 확인:

```powershell
gh repo view Appshines/Voice2Win --json hasWikiEnabled
```

필요하다면 활성화:

```powershell
gh repo edit Appshines/Voice2Win --enable-wiki
```

## 콘텐츠 규칙

- 페이지를 언어별로 그룹화하고 각 언어에서 일관된 레이블을 사용합니다.
- **홈**은 간단하게 유지하고, 자세한 정보는 별도의 집중된 페이지로 연결합니다.  
- 페이지가 추가, 삭제, 또는 이름이 변경될 때마다 `_Sidebar.md`를 업데이트합니다.  
- 버전 특정 스크린샷이나 정확한 다운로드 파일명보다 안정적인 설명을 우선합니다.  
- 플랫폼별 차이를 명확히 문서화합니다.  
- 페이지에서 처음 나타나는 약어는 처음에 설명합니다.  
- 페어링 토큰, 비밀번호, 개인 로그 또는 개인 녹음을 절대 공개하지 않습니다.  
- 페이지 이름을 변경한 후 모든 내부 링크를 테스트합니다.

GitHub 공식 가이드: [위키 페이지 추가 또는 편집](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages).


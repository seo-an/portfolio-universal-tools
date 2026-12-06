# Kosha (코샤) — portfolio-universal-tools

일상 업무와 자동화에 활용할 수 있는 독립 Python 도구 모음입니다. 특정 AI 에이전트, AWS, Slack, HR 업무 환경에 의존하지 않습니다.

## 도구

| 모듈 | 기능 | 선택 의존성 |
|---|---|---|
| [analysis](analysis/README.md) | 숫자 배열의 기술통계 | 표준 라이브러리만 사용 |
| [pdf_tools](pdf_tools/README.md) | PDF 페이지 병합·분할 | pdf: pypdf==7.2.0 |

Python 3.12 이상, uv 사용을 권장합니다. 기본 설치에는 외부 패키지가 없습니다. 필요한 도구만 extras로 선택합니다.

```bash
uv sync
uv run --extra analysis python -B -m unittest discover -s analysis/_tests -v
uv run --extra pdf python -B -m unittest discover -s pdf_tools/_tests -v
```

독립 CLI와 기존 모듈의 입력·출력 계약은 각 모듈 README를 참조하세요. PDF의 기존 파일·페이지 한도는 유지합니다. 실제 입력/출력 문서, 개인정보, 인증정보를 Git에 커밋하지 않습니다.

## 저장소 경계 및 이전

초기 분석·PDF 모듈 9개 파일은 기존 [Bhandara](https://github.com/seo-an/portfolio-hr-tools)의 commit `227d737b242ddb7aff48848c18b72c840a706cbe`에서 내용 변경 없이 복제했습니다. 이 단계에서는 기존 저장소의 모듈을 삭제하지 않습니다. 운영 소비자의 source root 전환과 독립 회귀 검증 후 별도 PR로 원본의 중복 모듈을 정리합니다.

AWS 호출, 인증·승인, 파일 수명, Docker 실행 및 AI 에이전트 연결은 소비자 쪽의 책임입니다. Hermes 운영 공유 환경은 이 프로젝트의 uv 환경과 독립적으로 관리합니다. PDF 선택 의존성은 기존과 같이 별도 실행 환경에서만 사용하며 Hermes 공유 환경에 추가하는 변경은 이 PR의 범위가 아닙니다. 공개 프로젝트의 lockfile은 실제 uv 해석 결과를 확보한 다음 추가할 예정입니다.

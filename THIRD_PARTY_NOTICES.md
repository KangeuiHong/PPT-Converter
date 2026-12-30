# 외부 라이브러리 및 서비스

PPT Converter 프로젝트 코드에는 동봉한 [MIT 라이선스](LICENSE)가 적용됩니다. 아래 외부 패키지, 서비스, 글꼴 및 응용 프로그램의 권리는 각 권리자에게 있습니다.

## 첫 실행에 설치되는 직접 의존성

배포 ZIP에는 다음 라이브러리 본체가 포함되어 있지 않습니다. 설치 프로그램은 requirements.txt를 사용해 Python 가상환경에 필요한 패키지를 설치합니다.

| 패키지 | 용도 | 출처 |
| --- | --- | --- |
| Pillow | 원본 이미지 읽기, 미리보기, 영역 추출 | [Pillow 라이선스](https://github.com/python-pillow/Pillow/blob/main/LICENSE) |
| PyYAML | 설계도 읽기 및 쓰기 | [PyYAML 라이선스](https://github.com/yaml/pyyaml/blob/main/LICENSE) |
| python-pptx | PowerPoint 파일 생성 | [python-pptx 라이선스](https://github.com/scanny/python-pptx/blob/master/LICENSE) |
| pywin32 | Windows PowerPoint 미리보기 연동 | [pywin32 프로젝트](https://pypi.org/project/pywin32/) |

간접 의존성과 정확한 버전은 설치 환경에 따라 달라집니다. 가상환경의 `python -m pip list`로 확인하고 설치된 각 패키지의 라이선스 파일을 참고하세요.

## 사용자가 준비하는 도구

- [Python](https://www.python.org/)과 Tcl/Tk는 프로그램 실행에 사용합니다.
- [OpenAI Codex](https://learn.chatgpt.com/docs/codex/cli)는 이미지 분석에 사용합니다. 로그인한 계정의 조건과 사용량 정책이 적용됩니다.
- [Microsoft PowerPoint](https://www.microsoft.com/microsoft-365/powerpoint)는 웹 미리보기에 사용합니다.
- [Pretendard](https://github.com/orioncactus/pretendard)는 기본 글꼴 이름으로 지정됩니다. 글꼴 파일은 제공하지 않습니다.

위 도구와 서비스는 별도로 제공됩니다. 변환하는 이미지와 문서의 이용 권한은 사용자가 확인해야 합니다.

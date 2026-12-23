# 안녕하세요, 빈유신입니다 

컴퓨터인공지능학부 학생입니다. 팀 프로젝트에서 **검토 업무 규칙과 기록**을 설계·구현하고, 테스트로 검증하는 일을 주로 맡았습니다.

**기술 스택:** Python · Kotlin · SQL · Streamlit · Firebase Authentication · Cloud Firestore · pytest · Git/GitHub · JCloud(Ubuntu)

---

## 🫀 Sunnybrook Cardiac MRI 기반 교육용 웹 PACS
> 2026-2 초급프로젝트 Term Project · 3인 팀 (김예찬, 김한울, 빈유신)

심장 MRI(DICOM) 영상을 웹에서 보고, 영상 처리와 AI 분할 결과를 확인한 뒤, **검토자가 판단 근거를 기록으로 남기는** 교육용 영상 관리 시스템입니다. 실제 진단용이 아닌 학습용입니다.

- 🔗 코드: https://github.com/PraiseChanKim/sunnybrook-cardiac-data
- 🌐 배포: http://s.jedutools.io:44045/
- 🎬 시연 영상: https://drive.google.com/file/d/1kIuShWC8U2pwnIUG08R23syZSBYzEimL/view

### 주요 기능
| 구분 | 기능 |
|---|---|
| 영상 | DICOM 조회, Cine 재생, 확대·이동, 좌심실 기능 분석 |
| 영상 처리 | CLAHE, Gaussian Blur, Canny Edge, ROI 분석, 전문가 윤곽 표시 |
| AI | 심장 영역 자동 분할(ONNX), Dice·IoU 성능 검증, LLM 참고 코멘트 |
| 검토 업무 | 역할별 권한(관리·검토·등록), 케이스 배정, 검토 메모, 상태 이력, 요약 리포트 |
| 배포 | JCloud 서버, systemd 서비스, Firebase 로그인 |

### 나의 역할과 기여 
팀에서 **검토 업무**를 맡아, "누가 어떤 케이스를 맡아 무엇을 보고 어떻게 판단했는지"가 기록으로 남도록 만들었습니다.

| 기능 | 내가 한 일 | PR |
|---|---|---|
| 검토 상태 전이·권한 | 접수 → 배정 → 검토 중 → 완료, 재검토 요청 흐름과 역할별 권한 규칙 (테스트 15개) | [#3](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/3) |
| 검토 메모 | 담당자만 작성, 수정 이력 보존, 메모에 당시 보던 영상·처리 방법·설정값 자동 기록 (테스트 21개) | [#20](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/20), [#21](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/21) |
| 검토 화면·요약 리포트 | 검토 패널, 첫 메모 저장 시 자동 검토 시작, 리포트 내려받기, 저장 직전 서버 역할 재확인 | [#37](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/37) |
| 로컬 테스트 도구 | Firebase 키 없이 역할별 화면을 확인하는 실행 도구 | [#38](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/38) |
| 사용자 역할 관리 | 계정 목록과 역할을 합쳐 보여 주고, 관리자가 역할 지정 (자기 변경 금지) | [#44](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/44) |
| AI 분할 결과 판정 | 검토자가 AI 결과를 승인·수정 필요·거절로 판정, 이유 필수, Dice와 함께 기록 | [#62](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/pull/62) |

- **코드 리뷰:** 팀원 PR #42(Firestore 전환), #49(역할별 접근 범위), #35(케이스 등록) 리뷰·승인
- **검증:** pytest 단위 테스트 + Streamlit AppTest 통합 테스트로 역할·상태 규칙 검증
- **문제 해결 기록:** [로컬 테스트 도구 화면 폭 오류](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/commit/073936eaced064352c0a2b118404b0efca8f0d4b), [AI 판정 칸이 사라지는 오류](https://github.com/PraiseChanKim/sunnybrook-cardiac-data/commit/cbd386c43958a500f741acced072f872578f9e6f)
###  실행 화면
| 영상 분석 중 메모 작성 | 검토하기 (메모·AI 판정·이력·리포트) |
|---|---|
| ![메모 작성](memo_input.jpg) | ![검토 기록](review_record.jpg) |

###  실행 방법
```bash
git clone https://github.com/PraiseChanKim/sunnybrook-cardiac-data.git
cd sunnybrook-cardiac-data
pip install -r requirements.txt
streamlit run app.py
```
※ Firebase 설정 파일(`.streamlit/secrets.toml`)과 데이터셋은 저장소에 포함되지 않습니다. 배포 사이트에서 바로 확인할 수 있습니다.
